# Docker and Deployment

## Dockerfile — Multi-Stage Build

Optimized for smallest possible runtime image:

```dockerfile
# Build stage
FROM rust:1.84-bookworm AS builder

RUN apt-get update && apt-get install -y \
    build-essential \
    pkg-config \
    libssl-dev \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY Cargo.toml Cargo.lock ./
# Cache dependency build
RUN mkdir src && echo "fn main() {}" > src/main.rs && cargo build --release && rm -rf src
COPY . .
RUN touch src/main.rs && cargo build --release

# Runtime stage — distroless for minimal attack surface
FROM gcr.io/distroless/cc-debian12
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /app/target/release/myapp /app/myapp
COPY --from=builder /app/static /app/static
COPY --from=builder /app/db /app/db
WORKDIR /app
EXPOSE 3000
ENTRYPOINT ["/app/myapp"]
```

## Docker Compose — Supporting Services

```yaml
# docker-compose.yml
services:
  surrealdb:
    image: surrealdb/surrealdb:v3
    command: start --user root --pass root surrealkv://data/myapp.db
    ports:
      - "8000:8000"
    volumes:
      - surreal-data:/data

  rustfs:  # Only if object storage is needed
    image: minio/minio
    command: server /data --console-address ":9001"
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - rustfs-data:/data
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin

volumes:
  surreal-data:
  rustfs-data:
```

## Makefile

```makefile
.PHONY: dev services build db-init db-drop db-seed test healthcheck

dev:
	PRETTY_LOGS=true cargo watch -x run

services:
	docker compose up -d

db-init:
	surreal import --conn http://localhost:8000 --ns $(DATABASE_NS) --db $(DATABASE_DB) \
		--user $(DATABASE_USER) --pass $(DATABASE_PASS) db/schema.surql

db-drop:
	surreal sql --conn http://localhost:8000 --ns $(DATABASE_NS) --db $(DATABASE_DB) \
		--user $(DATABASE_USER) --pass $(DATABASE_PASS) \
		"REMOVE DATABASE $(DATABASE_DB)"

db-seed:
	surreal import --conn http://localhost:8000 --ns $(DATABASE_NS) --db $(DATABASE_DB) \
		--user $(DATABASE_USER) --pass $(DATABASE_PASS) db/seed.surql

build:
	docker build -t myapp:latest .

test:
	cargo test

healthcheck:
	curl -s http://localhost:3000/healthcheck | jq .
```

## Environment Configuration

```bash
# .env-example (committed to repo)
DATABASE_URL=ws://localhost:8000
DATABASE_NS=myapp
DATABASE_DB=myapp
DATABASE_USER=root
DATABASE_PASS=root
JWT_SECRET=change-me-in-production
RUST_LOG=myapp=debug,tower_http=info
HOST=0.0.0.0
PORT=3000
PRETTY_LOGS=true
RUSTFS_ENDPOINT=http://localhost:9000
RUSTFS_ACCESS_KEY=minioadmin
RUSTFS_SECRET_KEY=minioadmin
RUSTFS_BUCKET=uploads
```

## .gitignore

```gitignore
/target/
.env
surreal-data/
*.db
rustfs-data/
minio-data/
.DS_Store
.idea/
.vscode/
*.swp
```

Note: `Cargo.lock` **should** be committed for binary projects.
