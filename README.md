# herdr-orch

[![GitHub release](https://img.shields.io/github/v/release/Hariketsu/herdr-orch)](https://github.com/Hariketsu/herdr-orch/releases)
[![Last commit](https://img.shields.io/github/last-commit/Hariketsu/herdr-orch)](https://github.com/Hariketsu/herdr-orch/commits/main)
[![Built on herdr-core](https://img.shields.io/badge/built_on-herdr--core-181717)](https://github.com/herdrdev/herdr-core)
[![Workers](https://img.shields.io/badge/workers-Codex_%7C_Antigravity_%7C_Pi-2563eb)](#models)
[![License](https://img.shields.io/github/license/Hariketsu/herdr-orch)](LICENSE)

English | [简体中文](README.zh-CN.md)

An agent skill on top of [`herdr-core`](https://github.com/herdrdev/herdr-core) (`hc`) for coordinating external coding workers—Codex, Antigravity CLI, and Pi—from one main session. `herdr-core` handles terminal mechanics; `herdr-orch` handles who gets what work, how worktrees and sandboxes stay isolated, and how outputs get audited before anything lands.

- **Keep judgment with the coordinator**: delegate bounded modules, reverse-TDD red tests, repo/log extraction, multi-file rebases, and independent code review; keep small edits, architecture alignment, visual direction, and human-facing writing in the main session.
- **Brief from verified code**: check current files and upstream state before writing a brief, pin allowed paths and full test commands, and give workers an explicit `blocked` exit so they stop instead of weakening tests.
- **Isolate workspaces**: read-only boundaries for audits and extraction; dedicated `git worktree` branches for coding and rebases. Pushing and external writes stay with the coordinator.
- **Audit the real diff**: read the actual patch (not just `--stat` and green tests), run full repo checks yourself, and stop rework loops at two rounds.

![herdr-orch coordinating Codex, Pi, and Opus sub-agents inside Herdr App](docs/media/herdr-orch-demo.webp)

*Coordinator (`gemini-4-neon`) spawning `codex-tax` (worktree), `pi-callsites`, and `opus-review` (read-only) as nested sub-agents in Herdr's agent tree, auditing the live diff, and running the final test gate.*

## Delegation boundaries

| Role | Isolation | Owns |
| --- | --- | --- |
| **Coordinator** | Main workspace | Fact-checking, contract locking, writing briefs, reading real diffs, full repo gates, `git push` & external writing |
| **Coding worker** | Dedicated `git worktree` | Bounded feature/algorithm modules, reverse-TDD red-phase tests, multi-file rebases & conflict resolution |
| **Read-only worker** | Read-only sandbox / tool allowlist | Large-repo or log triage, call-site mapping, checklist checks, independent cross-vendor code review |

## Models

Each profile under `references/` is self-contained—read only the card for the worker you are dispatching:

| Model | Good for | Default effort | Watch out for | Card |
| --- | --- | --- | --- | --- |
| Codex `gpt-6.3-astra` | Hard engineering, UI/3D with screenshot checks, low-noise review, measurable `persistent` runs | `medium` (`high` when stuck) | Stops at minimal v1 unless pushed with a clear bar; can simplify blockers; weaker open-ended judgment than Opus/Neon | [codex-gpt-6.3-astra.md](references/codex-gpt-6.3-astra.md) |
| Codex `gpt-6.2-sol` | Static cross-repo checks, reverse-TDD red tests, multi-file rebases, strict bug review | `medium` / `high` | Adjacent refactors, hardcoding test-probe assumptions, rough prose | [codex-gpt-6.2-sol.md](references/codex-gpt-6.2-sol.md) |
| Antigravity `claude-opus-5-5` | Selective cross-vendor code review and architectural critique | `medium` | High-leverage reviewer, not a bulk coding workhorse; `agy` read-only is best-effort | [agy-claude-opus-5-5.md](references/agy-claude-opus-5-5.md) |
| Antigravity `gemini-4-neon` | Clean module abstractions, 1M cross-repo synthesis, parallel features | `high` | Leftover test fakes or stubs; diminishing returns on `xhigh` | [agy-gemini-4-neon.md](references/agy-gemini-4-neon.md) |
| Antigravity `gemini-4-hydrogen` | Fast, low-cost 1M triage, well-patterned test/boilerplate batches, scoped fixes | `high` (`medium` for triage) | Declares success early without runnable checks; long-session drift | [agy-gemini-4-hydrogen.md](references/agy-gemini-4-hydrogen.md) |
| Pi `deepseek-v4.1-flash` | Parallel codebase/artifact extraction, checklist checks, focused diff review | `high` | Chatty sequential `bash` loops; factual slips on deep synthesis—cross-check key claims | [pi-deepseek-v4.1-flash.md](references/pi-deepseek-v4.1-flash.md) |

## Requirements

| Dependency | Verified with |
| --- | --- |
| [`herdr-core`](https://github.com/herdrdev/herdr-core) (`hc`) + `herdr-core` skill | `0.1.23` |
| [Herdr App](https://github.com/herdrdev/herdr-app) *(optional — live sub-agent tree & diff view)* | `0.1.21` |
| Worker CLIs *(install any combination you use)* | `codex` `0.177.4`, `agy` `1.5.30`, `pi` `1.8.0` |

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
Hydrogen summarizes the CI failure logs.

# Multi-file rebase with independent verification
/herdr-orch Rebase feature/eu-vat onto main in a worktree with Codex, then
audit the diff and run the full test suite before reporting back.
```

<details>
<summary>Repository layout</summary>

```text
herdr-orch/
├── SKILL.md                           # Core workflow and routing
├── references/                        # Self-contained per-model cards
│   ├── codex-gpt-6.3-astra.md
│   ├── codex-gpt-6.2-sol.md
│   ├── agy-claude-opus-5-5.md
│   ├── agy-gemini-4-neon.md
│   ├── agy-gemini-4-hydrogen.md
│   └── pi-deepseek-v4.1-flash.md
├── docs/media/herdr-orch-demo.webp    # README demo animation
├── CONTRIBUTING.md
├── CONTRIBUTING.zh-CN.md
├── LICENSE
├── README.md
└── README.zh-CN.md
```

</details>

## Contributing

Rules here come from real multi-worker runs and local CLI probes. See [CONTRIBUTING.md](CONTRIBUTING.md) for field-report prompts, self-contained model card standards, and the `[Model Co-build]` workflow.

Open model co-builds:
- [Codex `gpt-6.3-astra` (#10)](https://github.com/Hariketsu/herdr-orch/issues/10)
- [Pi `deepseek-v4-pro` (#9)](https://github.com/Hariketsu/herdr-orch/issues/9)
