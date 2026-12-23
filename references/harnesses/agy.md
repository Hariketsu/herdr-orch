# Antigravity CLI (`agy`)

Antigravity CLI harness for `herdr-core` workers. Used for Antigravity-hosted
models with native `read_file`/`write_file` tools and session-scoped JSON
permission rules.

## Launch & effort syntax

- Launch interactively—never use `-p`/`--print`, so the worker stays watchable
  and steerable inside `hc`.
- Pin model and effort together with `--model <model>-<effort>` (check
  `agy models` for exact slugs on the host).
- **Session resumption**: pass `-r <id>` / `--resume <id>` (alias for
  `--conversation <id>`) to resume a finished worker's conversation with its
  full prior context when follow-up iteration is needed instead of starting
  cold.
- **Startup handshake**: on startup, `agy` briefly reports `blocked, turn 0`
  (`auth`) while signing in, and a fresh directory (such as a new
  `git worktree`) triggers a one-time folder-trust dialog even with
  `--dangerously-skip-permissions` (`agy` CLI's `trustedWorkspaces` matches
  exact paths with no parent-folder or worktree inheritance). Inspect the
  screen, confirm trust with `enter` if prompted, and verify the `>` prompt is
  ready before `hc send`.
- **Transient `blocked` states**: if `hc` reports `blocked` later (startup
  notices or brief permission transitions), read the screen before sending
  keys or restarting—the worker may already be running normally.

## Isolation modes

- **Isolated `git worktree` coding/rebasing**: use
  `--dangerously-skip-permissions` to avoid `auto`-mode sandbox-breakout
  stalls (on `hc send`, worktree `.git` writes, or test runners), and always
  pair it with session-scoped `--settings` `deny` rules (which strictly
  override `--dangerously-skip-permissions` without modifying global
  `settings.json`) plus `--add-dir` for the main `.git` and briefs
  directories. Add `command(rm -rf)` to `deny` only when cleanup is not part
  of the task. Because `--dangerously-skip-permissions` disables the OS
  terminal sandbox, use it for coding only inside an isolated `git worktree`.
  ```bash
  agy --model <model>-<effort> \
    --dangerously-skip-permissions \
    --add-dir <main-repo/.git> --add-dir <briefs-dir> \
    --settings '{"permissions":{"deny":["command(git push)","command(gh)"]}}'
  ```
- **Read-only review/audit (best-effort)**: `--mode plan` does not enforce
  read-only isolation, and `agy` has no OS read-only filesystem flag (`cwd`
  remains writable via shell commands—use an OS-sandboxed harness when
  strict containment matters, and always verify `git status` afterward).
  Block file creation and editing with `write_file(*)` (covers both while
  allowing `read_file`; omit `edit_file(*)`—`agy` silently ignores it as an
  unknown action).
  ```bash
  agy --model <model>-<effort> \
    --dangerously-skip-permissions \
    --settings '{"permissions":{"deny":["write_file(*)","command(git commit)","command(git push)","command(gh)"]}}'
  ```
- **Optional `--sandbox` for read-only**: use `--sandbox` instead of
  `--dangerously-skip-permissions` when OS terminal sandboxing matters. Under
  `--sandbox`, omit `--add-dir` (it makes that directory writable and hijacks
  `run_command`'s default `cwd`), point external brief/patch reads to
  `read_file` (note outside-`cwd` reads may prompt unless allowed), and have
  the worker print structured findings for `hc wait`/`hc read` instead of
  calling `hc send`.

## Workspace & tool constraints

- **Keep staging dirs outside `brain/`**: place non-worktree staging
  workspaces outside `~/.gemini/antigravity-cli/brain/` (e.g., `/tmp/...`).
  `agy` enforces conversation-scoped artifact checks under `brain/` and
  rejects file writes from other sessions even with
  `--dangerously-skip-permissions`.
