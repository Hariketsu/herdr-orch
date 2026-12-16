# `gpt-6.2-sol`

High-rigor, cost-effective worker for bounded coding, conflict resolution, and
code review (applies equally to `gpt-6.1-sol`). Give it verified facts, tight
scope, and right-sized reasoning effort; audit every line it returns; keep all
human-facing writing with the coordinator.

## Profile

- **Strengths**: deep codebase tracing, static cross-repo fact-checking,
  reverse-TDD red-phase test authoring (locking edge cases and timing before
  implementation), multi-file rebase conflict resolution, isolated
  protocol/algorithm modules with settled contracts, and catching subtle bugs
  (races, boundary conditions, leaks) in independent code review.
- **Failure modes to guard against**:
  - *Test-probe overfitting & procedural collapse*: tends to hardcode single
    acceptance-probe assumptions or temporary placeholders into schemas and
    production logic, and packs complex state machines into monolithic
    procedural functions and module-level mutable state instead of clean
    abstractions. Avoid delegating greenfield architecture or long-lived
    domain modeling.
  - *Literal obedience*: executes wrong premises without pushing back, because
    it assumes the brief's facts are authoritative.
  - *Rabbit holes*: spots adjacent code and launches unrequested refactors,
    custom validation layers, or unused branches that inflate diffs.
  - *Local optimization*: while fixing a narrow bug, may trim existing comments
    that explain broader behavior or leak PR numbers into code comments.
  - *Defensive / noisy prose*: reports are dense and hard to read; commit
    messages and drafts often leak internal workflow jargon (`coordinator`,
    `red test`, local hashes).
  - *Long-chain drift*: on open-ended multi-step tasks without checkpoints, it
    can lose the primary goal while optimizing secondary details.

## Effort sizing

Match reasoning effort to risk rather than defaulting to the maximum:

- **`medium`**: routine scoped fixes, guard table updates, standard reviews.
- **`high`**: multi-file rebases, non-trivial backend logic, deeper reviews.
- **`xhigh`**: reserve for high-risk invariants (auth/permissions, financial
  or state integrity, external side effects, or core persistence/migration
  boundaries). Max effort on routine tasks causes spinning, pedantic loops,
  and does not reduce hallucination rates.

## Briefing guardrails

- **Pin the file scope**: name the exact files it may edit and state that
  adjacent code must stay untouched.
- **Forbid probe-specific shortcuts**: state clearly that test scenarios are
  examples, not upper bounds—do not hardcode single-probe assumptions or
  temporary caller placeholders into production schemas or control flow, and
  split multi-stage state machines into cohesive helpers rather than one
  monolithic function.
- **Forbid weakening tests & clarify offline limits**: explicitly forbid
  weakening tests or guards on scope conflicts, and if the worktree lacks
  local dependencies or network (e.g., partial clone or separate build host),
  tell it not to waste turns hunting for global toolchains.
- **Bound code reviews**: enforce a two-tier severity split—only reproducible
  correctness or safety defects (e.g., data loss, corrupted state, privilege
  bypass, unintended external side effects, or release regressions) are
  blocking; everything else is non-blocking advice. Filter out overfitting
  before applying any suggestion.

## Harness notes

Verified harness: `codex` (OS-enforced `-s read-only` pairs well with its
strict static review and cross-repo fact-checking role). If dispatched through
another harness (such as `pi`), validate tool behavior and isolation
separately.

## Auditing output

In addition to standard diff and test verification, check `gpt-6.2-sol` output
specifically for:

- Unrequested adjacent refactors, unused branches, truncated comments, leaked
  PR numbers, hardcoded test/placeholder assumptions, or monolithic procedural
  functions.
- Commit messages containing internal workflow jargon or missing required
  sign-offs (`Signed-off-by`); keep all PR descriptions and human-facing
  replies with the coordinator.
