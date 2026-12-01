# SurrealDB Patterns

> **New projects: SurrealDB 4 server (4.0.1+) with the v4 `surrealdb` Rust SDK.** The v4 SDK also connects to 3.x servers; the v3 SDK refuses a v4 server, so always upgrade the SDK first. Rust snippets below were verified to compile and pass tests on 2026-11-30 against `surrealdb` 4.0.1; SurrealQL was run against the `surrealdb/surrealdb:v4.0.1` image.

## Connection and State

```rust
use surrealdb::Surreal;
use surrealdb::engine::any::{self, Any};
use surrealdb::types::{RecordId, SurrealValue};   // v4: NOT at the crate root

pub type Db = Surreal<Any>;

#[derive(Clone)]
pub struct AppState {
    pub db: Db,                // cheap to clone; shares one connection
    pub config: Arc<Config>,
}

/// "ws://host:8000" in production, "surrealkv://path" for embedded, "mem://" in tests.
pub async fn connect(url: &str, ns: &str, database: &str) -> surrealdb::Result<Db> {
    let db = any::connect(url).await?;
    db.use_ns(ns).use_db(database).await?;
    Ok(db)
}
```

## Schema — Always SCHEMAFULL

```surql
-- db/schema.surql — always represents the current complete schema

DEFINE TABLE user SCHEMAFULL;
DEFINE FIELD email ON user TYPE string ASSERT string::is_email($value);   -- v4 name
DEFINE FIELD name ON user TYPE string ASSERT string::len($value) >= 1;
DEFINE FIELD password_hash ON user TYPE string;
DEFINE FIELD created_at ON user TYPE datetime DEFAULT time::now();
DEFINE FIELD updated_at ON user TYPE datetime DEFAULT time::now() VALUE time::now();
DEFINE INDEX idx_user_email ON user FIELDS email UNIQUE;

DEFINE TABLE team SCHEMAFULL;
DEFINE FIELD name ON team TYPE string;
DEFINE FIELD created_at ON team TYPE datetime DEFAULT time::now();
DEFINE FIELD updated_at ON team TYPE datetime DEFAULT time::now() VALUE time::now();

-- Graph relation: user is member of team with a role
DEFINE TABLE member_of SCHEMAFULL TYPE RELATION FROM user TO team;
DEFINE FIELD role ON member_of TYPE string ASSERT $value IN ["owner", "admin", "member"];
DEFINE FIELD joined_at ON member_of TYPE datetime DEFAULT time::now();
```

## Graph Queries — Favor Relations

For SaaS domains the graph is almost always the right shape. Reach for `RELATE` and edge tables before considering foreign-key columns. A single typed edge with attributes (`role`, `joined_at`, `permissions`, `weight`) replaces several tables and many JOINs.

```surql
-- Find all teams a user belongs to
SELECT ->member_of->team.* FROM user:abc;

-- Find all members of a team with their roles
SELECT <-member_of<-user.*, <-member_of.role FROM team:xyz;

-- Find all resources owned by teams the user belongs to
SELECT ->member_of->team->has_resource->resource.* FROM user:abc;
```

## Edges Carry Data — Don't Be Shy

A relation is just a table; give it the fields it deserves.

```surql
DEFINE TABLE invited_by SCHEMAFULL TYPE RELATION FROM user TO user;
DEFINE FIELD invited_at ON invited_by TYPE datetime DEFAULT time::now();
DEFINE FIELD scope      ON invited_by TYPE string ASSERT $value IN ["team", "org", "project"];
DEFINE FIELD accepted   ON invited_by TYPE bool DEFAULT false;

DEFINE TABLE follows SCHEMAFULL TYPE RELATION FROM user TO user;
DEFINE FIELD since   ON follows TYPE datetime DEFAULT time::now();
DEFINE FIELD muted   ON follows TYPE bool DEFAULT false;

DEFINE TABLE has_permission SCHEMAFULL TYPE RELATION FROM user TO resource;
DEFINE FIELD level   ON has_permission TYPE string ASSERT $value IN ["read", "write", "admin"];
DEFINE FIELD granted_at ON has_permission TYPE datetime DEFAULT time::now();
DEFINE FIELD granted_by ON has_permission TYPE record<user>;
```

Querying edges with their attributes:

```surql
-- Members + their role + when they joined
SELECT <-member_of.role AS role,
       <-member_of.joined_at AS joined_at,
       <-member_of<-user.* AS user
FROM team:xyz;

-- Resources where this user has at least write permission
SELECT ->has_permission[WHERE level IN ["write", "admin"]]->resource.*
FROM $auth_user;
```

