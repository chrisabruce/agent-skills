# Security Audit Checklist

Run this checklist **after every code change**. Flag and fix any violation before proceeding.

## Input Validation
- [ ] All user input is validated and sanitized before use
- [ ] SurrealQL queries use parameterized bindings — **never** string interpolation
- [ ] Form inputs have server-side validation (do not trust client-side only)
- [ ] File uploads validate type, size, and content (not just extension)

## Cross-Site Scripting (XSS)
- [ ] Askama auto-escapes all template variables — never use `|safe` on user content
- [ ] Any raw HTML rendering is explicitly justified and sanitized
- [ ] HTTP response headers include `Content-Security-Policy`
- [ ] Datastar fragment responses are also auto-escaped via Askama

## Authorization
- [ ] Every controller checks that the authenticated user owns or has access to the requested resource
- [ ] **No resource is accessible solely by knowing its ID** — always verify ownership/membership
- [ ] Role checks are performed for privileged operations
- [ ] JWT tokens have reasonable expiry times
- [ ] Fragment endpoints (Datastar partials) enforce the same auth as full page routes

## Data Exposure
- [ ] Password hashes are never included in responses or templates
- [ ] Internal IDs, debug info, and stack traces are not exposed in production
- [ ] Error responses are generic in production — no SQL/SurrealQL leaks

## Infrastructure
- [ ] `.env` is in `.gitignore`
- [ ] Secrets are loaded from environment variables, never hardcoded
- [ ] CORS is configured restrictively — not `*` in production
- [ ] Rate limiting is applied to auth endpoints (`tower_governor`, served with `into_make_service_with_connect_info::<SocketAddr>()`)
- [ ] `jsonwebtoken` has a crypto backend feature enabled (`rust_crypto` or `aws_lc_rs`) and a test round-trips a token — without one it panics at runtime

## HTTP Headers
- [ ] `X-Content-Type-Options: nosniff`
- [ ] `X-Frame-Options: DENY` (or `SAMEORIGIN` if iframes needed)
- [ ] `Strict-Transport-Security` in production
- [ ] `Content-Security-Policy` set appropriately: Datastar self-hosted, so `script-src 'self' 'unsafe-eval'`, or Datastar CSP mode (`<html data-nonce>` + `script-src 'self' 'nonce-…'`) to drop `'unsafe-eval'`
- [ ] No Datastar expression is built from user input; user data travels in signals or escaped HTML
- [ ] No secrets in Datastar signals (everything not prefixed `_` is sent with each request)
