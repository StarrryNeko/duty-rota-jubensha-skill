# T1–T3 comparison and regression checks

**Role C · 18 December 2026 · Baseline verified, revised generation pending**

## Eligibility for comparison

The v1 Skill at [34bf3e0](https://github.com/StarrryNeko/duty-rota-jubensha-skill/tree/34bf3e0/submission/skill/duty-rota-jubensha) and the directory at [548b261](https://github.com/StarrryNeko/duty-rota-jubensha-skill/tree/548b261/submission/skill/duty-rota-jubensha) have the same Git tree, `d9717d3a563012e89b7462f49339973011320ed6`. The two later commits on the Skill branch changed report sections only. A repeated generation at this snapshot would measure variation under v1.0. No revised game or score is recorded here yet.

Use the [exact inputs and digests](day-1-supplement.md), [archived runs](run-register.md) and [scoring conventions](evaluation-rubric.md). The paired baseline is the [17 December recheck](v1-evidence-review.md). Earlier preliminary scores and the coordinator's separate audit remain distinct. The three D1 probes and held-out T4 do not enter this table.

| Pair | B1 /5 | B2 /5 | B3 /7 | B4 /5 | B5 /5 | B6 /3 | v1 /30 | Revised /30 | Change |
|---|---:|---:|---:|---:|---:|---:|---:|---|---|
| T1 | 5 | 5 | 5 | 4.5 | 3.5 | 2.5 | 25.5 | Pending | — |
| T2 | 5 | 5 | 3.5 | 3.5 | 3.5 | 2.5 | 23 | Pending | — |
| T3 | 5 | 5 | 5.5 | 3.5 | 3.5 | 2.5 | 25 | Pending | — |

The baseline totals sum to 73.5 out of 90, a mean of 24.5 out of 30. B1 and B2 already reach their maxima. Check for regressions there and for changes in the other four dimensions. Calculate each difference as revised minus baseline only after both entries exist. A missing score has no numeric value.

## Additional v1 ending checks on 18 December

These are paper tests of written DM rules using the existing outputs. They do not count as additional model generations. The test asks whether a DM can assign exactly one outcome to a specified decision. We evaluated each printed trigger independently before any discretionary tie-breaking. A, B and C mean the game-specific ending labels, **B+C** means two applicable rules and **none** means no applicable rule.

### [T1](v1-runs/T1-output.md#L159-L178) · Commitment rules

The purge with the card at 03:45, timely evacuation without a purge, and a fully prepared four-person rescue each have an explicit result. With three volunteers, the four-badge requirement in C11 (L328) and the trigger at L172 exclude rescue, while L178 explicitly permits a costly extraction. L168 also allows evacuation if they leave. The DM must know whether three volunteers may attempt extraction and how to score all players if they do. This is a conflict between a prerequisite and an exception. It is excluded from the voting counts below.

### [T2](v1-runs/T2-output.md#L115-L125) · Hospital

For each of five named majority targets (three or more votes) and a 2–2–1 split, vary two decisions independently. **Keep** means the box and fragments are secured. **Suppress** means a majority adopts the full cover-up described in Ending B. **Full** means the DM accepts the proposed mechanism under the intended answer key, even though the call arithmetic itself is flawed. **Partial** means the mechanism is incomplete. The ruling for C treats either a missing explanation or missing evidence as failure once Sophia is identified.

| Accusation | Keep, full | Keep, partial | Suppress, full | Suppress, partial |
|---|---|---|---|---|
| Sophia | A | C | B+C | B+C |
| Julian | B | B | B | B |
| Elena | B | B | B | B |
| Maya | none | none | B | B |
| Marcus | none | none | B | B |
| Split | C | C | B+C | B+C |

Of 24 cells, 16 have one ruling, four have none and four have two. Even if the DM interprets C more narrowly, a split with suppression still triggers both B and C. The two unnamed innocent targets still lack a ruling with preserved evidence.

### [T3](v1-runs/T3-output.md#L135-L144) · Mall

Use four or more votes for Victor or for Noah as a representative innocent suspect, and a 2–2–2 split. A pact requires four or more votes. Full reasoning links both extensions and the forged manifests. The ambiguous three-vote exception is deliberately excluded here and should be checked separately with a 3–3 vote.

| Accusation | No pact, full | No pact, partial | Pact, full | Pact, partial |
|---|---|---|---|---|
| Victor | A | none | C | C |
| Noah | B | B | B+C | B+C |
| Split | C | C | C | C |

Of 12 cells, nine have one ruling, one has none and two have two. Across T2 and T3, **25 of 36** cells give a single ruling. Five leave a gap and six overlap. This is a set of deliberately selected rule combinations. It does not estimate how often players encounter a problem. The counts add evidence for F7 without a second score deduction.

## Comparison criteria for a revised Skill

| Issue | Baseline observation | Evidence to collect on the matched output |
|---|---|---|
| F1 | T2 L73 and L77 overlap by two minutes | Compare adjacent dated intervals for every role, including required travel. Exclude declared lies. |
| F2 | T2 L192 and L261 conflict with L463 | Compare the logged time with the range of possible trigger times plus delay. If the mechanism disappears, record “not exercised”. |
| F3 | T1, T2 and T3 booklet ID counts are 0, 27 and 27. All have premature disclosure. | Count visible labels separately from substantive spoilers. Check knowledge, objectives, questions and card faces against release times. |
| F4 | A full name recurs across T2 and T3. Both involve a fraud investigation. | Compare causes, relationship structure and evidence routes. A new name alone carries little weight. |
| F5 | T1 L208 and L271 distinguish a live entry from a physical tag only implicitly. | Track owner, object and record separately. Check DM readiness before the final choice. |
| F6 | The coat, sign-in and initialling times disagree across documents. | Check each fact across host, booklet, evidence and solution. Separate actions from later print times. |
| F7 | T1 has an unclear exception. T2 and T3 have the gaps and overlaps above. | Rebuild the table for the new rules. Include dissent, a wrong target, weak reasoning, ties and suppression where supported. Compare like decisions only. |
| F8 | T3 L102 keeps players seated while L121 requires searches. | Demonstrate an authorised route to every necessary clue when one player withholds information. Check whether clues prove the claimed time span. |

For each pair, cite the changed instruction and output lines separately. Use “observed again”, “absent in this sample”, “not exercised” or “inconclusive”. Report any new defect. If the new story changes voting rules, show its own denominator rather than subtracting incomparable counts.
