# Codex CLI (`codex`)

OpenAI Codex CLI harness for `herdr-core` workers. Best chosen when you need
OS-enforced read-only containment (`-s read-only`) or Codex-only reasoning
tiers such as `persistent`.

## Launch & effort syntax

- Always pass `--no-daemon` so commands execute inside `herdr-core`.
- Pin both `-m <model>` and `-c model_reasoning_effort="<level>"` explicitly.
  Codex exposes `low` (default), `medium`, `high`, `xhigh`, `max`, `ultra`,
  and `persistent` (availability depends on the selected model). Omitting the
  effort flag falls back to `low`.
- Launch interactively without an initial prompt and **always read the screen
  before sending the brief**—never send blindly after waiting. Dismiss any
  `Update available`, hooks review, or startup dialog with `esc` first
  (sending text or `enter` directly can trigger `Update now` and derail the
  worker).

## Isolation modes

For interactive `codex`, use `-s read-only -a never` for hands-off reviews and
audits, and `-s workspace-write -a on-request` for isolated `git worktree`
coding or rebasing:

```bash
# Read-only review or audit (OS-enforced containment)
codex --no-daemon -m <model> -c model_reasoning_effort="medium" \
  -s read-only -a never

# Isolated git worktree coding or rebasing
codex --no-daemon -m <model> -c model_reasoning_effort="medium" \
  -s workspace-write -a on-request \
  --add-dir <main-repo/.git>
```

## Sandbox & tool constraints

- **No `read_file` tool**: under `-s read-only`, point the worker to external
  brief or evidence paths via read-only shell commands (`cat`, `sed`, `rg`).
  `-s read-only` can already read external paths directly.
- **No `hc send` under `-s read-only`**: the OS sandbox (macOS Seatbelt /
  Linux Landlock) blocks Herdr's lock file. Do not instruct a read-only Codex
  worker to call `hc send`; have it print structured findings in its final
  response and collect them with `hc wait` and `hc read`.
- **`--add-dir` is write-mode only (and grants write access)**: never pass
  `--add-dir` with `-s read-only`—Codex exits immediately (`effective
  permissions do not allow additional writable roots`). In
  `-s workspace-write`, pass `--add-dir` only for external directories the
  worker must write to (such as `<main-repo/.git>` or build caches)—external
  briefs can already be read without making `<briefs-dir>` writable, and omit
  draft directories the worker should not touch.
- **Linked worktree `gitdir:` escalation**: even with
  `--add-dir <main-repo/.git>`, Codex keeps the linked worktree's `gitdir:`
  target (`<main-repo>/.git/worktrees/<wt>`) read-only, so `git add` and
  `git commit` under `-a on-request` still trigger escalation prompts.
- **Silent compaction pauses**: a worker may sit quiet for several minutes
  during context compaction or long background tool calls—inspect the screen
  before assuming it is stuck.
