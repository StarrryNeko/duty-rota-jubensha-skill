# v1.0 Skill Evaluation & Failure Analysis (T1–T3)

- **Branch**: `evaluation`
- **Owner**: Wu Jianfeng (Role C)
- **Evaluated Skill Version**: `duty-rota-jubensha v1.0` (commit `34bf3e0` on `skill-development`)
- **Execution Protocol**: Each test case (`T1`, `T2`, `T3`) was executed in a clean, isolated, tool-free LLM context given strictly the `v1.0` Skill files and the corresponding input block from `evaluation/test-inputs.md`. All raw outputs are preserved verbatim in `evaluation/v1-runs/`.

---

## 1. Preliminary Section-11 Rubric Scores (v1.0)

| Test Case | B1 Theme (5) | B2 Constraints (5) | B3 Logic (7) | B4 Solvability (5) | B5 Playability (5) | B6 Narrative (3) | Total (30) | Key Status |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **T1** (4p Chengming Building / Supernatural / Medium) | 5 | 4.5 | 6.0 | 4.5 | 4.5 | 2.5 | **27.0 / 30** | Minor leaks & formatting drift |
| **T2** (5p City Hospital / Realistic / Hard) | 5 | 4.5 | **4.0** | 4.5 | 4.0 | 2.5 | **24.5 / 30** | **FAIL — Critical timeline/math contradictions & severe spoiler leaks** |
| **T3** (6p Night Mall / Realistic / Medium) | 5 | 4.5 | 6.0 | 5.0 | 4.5 | 2.5 | **27.5 / 30** | Minor clue-ID leaks & cross-run name collision |

---

## 2. Documented v1.0 Failures (Verbatim Evidence & Root-Cause Analysis)

### Failure F1 — Simultaneous Two-Location Overlap in T2 (Critical Logical Consistency Failure)
- **Where**: `evaluation/v1-runs/T2-output.md` — Section 2 (Canonical Timeline) & Section 4 (Character 2: Elena Rostova).
- **Verbatim Evidence**:
  - Canonical Timeline: ``01:10 – 01:28 — Elena is behind the privacy curtain in Ward Bay B-202 adjusting Patient #6's oxygen.``
  - Two bullets later in the same timeline: ``01:26 – 01:32 — Elena secretly walks down the Records Corridor hoping to destroy her Ward-7 notes in B-209; Julian sees her leave Ward Bay.``
  - Character 2 Booklet repeats the exact contradiction: *"You were behind the privacy curtain in Ward Bay B-202 from `01:10` to `01:28`."* followed immediately by *"At `01:26–01:32`, you snuck down the Records Corridor..."*
- **Why It Happened**: `v1.0` Stage 3 asked for a narrative timeline list without requiring a **Character-Interval Matrix** that verifies contiguous, non-overlapping `[start, end]` timestamps per character. Worse, Stage 7's `Consistency Audit Summary` rubber-stamped *"every timestamp matches without overlap"* without performing interval arithmetic.
- **Required Fix for `v2.0`**: Add a mandatory **Character-Location Interval Table** in `assets/canonical-ledger-template.md` and an explicit **Interval Overlap Audit Rule** in `references/consistency-checklist.md` requiring every character's consecutive intervals to satisfy `end_i <= start_{i+1}`.

---

### Failure F2 — Mechanism & Timestamp Arithmetic Contradiction in T2 (Critical Logical Consistency Failure)
- **Where**: `evaluation/v1-runs/T2-output.md` — `C09`, Section 2 (`01:36–01:43`), and Section 5 (Final Solution).
- **Verbatim Evidence**:
  - `C09` Player-Facing Text: *"PLAR Crash-Line — Automatically dials Nurse Station (`Ext. 4000`) **3 seconds** after handset lifts."*
  - Section 5 Final Solution: *"At `01:37`, as Arthur fell from Sophia's blow, he knocked the `4099` handset off-hook; its 3-second auto-ring called Nurse Station at **`01:41`**."*
- **Why It Happened**: The `v1.0` checklist checked "timeline alignment" only as a vague prose goal, lacking a concrete check for **causal latency / mechanism arithmetic** (`trigger_time + device_delay == logged_event_time`). `01:37 + 00:00:03` cannot equal `01:41` (a 4-minute discrepancy).
- **Required Fix for `v2.0`**: Add a **Mechanism-to-Timestamp Verification Step** in Stage 7 requiring explicit arithmetic validation for every timed device, delay, call log, and travel duration.

---

