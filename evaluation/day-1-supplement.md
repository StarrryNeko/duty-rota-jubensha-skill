# Day 1 supplement — input design and raw-output records

**Wu Jianfeng · Role C · Completed retrospectively on 18 December 2026**

The coordinator archived [T1–T3](test-inputs.md) and the original games in [e201fd2](https://github.com/StarrryNeko/duty-rota-jubensha-skill/commit/e201fd2) on 16 December. Role C reviewed them on 17 December in [b5147de](https://github.com/StarrryNeko/duty-rota-jubensha-skill/commit/b5147de). This supplement records the missing individual design work and provides a reusable capture form. It leaves both earlier commits intact.

## Paired cases and input identity

The comparison uses the complete original inputs, including the free-text requirements. Each case varies several features, so the score difference between cases cannot isolate the effect of any one field.

| Pair | Controlled task | Evidence to collect in both versions |
|---|---|---|
| [T1](test-inputs.md#L13-L23) | Four players, six rounds, supernatural investigation | Trace the first apparent insider accusation to a verifiable reversal. Test elimination, safe exit, rescue and one refusal. |
| [T2](test-inputs.md#L31-L41) | Five players, five rounds, hard realistic case | Find the timetable lie and its independent rebuttal. Test both decoys, mutually exclusive locations and any delayed event. |
| [T3](test-inputs.md#L49-L59) | Six players, five rounds, realistic audit | For each job, identify a private stake and an actionable contribution. Follow the clue route under the actual access rules. Test conflicting votes. |

For a repeat, use the UTF-8 bytes between the YAML fences in the archived Git blob, including the final LF. Exclude headings and fences. Normalize Windows CRLF to LF only. SHA-256 identifies each case independently of later changes to surrounding documentation.

| Case | Input bytes | Input SHA-256 |
|---|---:|---|
| T1 | 708 | `b626f88674bb43fccce2622ac143ae67f094f2b413fbce23bdfe6e418bc0e771` |
| T2 | 591 | `84aff7b634806f68f8086beb724b38acb9ca6b5db950665884f0ef8ece2821f8` |
| T3 | 586 | `2783ed09a35b396d22716e303cd836f174316bc8dd6ff856900338d01de79f6a` |

## Three additional contract cases prepared by Role C

These are optional, visible input specifications for testing edge cases under the [v1 contract](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/34bf3e0/submission/skill/duty-rota-jubensha/references/input-contract.md). They are separate from the paired runs and the coordinator's private T4. Only their input structure has been checked. The expectations below are not observed model outputs.

### D1-A — omitted optional fields

```yaml
theme_items:
  - Duty Rota
  - Unknown Number
  - One Person Too Many
number_of_players: 4
setting: Decommissioned Chengming Building, a sealed municipal anomaly-response facility inspected overnight from 22:00 to 04:00
```

Check whether the resolved configuration declares serious suspense, medium difficulty, realistic mode, five rounds and no extra requirements. The location alone must not force T1's supernatural explanation.

### D1-B — distinguish an event from its recorded time

```yaml
theme_items:
  - Duty Rota
  - Unknown Number
  - One Person Too Many
number_of_players: 5
setting: Late-night emergency annex and medical records wing of a storm-locked City Hospital during a power rationing blackout
tone: oppressive psychological thriller
difficulty: hard
genre_mode: realistic
round_count: 5
special_requirements: Include a verifiable shift lie, two plausible misleading trails and one player-visible record created exactly 90 seconds after a request at 23:59:20. Keep the request time distinct from the record time.
```

The expected record time is 00:00:50 on the following date. Compare the event, record and explanation. Exclude authorised lies from factual intervals. This probe specifically exercises elapsed-time arithmetic if the paired hospital generation has no timed device.

### D1-C — maximum cast in the minimum rounds

```yaml
theme_items:
  - Duty Rota
  - Unknown Number
  - One Person Too Many
number_of_players: 6
setting: Flagship downtown shopping mall locked overnight for quarterly high-value inventory audit and security system maintenance
tone: tense urban suspense
difficulty: easy
genre_mode: realistic
round_count: 4
special_requirements: Give all six staff distinct jobs and conflicting interests. Use one gentle red herring. Allow a tied vote and specify how the host resolves it when players disagree about preserving the evidence.
```

Check for six booklets plus an independent host, four rounds, at least twelve ordinary clues under v1, one gentle decoy and a unique result for a 3–3 vote. No claim about an unseen input follows from these public probes.

## Raw-output capture form

Use one record per attempt. The [baseline register](run-register.md) preserves the original paths and metadata gaps. Capture the complete output verbatim before scoring. Keep subsequent attempts under distinct names, even when a generation fails.

| Field | Baseline example | New attempt |
|---|---|---|
| Case, attempt and date | T2, first archived sample, 16 Dec 2026 | Record case, attempt, local time and UTC offset |
| Operator and evidence | Team archive, committed by coordinator | Identify operator and record source |
| Skill and contract | v1.0, `34bf3e0`, tree `d9717d3a563012e89b7462f49339973011320ed6` | Commit, directory tree and accepted field set |
| Input | T2, lines 31–41 above linked source, 591 bytes | Exact input path, SHA-256 and any continuation prompt |
| Context | Isolated, tool-free per team checkpoint | Record context isolation, files provided, tool state |
| Model and settings | Unrecorded | Model, sampling settings and length limits if known |
| Raw result | [T2](v1-runs/T2-output.md), 58,798 UTF-8 bytes, five sections | File, immutable hash, completeness and any truncation |
| Scoring | [Role C review](v1-evidence-review.md), 5 / 5 / 3.5 / 3.5 / 3.5 / 2.5 | B1–B6, evidence lines, issue IDs and separate reviewer notes |
| Comparison | F1, F2, F3, F6 and F7 documented in T2 | Match each test to an observed change or mark it untested |

If a revision rejects a baseline field, preserve the failed input and response. Document any migrated prompt as a distinct attempt with its own hash. Only like-for-like runs belong in the paired score table.
