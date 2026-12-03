# skillhub-ops (Codex plugin)

Operate a SkillHub skills registry with the agents-store CLI: publish a skill from any project folder through the skills repository, keep every project in sync with the library, add a library skill to a project, give a person a read-only key, and check what is installed and what can be updated.

## Install

```bash
codex plugin marketplace add agents-store/skillhub-ops-codex
```

Or for local development:

```bash
codex plugin marketplace add .
```

## Components

- 7 skill(s) under `skills/` (includes 5 command(s) converted to skills — Codex has no custom slash-command system)
- No MCP server
- No hooks

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/skillhub-ops
