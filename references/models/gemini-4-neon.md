# `gemini-4-neon`

Balanced worker for parallel feature modules that require clean abstractions,
long-context cross-repo synthesis, and maintainable multi-file changes. Stronger than execution-only models on module boundaries
and human readability; reserve higher effort tiers for genuinely complex logic.

## Profile

- **Strengths**: maintainable software engineering structure (clean interfaces,
  polymorphic adapters, cohesive modules, readable prose), large-context
  cross-repo synthesis (1M context window across code, docs, and multimodal
  inputs such as diagrams or screenshots), complex multi-file refactoring, and
  low-hallucination structural code review.
- **Failure modes to guard against**:
  - *Leftover test fakes or stubs*: may leave demo/test scaffolding or fake
    branches wired into production paths unless explicitly asked to strip or
    isolate them.
  - *Over-thinking at `xhigh`*: burns excessive hidden thinking tokens and
    latency on `xhigh` with minimal accuracy gain over `high`.
  - *Unanchored visual craft*: without explicit design tokens, reference
    components, or rendered verification, free-form UI layouts can drift in
    typography and spacing.
  - *Long-thread audit fatigue*: over very long sessions, can slip into
    accepting green test summaries instead of checking every integration seam.
  - *Engineer-heavy user-facing copy*: tends to inject verbose technical
    caveats or parenthetical explanations into UI labels and end-user docs
    unless explicitly told to keep copy concise and user-facing.

## Effort sizing

- **`medium`**: routine feature modules with clear contracts, scoped refactors,
  and standard documentation or integration updates.
- **`high`** *(recommended default)*: parallel architecture-bearing modules,
  multi-file refactors, cross-repo synthesis, and deep code reviews.
- **`xhigh`**: avoid by default—diminishing returns on cost and latency; use
  only for unusually tangled concurrency, security, or migration boundaries.

## Briefing guardrails

- **Separate production from test scaffolding**: state explicitly where mocks,
  fixtures, or demo harnesses belong and forbid leaving test-only branches in
  production entry points.
- **Give concrete verification commands**: pair Neon with runnable compiler,
  lint, and test suites; for UI changes, point it to existing design tokens and
  require rendered/screenshot verification rather than visual guesswork.
- **Keep sessions scoped**: prefer one focused worktree task per worker rather
  than reusing one long-lived session across unrelated branches.
- **Bound code reviews**: enforce a two-tier severity split (reproducible
  correctness/safety defects vs. non-blocking advice) so deep reviews stay
  actionable instead of inflating token spend.

## Auditing output

In addition to standard diff and test verification, check `gemini-4-neon`
diffs specifically for leftover fake/mock branches, unrequested compatibility
shims, or incomplete integration seams across module boundaries.
