# `claude-opus-5-5`

Selective, high-leverage cross-vendor reviewer for independent code reviews,
design trade-offs, and architectural critique—reserve it for high-stakes
checkpoints rather than everyday bulk coding.

## Profile

- **Strengths**: independent cross-vendor code review (catching missing guards,
  contract gaps, and subtle edge cases with exact `file:line` pointers),
  design trade-off analysis, and architectural critique.
- **Scope limits**:
  - *Selective reviewer, not a bulk workhorse*: verified primarily for
    read-only review and design critique rather than large multi-file coding
    runs; reserve it for high-leverage checkpoints, and validate separately in
    an isolated `git worktree` with runnable checks if used for implementation.

## Effort sizing

- **`low`**: quick sanity checks on small diffs or single-file contracts.
- **`medium`** *(recommended default)*: routine PR reviews and scoped design
  critiques.
- **`high`**: deep multi-file audits, security/permission boundaries, and
  complex architectural trade-offs.

## Briefing guardrails

- **Enforce two-tier severity**: separate reproducible correctness or safety
  defects from non-blocking advice, requiring exact `file:line` citations
  grounded in the real files rather than coordinator summaries.
- **Keep reviews scoped**: pin the commit range and target paths, and call out
  generated or noisy files to ignore.

## Harness notes

Verified harness: `agy` (primarily in best-effort read-only mode). If run on
another harness (such as `pi` or `claude`), validate isolation and output
collection separately.

## Auditing output

In addition to verifying `git status` under best-effort read-only rules,
spot-check cited `file:line` claims against source before applying fixes and
run full tests yourself afterward.
