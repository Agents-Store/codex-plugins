# stack-deep-qa

> Deep autonomous QA and security testing of an application: web, Android, APIs and security, iOS (simulator when a Mac is available, static otherwise), MCP servers, command-line and terminal programs, and Telegram bots (their offline layers, with Mini Apps). Derives user flows from the code and the live interface, runs them as a user would, tests security inside a human-written scope, and leaves plain regression tests behind. Heavy work runs in a remote session on a leased Docker host. Open-source engines; every action above observing is checked, rate-limited and logged by a stdlib guard.

Canonical source: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/stack-deep-qa

## Skills

- **api-qa** — API QA of the run's sandbox or a staging host: finds or makes an OpenAPI spec, runs Schemathesis and CATS, writes and runs Hurl flows (login, then the calls that need it), turns output into finding candidates. Use for 'fuzz my API', 'script a login flow in Hurl', 'test BOLA between two roles'.
- **cli-qa** — Command-line and terminal-UI surface of a deep QA run: finds every command and flag (--help, completion: cobra, click, clap), runs it in a sandbox, fuzzes it for crashes and hangs, drives full-screen programs, writes bats tests. Use for 'test my CLI', 'fuzz my console tool', 'test my TUI'.
- **deep-qa** — Deep QA and security testing of a whole application across web, Android, iOS, APIs, MCP servers, CLIs and Telegram bots, also when one request names two or more of them (a shop, its app, its API). Use for 'run a deep QA pass', 'test my app end to end', 'find bugs before release'.
- **examples** — Worked examples of deep QA runs with stack-deep-qa, from detection to the report and through a production approval. Use for 'show an example deep QA run', 'what does a deep QA report look like', 'how do approvals work in deep QA'.
- **mcp-qa** — MCP server surface of a deep QA run: lists what the server offers, lints tool descriptions for tool poisoning and rug pulls, checks tool permissions, probes tools, runs the conformance suite. Use for 'test my MCP server', 'check my MCP tool permissions', 'run MCP conformance'.
- **mobile-qa** — Mobile surface of a deep QA run: an Android emulator on a KVM machine or an iOS simulator. Runs Maestro flows and Monkey, takes screenshots and the view hierarchy, reads the app statically (MobSF, mobsfscan), captures its API. Use for 'test my Android app', 'test my iOS app', 'start the emulator'.
- **qa-guard** — Gatekeeper of a deep QA run. Checks each test action against the human-written scope, runs scanners rate-limited, records approvals the human gives and the backoff after a 429 or a Telegram flood wait. Use for 'is this host in scope', 'approve this step on production', 'verify the QA ledger'.
- **security-qa** — Security scanning for a deep QA run: static scanners over code, dependencies, secrets and CI workflows (Opengrep, OSV-Scanner, Trivy, Betterleaks, TruffleHog, zizmor), plus ZAP and Nuclei on a live target. Use for 'scan for known CVEs in dependencies', 'run ZAP', 'find leaked secrets'.
- **telegram-qa** — Telegram bot surface of a deep QA run, through its offline layers: handler tests, Mini App initData and webhook checks, bot code rules; live checks go through a driver bound to ~~tg-user. Use for 'test my Telegram bot', 'check my Mini App initData', 'check the webhook secret'.
- **web-qa** — Browser QA of a web app: explores it with playwright-cli under the guard, writes and runs Playwright tests for a flow, turns failures into finding candidates, heals broken locators. Use for 'test my web app in a browser', 'explore the UI', 'write Playwright tests for my login flow'.

## Subagents

Codex does not install plugin subagents automatically — copy them manually before use:

```bash
cp agents/*.toml ~/.codex/agents/        # personal
cp agents/*.toml <repo>/.codex/agents/    # project-local
```

- **explorer** — Explores ONE surface (web, API, dynamic security, Android, iOS, MCP server, CLI or TUI, Telegram bot) of a deep QA run: fills the app model, drives the surface under the guard, leaves candidates for the verifier. Never stores a finding.

<example>
Context: A confirmed scope, a run and a web task in the plan.
user: "Explore the web surface. ROOT, RUN, SKILLS, BASE the app's URL."
assistant: "I'll dispatch the explorer for the web surface; it writes flows and leaves candidates."
<commentary>One explorer per surface, given the root, run id, skills folder and facts.</commentary>
</example>

<example>
Context: The run's MCP server is up behind its bridge.
user: "Explore the mcp surface. ROOT, RUN, SKILLS as before, MCP_TARGET mcp:shop-mcp."
assistant: "I'll dispatch the explorer for mcp; it lists, lints and probes the server, leaving MCP- candidates."
<commentary>The orchestrator starts the server; the explorer never does.</commentary>
</example>

- **triager** — Decides the static candidates of a deep QA run (code scanners, mobsfscan and MobSF, MCP description lint, Telegram bot rules): reads the code or text behind each, rules accept, known or reject with a reason, sends the decisions to the importer.

<example>
Context: The static scanners ran and the importer wrote the candidates.
user: "Triage the static candidates of this run. ROOT is the project, RUN the run id, SKILLS the skills folder."
assistant: "I'll dispatch the triager; it reads each candidate's code and stores the accepted."
<commentary>It reads the static candidates and the project's files only.</commentary>
</example>

<example>
Context: The team tracks some dependency advisories in its backlog.
user: "Triage again; the team tracks the vulnerable package advisories. ROOT, RUN, SKILLS as before."
assistant: "I'll dispatch the triager with that note; it marks those known where the code confirms them."
<commentary>A note is context, not a replacement for reading the code.</commentary>
</example>

- **verifier** — Reproduces finding candidates of a deep QA run (web, API, dynamic security, mobile, MCP, CLI, Telegram) from their evidence alone, up to three times each, and stores them as findings with the real numbers. Never reads the explorer's notes.

<example>
Context: The explorer wrote web candidates for the checkout flow.
user: "Verify the web candidates of flow checkout. ROOT, RUN, SKILLS as usual."
assistant: "I'll dispatch the verifier; it replays the flow up to three times and stores what it measured."
<commentary>It gets the run and the flow, never the explorer's reasoning.</commentary>
</example>

<example>
Context: ZAP, Schemathesis and the MCP probes left candidates.
user: "Verify DAST-0a1b2c3d, API-5e6f7a8b and MCP-9c0d1e2f. ROOT, RUN, SKILLS as before, BASE the sandbox origin."
assistant: "I'll dispatch the verifier; it replays each from its evidence and stores the real counts."
<commentary>A candidate is a claim until it reproduces; the count is the verifier's own.</commentary>
</example>


## Hooks

This plugin ships `hooks/hooks.json`. After installing, run `/hooks` to trust it before its hooks will run. Note: `PreToolUse.additionalContext` is currently ignored by Codex.
