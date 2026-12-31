# Hermes Agent CLI (`hermes`)

Interactive Hermes coordinator or worker for `herdr-core`. Observed on Hermes
Agent v1.1.2 with `hc` 0.1.23, driven by a scripted local endpoint, not a live
model. The probe ran once, by the author of this card, and kept no transcript
log: treat its results as author-reported, not independently reproduced. They
cover classic CLI `idle`/`done` status, an `hc` child whose `parent` was the
lead terminal, and two prompts answered in that same child. Not verified:
autonomous delegation roundtrips, blocked questions, restart or resume.

## Launch & routing

Choose a dedicated local profile and configure its provider, credentials and
permissions deliberately. Select the model according to the task's model card;
use provider and model names available on the host. A profile is a separate
configuration context, not a security boundary: check its effective credentials,
plugins, MCP servers, skills and permissions before launching. Creating a
profile without credentials does not by itself guarantee other credentials are
unavailable.

Launch interactively in `hc`, not in one-shot mode. For example, with a
prepared coding worktree and a profile configured for the task:

```sh
hc run --bg --name worker --cwd "$WORKTREE" \
  hermes -p "$PROFILE" chat --cli --provider "$PROVIDER" \
  --model "$MODEL" --reasoning medium -t terminal,file
```

Check `hermes chat --help` on the installed version. Inspect the screen and
confirm the launch profile, model, tools and input prompt before sending the
brief; do not send blindly or put secrets in command arguments. Keep the
worker alive for follow-ups. For a coordinator, make the `herdr-orch` skill
available in its profile and give it the tools needed to invoke `hc` and read
`hc --skill`. Verify the effective tools before dispatching.

## Tools and isolation

- Exclude Hermes's `delegation` toolset (`delegate_task`) from both coordinator
  and worker sessions when all workers must appear in `hc`. The explicit
  `terminal,file` worker selection above omits it; coordinator profiles can
  also use `agent.disabled_toolsets: [delegation]`. Check the effective tool
  list, including plugins and MCP. Do not invoke other native subagent or
  background-delegation features; tool filtering alone cannot prevent a shell
  from launching another process.
- `terminal` permits arbitrary commands, including network and filesystem
  access. Tool selection, prompts, profiles and a Git worktree are not OS
  containment. Require explicit human authorization for remote actions and
  use an appropriate sandbox when enforcement matters. Do not use `--yolo` to
  bypass approvals. Use a dedicated worktree and branch for edits; stop the
  worker before removing it.
- For a read-only task, select tools appropriate to the task and inspect their
  actual capabilities. Omitting shell and write tools is tool-level filtering,
  not an OS-enforced read-only or confidentiality boundary.

## Status and session limits

- Read `hc get` and the screen before acting. `blocked` needs a human decision;
  never answer an approval on their behalf. `done` is a completed turn, not
  proof of a correct result. Audit the reply, diff and tests independently.
- Follow up in the same live terminal only while the current turn, the input
  focus and the absence of a human draft are all proven. A screen check is not
  atomic with `hc send`, and a draft hold can expire while the person is still
  typing. When any of these cannot be established, fail closed: have the person
  deliver the prompt in the terminal. Do not send unguarded, force, clear
  input, press keys, or wait for a hold to lapse to make a send possible.
- Hermes's shared gateway can filter the client environment seen by tools, so
  do not assume a tool has the pane's `HC_TERMINAL_ID` or socket. The probe read
  child parentage from `hc get` and kept no log of it; verify identity and
  parentage in the live session before relying on callbacks or child ownership.
  If that cannot be established, collect output with `hc read` instead.
- Compaction inside a long worker session was not tested. After compaction,
  re-read the original brief and confirm the task, scope and authorization
  still hold before acting; if they cannot be recovered from the session,
  report `blocked` instead of continuing from a summary.
- `hermes chat --resume <session-id>` exists, but same-session restoration and
  `hc` recovery were not verified. Preserve the session ID and worktree while
  follow-up is possible; verify resume on the installed version before relying
  on it.
