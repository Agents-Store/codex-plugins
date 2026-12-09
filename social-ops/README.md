# social-ops (Codex plugin)

Organic social posting for a product through a self-hosted Postiz: brand voice from the product's site and code, a monthly plan, weekly drafts kept as files, one approval per brand and week, then a batch scheduled to Facebook and Instagram (X and LinkedIn later). Every publish waits for a person: the week is sent only with the approval code of the texts the person read, a run without a person cannot post, and a guard hook refuses Postiz MCP writes and asks about other Postiz calls. Health check of channels and stuck posts.

## Install

```bash
codex plugin marketplace add agents-store/social-ops-codex
```

Or for local development:

```bash
codex plugin marketplace add .
```

## Components

- 6 skill(s) under `skills/`
- MCP server config pointed to from the manifest (`.mcp.json`) — see AGENTS.md for the `~/.codex/config.toml` snippet
- Hooks in `hooks/hooks.json` — run `/hooks` after install to trust them

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/social-ops
