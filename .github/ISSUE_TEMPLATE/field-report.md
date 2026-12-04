---
name: Field Report / Session Retrospective
about: Share scrubbed findings from real herdr-orch orchestration sessions
title: "[Field Report] "
labels: field-report
---

> Need help generating a scrubbed report from local session logs? Copy the
> agent prompt from [CONTRIBUTING.md](https://github.com/Hariketsu/herdr-orch/blob/main/CONTRIBUTING.md)
> ([中文指南](https://github.com/Hariketsu/herdr-orch/blob/main/CONTRIBUTING.zh-CN.md)).

## Setup

- **Coordinator**: (e.g., Antigravity `gemini-4-neon-medium`, Claude Code, etc.)
- **Worker(s)**: (e.g., Codex `gpt-6.2-sol high`, Antigravity `gemini-4-hydrogen-high`)
- **Task shape**: (e.g., multi-file feature + reverse TDD, cross-repo audit, frontend refactor)
- **Rough scope / duration**: (optional, verifiable counts only)

## What worked well

-

## Friction & root-cause classification

List observed incidents only. Classify each into one primary bucket:
`herdr-orch rule` | `herdr-core CLI` | `model/worker CLI` | `workflow/local env`.

| Observed incident | Primary bucket | Related `SKILL.md` / `references/` section (if any) |
| --- | --- | --- |
| | | |

## Suggested improvements (optional)

Separate proposals from facts above, and note why each suggestion generalizes
beyond this specific repo, stack, or subscription setup.

-

## Privacy check

- [ ] Removed private repo/project/company names, real local paths, secrets,
      emails/usernames, and proprietary code snippets.
