# Authentication Patterns

## JWT Claims

```rust
use serde::{Deserialize, Serialize};
use surrealdb::sql::RecordId;

#[derive(Debug, Serialize, Deserialize)]
pub struct Claims {
    pub sub: String,          // User RecordId as string
    pub exp: usize,           // Expiry timestamp
    pub iat: usize,           // Issued at
}

impl Claims {
    pub fn user_id(&self) -> RecordId {
        RecordId::from(("user", self.sub.as_str()))
    }
}
```

## Password Hashing with Argon2

```rust
use argon2::{Argon2, PasswordHash, PasswordHasher, PasswordVerifier};
use argon2::password_hash::SaltString;
use argon2::password_hash::rand_core::OsRng;

pub fn hash_password(password: &str) -> anyhow::Result<String> {
    let salt = SaltString::generate(&mut OsRng);
    let argon2 = Argon2::default();
    let hash = argon2
        .hash_password(password.as_bytes(), &salt)?
        .to_string();
    Ok(hash)
}

pub fn verify_password(password: &str, hash: &str) -> anyhow::Result<bool> {
    let parsed_hash = PasswordHash::new(hash)?;
    Ok(Argon2::default()
        .verify_password(password.as_bytes(), &parsed_hash)
        .is_ok())
}
```

## JWT Flow

1. User logs in with email/password
2. Server verifies password with Argon2
3. Server issues a JWT with user ID and expiry
4. Client sends JWT via `Authorization: Bearer <token>` header or secure HTTP-only cookie
5. Axum extractor validates JWT on every authenticated request

## Auth Routes

```
GET    /login       # Login form
POST   /login       # Verify credentials, issue JWT
POST   /logout      # Clear JWT cookie
GET    /register    # Registration form
POST   /register    # Create user, issue JWT
```
