# Final delivery manifest · 22 December 2026

**3/3 course items ready.** Role C checked the assembled files against the [assignment](../Jubensha.md). This checklist stays in the repository. The coordinator handles integration into `main` and course upload separately.

## Package inventory

| Assessed item | Source | Verification |
|---|---|---|
| 1. [Group report](report.md) | PR #3 · `evaluation` | 3,857 whitespace-delimited words including headings, tables and the example. English Q1–Q7 in order. Q3 opens with Theme Set 15. Q7 contains the eight fields, example and operating instructions. |
| 2. [Skill directory](https://github.com/StarrryNeko/duty-rota-jubensha-skill/tree/fb06c727f1376eee2968ebb57ea758d017b71520/submission/skill/duty-rota-jubensha) | [PR #1](https://github.com/StarrryNeko/duty-rota-jubensha-skill/pull/1) · `fb06c727f1376eee2968ebb57ea758d017b71520` | Locked v2.1 tree `1b1d25cade5bafa7b4a84f46356767ec4ace2d39`. Seven Markdown files comprising the main instructions, two references and four assets. |
| 3. [Complete input and game](https://github.com/StarrryNeko/duty-rota-jubensha-skill/tree/d9bc36b6000835f4ffa05c7366ffc7e013cb4614/submission/final-game) | [PR #2](https://github.com/StarrryNeko/duty-rota-jubensha-skill/pull/2) · `d9bc36b6000835f4ffa05c7366ffc7e013cb4614` | *The Fifth Code: Back on Duty*. One complete input and a 1,041-line game, with a separate DM, six rounds, ten ordinary cards, one misleading card and four private booklets. Both files are copied byte for byte from B's commit. |

## Report and evaluation provenance

- Q1, Q4 and Q7 use [A's v2.1 chapters](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/fb06c727f1376eee2968ebb57ea758d017b71520/report/sections/Q1-Q4-Q7.md). Q7's water-treatment example is separate from the submitted input.
- Q2, Q3 and Q5 use [B's final chapters](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/d9bc36b6000835f4ffa05c7366ffc7e013cb4614/report/sections/Q2-Q3-Q5.md), edited for length and terminology. Check the three named endings against the game's four priorities. Priorities 1 and 4 both lead to Short-Handed.
- [Q6](../report/sections/Q6.md) matches the report. The [development scores](../evaluation/v2.1-evidence-review.md) remain unchanged. The [independent review](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/e8acb9e827af92e9a866862904c0f454e4be4be1/review/rubric-and-version-audit.md) agreed on six of nine totals. The three half-point differences are recorded in Q6.
- [PR #4](https://github.com/StarrryNeko/duty-rota-jubensha-skill/pull/4) · `e8acb9e827af92e9a866862904c0f454e4be4be1` assessed the [production game](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/e8acb9e827af92e9a866862904c0f454e4be4be1/review/final-game-audit.md) and [held-out T4](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/e8acb9e827af92e9a866862904c0f454e4be4be1/review/blind-test-T4/blind-evaluation.md) at 29.5/30 each. These internal scores use different model contexts from the Qwen3.5-4B development runs. B recorded DeepSeek-V4.1-Flash with Stage 7 repairs. T4 used a different, unnamed model.

## Integrity checks

The [generation record](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/d9bc36b6000835f4ffa05c7366ffc7e013cb4614/design/generation-record.md) identifies the exact Skill tree, input and output. The YAML payload alone, including its trailing LF and excluding the Markdown fences, has SHA-256 `b09b599430d10ac903f4a0719698343c78c99fda989791fe36c8dec7dda08809`. This and the game hash below match B's record. The complete input file has a separate hash.

Paths below are relative to the archive's `submission/` directory. Hashes cover original Git bytes before any platform-specific newline conversion.

| Path | Bytes | SHA-256 |
|---|---:|---|
| `report.md` | 23,784 | `daa05e1e51cfd4da5fdcb8b4c7c1ee16f1a902323e193fcd2790072d409dfacb` |
| `skill/duty-rota-jubensha/SKILL.md` | 9,397 | `6f8d70a98f9df7072ffbc68f34937a1cf485932f5f1fc6ab95c925c03e1467fc` |
| `skill/duty-rota-jubensha/assets/canonical-ledger-template.md` | 2,747 | `dd5bf751d041dc6b320acf8fc01e69529c4297f71b2d1d87cd89a8a87a1c717d` |
| `skill/duty-rota-jubensha/assets/character-booklet-template.md` | 2,748 | `ea93246ccbcecf970b767248d2e81d19c48b12d9f470d59f9cd6dc90b42066c0` |
| `skill/duty-rota-jubensha/assets/clue-card-template.md` | 1,460 | `79dff93cb57fc624c6517cdc566f9f8847f1f6c83577ec19e6b5765df535c026` |
| `skill/duty-rota-jubensha/assets/host-guide-template.md` | 5,303 | `1087f29a9f55867ab51c1cd6333f59b46059b0d9a6957c7b7fcda09ed407a05c` |
| `skill/duty-rota-jubensha/references/consistency-checklist.md` | 6,287 | `e375df992f71b4f45bf5fdcfdc8a91f3ef929c99d79ab23df9fc0e2d9965589c` |
| `skill/duty-rota-jubensha/references/input-contract.md` | 2,177 | `b7e0cdd2a3678cb9e0a4ed6e956bb85ecb7e6e86a29a9d4e9a9e58b2d07ce472` |
| `final-game/final-input.md` | 3,204 | `8198c1d55a40323d974a4c7b4f0f0a3828049060d7dcf1857457820f52107204` |
| `final-game/generated-game.md` | 127,208 | `ca6c18c42d5024161dd5b5fb34991cb72b17160eca94cafa8d1e8a3c9b153e77` |

## Coordinator handoff

1. After merging the four PRs, compare the files on `main` with the ten entries above. Rebuild the archive if the report changes. A changed Skill requires fresh generation and renewed checks.
2. Upload only `submission/report.md`, `submission/skill/duty-rota-jubensha/` and `submission/final-game/`. Keep this manifest, report fragments, tests, reviews, design notes, checksums and backups outside the course archive.
3. Keep the generated game intact. Retain the original input and [review sign-off](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/e8acb9e827af92e9a866862904c0f454e4be4be1/review/final-delivery-audit.md) for traceability.
