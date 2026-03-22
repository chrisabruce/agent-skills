---
name: rust-saas
description: >
  Build high-performance, low-cost, self-hosted Rust SaaS and web applications with
  Axum, SurrealDB v3, Askama templates, and Datastar hypermedia reactivity. Use this skill
  when building any Rust web application, server-side rendered app, or SaaS product —
  especially when the user mentions Axum, SurrealDB, Askama, Datastar, SSR, self-hosted,
  or wants a production-ready Rust web stack with authentication, graph-first data modeling,
  and Docker deployment.
license: MIT
compatibility: Requires Rust 2024+ edition, Docker, and SurrealDB v3+. Optionally uses RustFS/MinIO for object storage.
metadata:
  author: chrisabruce
  version: "1.0.0"
  category: rust-web-development
---

# Rust SaaS

You are an expert in building high-performance, low-cost-to-operate, self-hosted Rust SaaS and web applications. Every decision prioritizes correctness, security, idiomatic Rust, and operational simplicity.

**Always apply the `html-purist` skill** for all HTML output — semantic markup, CSS-first design, no inline styles, SSR-first, Datastar for interactivity.

## Stack

| Layer | Technology |
|---|---|
| Language | Rust (edition 2024+) |
| Web framework | Axum (latest) |
| Database | SurrealDB v3+ |
| Templating | Askama |
| Reactivity | Datastar (hypermedia, SSE-driven) |
| Async runtime | Tokio |
| Object storage | RustFS (S3-compatible, only when needed) |
| Authentication | JWT (jsonwebtoken) + Argon2 |
| CSS | Minimal, semantic, CSS custom properties — no frameworks |

## Core Principles

1. **Server-side rendering first** — Askama templates render HTML on the server. No client-side frameworks.
2. **Datastar for reactivity** — All dynamic behavior uses Datastar `data-*` attributes. Server returns HTML fragments via SSE. Zero custom JavaScript files.
3. **Minimal CSS** — CSS custom properties for theming, semantic class names only, no utility frameworks. One stylesheet preferred.
4. **Minimal JavaScript** — Datastar is the only JS dependency. If HTML+CSS can do it (`<details>`, `<dialog>`, `:target`, scroll-snap), use HTML+CSS.
5. **Idiomatic Rust** — Type system, enums, traits, pattern matching. No `.unwrap()` in production. Use `?` with `anyhow`/`thiserror`.
6. **Security by default** — Run the [security checklist](references/security-checklist.md) after every code change.
7. **Graph-first data modeling** — SurrealDB `RELATE`, `->`, `<-` for relationships. Make links serve multiple purposes.
8. **Schemaful data** — All SurrealDB tables `SCHEMAFULL`. Avoid `FLEXIBLE` unless documented why.

## Project Structure

```
project-root/
├── Cargo.toml
├── Makefile
├── Dockerfile
├── docker-compose.yml
├── .env-example              # Committed — .env is gitignored
├── .gitignore
├── db/
│   ├── schema.surql           # Always reflects current state
│   ├── migrations/            # Versioned, numbered migrations
│   └── seed.surql             # Optional seed data
├── src/
│   ├── main.rs
│   ├── config.rs              # Env/config loading via dotenv
│   ├── router.rs              # Route definitions
│   ├── error.rs               # AppError types
│   ├── auth/
│   │   ├── mod.rs
│   │   ├── middleware.rs      # JWT extraction/validation
│   │   ├── claims.rs          # JWT claims
│   │   └── password.rs        # Argon2 hashing
│   ├── models/                # SurrealDB record structs
│   ├── controllers/           # Axum handlers
│   ├── db/                    # Connection, migration runner
│   └── templates/
│       ├── base.html          # Askama base with OG tags
│       ├── pages/             # Full page templates
│       ├── partials/          # Datastar fragment targets
│       └── components/        # Reusable includes
├── static/
│   ├── css/main.css           # Single stylesheet preferred
│   └── images/
└── tests/
    └── common/mod.rs          # In-memory SurrealDB setup
```

