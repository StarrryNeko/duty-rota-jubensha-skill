# Day 2 handoff — 17 December 2026

**From Wu Jianfeng, Role C · evaluation · PR #3 · For A, B and the independent reviewer**

## Materials for the 20:00 handoff (Beijing time)

- Version: Skill `34bf3e0` (v1.0), unchanged at `548b261`. The [run register](run-register.md) identifies the exact source files and archived outputs at `e201fd2`.
- Complete inputs: [T1](test-inputs.md#L13-L23), [T2](test-inputs.md#L31-L41) and [T3](test-inputs.md#L49-L59). Reuse all eight fields in each block. Keep the held-out case separate.
- Findings: [line-level review and scoring differences](v1-evidence-review.md), [rubric](evaluation-rubric.md), [Q6 draft](../report/sections/Q6.md). Preserve [the initial review](v1-failure-analysis.md) and all original outputs.
- Key decision: address timing, disclosure, inaccessible evidence and ambiguous endings before cosmetic changes. Do not copy these characters, clues or specific scenarios into the Skill.

## What to change and how to check it

All rows are open recommendations for a revised generator. The source line numbers refer to the v1 samples. Apply the same tests to the new story, using its own facts and identifiers.

| Issue and impact | Evidence for reproduction | Suggested owner and change | Acceptance check |
|---|---|---|---|
| F1 · Simultaneous locations corrupt alibis | T2 L73, L77, L361–362, L376 | A, stages 3 and 7. Sort each person's dated intervals. Allow time to move. Correct the ledger before regenerating dependent text. | End of each stay plus minimum travel time is no later than the next arrival. Explicit lies remain distinguishable from facts. |
| F2 · A required explanation is impossible | T2 L79, L192, L261, L463 | A, stages 3 and 7. Separate trigger, delay, displayed time and duration. | Recalculate every timed mechanism, allowing only documented precision and delays. Verify against the clue, DM and solution. Mark absent mechanisms as untested. |
| F3 · Knowledge and identifier leaks | T1 L84–85, L415. T2 L332, L389, L413. T3 L114, L446 | A and B, stages 4 and 6. Give each fact a source and first release. Separate DM notes from every player-facing field. | No DM-only answer, red-herring label or unreleased finding in a starting handout, including questions and “unknown” clauses. Count internal tags separately. |
| F6 · Conflicting versions of the same event | T1 L74, L272. T2 L65, L251. T3 L76, L434 | A, stages 3 and 7. Track event date, action and timestamp separately from report or print time. | All factual versions agree across the midnight boundary. Any intended discrepancy is explicitly explained to the DM. |
| F7 · Valid actions yield zero or two endings | T1 L168–178, L328. T2 L116–125. T3 L135–143 | B, host template. A, stages 5–7. Define eligible voters, priorities, partial commitments, failed reasoning and final fallback. | Run each normal branch and all boundary examples in the review. Exactly one ending and scorable objectives for every player in each state. |
| F8 · Evidence may be inaccessible or overstated | T3 L102, L121–123, L232–241, L281 | B, evidence map. A, stages 5–7. Include access authority, alternate release and limits of inference. | A player who refuses to cooperate cannot block the central deduction. Every required clue is legally reachable before the verdict. A timestamped object alone cannot establish continuous presence. |
| F4–F5 · Repetition and ambiguous presentation | T2 L33, T3 L34, T1 L208 and L271, T3 L123 | A and B. Vary causal structure and role relationships. Distinguish an item from its identifier. Add an itemised pre-vote readiness check. | Compare cause, relationships and deductions across inputs. Check item custody. Do not infer duplicate plots from shared names or penalise punctuation as a logical error. |

## Dependencies and next checkpoint

- **A:** Please identify the revised Skill commit and the actual change for each issue by the planned 18 December 14:00 checkpoint. Q4 should describe checks that are actually present.
- **B:** Please compare the generated T1 with the concept. The live anchor, role names, C-series cards and purge consequences differ. Use the generated DM guide for the walkthrough. Resolve the three-person rescue ambiguity in the reusable template.
- **Independent reviewer:** Supply the separate B1–B6 evidence and differences under `review/`. Check the calls, fifth identity, commitments and action feasibility against the actual generated rules. Keep T4 private until candidate freeze.
- **C:** Run T1–T3 against the identified revision, preserve raw files separately, compare with this baseline and reconcile the independent review. Only then complete the revision and retest paragraphs in Q6.

No revision, blind-test result, independent score or final-game acceptance is claimed in this handoff.
