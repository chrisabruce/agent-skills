# Docker and Deployment

Verified 2026-11-30 against `surrealdb/surrealdb:v4.0.1`, `rust:1.100-trixie`, `gcr.io/distroless/cc-debian13`, and `rustfs/rustfs:1.0.7`.

## Dockerfile — Multi-Stage Build

With `rustls` throughout (the `surrealdb` default, `jsonwebtoken`'s `rust_crypto` backend) the app needs no OpenSSL, so the builder needs no extra packages.

```dockerfile
# Build stage
FROM rust:1.100-trixie AS builder
WORKDIR /app

# Cache the dependency build
COPY Cargo.toml Cargo.lock ./
RUN mkdir src && echo "fn main() {}" > src/main.rs && cargo build --release && rm -rf src

COPY . .
RUN touch src/main.rs && cargo build --release

# Runtime stage — distroless (Debian 13) for minimal attack surface; already ships CA certs
FROM gcr.io/distroless/cc-debian13:nonroot
WORKDIR /app
COPY --from=builder /app/target/release/myapp /app/myapp
COPY --from=builder /app/static /app/static
COPY --from=builder /app/db /app/db
EXPOSE 3000
ENTRYPOINT ["/app/myapp"]
```

If a dependency does pull in OpenSSL, add `apt-get install -y pkg-config libssl-dev` to the builder; the `cc` distroless image already includes `libssl`.

## Docker Compose — Supporting Services

```yaml
# docker-compose.yml
services:
  surrealdb:
    image: surrealdb/surrealdb:v4.0.1      # pin; bump deliberately
    # The image runs the server binary directly, so the command is `start`
    # (not the `surreal db start` form used by the host CLI launcher).
    command: start --user ${DATABASE_USER} --pass ${DATABASE_PASS} surrealkv:///data/myapp.db
    ports:
      - "8000:8000"
    volumes:
      - surreal-data:/data                 # image runs as uid/gid 65532; named volumes just work
      - ./db:/db:ro                        # schema + seed files for `make db-init` / `db-seed`

  rustfs:  # Only if object storage is needed (S3-compatible)
    image: rustfs/rustfs:1.0.7
    ports:
      - "9000:9000"                        # S3 API
      - "9001:9001"                        # web console
    environment:
      RUSTFS_ACCESS_KEY: ${RUSTFS_ACCESS_KEY}
      RUSTFS_SECRET_KEY: ${RUSTFS_SECRET_KEY}
      RUSTFS_CONSOLE_ENABLE: "true"
    volumes:
      - rustfs-data:/data                  # image runs as uid/gid 10001; bind mounts must be writable by it

volumes:
  surreal-data:
  rustfs-data:
```

SurrealDB 4 removed RocksDB; `surrealkv://` is the on-disk engine. `start` with no path runs in memory.

## Makefile

Run the SurrealDB CLI from the server container so its version always matches the server.

```makefile
.PHONY: dev services build db-init db-drop db-seed test check fmt lint healthcheck

SURREAL = docker compose exec -T surrealdb /surreal sql --hide-welcome \
	--endpoint http://localhost:8000 --ns $(DATABASE_NS) --db $(DATABASE_DB) \
	--user $(DATABASE_USER) --pass $(DATABASE_PASS)

dev:
	PRETTY_LOGS=true cargo watch -x run

services:
	docker compose up -d

# Apply schema/seed with `sql`, not `import`: in v4, `import` only accepts
# exports that start with `OPTION IMPORT;` and skips field processing.
db-init:
	$(SURREAL) < db/schema.surql

db-seed:
	$(SURREAL) < db/seed.surql

db-drop:
	echo "REMOVE DATABASE $(DATABASE_DB);" | $(SURREAL)

build:
	docker build -t myapp:latest .

fmt:
	cargo fmt --all

lint:
	cargo clippy --all-targets --all-features -- -D warnings

test:
	cargo test

check:
	cargo fmt --all --check && $(MAKE) lint && $(MAKE) test

healthcheck:
	curl -s http://localhost:3000/healthcheck | jq .
```

`surreal sql` exits non-zero when a piped statement fails (e.g. an `ASSERT` violation), so these targets fail loudly.

Backups and restores use `surreal export` / `surreal import` (from the container, or the host launcher's `surreal db export` / `surreal db import`).

## Environment Configuration

```bash
# .env-example (committed to repo)
DATABASE_URL=ws://localhost:8000
DATABASE_NS=myapp
DATABASE_DB=myapp
DATABASE_USER=root
DATABASE_PASS=change-me
JWT_SECRET=change-me-in-production   # 32+ random bytes; empty keys are rejected
RUST_LOG=myapp=debug,tower_http=info
HOST=0.0.0.0
PORT=3000
PRETTY_LOGS=true
RUSTFS_ENDPOINT=http://localhost:9000
RUSTFS_ACCESS_KEY=change-me
RUSTFS_SECRET_KEY=change-me
RUSTFS_BUCKET=uploads
```

Load it with `dotenvy::dotenv()` and ignore only the not-found case:

```rust
if let Err(e) = dotenvy::dotenv() {
    if !e.not_found() {
        eprintln!("failed to load .env: {e}");
    }
}
```

## .gitignore

```gitignore
/target/
.env
surreal-data/
*.db
rustfs-data/
.DS_Store
.idea/
.vscode/
*.swp
```

Note: `Cargo.lock` **should** be committed for binary projects.
