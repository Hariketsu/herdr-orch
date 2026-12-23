# `deepseek-v4.1-flash`

Fast, 1M-context multimodal (image+text) worker with parallel tool calling,
well suited for parallel codebase or artifact extraction, checklist
verification, focused diff reviews, and bounded coding or terminal tasks
backed by runnable verification gates.

## Profile

- **Strengths**: parallel tool calling and high-throughput source/artifact
  extraction across large trees, structured checklist verification, focused
  single-diff reviews with `file:line` or offset citations, and bounded
  coding or terminal execution with clear verification commands.
- **Failure modes to guard against**:
  - *Over-exploration & tool thrashing on vague scopes*: loosely bounded
    briefs can still trigger wide scans or redundant tool loops unless target
    paths and stop criteria are explicit.
  - *Factual slips & false negatives on deep synthesis*: across wide parallel
    extractions, can prematurely claim a symbol or table is absent or slip on
    low-level details—never treat its findings as final truth without
    independent cross-checking.
  - *Trails frontier models on complex architecture & wide refactors*: keep
    multi-module architecture design or subtle cross-system refactors on
    stronger models, and watch for context drift in very large sessions.

## Effort sizing

- **`low`**: quick bounded lookups, formatting, and small checklist passes.
- **`high`** *(default)*: parallel extraction, structured verification,
  focused diff reviews, and bounded coding (`medium` and `xhigh` map to
  `high`).
- **`max`**: harder multi-step debugging or long-horizon runs where `high`
  stalls.
- Avoid escalating effort as a substitute for narrowing scope or bounding
  target paths.

## Briefing guardrails

- **Bound paths, items, and stop criteria**: name the exact directories or
  checklist items, list noisy paths to ignore, and specify output format and
  length caps—otherwise it can wander through unbounded scans.
- **Require runnable verification for coding**: pair coding or terminal tasks
  with exact build, lint, and test commands, and verify diffs and test
  results independently.

## Auditing output

Before acting on findings from `deepseek-v4.1-flash`:

- Cross-check major conclusions—especially negative ("not found") claims and
  low-level constants or offsets—with an independent reviewer or direct source
  spot-checks.
- Verify cited `file:line` locations match the current tree and diff.
- Confirm any runtime, build, or test claims yourself when the worker ran
  without `bash`.
