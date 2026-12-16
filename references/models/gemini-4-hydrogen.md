# `gemini-4-hydrogen`

Fast, lower-cost execution worker with a 1M-token context window. Best used as
a short-lived worker for large-repo/log triage and high-throughput,
well-patterned execution once interfaces and plans are already settled.

## Profile

- **Strengths**: fast execution at lower cost, 1M context for ingesting large
  repositories, multi-doc bundles, or long logs into indexed summaries,
  well-patterned batch work (boilerplate, unit-test expansion, i18n migration,
  lint/type cleanup), and quick localized fixes under explicit specs.
- **Failure modes to guard against**:
  - *Premature success ("looks good on paper")*: optimizes for speed and may
    declare a task complete with clean-looking code without actually verifying
    runtime behavior or integration edges.
  - *Long-session context rot*: despite the 1M window, multi-hour or >300K
    token iterative threads degrade—it can forget prior fixes, re-solve closed
    issues, or reintroduce regressions.
  - *Weak autonomous architecture*: breaks down on ambiguous greenfield system
    design or deep multi-service root-cause debugging; keep architecture with
    the coordinator or Neon.
  - *Verbose burn at `xhigh`*: cranking effort to `xhigh` inflates output
    tokens and latency without matching stronger reasoning models, erasing its
    cost advantage.
  - *Edge-case API guessing*: may fabricate obscure CLI flags or niche library
    arguments when relevant docs or type definitions are not in context.

## Effort sizing

- **`low` / `medium`**: large-repo/log indexing and summarization, mechanical
  formatting, i18n extraction, and repetitive boilerplate.
- **`high`** *(workhorse default)*: scoped bug fixes, unit-test authoring from
  explicit specs, and deterministic multi-file refactors.
- **`xhigh`**: avoid—if a task needs heavier reasoning than Hydrogen `high`,
  dispatch `gemini-4-neon`, `gpt-6.3-astra`, or `gpt-6.2-sol` instead of
  pushing Hydrogen to `xhigh`.

## Briefing guardrails

- **One short-lived goal per worker**: dispatch for a single bounded task and
  terminate immediately after verification; do not keep a Hydrogen worker alive
  across multiple feature iterations.
- **Require executable proof**: include exact test, build, or grep commands in
  the brief and instruct the worker to report real exit codes and observed
  output—never accept a verbal "done".
- **Supply exact facts and references**: include verified file paths, symbol
  names, and flag syntax in the brief (or tell it to check `--help` / local
  types) so it does not guess obscure APIs.
- **Specify output format for triage**: when using Hydrogen to compress large
  logs or codebases, ask for concise bulleted findings with `path:line`
  citations rather than long prose.

## Harness notes

Verified harness: `agy`. If dispatched via another harness, validate tool
behavior and sandbox isolation separately.

## Auditing output

In addition to standard verification, check `gemini-4-hydrogen` output
specifically for:

- Unverified "completed" claims (always run real build/test checks yourself).
- Cited `path:line` triage pointers that may not match source.
- Skipped edge cases, fabricated CLI flags/options, and regressions.
