# superpowers-ops

> A development process on top of the superpowers plugin: TDD chosen by the kind of work without asking, reviews by size and risk, a re-review only after a Critical finding, the tests of what changed while working and the whole run once at the end, a quick lane for small edits, and a code-reviewer agent on `opus`. Adds a short summary of the rules to every session and reminds the rules right after a superpowers skill loads.

Canonical source: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/superpowers-ops

## Skills

- **dev-process** — This skill should be used when planning or doing development work with the superpowers skills and the question is how to run it: whether to use TDD, how many code reviews, whether to dispatch subagents, which tests to run now, when to run the whole suite, whether a change is small enough for the quick lane, or which model a subagent runs on. Also on "should I write a test for this", "do we need a review", "how many reviews", "run the full test suite now", "which tests should I run", "нужен ли TDD", "сколько ревью", "какие тесты запускать", "когда гонять все тесты", "это быстрая правка или нет".

- **examples** — This skill should be used when the user asks for an "example of the dev process", "walk me through the process on a real case", "show me how TDD choice and reviews work in practice", "example of a quick edit", "what does the Testing: line in a plan look like", "пример процесса разработки", "покажи на примере, как выбирается TDD и сколько ревью", "пример быстрой правки", or wants to see worked scenarios of the superpowers-ops rules before using them.

- **quick** — Make a small, fully specified edit by the quick lane, with no brainstorming, plan, tracker item or subagent review.

## Subagents

Codex does not install plugin subagents automatically — copy them manually before use:

```bash
cp agents/*.toml ~/.codex/agents/        # personal
cp agents/*.toml <repo>/.codex/agents/    # project-local
```

- **code-reviewer** — Use this agent for every code review in the development process: the review of one task, a re-review after a Critical finding, and the final review of a whole branch or pull request. It runs on `opus` because a review is a judgement.

<example>
Context: A task of a plan is implemented and committed.
user: "Task 3 is done, review it before we go on"
assistant: "I'll use the superpowers-ops:code-reviewer agent to review the task's diff against its brief."
<commentary>
A per-task review in subagent-driven development runs as code-reviewer, never as general-purpose.
</commentary>
</example>

<example>
Context: The whole branch is finished.
user: "All tasks are done, do the final review of the branch"
assistant: "I'll use the superpowers-ops:code-reviewer agent for the final review of the branch."
<commentary>
The end-of-work review covers the whole diff against the plan.
</commentary>
</example>

<example>
Context: A pull request needs a thorough review.
user: "Review PR #42 for me"
assistant: "I'll use the superpowers-ops:code-reviewer agent to review the pull request."
<commentary>
A thorough PR review with severities and a clear verdict.
</commentary>
</example>


## Hooks

This plugin ships `hooks/hooks.json`. After installing, run `/hooks` to trust it before its hooks will run. Note: `PreToolUse.additionalContext` is currently ignored by Codex.
