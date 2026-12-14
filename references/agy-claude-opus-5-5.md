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

Inherits the standard `agy` startup, staging-directory, and best-effort
read-only rules from [agy-gemini-4-neon.md](agy-gemini-4-neon.md) (launch
interactively, wait past `blocked, turn 0` and folder-trust prompts until `>`
is visible, keep staging workspaces outside `~/.gemini/antigravity-cli/brain/`,
omit `"edit_file(*)"`, and never pass `--add-dir` in `--sandbox` runs):

```bash
agy --model claude-opus-5-5-medium \
  --dangerously-skip-permissions \
  --settings '{"permissions":{"deny":["write_file(*)","command(git commit)","command(git push)","command(gh)"]}}'
```

Use `--sandbox` instead of `--dangerously-skip-permissions` when OS terminal
sandboxing matters (keeping briefs inside `cwd` or granting `read_file` as
needed).

## Auditing output

Before acting on a review from `claude-opus-5-5`:

- Verify `git status` is unchanged, since `agy` read-only rules are best-effort.
- Spot-check cited `file:line` claims against source before applying fixes, and
  run real tests and repository checks yourself afterward.
