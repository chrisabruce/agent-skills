# SurrealDB Patterns

> **Always use SurrealDB v3 server with the v3 `surrealdb` Rust SDK.** Do not use the v2 SDK against a v3 server — `RecordId`, errors, and connection APIs all differ.

## Connection and State

```rust
use surrealdb::engine::any::Any;
use surrealdb::{RecordId, Surreal};   // v3 — RecordId is at the crate root

pub type Db = Surreal<Any>;

pub struct AppState {
    pub db: Db,
    pub config: Config,
}
```

## Schema — Always SCHEMAFULL

```surql
-- db/schema.surql — always represents the current complete schema

DEFINE TABLE user SCHEMAFULL;
DEFINE FIELD email ON user TYPE string ASSERT string::is::email($value);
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
#[derive(Debug, Serialize, Deserialize)]
pub struct MemberOf {
    pub id: RecordId,
    pub r#in: RecordId,        // user
    pub out: RecordId,         // team
    pub role: Role,            // enum
    pub joined_at: DateTime<Utc>,
}

#[derive(Debug, Serialize, Deserialize)]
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
DEFINE FIELD email ON user TYPE string ASSERT string::is::email($value);
-- ... full initial schema
```

Track applied migrations:

```surql
DEFINE TABLE _migrations SCHEMAFULL;
DEFINE FIELD name ON _migrations TYPE string;
DEFINE FIELD applied_at ON _migrations TYPE datetime DEFAULT time::now();
DEFINE INDEX idx_migration_name ON _migrations FIELDS name UNIQUE;
```

## Testing with In-Memory Engine

```rust
// tests/common/mod.rs
use surrealdb::engine::any::Any;
use surrealdb::Surreal;

pub async fn setup_test_db() -> Surreal<Any> {
    let db = surrealdb::engine::any::connect("mem://")
        .await
        .expect("Failed to connect to in-memory SurrealDB");

    db.use_ns("test").use_db("test")
        .await
        .expect("Failed to set namespace/database");

    let schema = include_str!("../../db/schema.surql");
    db.query(schema).await.expect("Failed to apply schema");

    db
}
```

```rust
#[tokio::test]
async fn test_create_user() {
    let db = common::setup_test_db().await;

    let user: Option<User> = db
        .create("user")
        .content(CreateUser {
            email: "test@example.com".into(),
            name: "Test User".into(),
            password_hash: "hashed".into(),
        })
        .await
        .expect("Failed to create user");

    assert!(user.is_some());
    assert_eq!(user.unwrap().email, "test@example.com");
}
```

## RecordId — Use the SDK Type, Always

The v3 SDK exposes `surrealdb::RecordId` at the crate root. Use it everywhere a record id appears: model fields, function arguments, query parameters. Never substitute `String`, never reach for the v2 `Thing` name, never split/join id strings yourself.

```rust
use surrealdb::RecordId;

// Build from a known table + key — no formatting, no escaping bugs
let id = RecordId::from_table_key("user", user_key);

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

// ❌ v2 import path — won't even compile against the v3 SDK in some setups
//    and signals a mental model stuck on the old crate.
use surrealdb::sql::Thing;

// ❌ Storing ids as `String` on your structs to "make serde easier".
pub struct User { pub id: String, /* ... */ }
```

## Rules

- **Always `SCHEMAFULL`** — no schemaless tables. Concrete typed structs over flexible maps unless the shape is genuinely user-defined at runtime (and document why in a comment).
- **Use `surrealdb::RecordId`** everywhere — never `String`, never `Thing`, never string parsing.
- **Graph relations** for any entity relationship — prefer `RELATE` and edges-with-attributes over foreign-key fields.
- **Use `ASSERT`** for field validation at the database level.
- **Use `DEFAULT` and `VALUE`** for auto-populated fields like timestamps.
- **Use `DEFINE INDEX ... UNIQUE`** for uniqueness constraints.
- **Use parameterized queries** (`.bind(("name", value))`) — never interpolate user input into SurrealQL strings.
- **Test with in-memory engine** (`kv-mem` feature) — never hit a real database in tests.
- **Pin the SDK to the server major version** — v3 server ⇒ `surrealdb = "3"`. Re-verify after any dep bump.
- **When SurrealDB behaves unexpectedly**, search GitHub issues before assuming your code is wrong — v3 evolves quickly.

## Gotchas

- **v2 vs v3 SDK divergence** — `Thing` is gone, `RecordId` lives at the crate root, errors and `query().take(...)` semantics changed. Always verify against v3 docs and source, not older blog posts.
- **`SCHEMAFULL` silently drops undeclared fields** — declare every field your struct serializes.
- **`VALUE` runs on every update** (good for `updated_at`); **`DEFAULT` runs only on insert** when the field is missing.
- **Graph relation tables (`TYPE RELATION`) require both `FROM` and `TO` type constraints** — without them, queries that look right will silently return nothing.
- **`r#in` is the inbound field on edges** — Rust keyword escape is required (`pub r#in: RecordId`).
