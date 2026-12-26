# Days 3 and 4 · evaluation handoff

**19 December 2026 · Role C · [PR #3](https://github.com/StarrryNeko/duty-rota-jubensha-skill/pull/3)**

The 18 December reruns were completed on 19 December after A published v2.0. We tested commit `3e33b99` from [PR #1](https://github.com/StarrryNeko/duty-rota-jubensha-skill/pull/1). Only the Skill files and one [complete input](test-inputs.md) entered each model context, preceded by the common execution instruction. The [run register](v2-run-register.md) records all six new attempts including three supplementary v1 controls. The [comparison](v1-v2-comparison.md) and [case review](v2-evidence-review.md) support [Q6](../report/sections/Q6.md).

## Findings to resolve before release

| Owner | Evidence from the first v2 runs | Acceptance test for a revision |
|---|---|---|
| A | T2 L295–432 starts the package at Section 3. T1 L223–483 omits R01/R02. | Check actual headings after generation against every required section, character and promised clue. Require a complete round schedule before sign-off. |
| A | T1 L605–612 has three trigger times. T2 L68 puts one actor in two rooms. T3 L72 approves an impossible transfer. | Compare named people with P-numbers on the same row. Compute arrival and latency from the actual source values and carry dates across midnight. |
| A and B | T2 L516–518 reveals the killer. T3 L709–710 cites two exhibits that cannot establish the alibis. | Read all booklet fields as a player. Require a supporting quotation for every rebuttal and an acquisition path compatible with confinement. |
| B and A | T1 L193–209 leaves a tie unresolved. T3 L269–277 disagrees on a weak innocent accusation. | Derive the table from the ordered rules. Exercise refusal, split votes and suppression. Reconcile every objective with an observable event. |
| Coordinator | No published independent review in the inspected `evaluation-review` snapshot (`544a171`). | Provide separate evidence and differences for both versions. Keep T4 independent and record the candidate used. |

The [assembled report](../submission/report.md) includes a provisional treatment of Q2, Q3 and Q5 based on the two documents in [PR #2](https://github.com/StarrryNeko/duty-rota-jubensha-skill/pull/2) at `6a0e568`. The [delivery manifest](../submission/DELIVERY-MANIFEST.md) identifies the remaining chapter and final-game checks. No evaluated sample replaces the final generation. A revised Skill requires fresh evidence under a new version.
