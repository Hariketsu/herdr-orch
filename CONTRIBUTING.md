# Contributing to `herdr-orch`

English | [简体中文](CONTRIBUTING.zh-CN.md)

Thanks for helping improve `herdr-orch`. The best improvements come from real
orchestration sessions—not speculation—distilled into durable, general rules.

There are three ways to contribute:

1. **Submit a session field report** (GitHub Issue) from real usage.
2. **Add or update a model or harness card** under `references/models/<model>.md` or `references/harnesses/<harness>.md`.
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
herdr-orch's SKILL.md and the relevant references/models/*.md and
references/harnesses/*.md card(s), and draft a scrubbed Field Report in
Markdown for a GitHub Issue.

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

## 2. Adding or co-building a model or harness card (`references/`)

New models and worker CLIs evolve quickly, and a single session rarely shows
the full picture. We encourage co-building new profiles before locking them in:

### Co-building a new model profile (recommended for new releases)

1. **Start or join a `[Model Co-build]` Issue**: before writing a full card for
   a newly released model or CLI, open (or reply to) a co-build issue stating:
   - Locally verified CLI facts (exact model slug, supported effort/thinking
     flags, sandbox behavior, and any differences from API marketing specs).
   - Initial positioning relative to existing profiles.
   - 3–5 concrete questions to validate across different repos and tasks.
2. **Contribute lightweight field snippets**: you do not need to draft a whole
   card to help. Reply in the co-build issue with four scrubbed facts:
   - CLI version, exact launch command, and effort tier.
   - Task shape (coding, review, extraction, UI/visual, long-horizon, etc.).
   - Observed strengths and friction (note whether reproducible via command or
     seen in 2+ sessions).
   - Which points in the draft were confirmed, refined, or disproved.
3. **Distill into a profile PR once cross-validated**.

### Card standards (PR checklist)

- **Orthogonal, self-contained cards (no cross-card coupling)**: separate
  model behavior (`references/models/<model>.md`: Profile, Effort sizing,
  Briefing guardrails, brief `Harness notes` for verified combinations, and
  Auditing output) from CLI mechanics (`references/harnesses/<harness>.md`:
  Launch & effort syntax, Isolation modes, and Sandbox/tool constraints). Each
  card must stand on its own along its axis—a coordinator reads exactly **one
  model card + one harness card** before launching, with zero cross-model or
  cross-harness links.
- **One routing line in `SKILL.md`**: link the card under `## Models` or
  `## Harnesses` and sync `README.md` and `README.zh-CN.md`.
- **Verify CLI facts locally**: back every flag, model slug, permission action,
  and sandbox boundary with local `--help` output, probes, or real sessions—not
  API spec sheets or vendor marketing.
- **Be honest about scope, avoid overfitting**: state which harnesses and task
  shapes were actually verified, keep prose lean (~50–100 lines, plain ~80-col
  English, no buzzwords or exhaustive command denylists), and stick to
  interactive `herdr-core` launches rather than one-off `-p` exceptions.
- **Exclude transient noise**: omit one-off CLI notices, transient network/503
  errors, and personal subscription or quota assumptions.
- **Selective adoption**: to keep `herdr-orch` lean and high-signal,
  maintainers may trim or rewrite PR prose before landing (preserving
  `Co-authored-by` credit and explaining what was kept or cut).

---

## 3. Proposing changes to `SKILL.md` (PRs)

- **Generalize, do not overfit**: every rule must remain valid outside the
  specific repo, language, or incident that surfaced it. Prefer task-shape
  judgment over rigid numeric triggers or platform-locked policies.
- **Respect skill boundaries**: `SKILL.md` covers orchestration judgment; leave
  `hc` CLI mechanics to `herdr-core`, worker CLI mechanics to
  `references/harnesses/`, and model specifics to `references/models/`.
- **Keep prose lean and sync docs**: write `SKILL.md` and `references/` in
  plain, concise English (~80-col) without buzzwords. When core rules change,
  update both `README.md` and `README.zh-CN.md`.
