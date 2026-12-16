# Duty Rota Jubensha — Reusable LLM Skill Project

Group assignment repository for designing, testing, and packaging a **reusable, pure-text LLM Skill** that generates complete 4–6 player Jubensha-style tabletop role-playing games for **Theme Set 15 (`Duty Rota / Unknown Number / One Person Too Many`)**.

## Branch Ownership & Workflow

Each team member works on a dedicated branch forked from `main` and opens a Pull Request for final review and merge by the project coordinator:

| Role | Member | Branch | Owned Paths |
|---|---|---|---|
| A — Skill Architecture | 梁竞天 (Liang Jingtian) | `skill-development` | `submission/skill/duty-rota-jubensha/`, `report/sections/Q1-Q4-Q7.md` |
| B — Game Design & Final Package | 崔鉴宇 (Cui Jianyu) | `game-design` | `design/`, `submission/final-game/`, `report/sections/Q2-Q3-Q5.md` |
| C — Evaluation & Report Assembly | 邬健烽 (Wu Jianfeng) | `evaluation` | `evaluation/`, `report/sections/Q6.md`, `submission/report.md`, `submission/DELIVERY-MANIFEST.md` |
| C-Helper — Independent Audit & Blind Test | Coordinator | `evaluation-review` | `review/` (independent rubric audit, v1/v2 diffs, unseen blind test T4, final audit) |

## Final Deliverables (Assembled After Merging All PRs)

1. **Submission 1 — Group Report**: `submission/report.md` (Q1–Q7)
2. **Submission 2 — Skill Directory**: `submission/skill/duty-rota-jubensha/` (`SKILL.md`, `references/`, `assets/` only — zero executable code, zero external tools, zero hard-coded story)
3. **Submission 3 — Final Input & Generated Game**: `submission/final-game/final-input.md` and `submission/final-game/generated-game.md`

## Reference Documents (Baseline on `main`)

- `Jubensha.md` / `Jubensha.pdf` — Course assignment brief & marking rubric
- `五天分工与交接.md` — 5-day team schedule, handoff protocol, and branch plan
- `第五码归队-设定与课程审查.md` — Internal concept design & course audit notes (kept strictly outside the Skill directory)
