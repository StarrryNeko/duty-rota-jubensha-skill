# Unseen Blind Test T4 — Independent Evaluation & Generalization Comparison

- **Branch**: `evaluation-review`
- **Reviewer**: Project Coordinator (Role C-Helper, Independent Reviewer)
- **Date**: 2026-12-21 (Asia/Shanghai)
- **Tested Skill**: `duty-rota-jubensha v2.1` (locked commit `fb06c72`, tree `1b1d25cade5bafa7b4a84f46356767ec4ace2d39`, 7 pure Markdown files)
- **Test Artifacts**:
  - Input: `review/blind-test-T4/blind-input.md`
  - Verbatim Output: `review/blind-test-T4/blind-output.md` (`625` lines, `11,835` words, `73,461` bytes, SHA-256 `f5d9018ac76448d40548fbe3b06db81b9fd2235598a24ca54019c7b3ef2cd776`)
- **Isolation**: Fresh tool-free LLM context given strictly the 7 locked `v2.1` Skill files and `blind-input.md`. Note: Executed on an instruction-following general-purpose model (not `Qwen3.5-4B` from Q6 and not `DeepSeek-V4.1-Flash` from Role B's production run); scores must be reported with model context explicitly separated.

---

## 1. Generalization Comparison vs. Submitted Game (*The Fifth Code: Back on Duty*)

To confirm zero risk on **Component C (Unseen-Input Game — 30 Marks)**, we compare the held-out blind generation (`T4`) directly against the submitted production game (`submission/final-game/generated-game.md`):

| Dimension | Submitted Game (*The Fifth Code: Back on Duty*) | Unseen Blind Test T4 (*Cape Halcyon: Six Boots in a Five-Man Storm*) | Substantially Different? |
|---|---|---|---|
| **Setting & Scale** | 4 players, 6 rounds, decommissioned urban anomaly tower (`Chengming Building`, `22:00–04:00`) | 5 players, 5 rounds, remote sub-Antarctic coastal weather station (`Cape Halcyon Outpost`, `18:00–06:00`) | **Yes** |
| **Genre & Tone** | Supernatural rule-horror investigative suspense; solemn emotional weight | Strictly realistic, non-murder, dryly satirical dark comedy + brisk whodunit | **Yes** |
| **Central Cause & Crime** | Dead fifth officer's residual holds a supernatural seal; entity (`The Unassigned`) mimics voice to open the fifth slot | Glaciologist (`Dr. Priya Subramanian`) wipes `/HAL-06-RAW` via a 20-minute delayed local RS-485 macro to hide `+0.9°C` sensor drift before a `$4.2M` grant audit | **Yes** |
| **Duty Rota Role** | Printed 5-line inspection roster + archived 5-in/4-out evacuation register & active night challenge | Dry-erase Mess Hall watch board + Henrik's `23:00` smartphone photo exposing Priya's post-23:00 red-marker alibi forgery | **Yes** |
| **Unknown Number Role** | Synthesized voice call (`UNKNOWN NUMBER`) using retired challenge + 13 concealed prior calls | `UNREG-77`: accidental `22:15` analog yellow buoy call vs. `01:00` software-spoofed RS-485 dongle tag | **Yes** |
| **One Person Too Many Role** | Erased deceased teammate (`Xu Tingzhao`) whose sacrifice maintains the seal | Living unlogged maritime stowaway (`Declan Gallagher`, Mavis's nephew) padlocked in the Dry-Stores Loft—a completely separate cover-up | **Yes** |
| **Cast & Relationships** | 4 Grey Lamp officers (`Lin Qiaoyu`, `Gu Yichen`, `Luo Jiamu`, `Pei Da'ang`) bound by shared evacuation guilt | 5 polar crew & auditor (`Henrik Lindqvist`, `Dr. Priya Subramanian`, `Tomasz Kowalski`, `Mavis Gallagher`, `Gideon Cho`) hiding diesel skimming, brandy/cake theft, grant fraud, stowaway, and audit orders | **Yes** |
| **Ending Architecture** | Cooperative 4-anchor relief vs. 3-station purge vs. premature sign-out/failure | 5-player voting indictment with explicit statutory tie-breaker (`Gideon Cho` -> `Henrik Lindqvist` -> Deadlock) & 3-pillar reasoning check | **Yes** |

**Generalization Verdict**: **PASS (100% Distinct Scenario)** — Plot, world logic, cast, relationships, clue paths, red herrings, and ending mechanics transform completely in response to the changed input fields while keeping all three Theme Set 15 items structurally load-bearing.

---

## 2. Automated Verification Checks on `blind-output.md`

- **Sections**: 5 (`L7, L42, L179, L431, L586`) — **PASS**
- **Cards**: `12 C` (`C01–C12`, inside 5p budget `11–13`) + `2 R` (`R01–R02`, exact `hard: 2`) = `14` cards — **PASS**
- **Character Booklets**: 5 (`L433, L464, L495, L525, L555`) — **PASS**
- **Booklet ID Leaks (`C##/R##/P#/PC#`)**: `0` — **PASS**
- **Player-Facing Card Leaks**: `0` across all 14 card blocks — **PASS**
- **Anti-Cliché Banned Names**: `0` hits — **PASS**
- **Mixed-Script / CJK Leaks**: `0` — **PASS**

---

## 3. Independent Section-11 Rubric Evaluation (C / B1–B6)

| Criterion | Max | Score | Verbatim Evidence & Reasoning |
|---|---:|---:|---|
| **B1. Theme Integration** | 5 | **5.0** | All three Theme Set 15 items drive the solution. **Duty Rota** (`C01 L183–195`) + `C03` (`L248–254`) shatter Priya's forged shift alibi. **Unknown Number** (`R02 L286–293`, `C05 L306–314`, `C09 L373–378`) links the accidental `22:15` buoy ping to Priya's spoofed RS-485 macro. **One Person Too Many** (`R02 L292`, `C04 L265–271`) drives the stowaway cover-up and forces players to decouple Declan from the data wipe. |
| **B2. Constraint Satisfaction & Completeness** | 5 | **5.0** | Strictly satisfies every requested field and constraint: 5 players + 1 DM, 5 rounds, hard difficulty, realistic strictly non-supernatural non-murder climate sabotage & stowaway, all 5 named station roles, dryly satirical dark-comedy tone (*"Nobody is dead, though the coffee is deeply regrettable"*, `L111`), verifiable shift-schedule lies (Priya + Tomasz), 2 fair rebutted red herrings (`R01`, `R02`), and an explicit tie-breaking rule (`L153–157`). |
| **B3. Logical Consistency** | 7 | **6.5** | Almost spotless: `01:00:00 + 20m = 01:20:00` timed delay + `18s` execution (`C05 L308–312`) is mathematically exact; event times (`01:00–01:20`) stay cleanly distinct from print times (`02:35–02:50`); Henrik, Priya, Mavis, and Gideon's dated Day 1 -> Day 2 intervals satisfy `end + min_travel <= next_start` with zero overlaps; zero booklet leaks or culprit self-contradictions. **Minor -0.5 deduction**: Section 2 timeline lists Tomasz leaving Radio Shack at `23:55` (`L68`) with `Radio Shack <-> Telemetry Annex = 5 min` (`L58`), arriving at `00:00` (`L75`), whereas `R01` logs Tomasz's Keycard `#03` entry at `23:58:44` (`L229`)—a `1m 16s` margin discrepancy against the declared 5-minute walk. |
| **B4. Solvability & Fairness** | 5 | **5.0** | All 3 reasoning pillars (`C01/C03/C06/C07/C08` shift+keycard, `C04/C05/C09` 20m delay + RS-485 spoof, `C10/C11` selective Probe B motive) and `C12` physical linkage are grounded in player-facing cards with lawful access and explicit fallbacks. Both `R01` (`C07`+`C08`) and `R02` (`C04`+`C09`) remain 100% factually true while being fairly rebutted by player cards. |
| **B5. Playability & Engagement** | 5 | **5.0** | Every single player owns a juicy, comedy-tinged private secret (Henrik's 40L diesel cans, Priya's `+0.9°C` grant fraud, Tomasz's brandy & cake heist, Mavis's padlocked nephew, Gideon's sealed Priority Alpha audit), competing lies, and active interrogation hooks. The single-source Priority 1–4 tree (`L151–174`) handles every majority, `2–2` tie (Gideon -> Henrik -> Deadlock), and fragmented split deterministically, and the Boolean scoring matrix (`L176–183`) aligns identically with `P1–P4`. |
| **B6. Narrative Quality** | 3 | **3.0** | Sharp, witty dark-comedy prose (*"a joyless ferret in a fleece vest"*, *"boiled turnips till spring"*, `L438`, `L500`) sustained across five distinct non-boilerplate booklets and a tight, cohesive mystery arc. |
| **TOTAL** | **30** | **29.5 / 30** | **STRONG PASS — Proves genuine generalisation of locked `v2.1` Skill.** |
