# remote-browser-ops (Codex plugin)

A throwaway Chrome for an agent on a remote Linux server. A person signs in to it through a password-protected screen link (a quick tunnel), then the agent or a subagent drives the signed-in browser over CDP with short, predictable commands, and removes everything at the end. For consoles that only a person can sign in to: store consoles, cloud consoles, SaaS admin panels.

## Install

```bash
codex plugin marketplace add agents-store/remote-browser-ops-codex
```

Or for local development:

```bash
codex plugin marketplace add .
```

## Components

- 6 skill(s) under `skills/` (includes 3 command(s) converted to skills — Codex has no custom slash-command system)
- 1 subagent definition(s) under `agents/` — **not installed automatically by Codex**. Copy manually:

```bash
cp agents/*.toml ~/.codex/agents/        # personal
cp agents/*.toml <repo>/.codex/agents/    # project-local
```

- No MCP server
- No hooks

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/remote-browser-ops
