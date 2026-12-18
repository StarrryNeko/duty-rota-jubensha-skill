# Deterministic Consistency Audit & Repair Protocol (v2.0)

Execute **every check below in order** during Stage 7 after drafting Section 1–5. Do **not** sign off a check as `PASS` without performing the concrete verification procedure stated for that check.

---

## Ten Mandatory Checks

### Check 1 — Single Central Truth & Theme Integration
- **Procedure**: Verify that Section 2 (DM Guide), Section 3 (Clues), and Section 5 (Final Solution) agree on **one** identical Central Truth, Responsible Cause, Motive, and Causal Mechanism. Confirm `Duty Rota`, `Unknown Number`, and `One Person Too Many` all perform meaningful roles (at least two structural to the mechanism, timeline, or solution) and cannot be deleted without breaking the mystery.

### Check 2 — Character-Location Interval & Travel Arithmetic (Fixes F1)
- **Procedure**: Using `assets/canonical-ledger-template.md` Table 3, sort every character's **factual** intervals chronologically (handling midnight rollover across dates and excluding tagged deliberate lies). For every adjacent pair `(interval_i, interval_{i+1})` of the same character, compute:
  `end_i + min_travel_time <= start_{i+1}`
- **Fail Condition**: Any negative gap, simultaneous overlap, or impossible zero-minute jump between distant locations. Confirm the same intervals appear verbatim in the DM Timeline and Character Booklets.

### Check 3 — Timed Mechanism & Latency Arithmetic (Fixes F2)
- **Procedure**: Using Table 4 of the Canonical Ledger, inspect **every** timed device, auto-dial, forwarding rule, alarm, lock timer, or delayed log. Compute:
  `trigger_time + documented_delay == logged_event_time` (within stated timestamp precision, across midnight boundaries if applicable).
- **Explicit Distinction**: Verify that **delay** (time before triggering/logging) is never confused with **event duration** (e.g., call length), and **event time** is never confused with **print/report time**. If the scenario uses no timed mechanisms, explicitly record `Not exercised (no timed devices in scenario)` in the audit summary.

### Check 4 — Full-Booklet & Card-Face Sanitation Gate (Fixes F3)
- **Procedure**: Scan **every** subsection of **every** Character Booklet in Section 4 (`Public Identity`, `Background`, `Relationships`, `What You Know at Game Start`, `What You Do NOT Know`, `Your Secret`, `Personal Objectives`, `Reasons to Interact & Questions to Ask`, `Permitted Concealment / Lie Note`) AND **every** `Player-Facing Card Text` quote block in Section 3.
- **Fail Conditions**:
  1. Any internal DM identifier (`C01`, `C02`, ..., `R01`, `R02`, `PC1`, or spoiler labels like `(The Killer)`) appears in player-facing text. *(In-world codes like `Room B-202` or `Line 04-00` are fine.)*
  2. Any fact whose `Earliest Release` in Table 6 is `Round 1+` or `> T_start` appears anywhere in a Character Booklet—including inside `Relationships` or `Questions to Ask`.
  3. Any `What You Do NOT Know` or `Relationships` note accidentally explains the secret or twist in parentheses (e.g., *"not realizing X secretly forwarded the phone"*).

### Check 5 — Cross-Document Fact & Timestamp Alignment (Fixes F6)
- **Procedure**: Pick every key event in Table 2 (Canonical Timeline) and cross-check its **date**, **event time**, **distinct report/print time** (if any), and **description** across: (a) DM Central Truth, (b) DM Timeline, (c) Clue Card text + DM note, (d) all Character Booklets, and (e) Final Solution.
- **Fail Condition**: Any conflicting timestamp or contradictory description across documents that is not explicitly tagged as an authorized deliberate lie (Table 6) or documented perception error in DM notes.

### Check 6 — Solvability, Lawful Access & Inference Precision (Fixes F8)
- **Procedure**: Using Table 7 (Clue-to-Solution Dependency Map), inspect every core deduction and **every quantitative threshold** (percentages, deadlines, vote counts, tolerances) cited in Section 5 (Final Solution).
- **Fail Conditions**:
  1. Any essential fact or threshold appears only in the Final Solution and is absent from all player-accessible clues.
  2. Any required clue relies on a search/action forbidden by scene rules (e.g., searching locked corridors while confined to one room) without an explicit lawful escort, proxy, or scheduled DM fallback release.
  3. Any clue is claimed to prove **continuous presence** or causation beyond what its raw text supports (e.g., a single timestamped PIN or dropped tool proves point-in-time contact, not a 15-minute continuous alibi, unless corroborated).

### Check 7 — Deliberate Lies vs. Accidental Contradictions & Red-Herring Reconciliation
- **Procedure**: Verify every false statement in Section 4 is explicitly marked in Table 6 and in the booklet's `Permitted Concealment / Lie Note` with a rebutting player-accessible clue. Verify every red herring (`R01`, `R02`) appears in the Host Guide's **Red-Herring Reconciliation Table** and its raw player-facing text remains 100% factually true under the Canonical Truth.

### Check 8 — Unique Physical Artifact Custody & Output Language Purity (Fixes F5)
- **Procedure**: Using Table 5, verify no single physical object appears in two incompatible locations at once, and distinguish **identifier**, **physical carrier**, and **digital/system state** explicitly. Verify consistent output language and punctuation throughout (e.g., no mixed-script CJK brackets inside an English package) and avoid unnecessary verbatim repetition across adjacent summary subsections.

### Check 9 — Deterministic MECE Ending Partition & Objective Scoring Audit (Fixes F7)
- **Procedure**: Paper-test the Host Guide's priority-ordered Ending Decision Tree against **all** boundary decision states:
  1. Correct accusation/action + complete reasoning/evidence;
  2. Correct accusation/action + incomplete reasoning or missing evidence;
  3. Wrong accusation targeting a named decoy suspect;
  4. Wrong accusation targeting an **unlisted innocent** player;
  5. Tied or split vote (e.g., `2–2`, `2–2–1`, `3–3`) or partial volunteer commitment (e.g., `N-1` of `N` players agree);
  6. Evidence suppression / cover-up pact combined with wrong accusation or split vote.
- **Fail Conditions**: Any decision state maps to **zero endings** (gap), maps to **two or more endings** (overlap), contradicts a clue prerequisite (e.g., clue requires 4 badges while DM allows 3 without explicit rule reconciliation), or leaves any character's personal objective unscorable under that ending.

### Check 10 — Input Contract, Cast Diversity & Non-Filler Compliance (Fixes F4)
- **Procedure**: Confirm exact compliance with `number_of_players`, `setting`, `tone`, `difficulty`, `genre_mode` (including default `realistic` when omitted), `round_count`, `special_requirements`, and clue/red-herring budgets. Verify every character satisfies all four Zero-Filler invariants (exclusive starting fact/resource, active secret, ties to >=2 players, climax lever), uses setting-grounded non-cliché names, and avoids stock plot reuse.

---

## Authoritative Repair Protocol

Whenever any check above fails:
1. Treat the **Canonical Truth & Verification Ledger (Stages 3–5)** as the single authoritative source—unless the ledger itself violates arithmetic (Checks 2–3), in which case fix the ledger **first** and propagate the corrected timestamps downstream.
2. Edit the offending clue card, character booklet, DM rule, or solution passage **directly in place** before producing the final output.
3. Re-run the failed check until it passes.
4. Append a concise **Consistency Audit Summary** at the end of Section 5 reporting the status (`PASS` or `Not exercised` for Check 3 if no timed device exists) for Checks 1–10 and briefly noting any repair performed.
