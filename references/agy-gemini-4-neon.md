# Antigravity (`gemini-4-neon`)

Balanced, engineering-grade worker for parallel feature modules that require
clean abstractions, long-context cross-repo synthesis, and maintainable
multi-file changes. Stronger than execution-only models on module boundaries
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

## Effort sizing

Select the tier via `--model gemini-4-neon-<effort>`:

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
- **Bound code reviews**: enforce the same two-tier severity split (reproducible
  correctness/safety defects vs. non-blocking advice) so deep reviews stay
  actionable instead of inflating token spend.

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
- Pin the model explicitly with `--model gemini-4-neon-<effort>`.
- Place non-worktree staging workspaces outside
  `~/.gemini/antigravity-cli/brain/` (e.g., `/tmp/...`): `agy` enforces
  conversation-scoped artifact checks under `brain/` and rejects file writes
  from other sessions even with `--dangerously-skip-permissions`.
- **Isolated `git worktree` coding/rebasing**: use
  `--dangerously-skip-permissions` to avoid `auto`-mode sandbox-breakout
  prompt stalls (e.g., on `hc send`, worktree `.git` writes, or test runners),
  and always pair it with session-scoped `--settings` `deny` rules (which
  strictly override `--dangerously-skip-permissions` without modifying global
  `settings.json`) plus `--add-dir` for the main `.git` and briefs directories
  (add `command(rm -rf)` only when cleanup is not part of the task):
  ```bash
  agy --model gemini-4-neon-high \
    --dangerously-skip-permissions \
    --add-dir <main-repo/.git> --add-dir <briefs-dir> \
    --settings '{"permissions":{"deny":["command(git push)","command(gh)"]}}'
  ```
- **Read-only review/audit (best-effort)**: `--mode plan` does not enforce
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
  agy --model gemini-4-neon-high \
    --dangerously-skip-permissions \
    --settings '{"permissions":{"deny":["write_file(*)","command(git commit)","command(git push)","command(gh)"]}}'
  ```
- Note that `--dangerously-skip-permissions` disables the OS terminal sandbox,
  so use it for coding only inside an isolated `git worktree` and keep explicit
  `deny` guardrails in `--settings`.

## Auditing output

Before accepting a commit or patch from `gemini-4-neon`:

- Confirm `git rev-parse HEAD` and `git status` in the worktree.
- Read the diff specifically for leftover fake/mock branches, unrequested
  compatibility shims, or incomplete integration seams across module
  boundaries.
- Run the full repository verification gate (not only module-level checks) on
  the target environment.
