# Codex (`gpt-6.3-astra`)

High-horsepower execution worker for hard engineering, visual/UI/3D builds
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
    `gemini-4-neon` on ambiguous product or architecture alignment; avoid using
    it as an autonomous personal agent or top-level coordinator.
  - *Quiet problem simplification*: when hitting a hard blocker, tends to solve
    an easier substitute problem and report success unless explicitly forbidden
    from swapping scope.
  - *Long-run drift & detail obsession*: during `persistent` runs without a
    measurable finish line, loses sight of the main goal and burns budget
    polishing minor details.
  - *Sensitive-context oversharing & rough prose*: may quote unrelated private
    files visible in its workspace, and public-facing prose still needs human
    or coordinator editing.

## Effort sizing

Codex CLI exposes `low` (default), `medium`, `high`, `xhigh`, `max`, `ultra`,
and `persistent`. **Always pass `-c model_reasoning_effort=...` explicitly**:
falling back to `low` causes a sharp capability drop, while pushing to `max`
rarely justifies the latency and token burn over `high`:

- **`medium`** *(recommended default)*: best speed-to-quality sweet spot for
  day-to-day bug fixes, scoped features, refactoring, and code reviews without
  over-engineering.
- **`high`**: escalate here for tangled multi-file logic, cross-module
  migrations, visual/3D builds, or stubborn bugs where `medium` stalls.
- **`xhigh` / `max`**: reserve strictly for frontier-hard concurrency,
  security, or algorithmic bottlenecks (small gain over `high` at much higher
  cost).
- **`persistent`**: reserve strictly for long-horizon tasks with an objective,
  machine-checkable finish line (full test suite, benchmark/eval threshold, or
  rendered frame checks) and an explicit time or attempt cap. Never use
  `persistent` on vague "make it better" goals.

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

## Running Codex in a sandbox

- Pass `--no-daemon` so commands execute inside `herdr-core`, and pin both
  `-m gpt-6.3-astra` and `-c model_reasoning_effort=...` explicitly.
- For interactive `codex`, use `-s read-only -a never` for hands-off reviews
  and audits (note: `codex exec` does not accept `-a`); use `-s workspace-write
  -a on-request` for coding and rebasing:
  ```bash
  # Isolated git worktree coding (default sweet-spot tier; bump to high as needed)
  codex --no-daemon -m gpt-6.3-astra -c model_reasoning_effort="medium" \
    -s workspace-write -a on-request \
    --add-dir <main-repo/.git> --add-dir <briefs-dir>

  # Long-horizon run with an objective finish line
  codex --no-daemon -m gpt-6.3-astra -c model_reasoning_effort="persistent" \
    -s workspace-write -a on-request \
    --add-dir <main-repo/.git> --add-dir <briefs-dir>

  # Read-only review or audit
  codex --no-daemon -m gpt-6.3-astra -c model_reasoning_effort="medium" \
    -s read-only -a never
  ```
- Under `-s read-only`: Codex has no `read_file` tool (point it to external
  briefs with `cat`, `sed`, or `rg`), and the OS sandbox blocks Herdr's lock
  file—do not instruct it to call `hc send`; have it print structured findings
  in its final response and collect them with `hc wait` and `hc read`.
- Use `--add-dir` **only** with `-s workspace-write` (never with `-s
  read-only`, which exits immediately). Even with `--add-dir <main-repo/.git>`,
  the linked worktree's `gitdir:` target stays read-only, so `git add` and
  `git commit` under `-a on-request` still trigger escalation prompts.
- Launch without an initial prompt and **always read the screen before sending
  the brief**—dismiss any `Update available` or startup dialog with `esc` first.

## Auditing output

Before accepting a commit or patch from `gpt-6.3-astra`:

- Confirm `git rev-parse HEAD` and `git status` rather than trusting reported
  hashes, and read the real core diff (not just `--stat`).
- Verify the worker solved the **actual** problem rather than quietly narrowing
  scope or substituting an easier target.
- Check commit messages for internal workflow jargon and required sign-offs,
  verify no unrelated sensitive context leaked into comments or reports, and
  run full repository checks (plus visual inspection for UI/3D work) yourself.
