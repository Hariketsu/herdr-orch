# herdr-orch

[![GitHub release](https://img.shields.io/github/v/release/Hariketsu/herdr-orch)](https://github.com/Hariketsu/herdr-orch/releases)
[![Last commit](https://img.shields.io/github/last-commit/Hariketsu/herdr-orch)](https://github.com/Hariketsu/herdr-orch/commits/main)
[![Built on herdr-core](https://img.shields.io/badge/built_on-herdr--core-181717)](https://github.com/herdrdev/herdr-core)
[![Workers](https://img.shields.io/badge/workers-Codex_%7C_Claude_Code_%7C_Antigravity_%7C_Pi-2563eb)](#harnesses)
[![License](https://img.shields.io/github/license/Hariketsu/herdr-orch)](LICENSE)

English | [简体中文](README.zh-CN.md)

An agent skill on top of [`herdr-core`](https://github.com/herdrdev/herdr-core) (`hc`) for coordinating external coding workers—Codex, Claude Code, Antigravity CLI, and Pi—from one main session. `herdr-core` handles terminal mechanics; `herdr-orch` handles who gets what work, how worktrees and sandboxes stay isolated, and how outputs get audited before anything lands.

- **Keep judgment with the coordinator**: delegate bounded modules, reverse-TDD red tests, repo/log extraction, multi-file rebases, and independent code review; keep small edits, architecture alignment, visual direction, and human-facing writing in the main session.
- **Brief from verified code**: check current files and upstream state before writing a brief, state unknowns explicitly, pass prior outputs by reference (commit hashes, diffs, report paths), and give workers an explicit `blocked` exit so they stop instead of weakening tests.
- **Isolate workspaces**: read-only boundaries for audits and extraction; dedicated `git worktree` branches for coding and rebases. Pushing and external writes stay with the coordinator.
- **Audit the real diff**: read the actual patch (not just `--stat` and green tests), use one shared cross-slice verifier for parallel builds (verifier reports, author fixes), run full repo checks yourself, and stop rework loops at two rounds.

![herdr-orch coordinating Codex, Pi, and Opus sub-agents inside Herdr App](docs/media/herdr-orch-demo.webp)

*Coordinator (`gemini-4-neon`) spawning `codex-tax` (worktree), `pi-callsites`, and `opus-review` (read-only) as nested sub-agents in Herdr's agent tree, auditing the live diff, and running the final test gate.*

## Delegation boundaries

| Role | Isolation | Owns |
| --- | --- | --- |
| **Coordinator** | Main workspace | Fact-checking, contract locking, writing briefs, reading real diffs, full repo gates, `git push` & external writing |
| **Coding worker** | Dedicated `git worktree` | Bounded feature/algorithm modules, reverse-TDD red-phase tests, multi-file rebases & conflict resolution |
| **Read-only worker** | Read-only sandbox / tool allowlist | Large-repo or log triage, call-site mapping, checklist checks, independent cross-vendor code review |

## Harnesses

Models and worker CLIs are decoupled along two axes. Before launching a worker, read **one model card + one harness card**:

| Harness | Pick when | Isolation | Card |
| --- | --- | --- | --- |
| **Claude Code (`claude`)** | Native interactive Claude CLI; fixture-tested, not live-model verified | Manual approvals; tool filtering, no OS containment | [claude-code.md](references/harnesses/claude-code.md) |
| **Pi (`pi`)** | Any configured provider/model with zero-dialog startup, parallel `git worktree` coding/commits, or tool-filtered read-only runs | Tool-level (`--tools` / `--exclude-tools`); no OS sandbox | [pi.md](references/harnesses/pi.md) |
| **Codex (`codex`)** | OS-enforced read-only reviews or Codex-only reasoning tiers (`persistent`) | OS Seatbelt / Landlock (`-s read-only` / `-s workspace-write`) | [codex.md](references/harnesses/codex.md) |
| **Antigravity (`agy`)** | Antigravity-hosted models with native file tools | Session-scoped `--settings` `deny` (best-effort read-only) or `--sandbox` | [agy.md](references/harnesses/agy.md) |

## Models

Each model card covers strengths, failure modes, effort sizing, brief guardrails, and audit checks:

| Model | Good for | Default effort | Watch out for | Card |
| --- | --- | --- | --- | --- |
| `gpt-6.3-astra` | Hard engineering, parallel worktree coding, UI/3D with screenshot checks, low-noise review, measurable long-horizon runs | `medium` (`high` when stuck) | Stops at minimal v1 unless pushed with a clear bar; can simplify blockers; weaker open-ended greenfield framing than Opus/Neon | [gpt-6.3-astra.md](references/models/gpt-6.3-astra.md) |
| `gpt-6.2-sol` | Static cross-repo checks, reverse-TDD red tests, multi-file rebases, strict bug review | `medium` / `high` | Adjacent refactors, hardcoding test-probe assumptions, rough prose | [gpt-6.2-sol.md](references/models/gpt-6.2-sol.md) |
| `claude-opus-5-5` | Selective cross-vendor code review and architectural critique | `medium` | High-leverage reviewer, not a bulk coding workhorse | [claude-opus-5-5.md](references/models/claude-opus-5-5.md) |
| `gemini-4-neon` | Clean module abstractions, 1M cross-repo synthesis, parallel features | `high` | Leftover test fakes or stubs; engineer-heavy user-facing copy; diminishing returns on `xhigh` | [gemini-4-neon.md](references/models/gemini-4-neon.md) |
| `gemini-helium` | Fast, token-efficient 1M parallel codebase/log audits, focused code review, bounded multi-file implementation | `high` (`medium` for indexing) | Missed edge cases below `high`; premature "looks good" without runnable checks; long-session drift | [gemini-helium.md](references/models/gemini-helium.md) |
| `deepseek-v4.1-flash` | 1M parallel codebase/artifact extraction, checklist checks, focused diff review, bounded coding with runnable gates | `high` | Over-exploration on vague scopes; trails frontier models on complex architecture; factual slips on deep synthesis | [deepseek-v4.1-flash.md](references/models/deepseek-v4.1-flash.md) |

## Requirements

| Dependency | Verified with |
| --- | --- |
| [`herdr-core`](https://github.com/herdrdev/herdr-core) (`hc`) + `herdr-core` skill | `0.1.23` |
| [Herdr App](https://github.com/herdrdev/herdr-app) *(optional — live sub-agent tree & diff view)* | `0.1.21` |
| Worker CLIs *(install any combination you use)* | `codex` `0.177.4`, `agy` `1.5.31`, `pi` `1.10.0`; `claude` `2.1.358` (local fixture only) |

## Install

```sh
npx skills add Hariketsu/herdr-orch
```

Or from a local checkout:

```sh
npx skills add /path/to/herdr-orch
```

## Usage

Invoke `/herdr-orch` in your coordinator session, or mention the worker you want to dispatch:

```text
# Reverse TDD + cross-vendor review in an isolated worktree
/herdr-orch Create a worktree for the retry policy fix. Have Codex write failing
edge-case tests first, implement to green, then run a read-only Opus review
before I check the diff.

# Parallel read-only triage without touching the working tree
/herdr-orch Dispatch Pi (read-only) to map every caller of computeTotal() while
Helium summarizes the CI failure logs.

# Multi-file rebase with independent verification
/herdr-orch Rebase feature/eu-vat onto main in a worktree with Codex, then
audit the diff and run the full test suite before reporting back.
```

<details>
<summary>Repository layout</summary>

```text
herdr-orch/
├── SKILL.md                           # Core workflow and routing
├── references/
│   ├── harnesses/                     # Worker CLI launch, isolation & tool rules
│   │   ├── agy.md
│   │   ├── claude-code.md
│   │   ├── codex.md
│   │   └── pi.md
│   └── models/                        # Model behavior, guardrails & audit checks
│       ├── claude-opus-5-5.md
│       ├── deepseek-v4.1-flash.md
│       ├── gemini-4-neon.md
│       ├── gemini-helium.md
│       ├── gpt-6.2-sol.md
│       └── gpt-6.3-astra.md
├── docs/media/herdr-orch-demo.webp    # README demo animation
├── CONTRIBUTING.md
├── CONTRIBUTING.zh-CN.md
├── LICENSE
├── README.md
└── README.zh-CN.md
```

</details>

## Contributing

Rules here come from real multi-worker runs and local CLI probes. See [CONTRIBUTING.md](CONTRIBUTING.md) for field-report prompts, model/harness card standards, and the `[Model Co-build]` workflow.

Active model co-builds:
- [`gpt-6.3-astra` (#10)](https://github.com/Hariketsu/herdr-orch/issues/10)
- [`deepseek-v4-pro` (#9)](https://github.com/Hariketsu/herdr-orch/issues/9)
