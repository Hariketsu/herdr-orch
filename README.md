# herdr-orch

English | [简体中文](README.zh-CN.md)

An orchestration skill built on top of `herdr-core` (`hc`) for pairing a coordinator agent with external coding workers across complementary model tiers (Codex, Antigravity CLI, and Pi workers).

## Why herdr-orch

Different models have distinct strengths, cost profiles, and failure modes:

- **Codex (`gpt-6.3-astra`)** excels at hard engineering, visual/UI/3D builds with rendered self-checks, low-noise code review, and `persistent` runs with measurable finish lines—yet stays passive unless pushed with an explicit bar, can quietly simplify blockers, and trails Opus 5.5 and Neon on open-ended judgment.
- **Codex (`gpt-6.2-sol`)** excels at static cross-repo fact-checking, reverse-TDD red-phase test authoring, multi-file rebases, and rigorous bug review—yet struggles with human communication, scope creep, and overfitting code structure to a single test probe.
- **Antigravity (`claude-opus-5-5`)** excels at selective cross-vendor code review and architectural critique—best reserved for high-stakes checkpoints rather than everyday bulk coding.
- **Antigravity (`gemini-4-neon`)** excels at maintainable module abstractions, long-context cross-repo synthesis, and parallel engineering implementation—yet can leave test fakes behind or burn tokens on `xhigh`.
- **Antigravity (`gemini-4-hydrogen`)** offers half the cost and ~1.5x speed with a flat 1M context window for large-repo/log triage and well-patterned batch work—yet declares success too early without executable checks and degrades over long multi-turn sessions.
- **Pi (`deepseek-v4.1-flash`)** excels at parallel codebase/artifact extraction, checklist verification, and focused diff review—yet tends toward chatty sequential `bash` probes and factual slips on deep synthesis, requiring tight scope and independent cross-checking.

`herdr-orch` captures the practical discipline needed to route work across these profiles reliably without duplicating `herdr-core`'s own CLI documentation:

- **Clear delegation threshold & model routing**: delegate bounded modules (backend, algorithm, or settled UI/frontend), reverse-TDD test authoring, large-repo triage, complex conflict resolution, and independent reviews to the right tier; keep small edits, top-level alignment, visual/design direction and final visual review, and human-facing writing with the coordinator.
- **Verified briefs & escape hatches**: verify current code and upstream facts before briefing (without silently dispatching against stale local copies), specify full verification commands and worktree environment limits, pin file scope to prevent rabbit-hole refactors, and explicitly allow workers to abort and report `blocked` on scope/guard conflicts.
- **Workspace & sandbox isolation**: read-only sandboxes for pure audits; isolated `git worktree` branches for coding, rebasing, and merge experiments.
- **Independent verification & circuit breaker**: read real core diffs for both scope creep and engineering maintainability (not just `--stat` and green tests), run full verification gates yourself, and cap rework/review loops at two rounds.
- **Modular model profiles**: one-level-deep reference cards under `references/` so adding or updating a model never requires rewriting the core workflow.

## Structure

```text
herdr-orch/
├── SKILL.md                           # Core orchestration workflow and routing
├── references/
│   ├── codex-gpt-6.3-astra.md         # Model profile for Codex (gpt-6.3-astra)
│   ├── codex-gpt-6.2-sol.md           # Model profile for Codex (gpt-6.2-sol)
│   ├── agy-claude-opus-5-5.md         # Model profile for Antigravity (claude-opus-5-5)
│   ├── agy-gemini-4-neon.md           # Model profile for Antigravity (gemini-4-neon)
│   ├── agy-gemini-4-hydrogen.md       # Model profile for Antigravity (gemini-4-hydrogen)
│   └── pi-deepseek-v4.1-flash.md      # Model profile for Pi (deepseek-v4.1-flash)
├── README.md
└── README.zh-CN.md
```

## Prerequisites

- `herdr-core` (`hc`) installed along with its `herdr-core` skill.
- One or more supported worker CLIs (currently documented: OpenAI Codex with `gpt-6.3-astra` and `gpt-6.2-sol`, Antigravity CLI `agy` with `claude-opus-5-5`, `gemini-4-neon`, and `gemini-4-hydrogen`, and `pi` with `deepseek-v4.1-flash`).

## Installation

```bash
npx skills add Hariketsu/herdr-orch
```

Or install from a local checkout:

```bash
npx skills add /path/to/herdr-orch
```

## Extending with new models

Add a new flat, self-contained reference file under
`references/<agent>-<model>.md` (no cross-card links) covering:

- Profile (strengths and observed failure modes)
- Effort sizing
- Briefing guardrails
- Sandbox / CLI specifics
- Coordinator audit checklist

Then add a single routing line under `## Model profiles` in `SKILL.md` and sync
both READMEs. For newly released models or CLIs, start or join a
`[Model Co-build]` issue first—see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributing

Field reports from real sessions, model profile updates, and rule improvements are welcome—see [CONTRIBUTING.md](CONTRIBUTING.md) (includes a copy-paste prompt so your agent can generate a scrubbed report from local session logs).