In Rust, deserialize edges as their own typed struct — never as a stringly-typed map:

```rust
#[derive(Debug, Serialize, Deserialize, SurrealValue)]
pub struct MemberOf {
    pub id: RecordId,
    pub r#in: RecordId,        // user
    pub out: RecordId,         // team
    pub role: Role,            // enum
    pub joined_at: DateTime<Utc>,
}

#[derive(Debug, Serialize, Deserialize, SurrealValue)]
#[serde(rename_all = "lowercase")]
pub enum Role {
    Owner,
    Admin,
    Member,
}
```

## Versioned Migrations

Migrations are numbered sequentially and are idempotent where possible.

```surql
-- db/migrations/001_initial.surql
-- Migration: Initial schema
-- Date: 2024-01-15

DEFINE TABLE user SCHEMAFULL;
DEFINE FIELD email ON user TYPE string ASSERT string::is_email($value);
-- ... full initial schema
```

Apply migrations with `surreal sql` (see `make db-init` in [docker.md](docker.md)) or `db.query(...)` from the app. Don't use `surreal import` for schema files: in v4 it only accepts exports that begin with `OPTION IMPORT;`, and it skips field processing.

In v4, changing a field's type on a `SCHEMAFULL` table that already holds records may need `ALTER FIELD ... MIGRATE EXISTING ROWS`.

Track applied migrations:

```surql
DEFINE TABLE _migrations SCHEMAFULL;
DEFINE FIELD name ON _migrations TYPE string;
DEFINE FIELD applied_at ON _migrations TYPE datetime DEFAULT time::now();
DEFINE INDEX idx_migration_name ON _migrations FIELDS name UNIQUE;
```

## Testing with In-Memory Engine

Needs `surrealdb = { version = "4", features = ["kv-mem"] }` in `[dev-dependencies]`, and a bigger test stack in `.cargo/config.toml` (the in-memory engine hangs on multi-statement queries in debug builds otherwise):

```toml
[env]
RUST_MIN_STACK = "8388608"
```

```rust
// tests/common/mod.rs
pub async fn setup_test_db() -> anyhow::Result<Db> {
    let db = connect("mem://", "test", "test").await?;
    db.query(include_str!("../../db/schema.surql")).await?.check()?;   // .check() surfaces statement errors
    Ok(db)
}
```

```rust
#[derive(Debug, Serialize, Deserialize, SurrealValue)]
pub struct NewUser { pub email: String }

#[tokio::test]
async fn create_select_and_query_users() -> anyhow::Result<()> {
    let db = common::setup_test_db().await?;

    let created: User = db.create("user")
        .content(NewUser { email: "a@example.com".into() })
        .await?
        .expect("created");
    assert_eq!(created.id.table.as_str(), "user");

    let fetched: Option<User> = db.select(created.id.clone()).await?;
    assert_eq!(fetched.expect("fetched").email, "a@example.com");

    let mut res = db
        .query("SELECT * FROM user WHERE email = $email LIMIT 1")
        .bind(("email", "a@example.com".to_owned()))
        .await?;
    let found: Option<User> = res.take(0)?;
    assert_eq!(found.expect("found").id, created.id);

    // ASSERT is enforced by the database
    let bad: surrealdb::Result<Option<User>> =
        db.create("user").content(NewUser { email: "not-an-email".into() }).await;
    assert!(bad.is_err());
    Ok(())
}
```

## RecordId — Use the SDK Type, Always

The v4 SDK exposes the id type as `surrealdb::types::RecordId` (there is no `surrealdb::RecordId` at the crate root, and no `RecordId::from_table_key`). Use it everywhere a record id appears: model fields, function arguments, query parameters. Never substitute `String`, never reach for the v2 `Thing` name, never split/join id strings yourself.

```rust
use surrealdb::types::{RecordId, ToSql};

// Build from a known table + key — no formatting, no escaping bugs
let id = RecordId::new("user", user_key);
let user: Option<User> = db.select(("user", "alice")).await?;   // tuple form for one-offs

// Fields are public: id.table, id.key (RecordIdKey::String / Number / Uuid / Array / ...)
// RecordId has no Display impl in v4. When you need a string (JWT `sub`, URLs),
// use the SDK's SQL form and parser, which handle escaping:
let s = id.to_sql();                          // "user:alice", "user:`john-doe`"
let back = RecordId::parse_simple(&s)?;       // == id

// Pass through a query as a parameter — bound, escaped, typed
let mut res = db
    .query("SELECT * FROM $id")
    .bind(("id", id.clone()))
    .await?;
let user: Option<User> = res.take(0)?;

// Round-trip cleanly — no `to_string` + `split(':')` ever
let parent: RecordId = some_relation.r#in;
```

