# Pi (`deepseek-v4.1-flash`)

Fast, high-context worker running `deepseek-v4.1-flash` through the `pi` CLI.
Well suited for parallel codebase or artifact extraction, checklist
verification, and focused diff reviews.

## Profile

- **Strengths**: parallel source/artifact extraction across large trees,
  structured checklist verification, and focused single-diff reviews with
  `file:line` or offset citations.
- **Failure modes to guard against**:
  - *Chatty `bash` loops & over-exploration*: when `bash` is enabled, tends to
    run dozens or hundreds of tiny sequential shell probes instead of batching
    reads or stopping once evidence is sufficient.
  - *Factual slips & false negatives on deep synthesis*: across wide parallel
    extractions, can prematurely claim a symbol or table is absent or slip on
    low-level details—never treat its findings as final truth without
    independent cross-checking.
  - *Unverified for bulk multi-file coding*: validated for extraction,
    verification, and focused reviews; validate separately with runnable gates
    in an isolated `git worktree` before relying on it for multi-file coding.

## Effort sizing

`pi` sets reasoning depth with `--thinking <level>` (`off`, `minimal`, `low`,
`medium`, `high`, `xhigh`, `max`):

- **`low` / `medium`**: quick bounded lookups and small checklist passes.
- **`high`** *(verified baseline)*: parallel extraction, structured
  verification, and focused diff reviews.
- Avoid escalating effort as a substitute for narrowing scope or bounding
  target paths.

## Briefing guardrails

- **Bound paths, items, and output size**: name the exact directories or
  checklist items, list noisy paths to ignore, and cap report length—otherwise
  it can wander through unbounded scans. Instruct it to batch independent reads
  or edits rather than running one micro-step per turn.
- **Attach bounded git context when `bash` is disabled**: restricting `pi` to
  read-only tools removes `bash`, so the worker cannot run `git status` or
  `git diff`. Include a compact `git status` and `git diff` excerpt in the
  brief (or a local diff file) for it to inspect with `read` and `grep`.
- **Use `pi` tool names**: instruct the worker to use `read`, `grep`, `find`,
  and `ls` rather than `agy`'s `read_file` or ad-hoc shell scans when only file
  inspection is needed.

## Running `pi` in `herdr-core`

- Launch interactively inside `herdr-core` so you can monitor tool loops and
  steer the worker to wrap up once it has gathered enough evidence.
- Pin provider, model, and thinking explicitly (`--provider <provider> --model
  <deepseek-v4.1-flash-slug> --thinking high`).
- **Tool-level write restriction (not OS containment)**: `--tools
  read,grep,find,ls` removes `bash`, `edit`, and `write` (and prevents runaway
  `bash` loops), but `read` can still access paths outside `cwd` and `pi` keeps
  configured MCP tools enabled unless `--no-mcp` is passed. Always pair it with
  `--no-mcp --no-extensions --no-skills --no-approve` (`--no-approve` ignores
  project-local configs/extensions so startup does not block on a trust prompt;
  add `--no-context-files` to skip project `AGENTS.md`/`CLAUDE.md`):
  ```bash
  pi --provider <provider> --model <deepseek-v4.1-flash-slug> --thinking high \
    --tools read,grep,find,ls --no-mcp --no-extensions --no-skills --no-approve
  ```
- **Writable `--agent-dir` required**: even `pi --help` creates
  `trust.json.lock` under the agent config directory (`~/.pi/agent` by default)
  and exits with `EACCES`/`EROFS` if read-only. Inside an OS read-only sandbox,
  point `--agent-dir` (or `PI_CODING_AGENT_DIR`) to a writable directory.

## Auditing output

Before acting on findings from `pi` (`deepseek-v4.1-flash`):

- Cross-check major conclusions—especially negative ("not found") claims and
  low-level constants or offsets—with an independent reviewer (e.g., Codex) or
  direct source spot-checks.
- Verify cited `file:line` locations match the current tree and diff.
- Confirm any runtime, build, or test claims yourself when the worker ran
  without `bash`.
