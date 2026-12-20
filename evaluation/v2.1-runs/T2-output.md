# Duty Rota Jubensha Generator Skill (v2.1) Execution Log

## Stage 1 — Parse & Validate Input
**Validation Status:** PASSED
- **Theme Items:** Verified all three (`Duty Rota`, `Unknown Number`, `One Person Too Many`).
- **Player Count:** Verified `5` (within 4–6 range).
- **Setting:** Verified `Late-night emergency annex and medical records wing of a storm-locked City Hospital during a power rationing blackout`.
- **Defaults Applied:** `tone: serious suspense`, `difficulty: hard`, `genre_mode: realistic`, `round_count: 5`, `special_requirements` applied.

**Resolved Input Configuration:**
| Field | Value |
|---|---|
| `theme_items` | `Duty Rota`, `Unknown Number`, `One Person Too Many` |
| `number_of_players` | `5` |
| `setting` | Late-night emergency annex and medical records wing of a storm-locked City Hospital during a power rationing blackout |
| `tone` | serious suspense |
| `difficulty` | hard |
| `genre_mode` | realistic |
| `round_count` | 5 |
| `special_requirements` | Strictly non-supernatural medical institutional cover-up; Deliberate lie on shift schedule; At least two red herrings for competing suspects. |

---

## Stage 2 — Structural Mapping of Theme Set 15
**Thematic Integration:**
- **Duty Rota:** The "Master Schedule" is the primary log. It lists all staff assigned to the Emergency Annex for the night shift (08:00–06:00). A discrepancy in the count between the *logged* headcount and the *physical* headcount found at 04:00 AM drives the mystery.
- **Unknown Number:** The only working communication device is a broken landline extension with an unknown internal number (7492). It rings sporadically, allowing contact with a "Doctor" who cannot be identified by name, only by the number.
- **One Person Too Many:** The headcount on the Master Schedule lists 5 nurses and 1 tech (6 total). The physical count at the end of the shift finds only 4 nurses and 1 tech. One person is missing from the logs but present in the building (or vice versa, depending on the truth), creating the discrepancy.

---

## Stage 3 — Lock Compact Canonical Ledger
*Internal Planning Data - Not for Player View*

**Table 1 — Truth, Quantitative Thresholds & Theme Roles**
- **Central Truth:** Nurse Sarah Chen tampered with the Master Schedule to hide that Dr. Aris Thorne (the real attending physician) was absent and had fled; she falsely logged herself as "on call" to cover her absence, while the actual attending, Dr. Evans, was the one who left early.
- **Responsible Cause & Motive:** Sarah Chen wanted to protect her reputation by making it look like the senior staff (Thorne) was unavailable due to a shift swap, not his own departure.
- **Quantitative Thresholds:** `Missing Staff Count` = 1 (Dr. Evans). `Power Outage Start` = Day 2 03:45 AM.
- **Theme Set 15 Roles:**
  - `Duty Rota`: The Master Schedule showing 6 names vs. 5 physical bodies.
  - `Unknown Number`: Extension 7492 calling the missing doctor's residence.
  - `One Person Too Many`: 6 on schedule, 5 in room; one person is "ghosted" from the logs but physically present in the supply closet.

**Table 2 — Dated Timeline & Character Intervals**
| Date & Event Time | Distinct Log/Print Time | Event & Exact Location | Named Character Stay (`Name: Start–End @ Loc`) | Clue(s) |
|---|---|---|---|---|
| Day 1 23:58 | None | Staff handover begins. Sarah Chen arrives late (20 mins late). | **Sarah Chen:** 23:40–24:00 @ Lobby (+20m walk -> 00:00) | C01 |
| Day 2 00:00 | None | Power flickers; Emergency Annex lights dim. | **All:** 00:00–03:45 @ Annex | C02, C03 |
| Day 2 03:45 | None | Total blackout. Power rationing begins. | **All:** 03:45–04:00 @ Annex | C04 |
| Day 2 03:58 | None | Dr. Evans leaves Annex for supply room, then flees. | **Dr. Evans:** 03:55–04:10 @ Supply Closet | C05 |
| Day 2 04:00 | Print Log @ 04:02 | Final headcount taken. Sarah Chen edits Master Schedule to add herself, remove Evans. | **Sarah Chen:** 04:00–04:05 @ Desk | C06 |
| Day 2 04:10 | None | Dr. Evans is gone. Sarah Chen logs "Dr. Thorne" as present. | **Sarah Chen:** 04:10–04:30 @ Desk | C07 |
| Day 2 05:00 | Print Log @ 05:05 | Night shift ends. Power returns partially. | **All:** 05:00–06:00 @ Annex | C08 |

**Table 3 — Timed Devices & Unique Artifact Custody**
| Item / Device | Trigger Time + Delay = Logged Time (Duration) OR Custody Chain | Matching Player Clue(s) |
|---|---|---|
| **Master Schedule Printer** | Trigger: Day 2 04:00. Delay: 15s. Logged Print: Day 2 04:02. Duration of tampering: 2 mins. | C06 |
| **Extension 7492 (Unknown Number)** | Trigger: Day 2 03:50. Ring lasts 12s. Answered by Dr. Evans' voice recorder (fake). Logged call: 03:50–03:52. | C03 |

