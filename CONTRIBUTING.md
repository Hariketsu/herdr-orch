# Contributing to `herdr-orch`

English | [简体中文](CONTRIBUTING.zh-CN.md)

Thanks for helping improve `herdr-orch`. The best improvements come from real
orchestration sessions—not speculation—distilled into durable, general rules.

There are three ways to contribute:

1. **Submit a session field report** (GitHub Issue) from real usage.
2. **Add or update a model profile** under `references/<agent>-<model>.md`.
3. **Improve core orchestration rules** in `SKILL.md` via Pull Request.

---

## 1. Submitting a session field report (Issue)

Raw agent transcripts are usually too large and contain private code or paths.
Instead, have your agent summarize the session into a scrubbed, structured
report using the [Field Report issue template](.github/ISSUE_TEMPLATE/field-report.md).

### What makes a report actionable

- **Cite the rule**: point to the specific `SKILL.md` or `references/` section
  that guided (or failed to guide) the behavior.
- **Separate facts from proposals**: state what actually happened in the
  session first, then list suggested changes separately.
- **Classify every root cause** into one of four buckets so issues land in the
  right place:
  - `herdr-orch` rule (missing, vague, or misleading guidance)
  - `herdr-core` (`hc`) CLI or terminal mechanics
  - Model or worker CLI behavior (reproducible quirks, sandbox limits, prompts)
  - User workflow or local environment (session habits, local env/keys,
    toolchain setup)
- **Scrub private details before posting**: remove private repo/project/company
  names, real local paths, proprietary code, secrets/key names, emails, and
  usernames.

### Prompt to give your agent

Copy and paste the block below to your agent, filling in the session ID(s) or
log path(s) you want it to inspect:

````text
Please inspect my local session log(s) for <session-id or log-path>, along with
herdr-orch's SKILL.md and the relevant references/*.md file(s), and draft a
scrubbed Field Report in Markdown for a GitHub Issue.

Requirements:
1. Base every finding on observed evidence in the session log—do not guess or
   embellish. Include lightweight counts (e.g., turns, worker dispatches,
   rework loops) only if verifiable from the log.
2. Separate "Observed facts" from "Suggested changes".
3. For each friction point or failure, classify its primary root cause into one
   of four buckets:
   - herdr-orch rule (cite the exact SKILL.md or references/ section)
   - herdr-core (hc) CLI / terminal mechanics
   - Model or worker CLI behavior
   - User workflow or local environment setup
4. Self-check every suggested change for generalization: keep only proposals
   that still hold across different repos, tech stacks, and subscriptions. Drop
   single-incident workarounds, transient CLI banners, user-only controls,
   and personal quota/pricing assumptions.
5. Scrub all sensitive data: replace private repo/project/company names with
   generic labels (e.g., "web app", "firmware repo"), strip real local paths,
   emails, usernames, tokens/keys, and proprietary code snippets.
6. Structure the output to match:
   - Setup (coordinator, workers, task shape, rough duration/scope)
   - What worked well
   - Friction & root-cause classification
   - Suggested improvements (optional, separated from facts)
   - Privacy check summary (confirming what was redacted)
````

Review the generated Markdown yourself to verify nothing sensitive remains
before opening the issue.

---

## 2. Adding or updating a model profile (`references/`)

- Add a flat file at `references/<agent>-<model>.md` covering: Profile
  (strengths and observed failure modes), Effort sizing, Briefing guardrails,
  Sandbox / CLI specifics, and Auditing output.
- Link it with a single routing line under `## Model profiles` in `SKILL.md`.
- Back every claim—especially CLI flags, sandbox behavior, and failure modes—
  with real sessions or local probes rather than vendor marketing or guesswork.
- Exclude transient CLI notices, one-off version glitches, and personal
  subscription/quota assumptions.

---

## 3. Proposing changes to `SKILL.md` (PRs)

- **Generalize, do not overfit**: every rule must remain valid outside the
  specific repo, language, or incident that surfaced it. Prefer task-shape
  judgment over rigid numeric triggers or platform-locked policies.
- **Respect skill boundaries**: `SKILL.md` covers orchestration judgment; leave
  `hc` CLI mechanics to `herdr-core` and model specifics to `references/`.
- **Keep prose lean and sync docs**: write `SKILL.md` and `references/` in
  plain, concise English (~80-col) without buzzwords. When core rules change,
  update both `README.md` and `README.zh-CN.md`.