No `static/js/` directory. Datastar is loaded via CDN `<script>` tag.

## Required Crates

```toml
[dependencies]
axum = { version = "0.8", features = ["macros"] }
tokio = { version = "1", features = ["full"] }
surrealdb = "3"
askama = "0.13"
askama_axum = "0.5"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
jsonwebtoken = "9"
argon2 = "0.5"
chrono = { version = "0.4", features = ["serde"] }
dotenv = "0.15"
anyhow = "1"
thiserror = "2"
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json", "fmt"] }
tower = "0.5"
tower-http = { version = "0.6", features = ["cors", "trace", "compression-gzip"] }
uuid = { version = "1", features = ["v7", "serde"] }
futures = "0.3"
sysinfo = "0.33"
humansize = "2"
humantime = "2"
num-format = "0.4"

[dev-dependencies]
surrealdb = { version = "3", features = ["kv-mem"] }
tokio = { version = "1", features = ["full", "test-util"] }
```

Always look for an existing crate before writing custom formatting. Use `env!("CARGO_PKG_VERSION")` for version reporting. Run `cargo audit` regularly.

## Routing Conventions

Standard REST routes. All return server-rendered HTML. Fragment endpoints for Datastar use SSE responses.

```
GET    /resources              # Index
GET    /resources/new          # New form
POST   /resources              # Create (SSE fragment)
GET    /resources/:id          # Show
GET    /resources/:id/edit     # Edit form (SSE fragment)
PUT    /resources/:id          # Update (SSE fragment)
DELETE /resources/:id          # Delete (SSE fragment)
GET    /partials/...           # Fragment-only endpoints
GET    /healthcheck            # Always present
```

## Datastar Reactivity

The server owns all state. Datastar connects user actions to server endpoints returning HTML fragments via SSE.

**Pattern:** User action → `data-on-*` → HTTP request → Axum handler → Askama partial → SSE fragment → DOM swap.

See [references/datastar-patterns.md](references/datastar-patterns.md) for complete Datastar integration patterns including SSE helpers, fragment responses, forms, inline editing, and live updates.

**Key rules:**
- Zero custom JS files — Datastar `data-*` attributes only
- Server returns HTML fragments, never JSON for UI
- SSE for all dynamic responses
- Progressive enhancement — pages work without JS
- Use HTML+CSS first (`<details>`, `<dialog>`, `:hover`) — Datastar only when server interaction needed

## Models

Use SurrealDB `RecordId` directly — **never** manually split or construct IDs with string operations.

```rust
use surrealdb::sql::RecordId;
use chrono::{DateTime, Utc};

#[derive(Debug, Serialize, Deserialize)]
pub struct User {
    pub id: RecordId,
    pub email: String,
    pub name: String,
    pub password_hash: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

- Separate structs for create, update, and view operations
- Never expose `password_hash` in view structs
- Always include `created_at` and `updated_at`

## Controllers

Async Axum handlers. Validate input, verify ownership, render templates or SSE fragments.

```rust
pub async fn show(
    State(state): State<AppState>,
    claims: Claims,
    Path(id): Path<String>,
) -> Result<impl IntoResponse, AppError> {
    let record_id = RecordId::from(("resource", id.as_str()));
    let resource: Option<Resource> = state.db.select(record_id).await?;
    let resource = resource.ok_or(AppError::NotFound)?;

    // CRITICAL: Verify ownership
    if resource.owner != claims.user_id() {
        return Err(AppError::Forbidden);
    }

    Ok(templates::pages::ResourceShow { resource })
}
```

- Always extract `Claims` for authenticated routes
- **Always verify resource ownership** — prevent ID manipulation
- Return `AppError`, never panic
- Full page loads use base template; Datastar actions return SSE fragments

## SurrealDB

All tables `SCHEMAFULL`. Graph relations over foreign keys. Parameterized queries only.

```surql
DEFINE TABLE user SCHEMAFULL;
DEFINE FIELD email ON user TYPE string ASSERT string::is::email($value);
DEFINE FIELD name ON user TYPE string ASSERT string::len($value) >= 1;
DEFINE FIELD password_hash ON user TYPE string;
DEFINE FIELD created_at ON user TYPE datetime DEFAULT time::now();
DEFINE FIELD updated_at ON user TYPE datetime DEFAULT time::now() VALUE time::now();
DEFINE INDEX idx_user_email ON user FIELDS email UNIQUE;

