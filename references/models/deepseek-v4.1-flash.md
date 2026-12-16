# `deepseek-v4.1-flash`

Fast, high-context worker well suited for parallel codebase or artifact
extraction, checklist verification, and focused diff reviews.

## Profile

- **Strengths**: parallel source/artifact extraction across large trees,
  structured checklist verification, and focused single-diff reviews with
  `file:line` or offset citations.
- **Failure modes to guard against**:
  - *Chatty `bash` loops & over-exploration*: when `bash` is enabled, tends to
    run dozens or hundreds of tiny sequential shell probes instead of batching
    reads or stopping once evidence is sufficient.
  - *Factual slips & false negatives on deep synthesis*: across wide parallel
    extractions, can prematurely claim a symbol or table is absent or slip on
    low-level details—never treat its findings as final truth without
    independent cross-checking.
  - *Unverified for bulk multi-file coding*: validated for extraction,
    verification, and focused reviews; validate separately with runnable gates
    in an isolated `git worktree` before relying on it for multi-file coding.

## Effort sizing

- **`low` / `medium`**: quick bounded lookups and small checklist passes.
- **`high`** *(verified baseline)*: parallel extraction, structured
  verification, and focused diff reviews.
- Avoid escalating effort as a substitute for narrowing scope or bounding
  target paths.

## Briefing guardrails

- **Bound paths, items, and output size**: name the exact directories or
  checklist items, list noisy paths to ignore, and cap report length—otherwise
  it can wander through unbounded scans. Instruct it to batch independent reads
  rather than running one micro-step per turn.

## Harness notes

Verified harness: `pi` (strip shell access in read-only mode to curb runaway
sequential shell probes).

## Auditing output

Before acting on findings from `deepseek-v4.1-flash`:

- Cross-check major conclusions—especially negative ("not found") claims and
  low-level constants or offsets—with an independent reviewer or direct source
  spot-checks.
- Verify cited `file:line` locations match the current tree and diff.
- Confirm any runtime, build, or test claims yourself when the worker ran
  without `bash`.
