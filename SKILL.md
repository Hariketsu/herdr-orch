---
name: herdr-orch
description: >-
  Orchestrates external coding agents (such as Codex, Claude Code,
  Antigravity CLI, and Pi workers) through herdr-core with clear delegation
  boundaries, git worktree
  isolation, model-specific guardrails, and independent verification. Use
  whenever delegating substantial coding, reverse-TDD test authoring,
  large-repo triage, multi-file conflict resolution, or independent code review
  to a worker agent, or whenever the user mentions dispatching Claude Code,
  Codex, Astra, Opus, Neon, Helium, DeepSeek, pairing models, or running a worker via
  herdr-core.
---

# Herdr Orchestrator

Coordinate external coding workers through the `herdr-core` skill. This skill
covers *when* to delegate, *how* to pick a worker, frame and isolate work, and
*how* to audit results—leaving `hc` CLI mechanics to `herdr-core` itself.

## When to delegate

Every delegation carries fixed overhead: verifying facts, writing a brief,
auditing the diff, and running tests. Delegate only when the work justifies
that overhead, and match task shape to worker tier:

- **Good fits**:
  - *Bounded implementation & rebases*: independent modules (backend,
    algorithm, or UI/frontend once design and contracts are settled), parallel
    multi-file work, scripted visual/asset generation, and multi-file rebase or
    conflict resolution.
  - *Test-first splits (reverse TDD)*: having a strict worker author red-phase
    tests against a locked contract while the coordinator implements to green
    (or vice versa).
  - *Read-only triage & verification*: large-repo or long-log indexing, static
    cross-repo fact-checking, and independent code review after your own
    implementation. Dispatch a separate scouting worker only when its findings
    are needed to decide the task split or lock shared contracts—otherwise let
    coding workers read their own slice instead of reading files twice.
- **Keep with the coordinator**: small edits (a few dozen lines), open-ended
  product or top-level architecture alignment, visual/design direction and
  final visual review, tightly coupled exploratory iteration, and all
  human-facing writing (PR descriptions, review replies, issue comments, and
  user summaries).

## Preparing the brief

Workers see only the brief and the working tree, and execution-focused models
follow instructions literally. If a coordinator passes an unverified
assumption, the worker will faithfully build on the wrong premise.

Verify every file path, symbol name, and repository invariant in code before
writing the brief. If the task depends on external or upstream state (a sibling
repository, remote branch, API spec, or recent upstream change), verify that
your local copy is current first; if refreshing requires user permission or is
unavailable, ask or state the exact baseline explicitly instead of dispatching
workers against stale assumptions.

Put the brief in a local file and point the worker to it with a short message.
Keep briefs launcher-agnostic—do not hardcode one CLI's file-read tool or
callback command; follow the target harness card for reading external
paths/diffs and collecting output. When handing off prior worker output, pass
exact references (commit hashes, diff files, or saved report paths) instead of
paraphrasing them. Cover:

- **Goal, verified context, and unknowns**: what to achieve, the exact
  contracts to preserve, and any unverified unknowns stated explicitly so the
  worker does not invent workarounds.
- **Allowed scope**: the specific files or directories the worker may touch, so
  it does not drift into adjacent refactors. For read-only reviews, pin the
  commit range and note noisy paths to ignore (generated assets, lockfiles,
  snapshots, or long logs).
- **Verification commands**: the exact full check commands (including root
  typecheck, lint, and test suites—not just a local subset) the worker must run
  and report before finishing, along with any worktree environment flags or
  local-check limits. For read-only or shell-disabled workers, specify
  inspection coverage and keep executable checks with the coordinator.
- **Escape hatch**: explicit permission to abort cleanly and report `blocked`
  if an upstream rule, guard test, or design conflict alters scope—otherwise
  workers tend to hack around blockers or weaken tests.
- **Delivery and limits**: whether local commits are expected, and what stays
  off-limits (pushing, external write commands, subagents, or editing drafts).
  Require workers to finish all edits and local commits before reporting done
  and to stop once reported.

## Workspace and git boundaries

Match isolation to the task so workers cannot corrupt the main working tree or
collide with each other:

- **Read-only review or audit**: match containment to risk—use an OS-enforced
  read-only sandbox (e.g., `codex`) or a shell-disabled read-only tool
  allowlist (e.g., `pi`) when file mutation is unacceptable; treat
  shell-enabled reviews with deny rules (e.g., `agy`, or `pi` with `bash`) as
  best-effort, keep them off sensitive shared trees, and verify `git status`
  afterward.
- **Coding, rebasing, or merge experiments**: create an isolated `git worktree`
  on a dedicated branch (or a throwaway `/tmp/...` worktree for experimental
  merges), make sure its dependency/verification environment works (or document
  the needed flags/limits in the brief so the worker does not waste turns
  debugging setup), and remove temporary worktrees once finished.
