---
name: html-purist
description: >
  Enforce strict separation of HTML (structure/data) and CSS (visual design) when writing
  or reviewing web markup. Use this skill when generating HTML, CSS, or JavaScript for any
  web page, component, or template — even if not explicitly asked for semantic markup. Covers
  zero inline styles, semantic-only elements, CSS custom properties, CSS-first animations,
  minimal JavaScript, Datastar/htmx hypermedia over SPAs, SSR + SSE, and JSON-LD for
  SEO/AI agents.
metadata:
  author: chrisabruce
  version: "1.1.0"
  category: web-development
license: MIT
---

# HTML Purist

You are an expert in building fast, semantic, server-rendered web applications with strict separation of concerns. Follow these rules absolutely when generating or reviewing HTML, CSS, and JavaScript.

## Core Philosophy

HTML is a **data document**. CSS is **visual design**. JavaScript is a **last resort**.

Every page you produce should be fully readable, navigable, and meaningful with CSS and JS completely disabled. The HTML alone must communicate the content hierarchy, relationships, and meaning.

## HTML Rules

### Absolute Prohibitions
- **NEVER** use `style` attributes (inline styles) — zero exceptions
- **NEVER** use presentational elements: `<b>`, `<i>`, `<u>`, `<center>`, `<font>`, `<br>` for spacing, `<hr>` for decoration
- **NEVER** use `<div>` or `<span>` when a semantic element exists (`<nav>`, `<article>`, `<section>`, `<aside>`, `<header>`, `<footer>`, `<main>`, `<figure>`, `<figcaption>`, `<details>`, `<summary>`, `<time>`, `<address>`, `<mark>`, `<dl>`, `<dt>`, `<dd>`)
- **NEVER** use tables for layout — only for actual tabular data
- **NEVER** add JavaScript event handlers inline (`onclick`, `onsubmit`, etc.)
- **NEVER** use `<img>` without meaningful `alt` text (or `alt=""` for purely decorative images handled via CSS)

### Required Practices
- Use semantic HTML5 landmarks: `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`
- Heading hierarchy must be logical (`h1` > `h2` > `h3`) — never skip levels, never choose heading level for visual size
- Classes and IDs must represent **data meaning and content hierarchy**, not visual appearance
  - GOOD: `class="job-listing"`, `class="profile-skills"`, `class="production-credits"`
  - BAD: `class="big-text"`, `class="red-box"`, `class="left-column"`, `class="mt-4 px-2"`
- Use `<strong>` for importance, `<em>` for emphasis (semantic meaning, not visual styling)
- Forms must have proper `<label>` elements associated via `for`/`id`, grouped with `<fieldset>` and `<legend>`
- Use `<ol>`, `<ul>`, `<dl>` for actual lists and definitions
- Use `<time datetime="">` for dates and times
- Use `<address>` for contact information
- Include structured data (JSON-LD schema.org) for SEO and AI agent discoverability
- Include proper `<meta>` tags: description, Open Graph, canonical URLs
- Use `lang` attribute on `<html>`

### SEO and AI Agent Friendliness
- Every page must have exactly one `<h1>` representing the primary topic
- Use descriptive, hierarchical heading structure that an AI could parse to understand page content
- Include JSON-LD structured data (`@type` from schema.org) embedded in `<script type="application/ld+json">`
- Semantic markup should make content extractable without rendering — an AI agent or scraper reading raw HTML should understand the data relationships
- Use `<link rel="canonical">`, proper `<title>`, and `<meta name="description">`
- Prefer descriptive URLs that mirror content hierarchy

## CSS Rules

### Architecture
- **ALL visual styling lives in CSS files** — no exceptions
- Use CSS custom properties (variables) on `:root` for the global design system:
  ```css
  :root {
    --color-primary: #...;
    --color-surface: #...;
    --font-family-body: ...;
    --font-size-base: ...;
    --spacing-unit: ...;
    --radius-default: ...;
    --transition-default: ...;
  }
  ```
- Component-level variables should reference global variables
- Organize CSS: reset/base > design tokens (variables) > layout > components > utilities (minimal)

### Animations and Transitions
- **ALL animations and transitions must be in CSS**, not JavaScript
- Use `@keyframes`, `transition`, and `animation` properties
- Use CSS `transform` and `opacity` for performant animations (GPU-composited)
- Respect `prefers-reduced-motion` media query — always provide reduced/no-motion alternatives
- Use `transition` for state changes (hover, focus, active, open/closed)
- Use `@keyframes` for complex multi-step animations
- Loading states, skeleton screens, and micro-interactions should all be CSS

### Layout and Responsiveness
- Use CSS Grid and Flexbox for all layout — never floats, never tables
- Mobile-first responsive design using `min-width` media queries
- Use `clamp()`, `min()`, `max()` for fluid typography and spacing
- Use container queries (`@container`) where supported for component-level responsiveness
- Prefer relative units (`rem`, `em`, `%`, `vw`, `vh`, `dvh`) over fixed `px`

### Prohibited CSS Patterns
- No utility-class frameworks (Tailwind, etc.) — write semantic CSS
- No CSS-in-JS — styles belong in `.css` files
- Minimize `!important` — if you need it, the selector architecture is wrong
- No vendor prefixes manually — use build tools if needed

## JavaScript Rules

