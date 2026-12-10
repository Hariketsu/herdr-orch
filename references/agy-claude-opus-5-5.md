# Antigravity (`claude-opus-5-5`)

Anthropic Opus 5.5 worker running through Antigravity CLI (`agy`). Suited for
independent code and audit-trail reviews, blinded rubric grading, and
architectural boundary critique.

## Profile

- **Strengths**: independent code and audit-trail review (catching missing
  guards, contract gaps, and edge cases with exact `file:line` pointers),
  blinded rubric grading across anonymized candidates, and architectural
  boundary critique.
- **Verified scope limits**:
  - *Read-only review and critique first*: empirically verified for read-only
    reviews, blinded evaluation, and bounded critique; validate separately in
    an isolated `git worktree` with runnable gates before delegating large
    multi-file implementations.

## Effort sizing

Select the effort tier via the model slug `--model claude-opus-5-5-<effort>`
(`low`, `medium`, `high`; `agy` exposes these as explicit model suffixes rather
than requiring a separate `--effort` flag):

- **`low`**: quick sanity checks on small diffs or single-file contracts.
- **`medium`** *(recommended default for reviews and grading)*: routine PR
  reviews, blinded rubric evaluation, and scoped architectural critique.
- **`high`**: deep multi-file audit trails, security/permission boundary
  reviews, and complex architectural trade-offs.

## Briefing guardrails

- **Separate blocking defects from advice**: ask for a two-tier split
  (reproducible correctness/safety defects vs. non-blocking notes) with exact
  `file:line` citations grounded in actual files rather than coordinator
  summaries.
- **Use `read_file` for external paths**: in `--sandbox` read-only runs, tell
  the worker to inspect briefs, patches, or transcripts outside `cwd` with
  `read_file` instead of shell commands.
- **Print findings directly**: have read-only reviewers print their final
  structured findings in the response (collected via `hc wait` and `hc read`)
  rather than calling `hc send` from inside `--sandbox`.

## Running `agy` in `herdr-core`

Inherits the standard `agy` startup and workspace rules from
[agy-gemini-4-neon.md](agy-gemini-4-neon.md) (launch interactively without
`-p`/`--print`, wait past `blocked, turn 0` and folder-trust prompts until the
`>` prompt is visible, keep staging directories outside
`~/.gemini/antigravity-cli/brain/`, and never pass `--add-dir` in read-only
`--sandbox` runs). Opus-specific and hardened read-only launch notes:

- **Read-only `--settings` is best-effort**: `agy` has no OS-enforced read-only
  filesystem flag (`cwd` remains writable under `--sandbox`, so shell
  redirection or interpreters like `python -c` could still write). Omit
  `"edit_file(*)"`—`agy` silently ignores it as an unknown grant action—and
  use `write_file(*)` (which still permits `read_file`) plus common shell
  mutation denials to reduce accidental edits:
  ```bash
  agy --model claude-opus-5-5-medium \
    --sandbox \
    --settings '{"permissions":{"deny":["write_file(*)","command(git commit)","command(git push)","command(gh)","command(rm)","command(mv)","command(cp)","command(tee)","command(sed -i)","command(sed --in-place)"]}}'
  ```

## Auditing output

Before acting on a review or evaluation from `claude-opus-5-5`:

- Verify `git status` in the target repository is unchanged, since `agy`
  read-only rules are best-effort.
- Spot-check cited `file:line` claims against source before applying fixes,
  and run real tests and repository checks yourself afterward.