- **Local commits**: on a dedicated worktree branch, allow local commits (with
  `-s` if the repo requires DCO) so the coordinator gets an immutable commit
  hash for `git show` review, red/green test comparisons, and remote build
  checks. On a shared main working tree without a worktree, forbid `git commit`
  and review the unstaged diff directly.
- **Coordinator-only authority**: pushing, switching other branches, running
  `gh` write commands, accessing remote servers, and publishing drafts always
  stay with the coordinator.

## Orchestration workflow

1. **Select a model and harness** from the lists below and read both cards
   (`references/models/<model>.md` and `references/harnesses/<harness>.md`)
   before launching.
2. **Launch and dispatch via `herdr-core`**: start the worker interactively in
   the background with the right sandbox, read its screen to confirm it is at
   the input prompt (dismissing any startup, update, or folder-trust dialog
   first—never send blindly after waiting), then send the brief path.
3. **Audit independently**: green tests and a clean `git show --stat` are not
   enough. Never accept a worker's verbal summary or reported hash at face
   value—verify `git rev-parse HEAD` and `git status`, read the actual core
   diff (checking for scope creep, damaged comments, and model-specific traps
   from the model card), and run full tests plus repository guards yourself
   (or on the build machine).
4. **Verify across slices and filter findings**: for parallel multi-worker
   builds, prefer one shared verifier checking cross-slice seams, dependent
   callers, and external contracts over 1:1 reviewers, and keep roles strict—the
   verifier reports and the author fixes. Triage review comments before acting,
   separating reproducible defects from pedantic overfitting, and summarize the
   trade-offs for the user.
5. **Cap iterations at two rounds**: if rework or review still does not
   converge after two rounds, stop and escalate to the user with concrete
   options rather than looping.
6. **Manage lifecycle and clean up**: keep workers alive (or resume them) while
   follow-up rounds remain likely rather than killing them prematurely. Once
   verified, terminate finished workers *before* removing their temporary
   worktrees.

## Harnesses

Choose a harness by isolation needs, harness-only features, and provider
availability, then read its card before launching:

- **Claude Code (`claude`)** — native interactive Claude CLI with manual
  permissions; fixture-tested, not yet live-model verified: see
  [references/harnesses/claude-code.md](references/harnesses/claude-code.md)
- **Pi (`pi`)** — model- and provider-agnostic CLI with fast zero-dialog
  startup, frictionless worktree coding and local commits, and tool-level
  read-only filtering (no OS sandbox): see
  [references/harnesses/pi.md](references/harnesses/pi.md)
- **Codex (`codex`)** — OS-enforced read-only sandbox (`-s read-only`) and
  Codex-only reasoning tiers such as `persistent`: see
  [references/harnesses/codex.md](references/harnesses/codex.md)
- **Antigravity (`agy`)** — Antigravity-hosted models with native
  `read_file`/`write_file` tools and session-scoped JSON `deny` rules: see
  [references/harnesses/agy.md](references/harnesses/agy.md)

## Models

Read only the model card you are dispatching:

- **`gpt-6.3-astra`** — high-capability engineering, visual/UI/3D builds with
  screenshot self-checks, low-noise code review, parallel worktree coding, and
  long-horizon runs with measurable finish lines: see
  [references/models/gpt-6.3-astra.md](references/models/gpt-6.3-astra.md)
- **`gpt-6.2-sol`** — static cross-repo fact-checking, reverse-TDD red-phase
  test authoring, multi-file rebases, independent code review, and
  contract-locked protocol/algorithm modules: see
  [references/models/gpt-6.2-sol.md](references/models/gpt-6.2-sol.md)
- **`claude-opus-5-5`** — selective cross-vendor code review, design
  trade-offs, and architectural critique for high-stakes checkpoints: see
  [references/models/claude-opus-5-5.md](references/models/claude-opus-5-5.md)
- **`gemini-4-neon`** — parallel engineering modules requiring clean
  abstractions and long-term maintainability, large-context cross-repo
  refactors, and deep structural reviews: see
  [references/models/gemini-4-neon.md](references/models/gemini-4-neon.md)
- **`gemini-helium`** — fast, token-efficient execution with a 1M context
  window for parallel codebase/log audits, focused code review, and bounded
  multi-file implementation: see
  [references/models/gemini-helium.md](references/models/gemini-helium.md)
- **`deepseek-v4.1-flash`** — fast, 1M-context worker with parallel tool
  calling for codebase/artifact extraction, checklist verification, focused
  diff reviews, and bounded coding with runnable gates: see
  [references/models/deepseek-v4.1-flash.md](references/models/deepseek-v4.1-flash.md)
