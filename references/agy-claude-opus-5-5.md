# Antigravity (`claude-opus-5-5`)

Anthropic Opus 5.5 running through Antigravity CLI (`agy`). A selective,
high-leverage cross-vendor reviewer for independent code reviews, design
trade-offs, and architectural critique—reserve it for high-stakes checkpoints
rather than everyday bulk coding.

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

Select the tier via `--model claude-opus-5-5-<effort>`:

- **`low`**: quick sanity checks on small diffs or single-file contracts.
- **`medium`** *(recommended default)*: routine PR reviews and scoped design
  critiques.
- **`high`**: deep multi-file audits, security/permission boundaries, and
  complex architectural trade-offs.

## Briefing guardrails

- **Enforce two-tier severity**: separate reproducible correctness or safety
  defects from non-blocking advice, requiring exact `file:line` citations
  grounded in the real files rather than coordinator summaries.
- **Point external paths to `read_file`**: in `--sandbox` runs, instruct the
  worker to inspect briefs or patches outside `cwd` via `read_file` rather than
  shell commands.
- **Print findings directly**: under `--sandbox`, have the worker print its
  structured findings in the final response (collected via `hc wait` and
  `hc read`) rather than calling `hc send`.

## Running `agy` in `herdr-core`

- Launch interactively—never use `-p`/`--print`, so the worker stays watchable
  and steerable inside `hc`. On startup, `agy` briefly reports `blocked, turn 0`
  while signing in (~15–20s), and a fresh directory triggers a one-time
  folder-trust prompt even with `--dangerously-skip-permissions`. Always inspect
  the screen to clear startup dialogs and confirm the `>` prompt is ready before
  calling `hc send`.
- If `hc` reports `blocked` later (startup notices or brief permission
  transitions), read the screen before sending keys or restarting—the worker may
  already be running normally.
- Pin the model explicitly with `--model claude-opus-5-5-<effort>`, and keep
  any non-worktree staging directory outside `~/.gemini/antigravity-cli/brain/`
  (e.g., `/tmp/...`), since `agy` enforces conversation-scoped artifact checks
  under `brain/`.
- **Read-only review/audit (best-effort)**: `--mode plan` does not enforce
  read-only isolation, and `agy` has no OS read-only filesystem flag (`cwd`
  remains writable via shell commands—use Codex `-s read-only` when OS-enforced
  isolation matters, and always verify `git status` afterward). Block file
  writes and edits with `write_file(*)` (covers both while allowing `read_file`;
  omit `edit_file(*)`—`agy` silently ignores it as an unknown action). Use
  `--dangerously-skip-permissions` for zero-prompt shell inspection, or
  `--sandbox` when OS terminal sandboxing matters (under `--sandbox`, omit
  `--add-dir`—it makes that directory writable and hijacks `run_command`'s
  default `cwd`—avoid `hc send`, and note `read_file` outside `cwd` may prompt
  unless allowed):
  ```bash
  agy --model claude-opus-5-5-medium \
    --dangerously-skip-permissions \
    --settings '{"permissions":{"deny":["write_file(*)","command(git commit)","command(git push)","command(gh)"]}}'
  ```

## Auditing output

Before acting on a review from `claude-opus-5-5`:

- Verify `git status` is unchanged, since `agy` read-only rules are best-effort.
- Spot-check cited `file:line` claims against source before applying fixes, and
  run real tests and repository checks yourself afterward.
