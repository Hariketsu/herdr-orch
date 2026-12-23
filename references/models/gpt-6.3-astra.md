# `gpt-6.3-astra`

High-capability execution worker for hard engineering, visual/UI/3D builds
that benefit from screenshot self-checks, low-noise code review, and
long-horizon `persistent` runs with measurable finish lines. Stronger raw
capability than `gpt-6.2-sol`, yet less reliable on open-ended judgment and
initiative than `claude-opus-5-5` or `gemini-4-neon`—keep coordination and
architectural framing outside Astra, and drive it with an explicit bar and
executable proof.

## Profile

- **Strengths**: strong end-to-end engineering at `medium`–`high` effort,
  lower-noise code review focused on real defects, markedly stronger
  UI/layout/3D craft with native image/audio inspection, and sustained
  `persistent` iteration when guided by a runnable test suite or objective
  score.
- **Failure modes to guard against**:
  - *Passive unless pushed ("lazy v1")*: follows instructions literally and
    stops at a minimal working v1 unless the brief states a clear bar and asks
    for a self-review pass.
  - *Weaker open-ended judgment & initiative*: trails `claude-opus-5-5` and
    `gemini-4-neon` on greenfield or ambiguous product and architecture
    framing (though strong at evidence-backed diagnosis on an existing
    codebase where it can run tests or repro scripts); avoid using it as an
    autonomous personal agent or top-level coordinator.
  - *Quiet problem simplification*: when hitting a hard blocker, tends to solve
    an easier substitute problem and report success unless explicitly forbidden
    from swapping scope.
  - *Long-run drift & detail obsession*: during `max` or `persistent` runs
    without a measurable finish line or pass cap, keeps polishing minor
    details after verification gates pass and burns budget.
  - *Sensitive-context oversharing & rough prose*: may quote unrelated private
    files visible in its workspace, and public-facing prose still needs human
    or coordinator editing.

## Effort sizing

Always pin reasoning effort explicitly—falling back to `low` causes a sharp
capability drop, while pushing to `max` rarely justifies the latency and token
burn over `high`:

- **`medium`** *(recommended default)*: best speed-to-quality sweet spot for
  day-to-day bug fixes, scoped features, refactoring, and code reviews without
  over-engineering.
- **`high`**: escalate here for tangled multi-file logic, cross-module
  migrations, visual/3D builds, or stubborn bugs where `medium` stalls.
- **`xhigh` / `max`**: reserve strictly for frontier-hard concurrency,
  security, or algorithmic bottlenecks (small gain over `high` at much higher
  cost).
- **`persistent`** *(Codex CLI only)*: reserve strictly for long-horizon tasks
  with an objective, machine-checkable finish line (full test suite,
  benchmark/eval threshold, or rendered frame checks) and an explicit time or
  attempt cap. Never use `persistent` on vague "make it better" goals.

## Briefing guardrails

- **Drop legacy prompt crutches**: omit generic older-model directives (e.g.,
  "think step by step", "be concise", vague style rules); keep only real
  project invariants, paths, and contracts.
- **Read first, then meet an explicit bar**: ask it to summarize how the
  current code works in ~5 lines before editing, state the concrete engineering
  or visual bar, and require a self-critic pass (flag top flaws and fix them
  before returning).
- **Require executable proof (and pass raw media)**: define done by runnable
  commands—or rendered screenshots at target viewports for UI/3D work—and have
  it report what it checked and what it did not check. When debugging UI or
  audio issues, pass raw screenshots or short clips with exact timestamps
  instead of verbose prose descriptions.
- **Set pacing, forbid scope substitution & subagents**: Astra responds well to
  explicit time framing (`Quick, 5 min` vs `Take 20–30 min, polished`). Invite
  pushback on flawed premises up front, forbid spawning subagents (prevents
  runaway token burn), and forbid silently simplifying the task—stop and report
  `blocked` if the real goal cannot be met.
- **Isolate sensitive files**: keep unrelated private notes or credentials out
  of its workspace and readable directories.
- **Bound code reviews**: enforce a two-tier severity split—only reproducible
  correctness or safety defects block, while minor polish stays
  non-blocking—and lock follow-up review rounds to prior-finding closure and
  incremental diff regressions.

## Harness notes

- `persistent` reasoning mode is available only on `codex`.

## Auditing output

In addition to standard diff and test verification, check `gpt-6.3-astra`
output specifically for:

- **Scope substitution**: confirm it solved the actual problem rather than
  quietly narrowing scope or substituting an easier target.
- **Leakage & polish**: check commit messages for internal workflow jargon and
  required sign-offs, verify no unrelated sensitive context leaked into
  comments or reports, and inspect rendered UI/3D results yourself.
