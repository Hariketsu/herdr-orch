# AGENTS.md

Guidelines for maintaining `herdr-orch`.

- **Skill boundaries**: keep `SKILL.md` focused on orchestration judgment. Leave `hc` CLI mechanics to `herdr-core`, isolate model/agent specifics in flat, self-contained `references/<agent>-<model>.md` files (no cross-card links; linked by one line in `SKILL.md`), and never prescribe user-only controls or platform-locked policies.
- **Generalization over overfitting (泛化性 / 防过拟合)**: tracked files—including this one—carry only durable, cross-validated principles. Strip out single-incident workarounds, transient tool quirks, environment/provider assumptions, and laundry lists of past examples; treat outside reports critically and verify against real sessions before adopting.
- **Keep raw evidence local**: store session retrospectives, probes, and external evaluations (including rejected suggestions and why) in gitignored `ref/` if present, never in tracked files.
- **Stay lean and plain**: keep `SKILL.md`, `references/`, and `AGENTS.md` short, concrete, and free of buzzwords (~80-col English); every line must earn its place rather than repeating constraints across sections.
- **Sync READMEs with 信达雅 in Chinese**: update `README.md` and `README.zh-CN.md` whenever core rules or model profiles change. Translate `README.zh-CN.md` to the standard of **信达雅**—preserve established technical accuracy (**信**), eliminate stiff literal translationese (**达**), and keep phrasing natural (**雅**).
- **Refresh local install on release**: after publishing a release, update the local global install with `npx -y skills update -g -y herdr-orch`.
