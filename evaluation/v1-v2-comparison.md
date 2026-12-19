# T1–T3 comparison and regression checks

**Role C · 19 December 2026 · v1 archive versus v2.0 at [3e33b99](https://github.com/StarrryNeko/duty-rota-jubensha-skill/commit/3e33b99ad111b4049d32bcacd12c522423c4b686)**

The original Skill at `34bf3e0` and the 17 December snapshot at `548b261` share tree `d9717d3a563012e89b7462f49339973011320ed6`. The revision has tree `7bfb36d8620b22607acda4a1f53e774f12833b02`. All three eight-field [inputs](test-inputs.md) still meet the revised contract. We verified the [original input hashes](day-1-supplement.md) before supplying each case unchanged.

## Paired results

The [17 December baseline](v1-evidence-review.md) and [19 December review](v2-evidence-review.md) use the [same six criteria](evaluation-rubric.md). Each cell lists the baseline followed by the revision. These are internal evaluations. The original model and sampling settings are unknown. Differences describe the two samples, with both generator and potentially model changing. See the [run register](v2-run-register.md) for a separate same-model check.

| Input | B1 /5 | B2 /5 | B3 /7 | B4 /5 | B5 /5 | B6 /3 | v1 /30 | v2 /30 | Change |
|---|---|---|---|---|---|---|---:|---:|---:|
| T1 | 5 → 5 | 5 → 3.5 | 5 → 3 | 4.5 → 4 | 3.5 → 3 | 2.5 → 2.5 | 25.5 | 21 | −4.5 |
| T2 | 5 → 3.5 | 5 → 1.5 | 3.5 → 3.5 | 3.5 → 2.5 | 3.5 → 4 | 2.5 → 2.5 | 23 | 17.5 | −5.5 |
| T3 | 5 → 4.5 | 5 → 5 | 5.5 → 4.5 | 3.5 → 2.5 | 3.5 → 3 | 2.5 → 2 | 25 | 21.5 | −3.5 |

The total fell from 73.5 to 60 out of 90. The mean fell from 24.5 to 20 out of 30. The largest aggregate loss was completeness, including T2's missing host sequence. T2's branch selection improved. The mall rules still disagree with their own table, so counting first matches alone overstates the gain.

## What changed for each failure family

References to stages and checks identify the [revised Skill](https://github.com/StarrryNeko/duty-rota-jubensha-skill/tree/3e33b99/submission/skill/duty-rota-jubensha). Case lines below refer to [T1](v2-runs/T1-output.md), [T2](v2-runs/T2-output.md) and [T3](v2-runs/T3-output.md). Baseline tests and original lines follow below.

| Issue | Revision | Result and counterexample |
|---|---|---|
| F1 · Incompatible locations | Stage 3, ledger table 3 and check 2 add travel time. | **Observed again.** T2 L68 and L78 put P1 in different rooms at 22:30. T3 L72 passes a negative ten-minute travel margin. T1 lacks sufficient individual intervals for an equivalent calculation. |
| F2 · Delays | Table 4 and check 3 separate event, delay and duration. | **Observed again** in T1 L605–612. The local sum works for 22:00 only. **Inconclusive** for T2 L89, 350–353, 565 because no card shows the claimed delayed log. T3 L79, 299 and 688 agree on an instant unlock. A non-zero unlock delay is **not exercised** there. |
| F3 · Disclosure | Table 6, both handout templates and check 4 cover every player-facing field. | **C/R tags absent in this sample.** Counts in the three actual booklet sections fell from 0/27/27 to 0/0/0. The three T2 card-face references disappeared. **Disclosure observed again** in T1 L552–557 and T2 L517–518. Ten P-number labels remain in T2 relationships (L438–536). |
| F4 · Repetition | Stages 3–4 and check 10 ask for setting-specific names and causes. | **Observed again** for names. Elena Rossi appears in T1 L539 and T3 L577. T3 L552 uses the discouraged Marcus Cole. The motives and routes differ across containment, a hospital killing and a jewellery theft. Three related inputs cannot establish unseen performance. |
| F5 · Objects and presentation | Table 5, check 8 and a pre-decision checklist separate custody and state. | **Inconclusive** on the earlier badge ambiguity. T1 L359–361 separates fingerprint, expiry and bypass. T2 L96 describes a wiped record while L315–330 present it without recovery. T1 L179 and T3 L244 include readiness checks. T2 has no equivalent host sequence. |
| F6 · Event drift | Table 2 and check 5 separate dates, events and print times. | **Observed again.** T1 L160–161 lacks the date rollover. T2 L592–593 reverses the order of discovery and blackout. T3 L299, 331–335 calls five minutes immediate. |
| F7 · Ending coverage | Stage 5, host tables 8–9 and check 9 add first-match priority and personal scoring. | **Mixed.** T2 L263–281 settles 24/24 decisions versus 16/24. T3 L267–278 settles 12/12 by priority versus 9/12, but only 11 agree with the lookup. T1 L193, 201 and 209 still conflict over a tie. Personal scoring remains unreliable in all three. |
| F8 · Reachable proof | Table 7 and check 6 require permissions, fallback and inference limits. | **Observed again** for proof. T3 L385–386 and 400–401 offer terminal or DM access. Its alleged rebuttals at L709–710 still have no basis in L298–304 and 315–319. T2 L330 explicitly limits an inference that L598 then makes. |

The revised T2 and T3 grids use their own protagonists and evidence decisions. They test analogous categories, not identical fictional events. The original 36 cases below remain historical evidence. Do not interpret the change as an estimate of player behaviour.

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

## Planned checks from 18 December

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
