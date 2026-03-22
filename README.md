# agent-skills

My collection of AI agent skills for coding with Claude Code, Cursor, Codex, Windsurf, and any tool supporting the [Agent Skills](https://agentskills.io) spec.

These represent how I build things — opinionated standards I've developed through years of shipping software.

## Skills

| Skill | What It Enforces |
|---|---|
| [html-purist](skills/html-purist/) | Strict HTML/CSS separation. Semantic markup, CSS-first design, minimal JS, hypermedia over SPAs, SSR + SSE, JSON-LD for SEO/AI agents. |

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

I'm Chris Bruce — a software engineer who believes in semantic HTML, server-rendered pages, and letting the browser do its job. These skills encode the standards I bring to every project so my AI tools follow the same principles.

## License

MIT
