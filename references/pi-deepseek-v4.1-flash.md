# Pi (`deepseek-v4.1-flash`)

Worker profile for running `deepseek-v4.1-flash` through the `pi` CLI. Best
suited for bounded file/symbol lookups, quantitative log or checklist
extraction, and focused single-diff reviews.

## Profile

- **Strengths**: bounded symbol/path lookup, structured log and checklist
  extraction, and focused diff reviews with accurate `file:line` citations.
- **Failure modes & scope limits to guard against**:
  - *Timeouts on wide open-ended audits*: performs well on focused diffs and
    bounded lookups, but broad multi-file audits over large evidence packs can
    hit wall-clock timeouts where flagship reviewers finish cleanly. Keep
    prompts tightly scoped to a specific file list or bounded diff.
  - *Verified scope*: empirically validated for read-only lookups, triage, and
    focused diff reviews; validate separately with executable checks in an
    isolated `git worktree` before relying on it for multi-file coding.

## Effort sizing

`pi` controls reasoning depth with `--thinking <level>` (`off`, `minimal`,
`low`, `medium`, `high`, `xhigh`, `max`):

- **`high`** *(observed baseline)*: verified for bounded symbol lookups and
  focused diff reviews.
- Other `--thinking` levels (`low`, `medium`, `xhigh`, `max`) have not yet been
  benchmarked for this model; avoid escalating effort as a substitute for
  narrowing scope.

## Briefing guardrails

- **Attach bounded git context when `bash` is disabled**: restricting `pi` to
  read-only tools removes `bash`, leaving the worker unable to run `git status`
  or `git diff`. Include a compact `git status` and `git diff` excerpt in the
  brief (or a local diff file) so it can inspect the exact changed hunks with
  `read` and `grep`.
- **Use `pi` tool names**: tell the worker to inspect files with `read`,
  `grep`, `find`, and `ls`—not `agy`'s `read_file` or shell commands.
- **Bound scope**: cap the target file list and request concise findings with
  exact `file:line` pointers; ask the worker to mark unexecuted runtime
  behavior as static inference.

## Running `pi` in `herdr-core`

- Pin the provider and model explicitly (`--provider <provider> --model
  <deepseek-v4.1-flash-slug>`) and set `--thinking high`.
- **Tool-level write restriction (not OS containment)**: `--tools
  read,grep,find,ls` removes `bash`, `edit`, and `write`, but `read` can still
  access files outside `cwd`, and `pi` keeps configured MCP tools enabled
  unless `--no-mcp` is also passed. Always pair `--tools read,grep,find,ls`
  with `--no-mcp --no-extensions --no-skills --no-approve` (where
  `--no-approve` ignores project-local config/extension files so startup does
  not block on a project trust prompt; add `--no-context-files` to skip project
  `AGENTS.md`/`CLAUDE.md`).
- **Writable `--agent-dir` required**: even `pi --help` creates
  `trust.json.lock` under the agent config directory (`~/.pi/agent` by default)
  and exits with `EACCES`/`EROFS` if that directory is read-only. If running
  inside an OS read-only sandbox, point `--agent-dir` (or
  `PI_CODING_AGENT_DIR`) to a writable directory.
- **Interactive `herdr-core` session** *(preferred for watchable multi-turn
  reviews)*:
  ```bash
  pi --provider <provider> --model <deepseek-v4.1-flash-slug> --thinking high \
    --tools read,grep,find,ls --no-mcp --no-extensions --no-skills --no-approve
  ```
- **Optional one-shot mode**: for single-turn bounded lookups where you do not
  need follow-up turns, `-p --mode text --no-session -- "<prompt>"` exits on
  completion (note that `-p` / `--no-session` runs are ephemeral and cannot be
  resumed with `pi --continue`).

## Auditing output

Before acting on findings from `pi` (`deepseek-v4.1-flash`):

- Verify cited `file:line` locations exist in the current tree and match the
  actual diff.
- Confirm any runtime, build, or test claim yourself—a shell-less read-only
  worker only performs static source inspection.
- If a review times out or returns partial coverage, narrow the file list or
  escalate to a flagship reviewer rather than retrying the same broad brief.
