# Authentication Patterns

Verified to compile and pass tests on 2026-11-30 with `jsonwebtoken = { version = "12", features = ["rust_crypto"] }`, `argon2 = "0.6"`, and `surrealdb = "4"`.

## JWT Claims

The `sub` claim holds the user's full record id in SurrealQL form (`user:alice`, ``user:`john-doe` ``), produced and parsed by the SDK. Never build or split it by hand.

```rust
use jsonwebtoken::{Algorithm, DecodingKey, EncodingKey, Header, Validation, decode, encode};
use serde::{Deserialize, Serialize};
use surrealdb::types::{RecordId, ToSql};

#[derive(Debug, Serialize, Deserialize)]
pub struct Claims {
    pub sub: String, // RecordId::to_sql()
    pub exp: usize,  // expiry (unix seconds)
    pub iat: usize,  // issued at
}

impl Claims {
    pub fn user_id(&self) -> Result<RecordId, AppError> {
        RecordId::parse_simple(&self.sub).map_err(|_| AppError::Unauthorized)
    }
}

pub fn issue_token(user: &RecordId, secret: &[u8], ttl_secs: i64) -> jsonwebtoken::errors::Result<String> {
    let now = chrono::Utc::now().timestamp();
    let claims = Claims {
        sub: user.to_sql(),
        iat: now as usize,
        exp: (now + ttl_secs) as usize,
    };
    // v12: from_secret returns Result and rejects empty keys.
    encode(&Header::new(Algorithm::HS256), &claims, &EncodingKey::from_secret(secret)?)
}

pub fn verify_token(token: &str, secret: &[u8]) -> jsonwebtoken::errors::Result<Claims> {
    let mut validation = Validation::new(Algorithm::HS256);
    validation.leeway = 30;
    validation.set_required_spec_claims(&["exp", "sub"]);
    Ok(decode::<Claims>(token, &DecodingKey::from_secret(secret)?, &validation)?.claims)
}
```

**jsonwebtoken 10+ needs exactly one crypto backend feature** (`rust_crypto` or `aws_lc_rs`). Without it the crate compiles but panics on the first encode or decode, so add a test that round-trips a token.

## Password Hashing with Argon2

argon2 0.6 generates the salt internally (default `getrandom` feature). The old `SaltString::generate(&mut OsRng)` API is gone.

```rust
use argon2::{
    Argon2,
    password_hash::{PasswordHasher, PasswordVerifier, phc::PasswordHash},
};

pub fn hash_password(password: &str) -> Result<String, argon2::password_hash::Error> {
    Ok(Argon2::default().hash_password(password.as_bytes())?.to_string()) // "$argon2id$..."
}

pub fn verify_password(password: &str, phc: &str) -> bool {
    PasswordHash::new(phc)
        .map(|hash| Argon2::default().verify_password(password.as_bytes(), &hash).is_ok())
        .unwrap_or(false)
}
```

Argon2 is deliberately slow; call it from `tokio::task::spawn_blocking` in request handlers so it doesn't stall the async runtime.

## Rate Limiting Auth Routes

```rust
use std::net::SocketAddr;
use tower_governor::{GovernorLayer, governor::GovernorConfigBuilder};

let governor = GovernorConfigBuilder::default()
    .per_second(2)
    .burst_size(5)
    .finish()
    .expect("valid governor config");

let auth_routes = Router::new()
    .route("/login", post(login))
    .route("/register", post(register))
    .layer(GovernorLayer::new(governor));

// The default per-IP key extractor needs connection info:
axum::serve(listener, app.into_make_service_with_connect_info::<SocketAddr>()).await?;
```

Verified behavior: the sixth rapid request returns `429 Too Many Requests`. Behind a reverse proxy, switch to `SmartIpKeyExtractor` so the client IP comes from `X-Forwarded-For`.

## JWT Flow

1. User logs in with email/password
2. Server verifies the password with Argon2 (in `spawn_blocking`)
3. Server issues a JWT with the user's record id and an expiry
4. Client sends the JWT in a `Secure; HttpOnly; SameSite=Lax` cookie (preferred for SSR apps) or an `Authorization: Bearer` header
5. An Axum extractor validates the JWT on every authenticated request, including Datastar fragment endpoints

## Auth Routes

```
GET    /login       # Login form
POST   /login       # Verify credentials, issue JWT (rate limited)
POST   /logout      # Clear JWT cookie
GET    /register    # Registration form
POST   /register    # Create user, issue JWT (rate limited)
```