Anti-patterns (do not do these):

```rust
// ❌ String surgery — wrong on non-ascii keys, wrong on escaped table names,
//    wrong every time SurrealDB tightens id formatting.
let s = format!("user:{}", key);
let (table, key) = s.split_once(':').unwrap();

// ❌ Old import paths and constructors — none of these exist in the v4 SDK.
use surrealdb::sql::Thing;
use surrealdb::RecordId;
let id = RecordId::from_table_key("user", key);

// ❌ Storing ids as `String` on your structs to "make serde easier".
pub struct User { pub id: String, /* ... */ }
```

## Rules

- **Always `SCHEMAFULL`** — no schemaless tables. Concrete typed structs over flexible maps unless the shape is genuinely user-defined at runtime (and document why in a comment).
- **Use `surrealdb::types::RecordId`** everywhere — never `String`, never `Thing`, never string parsing. Derive `SurrealValue` on every struct and enum that crosses the SDK boundary.
- **Graph relations** for any entity relationship — prefer `RELATE` and edges-with-attributes over foreign-key fields.
- **Use `ASSERT`** for field validation at the database level.
- **Use `DEFAULT` and `VALUE`** for auto-populated fields like timestamps.
- **Use `DEFINE INDEX ... UNIQUE`** for uniqueness constraints.
- **Use parameterized queries** (`.bind(("name", value))`) — never interpolate user input into SurrealQL strings.
- **Test with in-memory engine** (`kv-mem` feature) — never hit a real database in tests.
- **SDK first, then server** — `surrealdb = "4"` works against 3.x and 4.x servers; never run a v3 SDK against a v4 server. Re-verify after any dep bump.
- **Always `ORDER BY`** when order matters — v4 no longer guarantees row order without it.
- **When SurrealDB behaves unexpectedly**, search GitHub issues before assuming your code is wrong — v4 is new.

## Gotchas

- **SDK path churn** — `Thing` (v2) is gone, and `RecordId` lives in `surrealdb::types` (not the crate root) with `RecordId::new`. Many blog posts and even older versions of this skill say otherwise. Verify against the v4 source/docs.
- **`SurrealValue` derive is required** — serde alone no longer satisfies `create`/`select`/`take`/`bind`.
- **`string::is::email` → `string::is_email`** — v4 rejects the old `::is::` names with a "did you mean" error. Check other `::is::` validators the same way.
- **Record ids from strings must be whole ids** — `type::record("user:john-doe")` errors in v4 (3.x silently returned `user:john`). Prefer `RecordId::new`.
- **A record id on a table that doesn't exist is an error** in v4, and writing to an undefined table needs `DEFINE TABLE` permission.
- **RocksDB is removed** — use `surrealkv://` (embedded or server). Existing RocksDB data is converted on first v4 start, which needs room for two copies.
- **`SCHEMAFULL` silently drops undeclared fields** — declare every field your struct serializes.
- **`VALUE` runs on every update** (good for `updated_at`); **`DEFAULT` runs only on insert** when the field is missing.
- **Graph relation tables (`TYPE RELATION`) require both `FROM` and `TO` type constraints** — without them, queries that look right will silently return nothing.
- **`r#in` is the inbound field on edges** — Rust keyword escape is required (`pub r#in: RecordId`).

## Upgrading from 3.x

- SurrealDB 4.0 is GA and recommended for **new** projects. For existing production 3.x databases the vendor recommends waiting for **4.1**, which brings better upgrade tooling; the 4.0 in-place upgrade is experimental and one-way.
- Order: move to the latest 3.3 → take and verify a `surreal export` → upgrade the Rust SDK to v4 (it still talks to 3.3) → start the first 4.0 node with `SURREAL_EXPERIMENTAL_UPGRADE_FROM_3X=true` (embedded: the `experimental_upgrade_from_3x` datastore option) → `REBUILD INDEX` for full-text, HNSW with `JACCARD`/`PEARSON`, and similar indexes.
- Bearer tokens issued before the upgrade are rejected; users must sign in again. `DEFINE ACCESS` keys aren't restored from exports and must be re-defined.
- Rollback = restore the export into 3.3. Writes made on 4.0 are lost.
- Sources: https://surrealdb.com/releases/4.0 and https://surrealdb.com/docs/build/migrating/from-old-surrealdb-versions/3x-to-4x
