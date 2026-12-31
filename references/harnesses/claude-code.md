# Claude Code CLI (`claude`)

Native interactive Claude Code harness for `herdr-core`, usable as coordinator
or worker. The launch syntax below was probed with Claude Code 2.1.358 and
`hc` 0.1.23 against a local deterministic API fixture, not a live model.
Confirm the installed `claude --help` and permissions before use.

## Launch & effort syntax

- Use interactive `claude`, not `-p`, `--print`, `--bg`, cloud, or a daemon
  session. Start workers through `herdr-core` in their dedicated worktree.
- `--model <model>` selects a locally available model or alias; `--effort
  <level>` selects effort. Discover supported values in `claude --help` and
  check the model actually shown at startup. Model availability and effort
  support depend on the account and version.
- Use `--permission-mode manual`; do not assume it guarantees an approval for
  every action. Existing allow rules, hooks, plugins, and user, project, local,
  or managed settings can affect what runs. Inspect effective configuration,
  tools, and permissions with the person before launch; if they cannot be
  established, stop. Do not weaken existing policies or use
  `--dangerously-skip-permissions` or `bypassPermissions` to unblock work.
  When a trust or permission prompt appears, let the person decide; do not
  treat `blocked` as completion or automatically press keys.
- For a direct interactive `hc run`, the initial task is an argument to
  `claude`, not an `hc` template task or an `hc send`. Pass a short, bounded
  brief reference without secrets: process arguments and terminal records may
  be visible. Check the actual session and response for delivery or failure;
  a later screen check cannot make delivery atomic. For Claude, use this route
  instead of the generic send-the-brief workflow. If the task or status is
  uncertain, stop rather than blindly resending; let the person take over.

  ```sh
  hc run --bg --name worker --cwd /path/to/worktree \
    claude --model sonnet --effort medium --permission-mode manual \
    --tools Bash,Read,Edit,Write --strict-mcp-config -- \
    "Read BRIEF.md and report the result; do not delegate."
  ```

  This is a direct CLI launch; template delivery has different semantics.
  Follow the current `herdr-core` manual for template and send behavior.

## Isolation modes

- **Coding**: a dedicated worktree is a collaboration boundary, not a
  sandbox. Explicitly restrict the worker to its assigned files and forbid
  pushes, external writes, further delegation, and human-facing drafts. For a
  simple coding worker, the tool selection in the launch example is a starting
  point, not an isolation guarantee. Shell access can still modify other
  paths, call network tools, or start processes; the brief and permissions
  are not OS containment. `--strict-mcp-config` restricts MCP configuration,
  not network access or other tools, hooks, plugins, and settings. Local commits
  and worktree metadata access may require approval. Do not grant extra
  directories or pre-approve commands just to make the worker run.
- **Inspection**: `--tools Read,Grep,Glob --strict-mcp-config` omits shell
  and edit built-in tools from the selected set; settings, hooks, plugins and
  MCP tools may still act. It is not an OS-enforced read-only
  filesystem, network, or confidentiality boundary. Check effective settings,
  hooks, plugins and tools; use appropriate OS isolation when strict
  containment is required, and check for unexpected changes afterward.
- Tool lists and MCP settings are version-dependent. Verify effective tools
  on the host. A coordinator can keep the tools it needs while disabling the
  native `Agent` tool with `--disallowedTools Agent`; direct further delegation
  through `hc` only when explicitly assigned. Do not hide a native subordinate
  tree behind a Herdr worker.

## Status, replies & constraints

- `hc` observes the interactive CLI's reported status. `blocked` or `error`
  needs inspection; `done` is a finished turn, not proof the task succeeded or
  that the process exited. Verify the actual response, diff, and tests.
- For a Claude coordinator, start `hc` children with `--no-notify`, have
  workers print their result, and collect it with `hc wait` and `hc read`.
  This avoids typing child reports or automatic notes into a person's draft or
  a focused native subagent. Do not direct workers to `hc send` the lead.
- On `hc` 0.1.23, a completed Claude turn can remain `done` while `--if idle`
  refuses it; there is no guarded `--if done`. A screen check is not atomic
  with delivery and draft holds expire. Do not force, clear input, use keys,
  or fall back to an unguarded send. Let the person deliver follow-ups until
  the core provides the needed turn, focus, and draft protections.
- Do not use Claude background sessions for coordination: a long-lived
  daemon can inherit another terminal's identity. Check the `hc` child parent
  before relying on ownership. Native teammate visibility and restart/resume
  are separate core concerns; don't assume hidden teammates or kept terminals
  will be represented or restored.
