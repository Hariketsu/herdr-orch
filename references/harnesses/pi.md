# Pi CLI (`pi`)

Lightweight, multi-provider coding CLI harness for `herdr-core` workers.
Provides fast, zero-dialog startup and frictionless `git worktree` coding and
local commits when project extensions/MCP are disabled, at the trade-off of
tool-level rather than OS-level isolation.

## Launch & effort syntax

- Launch interactively inside `herdr-core` (never `-p`/`--print`) so you can
  monitor tool loops and steer the worker.
- Discover the host's exact provider and model slug using the same
  resource-disabling flags you will launch with
  (`pi --no-mcp --no-extensions --no-skills --no-approve --list-models
  <keyword>`), then pin `--provider <provider> --model <model-slug> --thinking
  <level>` explicitly (`off`, `minimal`, `low`, `medium`, `high`, `xhigh`,
  `max`). Slugs depend on local provider configuration—never assume one fixed
  provider name.
- **Extension-registered providers**: if a provider appears only when an
  extension is loaded, pass that trusted extension explicitly via `-e <path>`
  (which still works alongside `--no-extensions`) instead of re-enabling all
  extensions.
- Always pass `--no-mcp --no-extensions --no-skills --no-approve` for worker
  launches: `--no-approve` ignores project-local configs/extensions so startup
  reaches `idle, turn 0` in seconds without trust prompts, and `--no-mcp`
  prevents configured MCP servers from staying enabled. Add
  `--no-context-files` when you want to skip project `AGENTS.md`/`CLAUDE.md`.
  Inspect the screen once before `hc send` and confirm the footer shows the
  expected model and thinking level (`pi` clamps unsupported levels).

## Isolation modes

`pi` provides **tool-level restriction, not OS containment**:

- **Isolated `git worktree` coding** *(default `read,bash,edit,write`)*: use
  only inside a dedicated `git worktree`, since `bash` runs unsandboxed.
  Supports direct `git commit` and `hc send` callbacks with no escalation
  stalls.
  ```bash
  pi --provider <provider> --model <model-slug> --thinking medium \
    --no-mcp --no-extensions --no-skills --no-approve
  ```
- **Tool-strict read-only extraction/review** *(no `bash`, no writes)*:
  `--tools read,grep,find,ls` removes `bash`, `edit`, and `write` (and stops
  runaway `bash` loops). Note `read` can still access paths outside `cwd`, and
  `--tools` keeps MCP tools unless paired with `--no-mcp`.
  ```bash
  pi --provider <provider> --model <model-slug> --thinking high \
    --tools read,grep,find,ls --no-mcp --no-extensions --no-skills --no-approve
  ```
- **Best-effort audit with `bash`** *(when `git diff` or test probes are
  needed)*: `--exclude-tools edit,write` keeps `read` and `bash` while
  disabling file-edit tools. Because `bash` can still mutate files, this is
  not true read-only isolation—always verify `git status` afterward, or use
  an OS-sandboxed harness when strict containment matters.

## Tool & filesystem constraints

- **Built-in tool names**: instruct workers to use `read`, `grep`, `find`,
  and `ls` (not `read_file`). When `bash` is disabled via `--tools`,
  the worker cannot run `git status` or `git diff`—attach a compact status and
  diff excerpt in the brief (or a local diff file) to inspect with `read`/`grep`.
- **Large reports**: for long audit outputs when `bash` or `write` is
  available, writing the report to a `/tmp/...` file avoids terminal scroll
  truncation in `hc read`; in tool-strict read-only mode, cap report length
  and print directly for `hc read`.
- **Writable `--agent-dir` required**: even `pi --help` creates
  `trust.json.lock` under the config directory (`~/.pi/agent` by default) and
  exits with `EACCES`/`EROFS` if read-only. Inside an OS read-only sandbox,
  point `--agent-dir` (or `PI_CODING_AGENT_DIR`) to a writable directory.
