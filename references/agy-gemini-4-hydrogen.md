# Antigravity (`gemini-4-hydrogen`)

Fast, low-cost execution worker with a flat 1M-token context window (half the
token cost of Neon and ~1.5x output speed). Best used as a short-lived worker
for large-repo/log triage and high-throughput, well-patterned execution once
interfaces and plans are already settled.

## Profile

- **Strengths**: high-speed execution at low cost, flat-priced 1M context for
  ingesting large repositories, multi-doc bundles, or long logs into indexed
  summaries, well-patterned batch work (boilerplate, unit-test expansion, i18n
  migration, lint/type cleanup), and quick localized fixes under explicit specs.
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
    tokens and latency without matching Neon/Codex accuracy, erasing its cost
    advantage.
  - *Edge-case API guessing*: may fabricate obscure CLI flags or niche library
    arguments when relevant docs or type definitions are not in context.

## Effort sizing

Select the tier via `--model gemini-4-hydrogen-<effort>`:

- **`low` / `medium`**: large-repo/log indexing and summarization, mechanical
  formatting, i18n extraction, and repetitive boilerplate.
- **`high`** *(workhorse default)*: scoped bug fixes, unit-test authoring from
  explicit specs, and deterministic multi-file refactors.
- **`xhigh`**: avoid—if a task needs heavier reasoning than Hydrogen `high`,
  dispatch `gemini-4-neon` or `gpt-6.2-sol` instead of pushing Hydrogen to
  `xhigh`.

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

## Running `agy` in `herdr-core`

- Launch interactively—never use `-p`/`--print`, so the worker stays watchable
  and steerable inside `hc`. On startup, `agy` briefly reports `blocked, turn 0`
  while signing in (~15–20s), and a brand-new directory (such as a fresh
  `git worktree`) still triggers a one-time folder-trust prompt even with
  `--dangerously-skip-permissions`. Always inspect the screen to confirm or
  dismiss startup dialogs and verify the `>` prompt is ready before calling
  `hc send`.
- If `hc` reports `blocked` later (startup notices or brief permission
  transitions), read the screen to check the actual state before sending keys
  or restarting—the worker may already be running normally.
- Pin the model explicitly with `--model gemini-4-hydrogen-<effort>`.
- Place non-worktree staging workspaces outside
  `~/.gemini/antigravity-cli/brain/` (e.g., `/tmp/...`): `agy` enforces
  conversation-scoped artifact checks under `brain/` and rejects file writes
  from other sessions even with `--dangerously-skip-permissions`.
- **Isolated `git worktree` coding/batch work**: use
  `--dangerously-skip-permissions` to avoid `auto`-mode sandbox-breakout
  prompt stalls (e.g., on `hc send`, worktree `.git` writes, or test runners),
  and always pair it with session-scoped `--settings` `deny` rules (which
  strictly override `--dangerously-skip-permissions` without modifying global
  `settings.json`) plus `--add-dir` for the main `.git` and briefs directories
  (add `command(rm -rf)` only when cleanup is not part of the task):
  ```bash
  agy --model gemini-4-hydrogen-high \
    --dangerously-skip-permissions \
    --add-dir <main-repo/.git> --add-dir <briefs-dir> \
    --settings '{"permissions":{"deny":["command(git push)","command(gh)"]}}'
  ```
- **Read-only triage/audit (best-effort)**: `--mode plan` does not enforce
  read-only isolation, and `agy` has no OS read-only filesystem flag (`cwd`
  remains writable via shell commands—use Codex `-s read-only` when OS-enforced
  isolation matters, and always verify `git status` afterward). Block file
  writes and edits with `write_file(*)` (covers both while allowing
  `read_file`; omit `edit_file(*)`—`agy` silently ignores it as an unknown
  action). Use `--dangerously-skip-permissions` for zero-prompt shell
  inspection, or `--sandbox` to keep OS terminal sandboxing (under `--sandbox`,
  omit `--add-dir`—it makes that directory writable and hijacks `run_command`'s
  default `cwd`—have the worker print findings for `hc wait`/`hc read` instead
  of calling `hc send`, and note that `read_file` outside `cwd` may prompt
  unless allowed):
  ```bash
  agy --model gemini-4-hydrogen-medium \
    --dangerously-skip-permissions \
    --settings '{"permissions":{"deny":["write_file(*)","command(git commit)","command(git push)","command(gh)"]}}'
  ```
- Note that `--dangerously-skip-permissions` disables the OS terminal sandbox,
  so use it for coding only inside an isolated `git worktree` and keep explicit
  `deny` guardrails in `--settings`.

## Auditing output

Before accepting a patch or report from `gemini-4-hydrogen`:

- Never trust a "completed" summary without running the real build, typecheck,
  and test suite yourself (or verifying actual runtime behavior).
- For triage reports, spot-check cited `path:line` references against the real
  files before building downstream plans on them.
- For code changes, check for skipped edge cases, hallucinated flags/options,
  and regressions against previously passing tests.
