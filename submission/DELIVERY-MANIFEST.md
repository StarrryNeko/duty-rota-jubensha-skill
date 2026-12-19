# Delivery manifest · 19 December 2026

**Integration draft for review. Release is pending.** This file is a team checklist. The course submission consists of the three items below. Paths refer to the assembled repository after the coordinator integrates the approved contributions.

| Submission | Required path | Current evidence | Remaining release check |
|---|---|---|---|
| 1. Group report | [report.md](report.md) | English Q1–Q7 assembled in order, Theme Set 15 stated at the start of Q3, Q6 includes failed outputs and reruns. | Reconcile B's chapters, the final input and any independent scoring differences. Update the version if the Skill changes. |
| 2. Pure-text Skill | `submission/skill/duty-rota-jubensha/` | [A's tested revision](https://github.com/StarrryNeko/duty-rota-jubensha-skill/tree/3e33b99/submission/skill/duty-rota-jubensha) contains SKILL.md, two Markdown references and four Markdown assets. | A and the coordinator confirm the frozen revision and run it from Q7. Compare the final tree with the tested tree. |
| 3. Complete generation pair | `submission/final-game/final-input.md` and `submission/final-game/generated-game.md` | Neither file was present at [B's observed head](https://github.com/StarrryNeko/duty-rota-jubensha-skill/tree/6a0e568). | B records the exact input and verbatim game from the frozen Skill. Confirm four player booklets, separate DM, accessible clues, solution, endings and personal scoring. |

## Chapter provenance

| Chapters | Basis of this assembly |
|---|---|
| Q1, Q4, Q7 | Edited for length and consistency from [A's v2.0 sections](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/3e33b99/report/sections/Q1-Q4-Q7.md) and checked against the actual seven files. Q7's example illustrates usage and does not stand in for B's final input. |
| Q2, Q3, Q5 | Provisional editorial synthesis by Role C, pending B's review. Based on [the gameplay draft](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/6a0e568/design/reusable-templates-draft.md), [the proposed concept](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/6a0e568/design/fifth-code-concept-and-playtest.md) and A's published checklist. B's combined report file was absent at that snapshot. |
| Q6 | Matches [Role C's section](../report/sections/Q6.md). See [run identities](../evaluation/v2-run-register.md), [comparison](../evaluation/v1-v2-comparison.md) and [case evidence](../evaluation/v2-evidence-review.md). No independent review or unseen score has been assumed. |

## Release procedure

1. Identify the exact Skill commit and tree used for the final generation and T4. The revision tested here is `3e33b99ad111b4049d32bcacd12c522423c4b686`, tree `7bfb36d8620b22607acda4a1f53e774f12833b02`. No freeze is inferred from its version label.
2. Keep previous runs unchanged. If the Skill changes, archive new attempts separately, repeat the affected checks, synchronise Q7 and Q6, and have B regenerate the complete pair. A changed report alone does not change the Skill tree.
3. Obtain the independent B1–B6 review and held-out comparison from the coordinator. Verify that the new case changes cause, relationships and solution route. Do not disclose the held-out prompt before the agreed freeze.
4. Verify the dossier against the [course brief](../Jubensha.md). Include the full input even if it resembles an example. Preserve original content when splitting files or adjusting layout. Keep this checklist, design notes, test archives, internal reviews and local runtime files outside the three assessed items.