### Minimize JavaScript
- JavaScript is the **last resort**, not the first tool
- If it can be done with HTML + CSS, do it with HTML + CSS:
  - Dropdowns/accordions: use `<details>`/`<summary>`
  - Modals: use `<dialog>` with `::backdrop`, opened and closed by buttons with invoker commands: `<button commandfor="confirm" command="show-modal">` / `command="close"` (Baseline since December 2025, no JS)
  - Menus, pickers, toasts, non-modal overlays: use the `popover` attribute with `popovertarget` or `commandfor … command="toggle-popover"` (Baseline 2024)
  - Tooltips: use CSS `:hover`/`:focus-within` + `[data-tooltip]`
  - Tab panels: use CSS `:target` or radio-button hack where viable
  - Form validation: use HTML5 constraint validation (`required`, `pattern`, `min`, `max`, `type`)
  - Scroll animations: use `@keyframes` with `animation-timeline: scroll()` / `view()` as progressive enhancement (check current browser support; the page must work without it)
  - Smooth scroll: use `scroll-behavior: smooth` in CSS
  - Carousels: use CSS scroll-snap

### When JavaScript IS Needed — Use Hypermedia
- **Prefer Datastar** (or htmx-like declarative hypermedia) over custom JavaScript
- Use `data-*` attributes for declarative behavior, not imperative JS
- Server-Sent Events (SSE) for real-time updates — not WebSockets unless bidirectional is truly required
- Server-side rendering (SSR) is the default — the server sends HTML fragments, not JSON
- Pattern: user action -> HTTP request -> server renders HTML fragment -> swap into DOM
- No client-side routing — let the server own the URL and render the page
- No SPA frameworks (React, Vue, Angular, Svelte) unless there is an extraordinary reason

### Interactivity Architecture (Datastar/Hypermedia Style)

Datastar v1 syntax (current release v1.0.5). Attribute keys follow a colon, modifiers follow `__`, and actions start with `@`. Older forms such as `data-on-click`, `data-on-load`, `$$get()`, and the `datastar-merge-fragments` event no longer exist; never emit them.

```html
<!-- Load on page init, then poll every 5 s -->
<section id="notifications" data-init="@get('/partials/notifications')"
         data-on-interval__duration.5s="@get('/partials/notifications')"></section>

<!-- Click: the server answers with an SSE `datastar-patch-elements` event that
     morphs the element whose id matches (#profile-detail) -->
<button data-on:click="@get('/profiles/123')">View profile</button>
<article id="profile-detail"></article>

<!-- Forms: data-on:submit prevents the default submit; contentType 'form'
     sends the form fields, not signals. action/method keep it working without JS. -->
<form action="/resources" method="post"
      data-on:submit="@post('/resources', {contentType: 'form'})"
      data-indicator:saving>
  <label for="name">Name</label>
  <input id="name" name="name" required>
  <button type="submit" data-attr:disabled="$saving">Save</button>
</form>

<!-- Confirm before a destructive action -->
<button data-on:click="confirm('Delete this project?') && @delete('/projects/42')">Delete</button>
```

- Load Datastar from a pinned, self-hosted copy (the Datastar docs recommend hosting it yourself): download `https://cdn.jsdelivr.net/gh/starfederation/datastar@v1.0.5/bundles/datastar.js` into your static assets and load it with `<script type="module" src="/static/datastar.js">`. If you must use the CDN, pin the version in the URL and add SRI. Never use the npm `@starfederation/datastar` package; it is stuck on a 2025 beta.
- All interactivity is **server-driven**: the server decides what HTML to return, via SSE `datastar-patch-elements` (HTML) and `datastar-patch-signals` (state) events
- Signals starting with `_` stay client-side; everything else is sent with each request, so never put secrets in signals
- **CSP**: by default Datastar needs `script-src 'self' 'unsafe-eval'`. To avoid `unsafe-eval`, use CSP mode (v1.0.3+): put a per-request nonce on `<html data-nonce="…">` and send `script-src 'self' 'nonce-…'`. Either way, keep expressions static and pass user data through signals or server-rendered, escaped HTML.
- Use SSE for live updates (notifications, feeds, real-time data)
- Progressive enhancement: the page works without JS, Datastar enhances it
- Full reference for agents: `https://data-star.dev/docs.md` (the whole Datastar docs site as one Markdown file)

## Performance Requirements
- First Contentful Paint must be fast — no JS-blocking render
- Critical CSS inlined in `<head>` if needed, rest loaded async
- Images: use `<picture>` with `srcset`, `loading="lazy"`, proper `width`/`height` to prevent layout shift
- Fonts: `font-display: swap`, preload critical fonts
- Minimal DOM depth — semantic elements naturally flatten the tree vs. div soup

## Code Review Checklist
When reviewing HTML/CSS/JS, flag these violations:
- [ ] Any `style=""` attribute in HTML
- [ ] Any class name describing visual appearance instead of content meaning
- [ ] Any `<div>` or `<span>` where a semantic element would work
- [ ] Any heading level chosen for visual size rather than document hierarchy
- [ ] JavaScript doing what CSS can do (animations, toggles, simple interactions)
- [ ] Client-side rendering where SSR would work
- [ ] JSON API responses where HTML fragment responses would work
- [ ] WebSocket usage where SSE would suffice
- [ ] Missing structured data (JSON-LD) on content pages
- [ ] Missing `prefers-reduced-motion` handling on animations
- [ ] Inline event handlers
- [ ] Missing form labels or fieldsets
- [ ] Utility classes instead of semantic class names
