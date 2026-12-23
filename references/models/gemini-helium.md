# `gemini-helium`

Fast, token-efficient execution worker with a 1M-token context window. Well
suited for parallel codebase or log audits, focused code review, and bounded
multi-file implementation once interfaces and contracts are settled.

## Profile

- **Strengths**: high speed and token efficiency, 1M context for parallel
  multi-repo, document, or log mapping, disciplined repository navigation
  (flags unverified details and risky assumptions before editing), focused
  diff/code review, and bounded multi-file implementation or test authoring
  under explicit specs.
- **Failure modes to guard against**:
  - *Under-budgeted thinking*: dialing effort down to `low` on nuanced logic
    can miss hidden constraints, multi-condition dependencies, or safety
    caveats while still producing confident-looking output.
  - *Premature completion*: optimizes for throughput and may declare a task
    done without verifying runtime behavior or integration edges unless
    executable checks are required.
  - *Long-session drift*: keeping one worker thread alive across unrelated
    iterations degrades focus and can repeat work or reintroduce regressions.
  - *Weak open-ended architecture*: keep greenfield system design and product
    trade-offs with the coordinator or a frontier planner.
  - *Unnecessary `xhigh` burn*: internal thinking tokens count toward usage,
    so reserve `xhigh` for genuinely hard debugging rather than routine work.

## Effort sizing

- **`low` / `medium`**: mechanical formatting, classification, log/repo
  indexing, and simple repetitive boilerplate.
- **`high`** *(recommended default)*: parallel codebase audits, focused code
  reviews, scoped bug fixes, test authoring, and bounded multi-file
  implementation.
- **`xhigh`**: selective use for repository-wide bug discovery or complex
  multi-condition edge cases where `high` is not enough.

## Briefing guardrails

- **One bounded goal per worker**: dispatch for a focused slice and keep
  unrelated follow-ups in separate workers.
- **Require executable proof**: include exact build, lint, or test commands in
  the brief and require observed exit codes and output rather than a verbal
  "done".
- **Specify output format for audits**: ask for concise bulleted findings with
  `path:line` citations rather than long prose.
- **Bound code reviews**: enforce a two-tier severity split (reproducible
  blocking defects vs. non-blocking advice) so reviews stay concrete and
  actionable.

## Auditing output

In addition to standard verification, check `gemini-helium` output specifically
for:

- Real build/test execution rather than unverified "completed" claims.
- Cited `path:line` audit pointers that match current source.
- Missed edge cases or constraints when run below `high`.