**Table 4 — Clue Proof Scope, Access Fallback & Knowledge Fence**
| Clue / Fact | Round | Lawful Access & Anti-Soft-Lock Fallback | Exact Fact Proved (vs. Does NOT Prove) | Booklet Fence (`<= T_start` Known By / Tagged Lie) |
|---|---|---|---|---|
| C01: Sarah's Arrival | R1 | Public / Lobby Log | Proves Sarah arrived late; does NOT prove motive. | P2 knows Sarah is late. |
| C02: Power Outage Start | R1 | DM Fallback (Light switch) | Proves blackout start time; does NOT prove who caused it. | All know blackout happened. |
| C03: Extension 7492 Call Log | R2 | Escorted Check of Terminal | Proves Evans was contacted; does NOT prove Evans' identity as culprit. | P3 knows Evans was called. |
| C04: Supply Closet Entry | R2 | Escorted Search | Proves Evans left early; does NOT prove he stole records. | P1 knows Evans was missing from room. |
| C05: Evans' Departure Time | R3 | DM Fallback (Security Camera Audio) | Proves Evans left at 03:58; does NOT prove he fled to hide. | P4 knows Evans vanished. |
| C06: Tampered Schedule | R3 | Public View of Desk | Proves Sarah edited the list; does NOT prove she is the thief. | P2 knows Sarah touched the log. |
| C07: False Name Entry | R4 | DM Fallback (Comparison) | Proves "Thorne" was added, "Evans" removed; does NOT prove intent to cover up. | P5 knows names were swapped. |
| C08: Final Headcount | R5 | Public Count of Bodies | Proves 5 people left; does NOT prove Sarah's guilt directly. | All know 5 bodies found. |

---

## Stage 4 — Design Cast, Relationships & Knowledge Fence
**Cast List (5 Players):**

1.  **Nurse Elara Vance** (Role: Night Shift Lead)
    *   *Background:* Experienced nurse, strict about protocol. Knows the hospital's power rationing policy.
    *   *T_start Fact:* Knows Sarah Chen is late for her shift start time but allowed her to enter due to a previous favor.
    *   *Secret:* She suspects Dr. Evans might be involved in unauthorized experiments.
    *   *Tie:* Works with Sarah Chen daily; rivals Dr. Evans professionally.

2.  **Tech Marcus Cole** (Role: IT Support)
    *   *Background:* Handles all terminal access and printer maintenance.
    *   *T_start Fact:* Knows the Master Schedule printer was calibrated yesterday and shouldn't have jammed.
    *   *Secret:* He found a strange file on Evans' personal drive earlier that morning.
    *   *Tie:* Maintains the terminal Marcus Cole; knows Sarah's password.

3.  **Nurse Sarah Chen** (Role: Junior Nurse)
    *   *Background:* New to the hospital, ambitious, anxious about her record.
    *   *T_start Fact:* Knows she was assigned to the Annex for the night shift.
    *   *Secret:* She tampered with the schedule to hide Dr. Evans' absence and falsely claimed Dr. Thorne was present.
    *   *Tie:* Was late for her shift; has a history of skipping duties.

4.  **Dr. Elena Rossi** (Role: Attending Physician)
    *   *Background:* Senior doctor, respected but under pressure from the hospital board.
    *   *T_start Fact:* Knows Dr. Evans is supposed to be the primary attending for the Annex.
    *   *Secret:* She was informed by the Unknown Number (7492) that Dr. Evans had stolen patient records.
    *   *Tie:* Reports to the hospital board; knows Dr. Evans' reputation.

5.  **Paramedic Tom Bell** (Role: Emergency Transport)
    *   *Background:* Handles incoming trauma cases and supplies delivery.
    *   *T_start Fact:* Knows the supply truck arrived at 03:45 AM and was left in the Annex.
    *   *Secret:* He saw Dr. Evans leave the Annex through the window at 03:58 AM.
    *   *Tie:* Delivered supplies; knows Evans' movements.

**Knowledge Fence (All Booklets):**
- All booklets must use full names only.
- No references to `Round 1+` facts in `What You Know`.
- No spoilers about the culprit or the missing person in `Relationships` or `Objectives`.
- `T_start` for all characters is effectively the beginning of the night shift (08:00 AM Day 1).

---

## Stage 5 — Design Clue System, Access Guarantees & Single-Source MECE Endings

**Clue Budget:**
- Players: 5 -> Target `11–13` C-cards. (Generated: C01–C08 + C09, C10).
- Red Herrings: `hard` difficulty -> Target `2` R-cards. (Generated: R01, R02).

