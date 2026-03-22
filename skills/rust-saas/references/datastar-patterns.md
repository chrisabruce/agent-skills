# Datastar + Axum Integration Patterns

## Base Template Setup

Datastar is the only JS dependency. Load via CDN at the bottom of the base template:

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

    <link rel="stylesheet" href="/static/css/main.css">
    {% block head %}{% endblock %}
</head>
<body>
    {% block body %}{% endblock %}

    <!-- Datastar — the only JS dependency -->
    <script type="module" src="https://cdn.jsdelivr.net/npm/@starfederation/datastar"></script>
</body>
</html>
```

## SSE Fragment Helper

Datastar expects SSE responses. Use this helper to return HTML fragments from Axum handlers:

```rust
use axum::response::sse::{Event, Sse};
use futures::stream;
use std::convert::Infallible;

/// Return an SSE response with a Datastar fragment merge
pub fn sse_fragment(
    selector: &str,
    html: String,
) -> Sse<impl futures::Stream<Item = Result<Event, Infallible>>> {
    let data = format!("selector {selector}\nmerge morph\nfragment {html}");
    let event = Event::default()
        .event("datastar-merge-fragments")
        .data(data);
    Sse::new(stream::once(async move { Ok(event) }))
}
```

## Interaction Patterns

### Click to Load Content

```html
<article class="resource-list">
    <h2>Projects</h2>
    <ul id="project-list" data-on-load="$$get('/partials/projects')">
        <!-- Server streams project list HTML here on page load -->
    </ul>
</article>
```

### Form Submission Without Page Reload

```html
<form data-on-submit="$$post('/resources')">
    <fieldset>
        <legend>New Resource</legend>
        <label for="name">Name</label>
        <input type="text" id="name" name="name" required minlength="1">
        <label for="description">Description</label>
        <textarea id="description" name="description"></textarea>
    </fieldset>
    <button type="submit">Create</button>
</form>
<section id="form-result"></section>
```

### Inline Editing

```html
<article class="resource-detail" id="resource-{{ resource.id }}">
    <h2>{{ resource.name }}</h2>
    <p>{{ resource.description }}</p>
    <button data-on-click="$$get('/resources/{{ resource.id }}/edit-form')">Edit</button>
</article>
<!-- Server returns an edit form fragment that replaces the article -->
```

### Live Updates via SSE

```html
<nav>
    <span id="notification-count"
          data-on-load="$$get('/partials/notification-count')"
          data-on-interval.5s="$$get('/partials/notification-count')">
    </span>
</nav>
```

### Delete with Confirmation

```html
<button data-on-click="confirm('Delete this?') && $$delete('/resources/{{ resource.id }}')">
    Delete
</button>
```

## Fragment Controller Example

```rust
pub async fn edit_form(
    State(state): State<AppState>,
    claims: Claims,
    Path(id): Path<String>,
) -> Result<impl IntoResponse, AppError> {
    let record_id = RecordId::from(("resource", id.as_str()));
    let resource: Option<Resource> = state.db.select(record_id).await?;
    let resource = resource.ok_or(AppError::NotFound)?;

    if resource.owner != claims.user_id() {
        return Err(AppError::Forbidden);
    }

    let html = templates::partials::ResourceEditForm { resource }
        .render()
        .map_err(|e| AppError::Internal(e.into()))?;

    Ok(sse_fragment(&format!("#resource-{}", id), html))
}
```

## Partial Templates

Fragment templates have no base template inheritance — just the component markup:

```rust
#[derive(Template)]
#[template(path = "partials/resource_edit_form.html")]
pub struct ResourceEditForm {
    pub resource: Resource,
}
```

```html
{# templates/partials/resource_edit_form.html #}
<form class="resource-edit" id="resource-{{ resource.id }}"
      data-on-submit="$$put('/resources/{{ resource.id }}')">
    <fieldset>
        <legend>Edit Resource</legend>
        <label for="name">Name</label>
        <input type="text" id="name" name="name" value="{{ resource.name }}" required>
        <label for="description">Description</label>
        <textarea id="description" name="description">{{ resource.description }}</textarea>
    </fieldset>
    <button type="submit">Save</button>
    <button type="button" data-on-click="$$get('/resources/{{ resource.id }}/detail')">Cancel</button>
</form>
```
