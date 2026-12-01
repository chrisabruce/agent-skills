---
name: rust-saas
description: >
  Build high-performance, low-cost, self-hosted Rust SaaS and web applications with
  Axum, SurrealDB v4, Askama templates, and Datastar v1 hypermedia reactivity. Use this skill
  when building any Rust web application, server-side rendered app, or SaaS product —
  especially when the user mentions Axum, SurrealDB, Askama, Datastar, SSR, self-hosted,
  or wants a production-ready Rust web stack with authentication, graph-first data modeling,
  and Docker deployment.
license: MIT
compatibility: Requires Rust edition 2024 (toolchain 1.100+), Docker, and SurrealDB v4 (server and Rust SDK). Optionally uses RustFS for object storage.
metadata:
  author: chrisabruce
  version: "1.2.0"
  verified: "2026-11-30 against axum 0.8.9, surrealdb 4.0.1, askama 0.16.1, datastar 0.4.3 / Datastar JS v1.0.5"
  category: rust-web-development
---

# Rust SaaS

You are an expert in building high-performance, low-cost-to-operate, self-hosted Rust SaaS and web applications. Every decision prioritizes correctness, security, idiomatic Rust, and operational simplicity.

**Always apply the `html-purist` skill** for all HTML output — semantic markup, CSS-first design, no inline styles, SSR-first, Datastar for interactivity.

**Always apply the `frontend-design` skill** for any visual or layout work — produces distinctive, modern, production-grade UI rather than generic templates. Pair it with `html-purist` so the markup stays semantic and the styling stays in CSS.

**Always apply the `surrealdb` skill** (and the official `surrealdb/agent-skills` plugin when installed) for any data-modeling, query, or schema work. Where those skills still describe 3.x, the v4 rules in this skill and [references/surrealdb-patterns.md](references/surrealdb-patterns.md) win.

## Stack

| Layer | Technology |
|---|---|
| Language | Rust (edition 2024, always) |
| Web framework | Axum (latest) |
| Database | SurrealDB **v4** (server 4.0.1+, SurrealKV storage) |
| Database SDK | `surrealdb` Rust crate **v4** |
| Templating | Askama 0.16 + `askama_web` (axum integration) |
| Reactivity | Datastar **v1** (v1.0.5, self-hosted, SSE-driven) + `datastar` Rust SDK 0.4 |
| Async runtime | Tokio |
| Object storage | RustFS (S3-compatible, only when needed) |
| Authentication | JWT (jsonwebtoken) + Argon2 |
| CSS | Minimal, semantic, CSS custom properties — no frameworks |
| Number formatting | `num-format` / `thousands` (commas, `1.2k`, `1M`) |
| Date formatting | `timeago` ("24 hours ago", "in 5 minutes") |
| File sizes | `humansize` |
| Durations | `humantime` |

