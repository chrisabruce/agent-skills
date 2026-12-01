# Datastar + Axum Integration Patterns

Datastar **v1** (JS v1.0.5) with the `datastar` Rust SDK 0.4 (`features = ["axum"]`). Rust snippets verified to compile on 2026-11-30. Full upstream reference for agents: `https://data-star.dev/docs.md`.

Syntax rules for v1: attribute keys follow a colon (`data-on:click`, `data-bind:name`), modifiers follow `__` (`data-on:input__debounce.300ms`), actions start with `@` (`@get`, `@post`, `@put`, `@patch`, `@delete`). The pre-1.0 forms (`data-on-click`, `data-on-load`, `$$get()`, `datastar-merge-fragments`) no longer exist.

## Loading Datastar

Self-host the pinned bundle (Datastar's docs recommend it, it keeps CSP at `'self'`, and the app works offline):

```sh
curl -fsSL -o static/js/datastar.js \
  https://cdn.jsdelivr.net/gh/starfederation/datastar@v1.0.5/bundles/datastar.js
head -1 static/js/datastar.js   # → // Datastar v1.0.5
```

```html
{# templates/base.html, end of <head> #}
<script type="module" src="/static/js/datastar.js"></script>
```

Never use the npm `@starfederation/datastar` package (stuck on a 2025 beta) or an unpinned CDN URL.

**CSP.** Datastar compiles expressions with `Function()`, so the default needs `script-src 'self' 'unsafe-eval'`. To drop `'unsafe-eval'`, use CSP mode (v1.0.3+): render a per-request nonce on `<html data-nonce="{{ nonce }}">` and send `script-src 'self' 'nonce-{{ nonce }}'`. Either way, keep expressions static and pass user data through signals or escaped HTML.

## SSE Responses

Every Datastar action expects an SSE response (`text/event-stream`). Two event types matter:

- `datastar-patch-elements` — HTML to morph into the page. By default (`mode outer`) it matches elements **by id**, so the fragment's root element must carry the target id.
- `datastar-patch-signals` — JSON merged into client signals (`null` removes one).

Wire format (what the SDK writes):

```
event: datastar-patch-elements
data: elements <div id="counter">5</div>

event: datastar-patch-signals
data: signals {"count": 5}

```

### One-shot fragment helper

The SDK has no `IntoResponse` for a single patch, so wrap it:

```rust
use std::convert::Infallible;
use axum::response::{IntoResponse, Response, Sse, sse::Event};
use datastar::prelude::PatchElements;
use futures::stream;

/// Respond with one `datastar-patch-elements` event.
pub fn sse_fragment(html: impl Into<String>) -> Response {
    let event: Event = PatchElements::new(html).into();
    Sse::new(stream::once(async move { Ok::<_, Infallible>(event) })).into_response()
}
```

### Reading signals and patching several things

`ReadSignals<T>` reads the JSON body (POST/PUT/PATCH) or the `?datastar=` query parameter (GET/DELETE).

```rust
use askama::Template;
use datastar::{axum::ReadSignals, prelude::{PatchElements, PatchSignals}};
use futures::{Stream, stream};
use serde::Deserialize;

#[derive(Template)]
#[template(path = "partials/counter.html")]      // <div id="counter">{{ count }}</div>
pub struct CounterFragment { pub count: i64 }

#[derive(Deserialize)]
pub struct Signals { pub count: i64 }

pub async fn increment(
    ReadSignals(signals): ReadSignals<Signals>,
) -> Result<Sse<impl Stream<Item = Result<Event, Infallible>>>, AppError> {
    let next = signals.count + 1;
    let html = CounterFragment { count: next }.render()?;
    Ok(Sse::new(stream::iter([
        Ok(PatchElements::new(html).write_as_axum_sse_event()),
        Ok(PatchSignals::new(format!(r#"{{"count": {next}}}"#)).write_as_axum_sse_event()),
    ])))
}
```

### Streaming updates

```rust
use std::time::Duration;
use axum::response::sse::KeepAlive;
use datastar::prelude::ElementPatchMode;

pub async fn ticker() -> Sse<impl Stream<Item = Result<Event, Infallible>>> {
    let events = stream::unfold(0u64, |n| async move {
        tokio::time::sleep(Duration::from_secs(1)).await;
        let event = PatchElements::new(format!("<li>tick {n}</li>"))
            .selector("#log")
            .mode(ElementPatchMode::Append)
            .write_as_axum_sse_event();
        Some((Ok(event), n + 1))
    });
    Sse::new(events).keep_alive(KeepAlive::default())
}
```

Other modes: `Inner`, `Replace`, `Prepend`, `Append`, `Before`, `After`, `Remove` (`PatchElements::new_remove("#selector")`). To run a script, the SDK's `ExecuteScript` appends a `<script>` to `body` via the same event. Note `tower_http::CompressionLayer`'s default predicate skips `text/event-stream`, so streams aren't buffered.

## Interaction Patterns

### Load on page init, poll

```html
<ul id="project-list" data-init="@get('/partials/projects')"></ul>

<output id="notification-count"
        data-init="@get('/partials/notification-count')"
        data-on-interval__duration.5s="@get('/partials/notification-count')"></output>
```

### Form submission without page reload

`data-on:submit` prevents the default submit. `{contentType: 'form'}` sends the form fields url-encoded (no signals), so the same handler can serve the no-JS fallback via `action`/`method`.

```html
<form action="/resources" method="post"
      data-on:submit="@post('/resources', {contentType: 'form'})"
      data-indicator:saving>
    <fieldset>
        <legend>New resource</legend>
        <label for="name">Name</label>
        <input type="text" id="name" name="name" required minlength="1">
        <label for="description">Description</label>
        <textarea id="description" name="description"></textarea>
    </fieldset>
    <button type="submit" data-attr:disabled="$saving">Create</button>
</form>
<section id="form-result"></section>
```

Handle it with `axum::Form<CreateResource>` and reply with `sse_fragment(...)` when the `datastar-request` header is present, or a redirect/full page when it isn't.

### Signals bound to inputs

```html
<div data-signals:query="''">
    <label for="q">Search</label>
    <input id="q" data-bind:query data-on:input__debounce.300ms="@get('/partials/search')">
    <ul id="search-results"></ul>
</div>
```

Signals named with a leading `_` (e.g. `data-indicator:_loading`) stay in the browser and are not sent to the server. Never put secrets in signals.

### Inline editing

`resource.key` here is a plain `String` on the view struct (e.g. the record key). `RecordId` has no `Display` in the v4 SDK, so it can't be printed in a template directly.

```html
<article class="resource-detail" id="resource-{{ resource.key }}">
    <h2>{{ resource.name }}</h2>
    <p>{{ resource.description }}</p>
    <button data-on:click="@get('/resources/{{ resource.key }}/edit')">Edit</button>
</article>
```

The edit handler returns a form whose root has the same id, so the default morph swaps it in place:

```html
{# templates/partials/resource_edit_form.html #}
<form class="resource-edit" id="resource-{{ resource.key }}"
      data-on:submit="@put('/resources/{{ resource.key }}', {contentType: 'form'})">
    <fieldset>
        <legend>Edit resource</legend>
        <label for="name">Name</label>
        <input type="text" id="name" name="name" value="{{ resource.name }}" required>
        <label for="description">Description</label>
        <textarea id="description" name="description">{{ resource.description }}</textarea>
    </fieldset>
    <button type="submit">Save</button>
    <button type="button" data-on:click="@get('/resources/{{ resource.key }}')">Cancel</button>
</form>
```

### Delete with confirmation

```html
<button data-on:click="confirm('Delete this?') && @delete('/resources/{{ resource.key }}')"
        data-indicator:_deleting data-attr:disabled="$_deleting">
    Delete
</button>
```

The handler responds with `PatchElements::new_remove("#resource-…")`.

## Fragment Controller Example

```rust
pub async fn edit_form(
    State(state): State<AppState>,
    claims: Claims,
    Path(key): Path<String>,
) -> Result<Response, AppError> {
    let id = RecordId::new("resource", key);
    let resource: Resource = state.db.select(id).await?.ok_or(AppError::NotFound)?;

    // Same authorization as the full-page route — fragments are not exempt.
    if resource.owner != claims.user_id()? {
        return Err(AppError::Forbidden);
    }

    let html = templates::partials::ResourceEditForm { resource }.render()?;
    Ok(sse_fragment(html))
}
```

## Templates

Full pages derive `askama_web::WebTemplate` so handlers can return them directly; fragments only need `Template` and are rendered to a `String` for SSE.

```rust
use askama::Template;
use askama_web::WebTemplate;

#[derive(Template, WebTemplate)]
#[template(path = "pages/resource_show.html")]
pub struct ResourceShow { pub resource: Resource }

#[derive(Template)]
#[template(path = "partials/resource_edit_form.html")]
pub struct ResourceEditForm { pub resource: Resource }
```