### Failure F3 — Severe Knowledge-Boundary & DM Clue-ID Leaks in Player Booklets (T1, T2, T3)
- **Where**: Section 4 (Character Booklets) across **all three runs**, most severely in `T2` and `T1`.
- **Verbatim Evidence**:
  - **T2 (Marcus Webb — Starting Knowledge)**: *"Anyone trying to burn something under that exhaust grille wouldn't realize the fan was dead—which is why smoke backed up and set off the `01:49` alarm!"* (Leaks Round 4 arson solution `C11` at `01:53` before B-207 is searched!) and *"You recognize the heavy brass fire-hose coupling missing from the corridor cabinet outside B-207 (`C14`) once searched."*
  - **T2 (Maya Lin — Starting Knowledge)**: *"You told Arthur to ring B-205 (`Ext. 4012`) if there was an emergency—not realizing B-205's phone auto-forwarded to Nurse Station B-2 (`Ext. 4000`) after `23:00`!"* (Tells the player at game start the Round 3 telecom twist `C09` that she explicitly did NOT realize!)
  - **T1 (Shen Zhao — Starting Knowledge)**: *"*(At `22:15`, Round 1)*: Your handset receives a call from `EXT-UNKNOWN (04-00)`..."* (Mixes a mid-Round-1 event into pre-game starting knowledge.)
  - **T2 & T3 (All Booklets)**: Player-facing character booklets repeatedly embed internal DM Clue IDs (`C01`, `C05`, `C08`, `C09`, `C11`, `C14`, `R01`, `R02`), breaking tabletop immersion and leaking which statements correspond to red herrings (`R01`/`R02`)!
- **Why It Happened**: `v1.0` did not enforce a **Strict Player-Safe Sanitation Rule** banning internal Clue/Red-Herring IDs (`C##`, `R##`) and future-round discoveries from Section 4 booklets.
- **Required Fix for `v2.0`**: Add an explicit **Booklet Sanitation Gate** in `SKILL.md` Stage 6 & Stage 7:
  1. Zero internal IDs (`C01`, `R01`, `PC3`, `The Killer` in public header) anywhere in Player-Facing Clue Card text or Character Booklets.
  2. Strict temporal fence: `What You Know at Game Start` may contain ONLY facts experienced at or before `T_start`; Round 1+ triggers belong strictly in the DM Guide.
  3. Explicitly list `What You Do NOT Know` inside each booklet without accidentally explaining the twist in parentheses.

---

### Failure F4 — Cross-Scenario Name & Archetype Repetition (T2 vs. T3 Generalization Issue)
- **Where**: `evaluation/v1-runs/T2-output.md` vs. `evaluation/v1-runs/T3-output.md`.
- **Verbatim Evidence**:
  - **T2 (City Hospital)** cast: `Elena Rostova` (Charge Nurse), `Marcus Webb` (Facilities Tech), victim `Arthur Bell`.
  - **T3 (Night Mall)** cast: `Elena Rostova` (exact duplicate full name — Lead Auditor), `Marcus Cole` (Security Lead), victim `Arthur Pendelton`.
- **Why It Happened**: Without an explicit anti-cliché naming rule in Stage 4, a general-purpose LLM falls back on high-frequency thriller defaults (`Elena Rostova`, `Marcus`, `Arthur`, `Julian Vance`, `Victor Sterling`).
- **Required Fix for `v2.0`**: Add a **Setting-Grounded Cast Naming & Diversity Rule** in Stage 4 forbidding default thriller cliché names and requiring names tailored to the specific setting and culture.

---

### Failure F5 — Minor Formatting & Mechanical Ambiguities (T1)
- **Where**: `evaluation/v1-runs/T1-output.md`.
- **Verbatim Evidence**:
  - Title uses Chinese guillemets in an English package: `# 《The Fifth Entry on Line 04-00》`.
  - `R02` states a warped steel badge tag `07-M — LIN MO` sits on Floor 12, whereas `C01` claims `Badge #07-M` remains active in Sub-Level 3 without explicitly distinguishing the physical lapel dog-tag from the biometric wrist/keycard chip.
  - `T3` `C02` vs `Section 2`: `C02` states *"estimated time of death `23:50–00:05`"* accurately, but lacks a DM-only **Pre-Climax Evidence Readiness Checklist** (recommended by Role B in `design/reusable-templates-draft.md`).
- **Required Fix for `v2.0`**: Enforce strict output-language punctuation consistency, merge Role B's **Pre-Climax DM Audit Checklist** and **Red-Herring Reconciliation Table**, and require physical-artifact consistency checks (no duplicate unique item in two places).

---

## 3. Handoff Action Items for `skill-development` (Role A) & `evaluation-review` (C-Helper)

1. **To Role A (`skill-development`)**: Incorporate Failures **F1–F5** plus Role B's `design/reusable-templates-draft.md` into `duty-rota-jubensha v2.0`, adding `assets/canonical-ledger-template.md` and upgrading `references/consistency-checklist.md` into a deterministic repair protocol.
2. **To C-Helper (`evaluation-review`)**: Independently audit `evaluation/v1-runs/T1–T3` against Section 11 criteria, check whether any additional hidden contradictions were missed, and prepare the unseen blind test input (`T4`) to run once `v2.0` is frozen.