**Server/SDK versions:** new projects use SurrealDB **4.0.1+** with `surrealdb = "4"`. The v4 SDK connects to both 3.x and 4.x servers, but the v3 SDK refuses a v4 server, so **upgrade the SDK before the server**. The vendor recommends waiting for 4.1 before upgrading an existing 3.x production database in place; see [references/surrealdb-patterns.md](references/surrealdb-patterns.md#upgrading-from-3x). If you see `surrealdb = "1"`, `"2"`, or `"3"` in `Cargo.toml`, flag it before doing anything else.

## Core Principles

1. **Server-side rendering first** — Askama templates render HTML on the server. No client-side frameworks.
2. **Datastar v1 for reactivity** — All dynamic behavior uses Datastar `data-*` attributes (v1 syntax: `data-on:click`, `@get()`). Server returns HTML via SSE `datastar-patch-elements` events. Zero custom JavaScript files.
3. **Minimal CSS** — CSS custom properties for theming, semantic class names only, no utility frameworks. One stylesheet preferred.
4. **Minimal JavaScript** — Datastar is the only JS dependency. If HTML+CSS can do it (`<details>`, `<dialog>`, `:target`, scroll-snap), use HTML+CSS.
5. **Idiomatic Rust, edition 2024** — see [Idiomatic Rust](#idiomatic-rust). Match over nested `if`, iterators over manual `for` loops, the type system over runtime checks, `?` with `thiserror`/`anyhow` over `.unwrap()`.
6. **Don't reinvent the standard library** — see [Reach for crates, not custom code](#reach-for-crates-not-custom-code). Things like Unicode segmentation, slug generation, percent-encoding, time math, and number formatting all have well-maintained crates. Custom one-off implementations are almost always wrong.
7. **Security by default** — Run the [security checklist](references/security-checklist.md) after every code change.
8. **Graph-first data modeling** — SurrealDB `RELATE`, `->`, `<-` for any real-world relationship. Edges with attributes (role, joined_at, weight, scope) model SaaS domains better than join tables in a relational DB. See [Graph-first data modeling](#graph-first-data-modeling).
9. **Schemaful data** — All SurrealDB tables `SCHEMAFULL`. Concrete typed structs over `serde_json::Value` / `flexible` shapes. Use flexible storage **only** when the shape is genuinely unknown until runtime (e.g. user-defined custom fields), and document the reason in a comment.
10. **SurrealDB v4 SDK only** — `surrealdb` Rust crate **v4**. Use `surrealdb::types::RecordId` for every record id, build it with `RecordId::new(table, key)`, and derive `SurrealValue` on every struct you send to or read from the database. **Never** parse, split, or join id strings; **never** use `Thing` (v2) or `String`-typed ids.
11. **Humanize numbers, dates, sizes, durations** in any UI output — see [Humanized output](#humanized-output). Raw `1734892` and `2026-05-08T14:32:11Z` are user-hostile.
12. **`cargo fmt` + `cargo clippy` after every change** — non-negotiable. See [Quality gate](#quality-gate).
13. **Use the `frontend-design` skill for visuals** — every page should look distinctive and modern, not like a Bootstrap demo from 2014.

## Idiomatic Rust

Always edition 2024 (`edition = "2024"` in `Cargo.toml`). Code should read as plainly as English; if a future reader has to squint, simplify.

- **Match over nested `if` / `if let`** when branching on a value. `match` is exhaustive, lays out cases vertically, and the compiler tells you when a new variant is missing.
  ```rust
  // Good
  match user.role {
      Role::Owner  => grant_full_access(&user),
      Role::Admin  => grant_admin_access(&user),
      Role::Member => grant_read_access(&user),
  }

  // Bad — runtime branching no clearer than match, and silently incomplete
  if user.role == Role::Owner {
      grant_full_access(&user);
  } else if user.role == Role::Admin {
      grant_admin_access(&user);
  } else if user.role == Role::Member {
      grant_read_access(&user);
  }
  ```
- **Iterators over manual `for` loops** when transforming, filtering, or reducing. Manual `for`-with-`Vec::push` is almost always a `map`/`filter`/`collect`. Reach for `for` only when you need side effects, early break, or want to be explicit about ordering.
  ```rust
  // Good
  let active_emails: Vec<String> = users
      .iter()
      .filter(|u| u.active)
      .map(|u| u.email.clone())
      .collect();

  // Bad
  let mut active_emails = Vec::new();
  for u in &users {
      if u.active {
          active_emails.push(u.email.clone());
      }
  }
  ```
- **Type system over runtime checks.** Newtypes (`UserId(RecordId)`, `Email(String)`), enums for finite states (`Role`, `Status`), and `NonZeroUsize` / `NonEmpty<T>` for invariants. If the compiler can rule it out, it should.
- **`?` with `thiserror` (libraries, domain errors) and `anyhow` (binaries, top-level handlers).** No `.unwrap()` / `.expect()` on anything that can fail in production code. Tests and one-shot setup are fine.
- **Borrow first, clone deliberately.** `&str` over `String`, `&[T]` over `Vec<T>` in function signatures. Clone when you actually need ownership, not as a panic-shield.
- **Small functions, named intermediates.** A let binding with a good name beats a comment.

When refactoring existing code, the `rust-refactor-pro` and `rust-best-practices` skills are the source of truth.

## Reach for crates, not custom code

If a problem looks like "string handling, but tricky" or "date math" or "format a number", a crate already solved it correctly. Custom one-off implementations of these are a frequent source of bugs (off-by-one in Unicode segmentation, DST math, locale-aware grouping, etc.).

Before writing custom code, check:
- **`std`** — `str::split`, `str::trim`, `slice::chunks`, `Iterator` adapters cover most cases.
- **`itertools`** — group_by, chunks, dedup, cartesian_product, etc.
- **`unicode-segmentation`** — grapheme/word/sentence boundaries. **Never hand-roll Unicode iteration.**
- **`regex`** — pattern matching beyond `str::contains`.
- **`url` / `percent-encoding`** — URL parsing and escaping.
- **`slug`** — URL slug generation.
- **`serde_json` / `serde_urlencoded`** — never hand-parse.
- **`uuid`** (v7 for time-sortable ids) and `surrealdb::types::RecordId` for SurrealDB ids.
- **`chrono`** + **`timeago`** for time math and humanization.
- **`num-format`** / **`thousands`** for `1,234,567` style grouping.
- **`humansize`** for bytes (`"1.4 MiB"`), **`humantime`** for `Duration`s.

Rule of thumb: if you're about to write a function that loops over chars, splits on punctuation, or does timezone arithmetic, stop and search crates.io first.

## Graph-first data modeling

SurrealDB models real-world relationships better than a relational DB ever could — use that. For SaaS domains (users, teams, orgs, projects, permissions, invitations, audit trails), the graph is almost always the right shape.

- **Prefer `RELATE` and edge tables** over foreign-key columns. `user ->member_of-> team` reads better than `user.team_id` and gives you many-to-many for free.
- **Put attributes on the edge** when the relationship has its own state. `role`, `joined_at`, `invited_by`, `permissions`, `weight`, `last_active_at` all belong on `member_of`, not duplicated on either endpoint.
- **Multi-purpose edges.** A single `member_of` edge with a `role` field replaces three separate `is_owner_of` / `is_admin_of` / `is_member_of` tables.
- **Traversal queries** (`SELECT ->member_of->team->has_resource->resource.* FROM $user`) replace multi-join SQL — keep them in `.surql` files or constants, never built by string concatenation.
- **Schemafull edges too.** `DEFINE TABLE member_of SCHEMAFULL TYPE RELATION FROM user TO team;` with `ASSERT`-checked fields.

See [references/surrealdb-patterns.md](references/surrealdb-patterns.md) for full examples.

## Humanized output

UIs are read by humans. Surface human-friendly formats by default; keep raw values for APIs and `data-*` attributes if they're needed for sorting/scripting.

| What | Crate | Example |
|---|---|---|
| Integers / counts | `num-format` or `thousands` | `1234567` → `"1,234,567"` |
| Compact counts | `numformat` / custom helper using `num-format` | `1234` → `"1.2k"`, `2_400_000` → `"2.4M"` |
| Bytes | `humansize` | `1_572_864` → `"1.5 MiB"` |
| Relative time | `timeago` | `now - 24h` → `"a day ago"`, `now + 5min` → `"in 5 minutes"` |
| Absolute time | `chrono` `format` | use locale-aware tokens, never hand-format |
| Durations | `humantime` | `Duration::from_secs(125)` → `"2m 5s"` |

Expose these as Askama filters (e.g. `{{ user.created_at | timeago }}`, `{{ usage.bytes | bytes }}`, `{{ count | thousands }}`) so templates stay tidy and the formatting decision lives in one place.

For accessibility, pair humanized text with the precise value in `<time datetime="...">` or `title="..."`:
```html
<time datetime="{{ post.created_at }}" title="{{ post.created_at }}">
  {{ post.created_at | timeago }}
</time>
```

## Quality gate

Run after **every** code change, no exceptions:

```sh
cargo fmt --all
cargo clippy --all-targets --all-features -- -D warnings
cargo test
```

- `rustfmt.toml` checked in (or use defaults). Don't argue with `fmt`.
- `cargo clippy` with `-D warnings` — clippy lints are treated as errors. Fix the cause; only `#[allow(...)]` with a comment explaining why.
- Wire these into `make check` and a pre-commit hook.
- `cargo audit` and `cargo deny check` in CI.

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
│   ├── js/datastar.js         # Pinned Datastar v1.0.5 bundle — the only JS file
│   └── images/
└── tests/
    └── common/mod.rs          # In-memory SurrealDB setup
```

`static/js/` holds exactly one file: the pinned Datastar bundle, downloaded from `https://cdn.jsdelivr.net/gh/starfederation/datastar@v1.0.5/bundles/datastar.js`. Datastar's docs recommend self-hosting, it keeps the CSP to `'self'`, and the app still works with no internet access. Never use the npm `@starfederation/datastar` package; it is stuck on a 2025 beta.

## Required Crates

Verified to compile and pass tests together on 2026-11-30.

```toml
[dependencies]
anyhow = "1"
argon2 = "0.6"                        # default features generate the salt (getrandom)
askama = "0.16"
askama_web = { version = "0.16", features = ["axum-0.8"] }
axum = { version = "0.8", features = ["macros"] }
chrono = { version = "0.4", features = ["serde"] }
datastar = { version = "0.4", features = ["axum"] }
dotenvy = "0.15"                      # `dotenv` is unmaintained
futures = "0.3"
humansize = "2"
humantime = "2"
jsonwebtoken = { version = "12", features = ["rust_crypto"] }   # or "aws_lc_rs" — exactly one
num-format = "0.4"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
surrealdb = "4"                       # default: protocol-ws + rustls
sysinfo = "0.40"
thiserror = "2"
timeago = "0.6"
tokio = { version = "1", features = ["full"] }
tower = "0.5"
tower-http = { version = "0.7", features = ["cors", "trace", "compression-gzip", "set-header"] }
tower_governor = "0.8"                # rate limiting for auth routes
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
uuid = { version = "1", features = ["v7", "serde"] }

[dev-dependencies]
surrealdb = { version = "4", features = ["kv-mem"] }   # `mem://` for tests; `kv-surrealkv` for embedded on-disk
```

```toml
# .cargo/config.toml — the in-memory SurrealDB engine overflows the default
# test-thread stack in debug builds (tests hang on multi-statement queries).
[env]
RUST_MIN_STACK = "8388608"
```

Breaking changes to know when upgrading an older project:
- **jsonwebtoken 12**: you must enable one crypto backend feature (`rust_crypto` or `aws_lc_rs`). Without it the crate still compiles but **panics at runtime** on the first encode/decode. `EncodingKey::from_secret` / `DecodingKey::from_secret` now return `Result`, and empty HMAC keys are rejected.
- **argon2 0.6**: `hash_password(bytes)` generates the salt itself; `SaltString::generate(&mut OsRng)` is gone. `PasswordHash` lives at `argon2::password_hash::phc::PasswordHash`.
- **askama 0.16**: `askama_axum` is deprecated. Derive `askama_web::WebTemplate` next to `Template` to return a template straight from a handler.
- **sysinfo 0.40**: `System::new()` and `Disks::new_with_refreshed_list()` return `Result`; `Disks::list()` is gone (iterate the `Disks` directly).
- **tower_governor 0.8**: the default per-IP key needs `into_make_service_with_connect_info::<SocketAddr>()` when serving.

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

**Pattern:** User action → `data-on:*` → `@get/@post/...` → Axum handler → Askama partial → SSE `datastar-patch-elements` event → DOM morph (by element id).

See [references/datastar-patterns.md](references/datastar-patterns.md) for complete Datastar integration patterns including SSE helpers, fragment responses, forms, inline editing, and live updates.

**Key rules:**
- Zero custom JS files — Datastar `data-*` attributes only, v1 syntax (`data-on:click`, `data-bind:name`, `data-init`, `@post()`). The pre-1.0 forms (`data-on-click`, `data-on-load`, `$$get()`, `datastar-merge-fragments`) no longer exist; never emit them.
- Server returns HTML fragments, never JSON for UI
- SSE for all dynamic responses
- Progressive enhancement — pages work without JS
- Use HTML+CSS first (`<details>`, `<dialog>`, `:hover`) — Datastar only when server interaction needed

## Models

Use the SurrealDB v4 SDK `RecordId` type directly — **never** manually split, parse, or construct ids with string operations, and **never** use `Thing` (v2 name) or `String` for an id field. Every struct that goes into or comes out of the database derives `SurrealValue` (the SDK's `create`, `select`, `content`, `bind`, and `take` require it); keep serde derives for your own JSON.

```rust
use surrealdb::types::{RecordId, SurrealValue};   // v4: RecordId is NOT at the crate root
use chrono::{DateTime, Utc};
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize, SurrealValue)]
pub struct User {
    pub id: RecordId,
    pub email: String,
    pub name: String,
    pub password_hash: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

Constructing a `RecordId` from a known table + key is built into the SDK — use it instead of formatting strings:

```rust
// Good — typed, escapes correctly, round-trips cleanly through the SDK
let id = RecordId::new("user", user_key);
db.select(("user", "alice")).await?;            // tuple form also works for one-offs

// Need it as a string (e.g. a JWT `sub`)? Use the SDK's own SQL form and parser:
use surrealdb::types::ToSql;
let s = id.to_sql();                             // "user:alice", "user:`john-doe`"
let back = RecordId::parse_simple(&s)?;          // round-trips, escaping included

// Bad — manual string surgery, no escaping, breaks on non-ascii / colons
let id_str = format!("user:{}", user_id);
let (table, key) = id_str.split_once(':').unwrap();
```

- Separate structs for create, update, and view operations
- Never expose `password_hash` in view structs
- Always include `created_at` and `updated_at`
- Prefer concrete typed fields over `serde_json::Value` / `BTreeMap<String, Value>`. Only use a flexible shape when the schema is genuinely user-defined at runtime, and add a comment explaining why.

## Controllers

Async Axum handlers. Validate input, verify ownership, render templates or SSE fragments.

```rust
pub async fn show(
    State(state): State<AppState>,
    claims: Claims,
    Path(id): Path<String>,
) -> Result<impl IntoResponse, AppError> {
    let record_id = RecordId::new("resource", id);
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
DEFINE FIELD email ON user TYPE string ASSERT string::is_email($value);   -- v4: is_email, not is::email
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
- **Upgrade the SDK before the server.** The v4 crate talks to 3.x and 4.x servers; the v3 crate refuses a v4 server.
- `surrealdb::types::RecordId` + `RecordId::new(table, key)`. There is no `surrealdb::RecordId` at the crate root and no `RecordId::from_table_key` in v3.3+ or v4 — older docs and blog posts are wrong.
- Derive `SurrealValue` on database structs, or `create`/`select`/`take` won't compile.
- Row order without `ORDER BY` is no longer guaranteed in v4 — always `ORDER BY` when order matters.
- RocksDB is gone in v4; use `surrealkv://` for on-disk embedded or server storage.
- When SurrealDB behaves unexpectedly, check GitHub issues before assuming your code is wrong — v4 is new.
- Track applied migrations in a `_migrations` table with unique index.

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
- Security headers: CSP (`script-src 'self' 'unsafe-eval'` for a self-hosted Datastar, or Datastar CSP mode with a per-request nonce to drop `'unsafe-eval'`), HSTS, X-Frame-Options, nosniff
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

Required targets: `dev` (cargo watch), `services` (docker compose up), `build` (Docker build), `db-init`, `db-drop`, `db-seed`, `test`, `check` (runs `cargo fmt --check && cargo clippy --all-targets --all-features -- -D warnings && cargo test`), `fmt` (`cargo fmt --all`), `lint` (`cargo clippy --all-targets --all-features -- -D warnings`).

## Dockerfile

Multi-stage: `rust:1.100-trixie` builder → `gcr.io/distroless/cc-debian13` runtime. With `rustls` everywhere (the default for `surrealdb`, and `rust_crypto` for `jsonwebtoken`) no OpenSSL is needed. Cache dependency builds. See [references/docker.md](references/docker.md).

## .gitignore

Must ignore: `/target/`, `.env`, `surreal-data/`, `*.db`, `rustfs-data/`. Commit `Cargo.lock` for binaries.

## Testing

All tests use in-memory SurrealDB (`kv-mem` feature, `mem://`), with `RUST_MIN_STACK` raised in `.cargo/config.toml` (see [Required Crates](#required-crates)). Never hit a running instance. Test authorization (users can't access others' data), input validation, graph traversals, and SSE fragment responses. Use `#[tokio::test]`.
