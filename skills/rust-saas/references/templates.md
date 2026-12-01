# Templates and CSS

## Askama 0.16

- `askama = "0.16"` + `askama_web = { version = "0.16", features = ["axum-0.8"] }`. The old `askama_axum` crate is deprecated.
- Full pages: `#[derive(Template, WebTemplate)]` and return the struct from the handler (served as `text/html; charset=utf-8`).
- Fragments for Datastar: `#[derive(Template)]` and call `.render()?` (returns `askama::Result<String>`).
- Templates live in `templates/` by default; to keep them under `src/templates/`, add an `askama.toml` with `[general]` / `dirs = ["src/templates"]`.
- `RecordId` has no `Display` in the v4 SDK, so `{{ resource.id }}` won't compile. Give view structs a ready-made string (e.g. `key: String` from the id's key, or `id.to_sql()`).

## Base Template with Open Graph

Every page must include OG tags for link unfurling via Askama template inheritance:

```html
{# templates/base.html #}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% block title %}{{ default_title }}{% endblock %}</title>
    <meta name="description" content="{% block description %}{{ default_description }}{% endblock %}">
    <link rel="canonical" href="{% block canonical %}{{ base_url }}{% endblock %}">

    <!-- Open Graph -->
    <meta property="og:title" content="{% block og_title %}{% block title %}{% endblock %}{% endblock %}">
    <meta property="og:description" content="{% block og_description %}{% block description %}{% endblock %}{% endblock %}">
    <meta property="og:type" content="{% block og_type %}website{% endblock %}">
    <meta property="og:url" content="{% block og_url %}{{ base_url }}{% endblock %}">
    <meta property="og:image" content="{% block og_image %}{{ base_url }}/static/images/og-default.png{% endblock %}">
    <meta property="og:site_name" content="{{ app_name }}">

    <!-- Twitter Card -->
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="{% block twitter_title %}{% block og_title %}{% endblock %}{% endblock %}">
    <meta name="twitter:description" content="{% block twitter_description %}{% block og_description %}{% endblock %}{% endblock %}">

    <link rel="stylesheet" href="/static/css/main.css">
    {% block head %}{% endblock %}
</head>
<body>
    {% block body %}{% endblock %}

    <!-- Datastar v1.0.5, self-hosted — the only JS dependency (see datastar-patterns.md) -->
    <script type="module" src="/static/js/datastar.js"></script>
</body>
</html>
```

## CSS Architecture — Single Stylesheet

Prefer one `main.css` file. Semantic class names only. CSS custom properties for all tokens.

```css
/* static/css/main.css */

/* === Design Tokens === */
:root {
    --color-primary: #2563eb;
    --color-primary-hover: #1d4ed8;
    --color-surface: #ffffff;
    --color-background: #f8fafc;
    --color-text: #1e293b;
    --color-text-muted: #64748b;
    --color-border: #e2e8f0;
    --color-error: #dc2626;
    --color-success: #16a34a;

    --font-family: system-ui, -apple-system, sans-serif;
    --font-size-sm: clamp(0.8rem, 0.5vw + 0.7rem, 0.875rem);
    --font-size-base: clamp(0.9rem, 0.5vw + 0.8rem, 1rem);
    --font-size-lg: clamp(1.1rem, 0.8vw + 0.9rem, 1.25rem);
    --font-size-xl: clamp(1.3rem, 1vw + 1rem, 1.5rem);
    --font-size-2xl: clamp(1.6rem, 1.5vw + 1.1rem, 2rem);

    --spacing-xs: 0.25rem;
    --spacing-sm: 0.5rem;
    --spacing-md: 1rem;
    --spacing-lg: 1.5rem;
    --spacing-xl: 2rem;
    --spacing-2xl: 3rem;

    --radius: 0.375rem;
    --transition: 150ms ease;
}

/* === Base === */
*, *::before, *::after { box-sizing: border-box; }

body {
    font-family: var(--font-family);
    font-size: var(--font-size-base);
    color: var(--color-text);
    background: var(--color-background);
    line-height: 1.6;
    margin: 0;
}

/* === Layout === */
main {
    max-width: 64rem;
    margin-inline: auto;
    padding: var(--spacing-lg);
}

/* === Components — semantic class names only === */
/* Follow html-purist: classes describe content, not appearance */
/* .job-listing, .profile-header — NOT .mt-4, .flex, .text-lg */
```

## CSS Rules

- No utility class frameworks (Tailwind, Bootstrap, etc.)
- No CSS-in-JS — styles in `.css` files only
- No inline styles — zero exceptions
- Semantic class names — `.job-listing`, not `.mt-4`
- CSS custom properties for all design tokens
- `clamp()` for fluid typography and spacing
- CSS Grid/Flexbox for layout — never floats or tables
- `prefers-reduced-motion` on all animations
- `prefers-color-scheme` for dark mode if applicable
- Minimal specificity — avoid nesting more than 2-3 levels

## Error Templates

```rust
use axum::http::StatusCode;
use axum::response::{IntoResponse, Response};
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("Not found")]
    NotFound,
    #[error("Forbidden")]
    Forbidden,
    #[error("Unauthorized")]
    Unauthorized,
    #[error("Validation error: {0}")]
    Validation(String),
    #[error(transparent)]
    Database(#[from] surrealdb::Error),
    #[error(transparent)]
    Template(#[from] askama::Error),
    #[error(transparent)]
    Internal(#[from] anyhow::Error),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let status = match &self {
            AppError::NotFound => StatusCode::NOT_FOUND,
            AppError::Forbidden => StatusCode::FORBIDDEN,
            AppError::Unauthorized => StatusCode::UNAUTHORIZED,
            AppError::Validation(_) => StatusCode::BAD_REQUEST,
            _ => {
                tracing::error!(error = %self, "Internal server error");
                StatusCode::INTERNAL_SERVER_ERROR
            }
        };
        // Render error template in production — never expose internals
        (status, status.canonical_reason().unwrap_or("Error")).into_response()
    }
}
```

## Logging Setup

```rust
use tracing_subscriber::{EnvFilter, fmt, prelude::*};

pub fn init_logging(pretty: bool) {
    let filter = EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| EnvFilter::new("info"));

    if pretty {
        tracing_subscriber::registry()
            .with(filter)
            .with(fmt::layer().pretty())
            .init();
    } else {
        tracing_subscriber::registry()
            .with(filter)
            .with(fmt::layer().json())
            .init();
    }
}
```

Logging rules:
- `tracing::info!`, `warn!`, `error!`, `debug!` — not `println!`
- Structured fields: `tracing::info!(user_id = %claims.sub, "resource created")`
- Never log passwords, tokens, or secrets
- Middleware-level request logging via `tower_http::trace`
- `RUST_LOG` env var for filtering