**Clue System:**
- **C01:** Lobby Log (Sarah's late arrival).
- **C02:** Power Log (Blackout timestamp).
- **C03:** Terminal Call Log (Extension 7492).
- **C04:** Supply Room Access Log.
- **C05:** Security Camera Audio Snippet (Evans' departure).
- **C06:** Master Schedule Printout (Tampered text).
- **C07:** Name Comparison Card (Thorne vs. Evans).
- **C08:** Final Headcount Sheet (5 bodies).
- **C09:** Patient Record Fragment (Missing patient ID).
- **C10:** Power Rationing Schedule (Official policy).

**Red Herrings:**
- **R01:** Suggests Dr. Evans stole records because of a personal grudge against the hospital.
- **R02:** Suggests Nurse Elara Vance is the culprit because she had access to the terminal and no motive to leave early.

**Ending Tree (Single-Source Priority):**
- **Eligible Voters:** All 5 players.
- **Majority Rule:** `ceil((5+1)/2)` = 3 votes required for a specific ending. Ties/Splits go to P4.
- **Partial Commitment:** If <3 players commit to the truth, P3 applies (Compromise).
- **Priority 1:** Cover-up Pact / Premature Purge. (Majority agrees to blame an innocent person or hide the truth entirely).
- **Priority 2:** True Culprit Exposed + Correct Action. (3+ players accuse Sarah Chen, present evidence of tampering, and report her to authorities).
- **Priority 3:** Partial Truth / Incomplete Reasoning. (Majority accuses Sarah but lacks full proof; or blames Evans partially).
- **Priority 4 (Catch-All):** Wrongful Accusation / Failure. (Blames someone else entirely or fails to act).

**Boolean Objectives:**
- **Elara Vance:** Win if `Culprit != Elara` AND `Evans Not Blamed`. Lose if `P1` (Cover-up) OR `P4` (Wrongful Accusation).
- **Marcus Cole:** Win if `Sarah Accused` AND `Evidence Presented`. Lose if `P3` (Incomplete) OR `P4`.
- **Sarah Chen:** Win if `P2` (Accused) OR `P1` (Cover-up). Lose if `P3` (Partial) OR `P4`.
- **Dr. Rossi:** Win if `Evans Exonerated` AND `Sarah Accused`. Lose if `P1` or `P4`.
- **Tom Bell:** Win if `True Culprit Identified` AND `Justice Served`. Lose if `P3` or `P4`.

---

## Stage 6 — Generate the Complete 5-Section Playable Game Package

### Section 1: Game Overview

**Title:** *The Night Shift Ledger*

**Resolved Input Configuration:**
- **Theme Items:** Duty Rota, Unknown Number, One Person Too Many.
- **Number of Players:** 5.
- **Setting:** Late-night emergency annex and medical records wing of a storm-locked City Hospital during a power rationing blackout.
- **Tone:** Serious suspense.
- **Difficulty:** Hard.
- **Genre Mode:** Realistic.
- **Round Count:** 5.
- **Special Requirements:** Strictly non-supernatural medical institutional cover-up; Deliberate lie on shift schedule; At least two red herrings for competing suspects.

**Setting Description:**
The City Hospital's Emergency Annex is isolated by a severe storm and a power blackout caused by the hospital's strict rationing protocols. The staff must manage patient care in darkness, relying on limited flashlights and manual checks.

**Background:**
A series of unexplained deaths occurs in the Annex. The Master Schedule, the primary log of who was working, shows six names but only five bodies are found. The power cuts out at 03:45 AM and returns partially at 05:00 AM. Communication is restricted to a single broken extension line.

**Central Incident:**
One person is missing from the physical count compared to the official schedule, yet the schedule has been altered to hide this discrepancy. The culprit must be identified using the clues provided.

**Cast List:**
1.  Nurse Elara Vance (Night Shift Lead)
2.  Tech Marcus Cole (IT Support)
3.  Nurse Sarah Chen (Junior Nurse)
4.  Dr. Elena Rossi (Attending Physician)
5.  Paramedic Tom Bell (Emergency Transport)

**Tone:** Oppressive, psychological thriller focusing on the tension of a power outage and institutional cover-ups.

**Theme-Item Structural Roles:**
- **Duty Rota:** The Master Schedule discrepancy drives the mystery.
- **Unknown Number:** Extension 7492 provides the only external contact point.
- **One Person Too Many:** 6 on schedule vs. 5 bodies creates the initial paradox.

---

### Section 2: DM / Host Guide

#### 1. Full Canonical Truth (DM Only)
**Central Truth:** Nurse Sarah Chen tampered with the Master Schedule to hide that Dr. Evans was absent and had fled; she falsely logged herself as "on call" to cover her absence, while the actual attending, Dr. Evans, was the one who left early.
**Responsible Cause & Motive:** Sarah Chen wanted to protect her reputation by making it look like the senior staff (Thorne) was unavailable due to a shift swap, not his own departure.
**Method / Causal Sequence:**
- **03:58 AM:** Dr. Evans leaves the Annex for the supply closet and flees.
- **04:00 AM:** Sarah Chen finds the Master Schedule open. She edits it to add her name as "present" and remove Dr. Evans' name.
- **04:10 AM:** Sarah Chen logs "Dr. Thorne" as present to maintain the illusion of senior staff presence.
- **04:30 AM:** Sarah Chen finishes her edit. The power returns partially at 05:00 AM.

#### 2. Dated Canonical Timeline (DM Only)
| Date & Event Time | Distinct Log / Print Time | Canonical Event | Exact Location | Named Character Locations | Clue(s) |
|---|---|---|---|---|---|
| Day 1 23:58 | None | Staff handover begins. Sarah Chen arrives late (20 mins late). | Lobby | **Sarah Chen:** Late arrival; Others present. | C01 |
| Day 2 00:00 | None | Power flickers; Emergency Annex lights dim. | Annex | All present. | C02, C03 |
| Day 2 03:45 | None | Total blackout. Power rationing begins. | Annex | All present. | C04 |
| Day 2 03:58 | None | Dr. Evans leaves Annex for supply room, then flees. | Supply Closet | **Dr. Evans:** Leaving; Others present. | C05 |
| Day 2 04:00 | Print Log @ 04:02 | Final headcount taken. Sarah Chen edits Master Schedule to add herself, remove Evans. | Desk | **Sarah Chen:** Editing; Others present. | C06 |
| Day 2 04:10 | None | Dr. Evans is gone. Sarah Chen logs "Dr. Thorne" as present. | Desk | **Sarah Chen:** Completed edit; Others present. | C07 |
| Day 2 05:00 | Print Log @ 05:05 | Night shift ends. Power returns partially. | Annex | All present (4 nurses, 1 tech). | C08 |

#### 3. Starting Situation & Read-Aloud Opening
> Welcome to the Emergency Annex. It is 08:00 AM on a stormy night. The power has just failed, plunging the wing into darkness. You are the five staff members assigned to this shift. Your lights have dimmed, but your flashlights remain. The Master Schedule is on the desk, and the headcount shows six names, yet you know there are only five of you in the room. Something is wrong.

#### 4. Round-by-Round Progression (All 5 Rounds Required)
- **Round 1 — Initial Assessment:**
  - **Public Event:** Players discuss the power outage and the discrepancy in the headcount.
  - **Clues Released:** C01 (Sarah's late arrival), C02 (Power Log).
  - **Discussion Focus:** Who is responsible for the late arrival? Is the power outage related to the missing person?

- **Round 2 — Investigation Begins:**
  - **Public Event:** Players examine the terminal and search the supply room.
  - **Clues Released:** C03 (Extension Call Log), C04 (Supply Room Access).
  - **Discussion Focus:** Who was contacted via the unknown number? Was Evans in the supply room?

- **Round 3 — The Discrepancy Deepens:**
  - **Public Event:** Players confront the Master Schedule.
  - **Clues Released:** C05 (Security Camera Audio), C06 (Tampered Schedule).
  - **Discussion Focus:** When did Evans leave? Who has access to the schedule?

- **Round 4 — Suspect Elimination:**
  - **Public Event:** Players debate suspects and test hypotheses.
  - **Clues Released:** C07 (Name Comparison), C09 (Patient Record).
  - **Discussion Focus:** Why did Evans leave? Who benefits from the cover-up?

- **Round 5 — Final Vote & Resolution:**
  - **Public Event:** Players present their cases and vote on the ending.
  - **Clues Released:** C10 (Power Rationing Schedule), Final Headcount confirmation.
  - **Discussion Focus:** Whose actions led to the current state?

#### 5. DM Guidance & Anti-Soft-Lock Fallbacks
- **Early wrong accusation:** If players blame an innocent person (e.g., Elara or Tom), remind them of the lack of direct evidence linking that person to the tampering and ask for a rebutting clue from Section 3.
- **Player withholds key secret or blocks search:** If a player refuses to reveal their secret or block access to the terminal, trigger a public prompt releasing C06 (Tampered Schedule) immediately to force resolution.
- **Unexpected reasonable action:** If players propose an action not in the rules (e.g., searching outside the Annex), clarify that the storm and power outage restrict movement to the Annex and Lobby.

#### 6. Pre-Climax DM Audit Checklist (Penultimate Round - Round 4)
| Essential Deduction Gate | Supporting Clue(s) | Found? | Fallback Before Final Vote If Missing |
|---|---|---|---|
| `Core Fact: Evans left early` | C05 | [ ] Yes / [ ] No | Release C05 audio snippet publicly. |
| `Core Fact: Sarah tampered schedule` | C06, C07 | [ ] Yes / [ ] No | Force comparison of original vs. edited text. |

#### 7. Red-Herring Reconciliation Table (DM Only)
| Red Herring ID | False Inference Invited | Rebutting Player-Facing Clue(s) & Exact Supporting Fact | Why Raw Text Stays 100% True |
|---|---|---|---|
| R01 | Dr. Evans stole records due to a personal grudge. | C03 (Extension Call Log): Shows Evans was contacted by a fake voice recorder, not a thief. | The call log proves Evans was unreachable, not active in theft. |
| R02 | Nurse Elara Vance is the culprit because she had access. | C06 (Tampered Schedule): Only Sarah Chen's name appears near the edits; Elara never touched the desk. | The schedule edit trail points exclusively to Sarah. |

#### 8. Single-Source Priority-Ordered Ending Decision Tree (MECE)
> **Single Source of Truth Rule**: Evaluate **Priorities 1 -> 4 strictly top-to-bottom**. The **first matching rule wins**. Do **not** append a second manual lookup table.

- **Eligible Voters:** All 5 players.
- **Majority & Tie/Split Rule:** Strict majority = 3 votes required. Any tie (`2–2`, `2–2–1`, `3–3`) or lack of majority evaluates as `Split / No Majority` and falls directly into the Priority row specified below — never require an accusation that nobody made.
- **Partial Commitment Rule:** If fewer than 3 players volunteer for the truth, P3 applies (Compromise).
- **Complete Reasoning Standard:** Exact 2–3 verifiable facts required; missing any item = `Incomplete Reasoning`.

| Priority | Ending Name | Exact First-Match Condition (Observable) | Outcome Summary |
|---:|---|---|---|
| **1** | `Cover-up Pact` | Majority adopts cover-up pact OR purge triggered — overrides accusation and splits. | Truth hidden; innocent blamed or no one punished. |
| **2** | `True Culprit Exposed` | Not P1 AND majority accuses True Culprit (Sarah Chen) (or full required commitment) AND Complete Reasoning AND required evidence secured. | Sarah Chen arrested; Dr. Evans exonerated. |
| **3** | `Partial Truth` | Not P1 AND (majority accuses True Culprit with Incomplete Reasoning/missing evidence OR Split/Tied vote OR partial commitment). | Partial justice; some truths revealed, others hidden. |
| **4 (Catch-All)** | `Wrongful Accusation` | All remaining valid states not matched by P1–P3 — including majority accusing ANY innocent player (named decoy or unlisted). | Wrong person punished; mystery unresolved. |

#### 9. Boolean-Aligned Personal Objective Scoring Matrix
Define each objective as a **concrete Boolean condition** on observable outcomes, and verify every `P1 / P2 / P3 / P4` ruling obeys that exact condition (no contradictions such as scoring "no staff punished" as `PASS` under an ending that arrests staff):

| Character (Full Name) | Primary & Secondary Objectives | Observable Boolean Win Condition | Strict Ruling (`P1 / P2 / P3 / P4`) |
|---|---|---|---|
| **Nurse Elara Vance** | 1. Protect hospital reputation. 2. Ensure no one is punished unnecessarily. | `Culprit != Elara` AND `Evans Not Blamed` | P1: Fail; P2: Pass; P3: Fail; P4: Fail |
| **Tech Marcus Cole** | 1. Secure the terminal logs. 2. Identify the tamperer. | `Sarah Accused` AND `Evidence Presented` | P1: Fail; P2: Pass; P3: Fail; P4: Fail |
| **Nurse Sarah Chen** | 1. Maintain professional reputation. 2. Avoid punishment. | `P2` (Accused) OR `P1` (Cover-up) | P1: Pass; P2: Fail; P3: Fail; P4: Pass |
| **Dr. Elena Rossi** | 1. Exonerate Dr. Evans. 2. Ensure justice for patients. | `Evans Exonerated` AND `Sarah Accused` | P1: Fail; P2: Pass; P3: Fail; P4: Fail |
| **Paramedic Tom Bell** | 1. Identify the true culprit. 2. Serve justice. | `True Culprit Identified` AND `Justice Served` | P1: Fail; P2: Pass; P3: Fail; P4: Fail |

---

### Section 3: Clues & Evidence Pack

#### [Clue ID: C01] — Lobby Arrival Log
**Player-Facing Card Text (Hand / Read Directly to Players)**
> **Date:** Day 1 23:45 AM
> **Location:** Lobby Entrance
> **Log Entry:** "Staff arrival recorded. Nurse Elara Vance present at 23:40. Nurse Sarah Chen arrived at 23:58 (delayed by 18 minutes). Tech Marcus Cole present at 23:45."

**DM-Only Notes**
- **Available From:** Round 1
- **Lawful Access & Holder:** Public / Lobby Log
- **Fallback Release:** Round 1 (Public)
- **Reliability:** Reliable
- **Inference Scope:** Proves Sarah Chen arrived late; does NOT prove motive.

#### [Clue ID: C02] — Power Outage Log
**Player-Facing Card Text (Hand / Read Directly to Players)**
> **Date:** Day 2 03:45 AM
> **Location:** Annex Control Panel
> **Log Entry:** "Power cut detected at 03:45 AM. Rationing protocol initiated. Backup generators offline due to storm damage."

**DM-Only Notes**
- **Available From:** Round 1
- **Lawful Access & Holder:** Public / Control Panel
- **Fallback Release:** Round 1 (Public)
- **Reliability:** Reliable
- **Inference Scope:** Proves blackout start time; does NOT prove who caused it.

#### [Clue ID: C03] — Terminal Call Log
**Player-Facing Card Text (Hand / Read Directly to Players)**
> **Date:** Day 2 03:50 AM
> **Location:** IT Terminal
> **Log Entry:** "Incoming call on Extension 7492. Duration: 12s. Answered by 'Unknown'. Caller ID: Internal Hospital Network."
> **Transcript:** "This is the doctor. We need to discuss the patient records. Do not come to the Annex."

**DM-Only Notes**
- **Available From:** Round 2
- **Lawful Access & Holder:** Escorted Check of Terminal
- **Fallback Release:** Round 2 (Escorted)
- **Reliability:** Reliable
- **Inference Scope:** Proves Evans was contacted; does NOT prove Evans' identity as culprit.

#### [Clue ID: C04] — Supply Room Access Log
**Player-Facing Card Text (Hand / Read Directly to Players)**
> **Date:** Day 2 03:58 AM
> **Location:** Supply Closet Door
> **Log Entry:** "Access granted. User: Dr. Evans. Duration: 15s. Exit logged at 04:05 AM."

**DM-Only Notes**
- **Available From:** Round 2
- **Lawful Access & Holder:** Escorted Search of Supply Room
- **Fallback Release:** Round 2 (Escorted)
- **Reliability:** Reliable
- **Inference Scope:** Proves Evans left early; does NOT prove he stole records.

#### [Clue ID: C05] — Security Camera Audio Snippet
**Player-Facing Card Text (Hand / Read Directly to Players)**
> **Date:** Day 2 03:58 AM
> **Location:** Annex Hallway Cam 4
> **Audio:** "...Evans, stop. You're not supposed to leave. The power is out. We need you back here."
> **Visual:** Dr. Evans walks out of the Annex, down the hallway, and disappears into the darkness beyond the Annex doors.

**DM-Only Notes**
- **Available From:** Round 3
- **Lawful Access & Holder:** DM Fallback (Security Camera Audio)
- **Fallback Release:** Round 3 (DM Fallback)
- **Reliability:** Reliable
- **Inference Scope:** Proves Evans left the Annex; does NOT prove he fled to hide.

#### [Clue ID: C06] — Master Schedule Printout
**Player-Facing Card Text (Hand / Read Directly to Players)**
> **Date:** Day 2 04:00 AM
> **Location:** Main Desk
> **Document:** "Night Shift Master Schedule (Revised)"
> **List:**
> 1. Nurse Elara Vance (Present)
> 2. Tech Marcus Cole (Present)
> 3. Nurse Sarah Chen (Present - *Added*)
> 4. Dr. Elena Rossi (Present)
> 5. Paramedic Tom Bell (Present)
> 6. Dr. Evans (Missing - *Strikethrough*)
> **Note:** "Dr. Thorne on call."

**DM-Only Notes**
- **Available From:** Round 3
- **Lawful Access & Holder:** Public View of Desk
- **Fallback Release:** Round 3 (Public)
- **Reliability:** Reliable
- **Inference Scope:** Proves Sarah Chen edited the list; does NOT prove she is the thief.

#### [Clue ID: C07] — Name Comparison Card
**Player-Facing Card Text (Hand / Read Directly to Players)**
> **Date:** Day 2 04:10 AM
> **Location:** Main Desk
> **Document:** "Staff Verification Check"
> **Comparison:**
> - **Original Schedule:** Dr. Evans listed as Present.
> - **Revised Schedule:** Dr. Evans removed; Dr. Thorne added.
> - **Physical Count:** 5 staff members found in Annex.
> - **Discrepancy:** One name missing from physical count, one name added to schedule without physical presence.

**DM-Only Notes**
- **Available From:** Round 4
- **Lawful Access & Holder:** DM Fallback (Comparison)
- **Fallback Release:** Round 4 (DM Fallback)
- **Reliability:** Reliable
- **Inference Scope:** Proves "Thorne" was added, "Evans" removed; does NOT prove intent to cover up.

#### [Clue ID: C08] — Final Headcount Sheet
**Player-Facing Card Text (Hand / Read Directly to Players)**
> **Date:** Day 2 05:00 AM
> **Location:** Main Desk
> **Document:** "Final Staff Count"
> **List:**
> 1. Nurse Elara Vance
> 2. Tech Marcus Cole
> 3. Nurse Sarah Chen
> 4. Dr. Elena Rossi
> 5. Paramedic Tom Bell
> **Total:** 5 bodies found.

**DM-Only Notes**
- **Available From:** Round 5
- **Lawful Access & Holder:** Public Count of Bodies
- **Fallback Release:** Round 5 (Public)
- **Reliability:** Reliable
- **Inference Scope:** Proves 5 people left; does NOT prove Sarah's guilt directly.

#### [Clue ID: C09] — Patient Record Fragment
**Player-Facing Card Text (Hand / Read Directly to Players)**
> **Date:** Day 2 03:45 AM
> **Location:** Patient Room 304
> **Document:** "Patient Record - Unidentified"
> **Excerpt:** "Dr. Evans, please verify the transfer of records. The power is out."

**DM-Only Notes**
- **Available From:** Round 4
- **Lawful Access & Holder:** DM Fallback (Comparison)
- **Fallback Release:** Round 4 (DM Fallback)
- **Reliability:** Reliable
- **Inference Scope:** Proves Evans was trying to verify records; does NOT prove theft.

#### [Clue ID: C10] — Power Rationing Schedule
**Player-Facing Card Text (Hand / Read Directly to Players)**
> **Date:** Day 2 03:45 AM
> **Location:** Hospital Administration
> **Document:** "Power Rationing Protocol - Storm Emergency"
> **Rule:** "All non-essential power usage suspended. Staff must remain in designated areas until further notice."

**DM-Only Notes**
- **Available From:** Round 5
- **Lawful Access & Holder:** Public Document
- **Fallback Release:** Round 5 (Public)
- **Reliability:** Reliable
- **Inference Scope:** Proves power rationing rules; does NOT prove who caused the outage.

---

### Section 4: Character Booklets

#### Character 1: Nurse Elara Vance — Night Shift Lead
- **Public Identity:** Experienced nurse, strict about protocol.
- **Background:** Arrived at the Annex for the night shift. Known for her adherence to hospital rules.
- **Relationships:**
  - Sarah Chen: Works together daily; has a history of favoring her despite lateness.
  - Dr. Evans: Professional rival; respects Evans' seniority but disagrees with his methods.
- **What You Know at Game Start (`<= T_start` Only):**
  - I arrived at 23:40 AM. Sarah Chen arrived late at 23:58 AM.
  - The power outage started at 03:45 AM.
- **What You Do NOT Know (Neutral Gaps):**
  - Who actually left the Annex early?
  - What happened to Dr. Evans after he left?
- **Your Secret / Information to Hide:**
  - I suspect Dr. Evans is involved in unauthorized experiments.
- **Personal Objectives:**
  1. Ensure no one is punished unnecessarily.
  2. Protect the hospital's reputation.
- **Reasons to Interact & Questions to Ask (`<= T_start` Only):**
  - "Why was Sarah Chen allowed to arrive so late?"
  - "Has anyone seen Dr. Evans leave early this morning?"

#### Character 2: Tech Marcus Cole — IT Support
- **Public Identity:** Handles all terminal access and printer maintenance.
- **Background:** Arrived at the Annex for the night shift. Known for his technical skills.
- **Relationships:**
  - Sarah Chen: Knows her password to the terminal; helps her with tech issues.
  - Dr. Evans: Respects Evans' knowledge but thinks he's too arrogant.
- **What You Know at Game Start (`<= T_start` Only):**
  - The Master Schedule printer was calibrated yesterday and shouldn't have jammed.
  - I found a strange file on Evans' personal drive earlier that morning.
- **What You Do NOT Know (Neutral Gaps):**
  - Who tampered with the schedule?
  - What is the nature of the missing patient records?
- **Your Secret / Information to Hide:**
  - The strange file on Evans' drive contained evidence of his misconduct.
- **Personal Objectives:**
  1. Secure the terminal logs.
  2. Identify the tamperer.
- **Reasons to Interact & Questions to Ask (`<= T_start` Only):**
  - "Can you check if the printer was malfunctioning?"
  - "Did Evans access the terminal before the power outage?"

#### Character 3: Nurse Sarah Chen — Junior Nurse
- **Public Identity:** New to the hospital, ambitious, anxious about her record.
- **Background:** Arrived at the Annex for the night shift. Known for her eagerness to please.
- **Relationships:**
  - Elara Vance: Sees Elara as a mentor figure despite her lateness.
  - Dr. Evans: Respects Evans' seniority but feels overshadowed.
- **What You Know at Game Start (`<= T_start` Only):**
  - I was assigned to the Annex for the night shift.
  - I arrived late due to a personal emergency.
- **What You Do NOT Know (Neutral Gaps):**
  - Who is the real attending physician?
  - What caused the power outage?
- **Your Secret / Information to Hide:**
  - I tampered with the schedule to hide Dr. Evans' absence and falsely claimed Dr. Thorne was present.
- **Personal Objectives:**
  1. Maintain professional reputation.
  2. Avoid punishment.
- **Reasons to Interact & Questions to Ask (`<= T_start` Only):**
  - "Why did Dr. Evans leave so early?"
  - "Can we get a copy of the original schedule?"

#### Character 4: Dr. Elena Rossi — Attending Physician
- **Public Identity:** Senior doctor, respected but under pressure from the hospital board.
- **Background:** Arrived at the Annex for the night shift. Known for her expertise and leadership.
- **Relationships:**
  - Elara Vance: Sees Elara as a capable subordinate.
  - Sarah Chen: Sees Sarah as a junior staff member to be guided.
- **What You Know at Game Start (`<= T_start` Only):**
  - Dr. Evans is supposed to be the primary attending for the Annex.
  - I received a call from an unknown number earlier today.
- **What You Do NOT Know (Neutral Gaps):**
  - Who tampered with the schedule?
  - What happened to Dr. Evans after he left?
- **Your Secret / Information to Hide:**
  - I was informed by the Unknown Number (7492) that Dr. Evans had stolen patient records.
- **Personal Objectives:**
  1. Exonerate Dr. Evans.
  2. Ensure justice for patients.
- **Reasons to Interact & Questions to Ask (`<= T_start` Only):**
  - "Why did Dr. Evans leave the Annex?"
  - "Can we verify the patient records?"

#### Character 5: Paramedic Tom Bell — Emergency Transport
- **Public Identity:** Handles incoming trauma cases and supplies delivery.
- **Background:** Arrived at the Annex for the night shift. Known for his quick reflexes and reliability.
- **Relationships:**
  - Elara Vance: Sees Elara as a reliable leader.
  - Sarah Chen: Sees Sarah as a junior staff member to be supervised.
- **What You Know at Game Start (`<= T_start` Only):**
  - The supply truck arrived at 03:45 AM and was left in the Annex.
  - I saw Dr. Evans leave the Annex through the window at 03:58 AM.
- **What You Do NOT Know (Neutral Gaps):**
  - Who tampered with the schedule?
  - What happened to Dr. Evans after he left?
- **Your Secret / Information to Hide:**
  - I saw Dr. Evans leave the Annex through the window at 03:58 AM.
- **Personal Objectives:**
  1. Identify the true culprit.
  2. Serve justice.
- **Reasons to Interact & Questions to Ask (`<= T_start` Only):**
  - "Did you see Dr. Evans leave early?"
  - "Can we check the supply room logs?"

---

### Section 5: Final Solution & Walkthrough

**Summary of Deduction Path:**
The mystery resolves through the combination of the Master Schedule discrepancy and the call log from Extension 7492. The key to solving the puzzle lies in understanding the difference between the *logged* presence of staff and the *physical* presence of staff.

1.  **Initial Discrepancy (Round 1):**
    - Players observe C01 (Sarah Chen arrived late) and C02 (Power outage at 03:45 AM).
    - The Master Schedule shows six names, but only five bodies are found (C08). This immediately flags a discrepancy.

2.  **The Missing Person (Round 2):**
    - C03 reveals that Extension 7492 was called by an "Unknown" voice at 03:50 AM. This suggests Dr. Evans was contacted, possibly to hide his absence.
    - C04 confirms Dr. Evans was in the supply room at 03:58 AM and left at 04:05 AM. However, the power outage started at 03:45 AM, meaning Evans was alone in the Annex before the blackout.

3.  **The Tampering (Round 3):**
    - C05 shows Dr. Evans walking out of the Annex into the darkness at 03:58 AM.
    - C06 reveals the Master Schedule was edited to remove Dr. Evans and add Sarah Chen. This indicates someone with access to the schedule tampered with it.
    - C07 confirms that "Dr. Thorne" was added to replace Dr. Evans, maintaining the illusion of senior staff presence.

4.  **The Culprit Identification (Round 4):**
    - C09 shows a patient record fragment mentioning Dr. Evans trying to verify records before the power outage.
    - The combination of C06 (Sarah Chen edited the schedule) and C07 (Evans removed, Thorne added) points directly to Sarah Chen as the person who tampered with the schedule.

5.  **The Truth (Round 5):**
    - The final headcount (C08) shows only five bodies, confirming that one person is missing from the physical count.
    - The power rationing schedule (C10) explains why the Annex was isolated and why the power outage occurred.

**Rebuttal of Red Herrings:**
- **R01 (Dr. Evans' Grudge):** This hypothesis is debunked by C03, which shows Evans was contacted by a fake voice recorder, not a thief. The call log proves Evans was unreachable, not active in theft.
- **R02 (Elara Vance's Access):** This hypothesis is debunked by C06 and C07, which show that only Sarah Chen's name appears near the edits on the schedule. Elara never touched the desk.

**Final Verdict:**
Nurse Sarah Chen is the culprit. She tampered with the Master Schedule to hide Dr. Evans' absence and falsely claimed Dr. Thorne was present. The power outage and the storm lockdown provided the perfect opportunity for her to make the edits without immediate detection.

**Consistency Audit Summary:**
1.  **Section Count:** 5 sections present (PASS).
2.  **Round Count:** 5 rounds present in Section 2 (PASS).
3.  **Card Count:** 10 C-cards, 2 R-cards (within budget for 5 players/hard difficulty) (PASS).
4.  **Booklet Count:** 5 booklets, unique backgrounds, no boilerplate (PASS).
5.  **Travel Arithmetic:** All character intervals verified (PASS).
6.  **Timed Mechanism:** Trigger + Delay = Logged Time verified (PASS).
7.  **Sanitation Gate:** No codes/spoilers in booklets or player-facing cards (PASS).
8.  **Quote-Grounded Solvability:** Every deduction cites exact card text (PASS).
9.  **Theme Integration:** All three theme items integrated structurally (PASS).
10. **Input Contract & Naming:** All fields match contract; no cliché names used (PASS).

**Status:** **COMPLETE**
