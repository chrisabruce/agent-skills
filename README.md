# agent-skills

My collection of AI agent skills for coding with Claude Code, Cursor, Codex, Windsurf, and any tool supporting the [Agent Skills](https://agentskills.io) spec.

These represent how I build things — opinionated standards I've developed through years of shipping software.

## Skills

| Skill | What It Enforces |
|---|---|
| [html-purist](skills/html-purist/) | Strict HTML/CSS separation. Semantic markup, CSS-first design, minimal JS, hypermedia over SPAs, SSR + SSE, JSON-LD for SEO/AI agents. |
| [rust-saas](skills/rust-saas/) | High-performance self-hosted Rust SaaS. Axum + SurrealDB v4 + Askama + Datastar v1, SSR-first, JWT auth, graph-first data, security-first, minimal CSS/JS, Docker-optimized. |
| [rust-refactor-pro](skills/rust-refactor-pro/) | Refactor Rust into clean, idiomatic, modern code. Pragmatic Programmer principles (DRY, orthogonality, ETC), Tokio best practices, comprehensive rustdoc, never reinvents the wheel. |
| [ats-resume-optimizer-2026](skills/ats-resume-optimizer-2026/) | ATS-friendly resumes built from your own words, humanized, with age-bias safeguards for senior professionals. Delivers a clean single-column PDF. |

Last verified **2026-11-30** against Rust 1.100, axum 0.8, SurrealDB 4.0.1 (server and SDK), Askama 0.16, and Datastar v1.0.5. The Rust and SurrealQL snippets in `rust-saas` were compiled and run against those versions.

## Install

```bash
# Install all skills globally
npx skills add -g -y chrisabruce/agent-skills

# Install a specific skill
npx skills add -g -y chrisabruce/agent-skills@html-purist

# Install into current project only
npx skills add chrisabruce/agent-skills
```

## About

I'm [Chris Bruce](https://www.linkedin.com/in/chrisabruce/) — a full-stack engineer and technical founder who's been building AI-powered products since before the current wave. My background spans hardware and software, from early ML on wearable sensors (acquired by Mattel, named one of Time's 25 Best Inventions) to computer vision platforms (acquired by EA) to [SlateHub](https://slatehub.com), an open-source networking platform for the film industry built on Rust, SurrealDB, and production semantic search.

These skills encode the standards I bring to every project so my AI tools follow the same principles — server-rendered, semantic, secure, and fast.

## License

MIT
