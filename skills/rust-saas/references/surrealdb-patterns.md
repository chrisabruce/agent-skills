# SurrealDB Patterns

## Connection and State

```rust
use surrealdb::engine::any::Any;
use surrealdb::Surreal;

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

```surql
-- Find all teams a user belongs to
SELECT ->member_of->team.* FROM user:abc;

-- Find all members of a team with their roles
SELECT <-member_of<-user.*, <-member_of.role FROM team:xyz;

-- Find all resources owned by teams the user belongs to
SELECT ->member_of->team->has_resource->resource.* FROM user:abc;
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

## Rules

- **Always `SCHEMAFULL`** — no schemaless tables
- **Use `RecordId`** everywhere — never parse or construct IDs with string operations
- **Graph relations** for any entity relationship — prefer `RELATE` over foreign key fields
- **Use `ASSERT`** for field validation at the database level
- **Use `DEFAULT` and `VALUE`** for auto-populated fields like timestamps
- **Use `DEFINE INDEX ... UNIQUE`** for uniqueness constraints
- **Use parameterized queries** — never interpolate user input into SurrealQL strings
- **Test with in-memory engine** (`kv-mem` feature) — never hit a real database in tests
- **When SurrealDB behaves unexpectedly**, search GitHub issues before assuming your code is wrong. SurrealDB v3 is relatively new.

## Gotchas

- SurrealDB v3 changed many APIs from v2 — always verify against v3 docs, not older examples
- `RecordId` serialization format may differ between SurrealDB versions — always use the `RecordId` type, never string parsing
- `SCHEMAFULL` tables silently drop fields not defined in the schema — make sure all fields are declared
- `VALUE` clause runs on every update (good for `updated_at`), `DEFAULT` only on insert when field is missing
- Graph relation tables (`TYPE RELATION`) require both `FROM` and `TO` type constraints
