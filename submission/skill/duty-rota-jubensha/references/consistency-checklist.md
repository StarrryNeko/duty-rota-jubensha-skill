# Deterministic Consistency Audit & Repair Protocol (v2.1)

Run **Checks 1–10 in order** during Stage 7 after drafting Sections 1–5. Do **not** write `PASS` for any check until you have performed the concrete verification below and repaired any failure directly in place.

---

## Ten Mandatory Checks

1. **Structural Completeness & Heading Inventory Gate (Fixes Missing Sections / Cards)**:
   - Explicitly inspect your generated headings and count:
     - All **5 sections** present (`Section 1`–`Section 5`) — no skipped Host Guide or round flow;
     - All `round_count` rounds (`Round 1`–`Round N`) present in Section 2, with every card's scheduled release round matching its `Available From` field in Section 3;
     - Exact `C`-series card count inside budget (`4p: 9–11`, `5p: 11–13`, `6p: 13–15`) AND exact `R`-series card count matching `difficulty` (`easy: 1`, `medium: 1–2`, `hard: 2`); **every `C##`/`R##` promised in Section 2 must have a real card heading in Section 3**;
     - Exact Character Booklet count in Section 4 equals `number_of_players` (no duplicate booklets, no cloned boilerplate backgrounds/questions).
   - *Repair*: Insert any missing section, round, card, or booklet directly before finalizing.

2. **Named Character-Location Interval & Travel Arithmetic (Fixes F1)**:
   - Using **character full names** (never bare `P1`–`P6` codes), list each character's factual intervals chronologically with explicit dates across midnight (`Day 1` -> `Day 2`), excluding tagged deliberate lies.
   - Verify `end_i + min_travel_time <= start_{i+1}` for every adjacent pair. Reject negative margins (e.g., `Day 2 00:00 <= Day 1 23:50`) and verify the same person is never in two rooms on the same timeline row.

3. **Timed Mechanism, Latency & Duration Arithmetic (Fixes F2)**:
   - Quote the exact trigger timestamp, delay, and logged timestamp from Section 2, Section 3, and Section 5 side by side. Verify **one** unified trigger time and `trigger_time + delay == logged_time` (across midnight if needed).
   - Never confuse **delay** with **duration**, never call a non-zero delay (e.g., 5 minutes) "immediately", and verify any claimed delayed log actually appears on a player-facing card. If no timed devices exist, record `Not exercised`.

4. **Full-Booklet & Card-Face Sanitation Gate (Fixes F3)**:
   - Read every field of every Character Booklet (`Public Identity`, `Background`, `Relationships`, `What You Know`, `What You Do NOT Know`, `Secret`, `Personal Objectives`, `Questions to Ask`, `Lie Note`) and every `Player-Facing Card Text` quote block **as a player at `T_start`**.
   - *Fail Conditions*: (a) any `C##`, `R##`, `P1`–`P6`, `PC1`–`PC6`, or spoiler role label; (b) any fact released in `Round 1+`; (c) any identity/culprit reveal inside `Personal Objectives`, `Relationships`, or `What You Do NOT Know` (neutral gaps only); (d) the culprit's own booklet contradicting itself by claiming ignorance of the crime they committed.

5. **Cross-Document Event vs. Print-Time Alignment (Fixes F6)**:
   - Cross-check every key event's date, chronological order, action time, and distinct report/print time across Section 2, Section 3, Section 4, and Section 5. Verify midnight date rollover and ensure no process duration exceeds its start-to-end window (e.g., a 10-minute timer starting at `03:58` cannot finish at `04:00`).

6. **Quote-Grounded Solvability, Lawful Access & Inference Precision (Fixes F8)**:
   - For every core deduction, quantitative threshold, and red-herring rebuttal in Section 5, cite the **exact player-facing card text** that supports it (no DM-only rebuttal lacking a player card).
   - Confirm every required clue has a **lawful in-fiction acquisition path** compatible with scene confinement rules plus an anti-soft-lock fallback.
   - Reject overstated inferences: an anonymous camera figure, port/badge log, or dropped item **never** proves a named person's continuous physical presence without corroboration.

7. **Theme Integration & Single Central Truth**:
   - Confirm Section 2, Section 3, and Section 5 share **one** identical Central Truth, Cause, Motive, and Mechanism, and that `Duty Rota`, `Unknown Number`, and `One Person Too Many` all perform functional roles (>=2 structural) with unambiguous headcount framing.

8. **Unique Artifact Custody & Language Purity (Fixes F5)**:
   - Confirm every unique physical artifact distinguishes **identifier**, **physical carrier**, and **system state** with no impossible duplication. Verify uniform English punctuation (no mixed-script CJK brackets) and trim redundant repetition in Section 5.

9. **Single-Source Priority Ending Tree & Boolean Objective Audit (Fixes F7)**:
   - Confirm the **Priority 1 -> 4 Ending Decision Tree** is the **sole** ending rule table (no conflicting secondary lookup grid).
   - Paper-test: (a) correct target + complete reasoning; (b) correct target + incomplete reasoning; (c) wrong named decoy; (d) wrong unlisted innocent; (e) tie/split vote (`2–2`, `2–2–1`, `3–3`) and partial commitment (`N-1` of `N`); (f) evidence suppression/cover-up combined with split or wrong accusation. Confirm **every** state matches **exactly one** priority rule and never conflicts with card prerequisites.
   - Verify every player's `P1/P2/P3/P4` objective score strictly obeys its observable Boolean win condition (e.g., if an ending arrests staff, an objective requiring "no staff punished" must score `FAIL`).

10. **Input Contract, Anti-Cliché Naming & Non-Filler Audit (Fixes F4)**:
    - Confirm all 8 resolved fields match `references/input-contract.md` (including default `realistic` when `genre_mode` is omitted).
    - Verify **zero** banned cliché names (`Elena`, `Rossi`, `Rostova`, `Marcus`, `Cole`, `Webb`, `Arthur`, `Bell`, `Pendelton`, `Thorne`, `Vance`, `Sterling`), distinct non-boilerplate backgrounds/questions per character, and all 4 zero-filler invariants.

---

## Authoritative Repair Rule

Fix any arithmetic error in the Canonical Ledger **first**, then edit the conflicting Section 1–5 text **directly in place** and re-verify before writing the final 10-line **Consistency Audit Summary** (listing exact section/card/booklet counts in Check 1 and `PASS` or `Not exercised` per check).