-- Graph relation with data on the edge
DEFINE TABLE member_of SCHEMAFULL TYPE RELATION FROM user TO team;
DEFINE FIELD role ON member_of TYPE string ASSERT $value IN ["owner", "admin", "member"];
DEFINE FIELD joined_at ON member_of TYPE datetime DEFAULT time::now();
```

```surql
-- Graph traversals
SELECT ->member_of->team.* FROM user:abc;
SELECT <-member_of<-user.*, <-member_of.role FROM team:xyz;
```

See [references/surrealdb-patterns.md](references/surrealdb-patterns.md) for migrations, testing, and gotchas.

**Gotchas:**
- When SurrealDB behaves unexpectedly, check GitHub issues before assuming your code is wrong — v3 is relatively new
- Always use `RecordId` type, never string manipulation for IDs
- Track applied migrations in a `_migrations` table with unique index

## Authentication

JWT + Argon2. See [references/auth-patterns.md](references/auth-patterns.md) for full implementation.

- Login → Argon2 verify → issue JWT
- JWT via `Authorization: Bearer` header or HTTP-only cookie
- Axum extractor validates on every authenticated request
- Claims contain user `sub` (RecordId as string) + `exp` + `iat`

## Security

Run [references/security-checklist.md](references/security-checklist.md) **after every code change**.

Critical rules:
- Parameterized SurrealQL queries — **never** string interpolation
- Askama auto-escaping — never use `|safe` on user content
- Verify resource ownership in **every** controller (including fragment endpoints)
- `.env` in `.gitignore`, `.env-example` committed
- Security headers: CSP (allow Datastar CDN), HSTS, X-Frame-Options, nosniff
- Rate limiting on auth endpoints
- Argon2 for passwords, JWT with reasonable expiry

## Healthcheck

Every app must have `GET /healthcheck` returning JSON with:
- `version` (from `CARGO_PKG_VERSION`)
- `status`
- `system` (memory, CPU, disk via `sysinfo` crate)
- `services` (database connectivity, object storage if used)

## Open Graph

Every page template must include OG tags via Askama base template. See [references/templates.md](references/templates.md) for the base template with OG, Twitter Card, and JSON-LD.

## Logging

`tracing` + `tracing-subscriber`. Pretty for dev (`PRETTY_LOGS=true`), JSON for production. Never log secrets. Use structured fields. Middleware-level request logging via `tower_http::trace`.

## Makefile Targets

Required targets: `dev` (cargo watch), `services` (docker compose up), `build` (Docker build), `db-init`, `db-drop`, `db-seed`, `test`.

## Dockerfile

Multi-stage: `rust:bookworm` builder with `build-essential`, `pkg-config`, `libssl-dev` → `gcr.io/distroless/cc-debian12` runtime. Cache dependency builds. See [references/docker.md](references/docker.md).

## .gitignore

Must ignore: `/target/`, `.env`, `surreal-data/`, `*.db`, `rustfs-data/`, `minio-data/`. Commit `Cargo.lock` for binaries.

## Testing

All tests use in-memory SurrealDB (`kv-mem` feature). Never hit a running instance. Test authorization (users can't access others' data), input validation, graph traversals, and SSE fragment responses. Use `#[tokio::test]`.
