# Canonical Truth & Verification Ledger Template (v2.0 — DM-Only Foundation)

Complete **every table below** during Stages 3–5 **before** drafting Section 3 (Clue Cards) or Section 4 (Character Booklets). Treat this ledger as the single authoritative source of truth during Stage 7 consistency repair.

---

## 1. Central Truth, Mechanism & Theme-Item Roles

- **Central Truth (1–2 sentences)**: `[Single immutable explanation of what really happened]`
- **Responsible Party / Hidden Cause**: `[Specific actor, institutional failure, or genre-consistent force]`
- **Motive / Underlying Conflict**: `[Why the incident started and why tensions peak tonight]`
- **Method / Exact Causal Sequence**: `[Step 1 (Date/Time) -> Step 2 (Date/Time) -> Step 3 (Date/Time)]`
- **Quantitative Thresholds Used in Solution** *(if any — e.g., countdown limit, battery percentage, vote quorum)*: `[List exact numbers and which player-accessible clue reveals each]`
- **Theme-Item Structural Roles (Theme Set 15)**:
  - `Duty Rota`: `[Exact functional role in chronology, shift accountability, or handoff]`
  - `Unknown Number`: `[Exact functional role in covert contact, routing, deception, or verification]`
  - `One Person Too Many`: `[Exact functional role in headcount/identity discrepancy and mid-game reinterpretation]`

---

## 2. Canonical Timeline (Action Time vs. Report/Print Time)

Record **date** alongside time whenever events cross midnight (`Day 1 23:55` -> `Day 2 00:05`). Keep **actual event time** strictly separate from **log/print/discovery time**.

| Event ID | Date & Event Time | Distinct Log / Print Time (if any) | Canonical Event | Exact Location | All Player Locations (`P1`–`Pn`) | Supporting Clue ID(s) |
|---|---|---|---|---|---|---|
| `E01` | `[Day 1 HH:MM]` | `[None / Day 1 HH:MM]` | `[Pre-game origin event]` | `[Loc]` | `P1:..., P2:..., ...` | `[C01]` |
| `E02` | `[Day 1 HH:MM]` | `[None / Day 2 HH:MM]` | `[Central triggering incident]` | `[Loc]` | `P1:..., P2:..., ...` | `[C03, C04]` |
| `E03` | `[Day 2 HH:MM]` | `[Day 2 HH:MM]` | `[Cover-up / aftermath / T_start]` | `[Loc]` | `P1:..., P2:..., ...` | `[C05]` |

---

## 3. Character-Location Interval Table (Anti-Overlap Check — F1)

List every player's **canonical factual intervals** in strict chronological order (exclude authorized deliberate lies—record those in Table 6). For every consecutive pair of rows for the same character, verify: `end_i + min_travel_time <= start_{i+1}`.

| Character | Date | Start Time | End Time | Exact Location | Min Travel to Next Loc | Next Start Time | Overlap / Travel Check (`PASS/FAIL`) |
|---|---|---|---|---|---|---|---|
| `P1` | `[Day 1]` | `[HH:MM]` | `[HH:MM]` | `[Loc A]` | `[e.g., 2 min]` | `[HH:MM]` | `PASS` |
| `P1` | `[Day 1]` | `[HH:MM]` | `[HH:MM]` | `[Loc B]` | `[e.g., 3 min]` | `[HH:MM]` | `PASS` |

---

## 4. Timed Mechanism & Latency Arithmetic Table (Anti-Math-Drift — F2)

List **every** timed device, auto-dial, call-forwarding rule, alarm, lock timer, or delayed log. Explicitly distinguish **delay** (wait before trigger/logging) from **duration** (how long the call/event lasted). If the scenario uses no timed mechanisms, write `None — no timed devices used`.

| Mechanism / Device | Trigger Time (Date + Precision) | Documented Delay / Offset | Computed Logged Time (`Trigger + Delay`) | Event Duration (Distinct from Delay) | Logged Time in Clues & Solution | Arithmetic Match (`PASS/FAIL`) |
|---|---|---|---|---|---|---|
| `[e.g., Auto-dial line]` | `[Day 2 01:37:00]` | `[+3 sec]` | `[Day 2 01:37:03]` | `[4 sec call]` | `[01:37:03]` | `PASS` |

---

## 5. Unique Physical Artifact & Identifier Custody Table (Anti-Duplication — F5)

Separate each **identifier** (code/number), its **physical carrier** (paper/card/badge/device), and its **digital/system state** so no unique physical object appears in two places simultaneously.

| Identifier / Label | Physical Carrier | Digital / System Record State | Canonical Custody & Location History (with Times) | Relevant Clue ID(s) |
|---|---|---|---|---|
| `[e.g., Staff ID #07]` | `[Laminated lapel tag — Drawer B]` | `[Biometric credential — Active on Sub-Level 3 terminal]` | `[Exact custody chain]` | `[C01, R02]` |

---

## 6. Knowledge Boundary, Release Timing & Deliberate-Lie Matrix (Anti-Leak — F3)

Every player-visible fact must declare its **source** and **earliest release round** (`<= T_start` vs. `Round k`). Nothing with `Round >= 1` may appear anywhere in Section 4 Character Booklets (including Relationships, Objectives, or Questions to Ask).

| Character | Verified Facts Known at `<= T_start` (with Source) | Explicitly Unknown Facts *(DM-Only Note — Never Explain Twist in Booklet)* | Authorized Deliberate Lie / Concealment (Tagged) | Canonical Truth Behind Lie | Rebutting Clue ID(s) |
|---|---|---|---|---|---|
| `P1` | `[Fact 1 (witnessed at HH:MM)]` | `[Fact X (discovered in Round 3)]` | `[Exact false claim or omission]` | `[True event/time]` | `[C06]` |

---

## 7. Clue-to-Solution Dependency, Access & Inference Scope Map (Anti-Soft-Lock — F8)

Every core deduction and quantitative threshold in Section 5 must be backed by at least one player-accessible clue with a **lawful in-fiction access path** (compatible with any lockdown or confinement rules) and a **fallback release** if a player refuses to cooperate.

| Solution Fact / Threshold | Required Clue(s) | Earliest Round | In-Fiction Access Authority (Compatible with Scene Rules) | Fallback Release If Player Withholds | Exact Inference Scope *(Proves vs. Does NOT Prove)* |
|---|---|---|---|---|---|
| `[Core Fact 1]` | `[C02 + C07]` | `Round 2` | `[e.g., Escorted room check / public console printout]` | `[DM Round 3 system alert / shift log printout]` | `[Proves entry at 23:48; does NOT prove continuous stay until 00:05]` |
