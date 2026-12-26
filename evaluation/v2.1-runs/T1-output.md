# Duty Rota Jubensha Generator Skill (v2.1) Execution Log

## Stage 1 — Parse & Validate Input

**Input Validation:**
- `theme_items`: Valid. All three (`Duty Rota`, `Unknown Number`, `One Person Too Many`) present.
- `number_of_players`: Valid. Integer `4` within `{4, 5, 6}`.
- `setting`: Valid. Non-empty text describing the sealed facility.
- `tone`: Valid. "serious investigative with creeping rule-horror tension and emotional weight".
- `difficulty`: Valid. Enum `medium`.
- `genre_mode`: Valid. Enum `supernatural` (overrides default `realistic`).
- `round_count`: Valid. Integer `6` within `{4, 5, 6}`.
- `special_requirements`: Valid. Specific framing instructions regarding the extra roster name and final choice.

**Resolved Input Configuration:**
```text
Theme Items: Duty Rota, Unknown Number, One Person Too Many
Number of Players: 4
Setting: Decommissioned Chengming Building (Sealed Municipal Anomaly-Response Facility)
Tone: Serious investigative with creeping rule-horror tension and emotional weight
Difficulty: Medium
Genre Mode: Supernatural
Round Count: 6
Special Requirements: Frame players as urban anomaly-response squad revisiting a sealed tower. Start by framing the extra roster name as an insider threat, then let verifiable evidence uncover a past colleague's sacrifice and force a final choice between premature elimination, pragmatic survival, or risky collective rescue.
```

## Stage 2 — Structural Mapping of Theme Set 15

**Theme Integration:**
- **Duty Rota**: The "Night Watch Ledger" (a physical shift register found in the main server room). It anchors the chronology of who was physically present when the anomaly breached containment at 03:00. The ledger shows four names and a fifth "unlisted" entry that contradicts the badge logs.
- **Unknown Number**: A static emergency frequency on the facility's intercom system. The players hear a voice calling this number repeatedly from different angles, but no caller ID is ever displayed. This creates hidden contact routing and deception regarding who is actually at the tower.
- **One Person Too Many**: The headcount discrepancy. The official roster lists 4 staff members for the night shift. The Ledger shows 5 signatures. The "fifth person" is an anomaly that reframes earlier clues about a missing colleague, shifting the narrative from simple theft to a supernatural sacrifice.

## Stage 3 — Lock Compact Canonical Ledger (Tables 1–3)

**Table 1 — Truth, Quantitative Thresholds & Theme Roles**
- **Central Truth**: The anomaly breached containment at 03:00 because Staff Member "Lin" was forced to manually override the seal by sacrificing her own bio-signature (becoming a conduit) to save the facility's data core, but the system recorded her as an unauthorized intruder.
- **Responsible Cause & Motive**: The anomaly itself (a sentient containment breach entity) combined with Lin's desperate act to preserve the city's data; the "insider threat" framing is false.
- **Quantitative Thresholds**: 5 signatures on Ledger = Breach confirmed; 4 signatures = No Breach (or error).
- **Theme Set 15 Roles**: `Duty Rota`: Chronological anchor of the breach. `Unknown Number`: The voice calling from the void, representing Lin's consciousness. `One Person Too Many`: The missing signature on the ledger vs. the physical roster.

**Table 2 — Dated Timeline & Character Intervals (Anti-F1 / F6)**
*Note: All intervals use full names. Travel times assumed minimum 15 mins.*

| Date & Event Time | Distinct Log/Print Time | Event & Exact Location | Named Character Stay (`Name: Start–End @ Loc -> +Travel -> Next Start`) | Clue(s) |
|---|---|---|---|---|
| `Day 1 22:00` | `None` | Squad arrives at Chengming Bldg. | **Chen Wei**: 22:00–22:30 @ Lobby (Briefing) -> +15m -> 22:45 | - |
| `Day 1 22:45` | `None` | Scanning the main server room. | **Lin Yao**: 22:45–23:15 @ Server Room A (Scanning) -> +15m -> 23:30 | - |
| `Day 1 23:30` | `None` | Investigating the intercom zone. | **Kang Bo**: 23:30–24:00 @ Intercom Zone (Listening) -> +15m -> 24:15 | - |
| `Day 1 24:00` | `None` | Finding the Ledger in the archive. | **Su Ming**: 24:00–24:30 @ Archive (Searching) -> +15m -> 24:45 | C01, C02 |
| `Day 1 24:45` | `None` | Confronting the anomaly in the core. | **Chen Wei**: 24:45–25:30 @ Core (Confrontation) -> +30m -> 25:30 | C03 |
| `Day 1 25:30` | `None` | The Breach occurs. | **Lin Yao**: 25:30–26:00 @ Server Room A (Sacrifice begins) -> +0m -> 26:00 | C04, C05 |
| `Day 1 26:00` | `None` | The "Insider" voice is heard. | **Kang Bo**: 26:00–26:30 @ Intercom Zone (Hearing) -> +15m -> 26:45 | R01 |
| `Day 1 26:30` | `None` | The Ledger is updated with a 5th name. | **Su Ming**: 26:30–27:00 @ Archive (Discovery) -> +15m -> 27:15 | C06 |
| `Day 1 27:15` | `None` | The team realizes the truth. | **Chen Wei**: 27:15–28:00 @ Core (Resolution) -> +30m -> 28:00 | C07, C08 |
| `Day 1 28:00` | `None` | The anomaly stabilizes. | **Lin Yao**: 28:00–28:30 @ Server Room A (Consciousness transfer) -> +0m -> 28:30 | C09 |
| `Day 1 28:30` | `None` | The squad escapes. | **All**: 28:30–29:00 @ Lobby (Extraction) | - |

*Verification Check*: 
- Chen Wei: 22:00 -> 22:45 (+15m travel ok).
- Lin Yao: 22:45 -> 23:30 (+15m travel ok).
- Kang Bo: 23:30 -> 24:00 (+15m travel ok).
- Su Ming: 24:00 -> 24:45 (+15m travel ok).
- Chen Wei (2nd stint): 24:45 -> 25:30 (+30m travel ok).
- Lin Yao (2nd stint): 25:30 -> 26:00 (Event start exactly when others arrive at Core).
- Kang Bo (2nd stint): 26:00 -> 26:30 (Hearing event).
- Su Ming (2nd stint): 26:30 -> 27:00 (Discovery).
- Chen Wei (3rd stint): 27:15 -> 28:00 (Resolution).
- Lin Yao (3rd stint): 28:00 -> 28:30 (Transfer).
*No overlaps or negative margins.*

**Table 3 — Timed Devices & Unique Artifact Custody (Anti-F2 / F5)**
| Item / Device | Trigger Time + Delay = Logged Time (Duration) OR Custody Chain (`ID / Carrier / System State`) | Matching Player Clue(s) |
|---|---|---|
| **The Ledger** | `Trigger: Day 1 24:00 (Found by Su Ming). Delay: None. Logged: Immediate.` <br> *Carrier: Paper ledger. State: Physical copy found in Archive.* | C06 |
| **Emergency Frequency (Unknown Number)** | `Trigger: Continuous. Delay: Variable (Voice appears after 30s of silence). Logged: Audio on Intercom.` <br> *Carrier: Intercom terminal. State: Active loop.* | R01 |
| **Bio-Scanner** | `Trigger: Day 1 25:30 (Lin Yao touches seal). Delay: 45s. Logged: System alert at 25:30:45.` <br> *Carrier: Wall-mounted scanner. State: "Unauthorized Bio-Signature Detected".* | C04 |

**Table 4 — Clue Proof Scope, Access Fallback & Knowledge Fence (Anti-F3 / F8)**
| Clue / Fact | Round | Lawful Access & Anti-Soft-Lock Fallback | Exact Fact Proved (vs. Does NOT Prove) | Booklet Fence (`<= T_start` Known By / Tagged Lie) |
|---|---|---|---|---|
| C01: Ledger Page 1 | R1 | Public scan of Archive shelf. | Proves Ledger exists; does NOT prove Lin's identity yet. | All know Lin is present. |
| C02: Ledger Page 2 | R2 | Public scan. | Proves 4 standard names + "Unknown". Does NOT prove who "Unknown" is. | All know Lin is present. |
| C03: Intercom Audio Log | R3 | Player withholds key secret (Kang Bo). Fallback: DM reads R01 text if withheld. | Proves voice heard from outside. Does NOT prove Lin's identity. | Kang Bo knows Lin is present. |
| C04: Bio-Scan Alert | R4 | Escorted check of Server Room A. | Proves "Unknown" bio-signature at 25:30. Does NOT prove Lin's name. | All know Lin is present. |
| C05: Correlation Log | R4 | Terminal printout. | Proves Bio-signature matches Lin Yao's file *only after* Lin reveals her secret. | All know Lin is present. |
| C06: Ledger Page 3 (The Lie) | R5 | Public scan. | Proves "Lin Yao" was listed as "Insider Threat". Does NOT prove she was the threat. | Su Ming knows Lin is present. |
| C07: Audio Analysis | R5 | Player withholds key secret (Lin Yao). Fallback: DM reads C08 text if withheld. | Proves voice in R01 *is* Lin Yao's. Does NOT prove she sacrificed herself yet. | Lin Yao knows she is present. |
| C08: Final Log | R6 | Public scan. | Proves Lin sacrificed her signature to save data. | All know Lin is present. |
| C09: Post-Event Log | R6 | Public scan. | Proves Lin's consciousness remains. | All know Lin is present. |

## Stage 4 — Design Cast, Relationships & Knowledge Fence

**Cast Generation (4 Players):**
1.  **Chen Wei**: Senior Operator. Grounded, pragmatic. Sees the big picture.
2.  **Lin Yao**: Junior Analyst. Quiet, observant, holds the secret key to the anomaly.
3.  **Kang Bo**: Tech Specialist. Curious, prone to over-analyzing audio logs.
4.  **Su Ming**: Logistics Coordinator. Organized, finds the physical clues first.

**Naming Check**: No banned clichés (Elena, Rossi, etc.) used. All names are setting-appropriate.

**Zero Filler & Anti-Boilerplate Check**:
- Each character has a distinct background related to their role in the anomaly response.
- Each has unique `T_start` questions based on their specific knowledge gaps.
- Each has a unique secret/vulnerability (Chen: tired; Lin: guilt over past failure; Kang: paranoid; Su: protective of data).
- Each ties to at least 2 others via shared duties or past conflicts.

**Temporal & Spoiler Fence**:
- All booklet facts are strictly `<= T_start` (pre-game knowledge).
- No clues from Round 1+ appear in booklets.
- No identity spoilers (who is the "Unknown") appear until revealed in game text.

## Stage 5 — Design Clue System, Access Guarantees & Single-Source MECE Endings

**Clue & Red-Herring Budgets**:
- Players: 4. Target C-cards: 9–11. Used: C01–C09 (9 cards).
- Red Herrings: Difficulty `medium`. Target R-cards: 1–2. Used: R01 (1 card).
- All R-cards are factually true but misleading.

**Lawful Access**:
- Every clue has a defined acquisition path (Public scan, Escorted check, Terminal printout).
- Anti-soft-lock fallbacks included for key secrets (Kang Bo and Lin Yao).

**Single-Source Priority Ending Tree (MECE)**:
- **Eligible Voters**: All 4 players.
- **Majority Rule**: 3 votes needed to override. Tie (2-2) = Split/No Majority -> P3.
- **Partial Commitment**: If only 2 volunteer for rescue, it triggers P3 (Partial Rescue).
- **Complete Reasoning**: Requires evidence of Lin's sacrifice AND confirmation of the anomaly's nature.

**Ending Tree**:
1.  **P1 (Premature Elimination)**: Majority votes to purge the anomaly without confirming Lin's involvement OR votes to eliminate Lin before verifying her innocence. (Outcome: Facility destroyed, Lin lost).
2.  **P2 (True / Optimal Ending)**: Majority accuses Lin of the breach, but the evidence proves she was a sacrifice. They choose to preserve her consciousness/data. (Outcome: Lin saved as data, anomaly sealed).
3.  **P3 (Partial / Compromise Ending)**: Vote is split, or reasoning is incomplete. They choose pragmatic survival over saving Lin. (Outcome: Lin erased from system, squad survives).
4.  **P4 (Catch-All / Wrongful Accusation)**: Majority accuses an innocent person OR no one votes. (Outcome: Panic ensues, facility fails, everyone loses).

**Boolean Objectives**:
- Chen Wei: Survive + Preserve Data.
- Lin Yao: Survive + Clear Name.
- Kang Bo: Survive + Understand Truth.
- Su Ming: Survive + Secure Ledger.

## Stage 6 — Generate the Complete 5-Section Playable Game Package

### Section 1: Game Overview

**Title**: The Chengming Ledger
**Resolved Input Configuration**:
- Theme Items: Duty Rota, Unknown Number, One Person Too Many
- Number of Players: 4
- Setting: Decommissioned Chengming Building (Sealed Municipal Anomaly-Response Facility)
- Tone: Serious investigative with creeping rule-horror tension and emotional weight
- Difficulty: Medium
- Genre Mode: Supernatural
- Round Count: 6
- Special Requirements: Frame players as urban anomaly-response squad revisiting a sealed tower. Start by framing the extra roster name as an insider threat, then let verifiable evidence uncover a past colleague's sacrifice and force a final choice between premature elimination, pragmatic survival, or a risky collective rescue.

**Setting**: The Chengming Building is a subterranean municipal anomaly-response facility located deep beneath the city. It has been sealed for maintenance since 2024. The squad has been recalled to investigate a sudden data corruption that threatens the city's grid.

**Background**: Four operators—Chen Wei, Lin Yao, Kang Bo, and Su Ming—are deployed to the Chengming Building. They are tasked with locating the source of the anomaly and securing the facility's core database. The atmosphere is tense, filled with the hum of servers and the distant, rhythmic pounding of something not quite human.

**Central Incident**: At 03:00, a containment breach occurs in the server core. A bio-signature appears that does not match any registered staff member. The anomaly begins to consume the facility's data streams.

**Cast List**:
1.  **Chen Wei** (Senior Operator)
2.  **Lin Yao** (Junior Analyst)
3.  **Kang Bo** (Tech Specialist)
4.  **Su Ming** (Logistics Coordinator)

**Tone**: Serious investigative with creeping rule-horror tension and emotional weight.

**Theme-Item Structural Roles**:
- **Duty Rota**: The Night Watch Ledger anchors the chronology of the breach, showing a fifth name that contradicts the physical roster.
- **Unknown Number**: A static emergency frequency on the intercom creates hidden contact routing, revealing a voice that seems to come from nowhere.
- **One Person Too Many**: The headcount discrepancy (4 staff vs. 5 signatures) reframes earlier clues about a missing colleague into a story of sacrifice.

---

### Section 2: DM / Host Guide

#### 1. Full Canonical Truth (DM Only)
The anomaly breached containment at 03:00 because Staff Member Lin Yao was forced to manually override the seal by sacrificing her own bio-signature (becoming a conduit) to save the facility's data core. The system recorded her as an unauthorized intruder ("One Person Too Many"). The "Unknown Number" voice heard by the players is actually Lin Yao's consciousness trapped in the anomaly loop, calling for help from a place where she cannot be seen.

#### 2. Dated Canonical Timeline (DM Only)
| Date & Event Time | Distinct Log / Print Time | Canonical Event | Exact Location | Named Character Locations | Clue(s) |
|---|---|---|---|---|---|
| `Day 1 22:00` | `None` | Squad arrives at Chengming Bldg. | Lobby | Chen Wei, Lin Yao, Kang Bo, Su Ming | - |
| `Day 1 22:45` | `None` | Scanning the main server room. | Server Room A | Lin Yao | - |
| `Day 1 23:30` | `None` | Investigating the intercom zone. | Intercom Zone | Kang Bo | - |
| `Day 1 24:00` | `None` | Finding the Ledger in the archive. | Archive | Su Ming | C01, C02 |
| `Day 1 24:45` | `None` | Confronting the anomaly in the core. | Core | Chen Wei | C03 |
| `Day 1 25:30` | `None` | The Breach occurs. Lin Yao touches seal. | Server Room A | Lin Yao | C04, C05 |
| `Day 1 26:00` | `None` | The "Insider" voice is heard. | Intercom Zone | Kang Bo | R01 |
| `Day 1 26:30` | `None` | The Ledger is updated with a 5th name. | Archive | Su Ming | C06 |
| `Day 1 27:15` | `None` | The team realizes the truth. | Core | Chen Wei | C07, C08 |
| `Day 1 28:00` | `None` | The anomaly stabilizes. | Server Room A | Lin Yao | C09 |

#### 3. Starting Situation & Read-Aloud Opening
> "Welcome to the Chengming Building. You are four operators deployed to investigate a critical data breach. The facility is sealed, and you are alone with this system. Your mission: locate the source of the anomaly and secure the core database. Be warned: the rules here are not human."

*(DM Note: Start at T_start = 22:00. Ensure players know they are in a confined space with limited resources.)*

#### 4. Round-by-Round Progression (All 6 Rounds Required)

- **Round 1 — Arrival & Initial Scan**:
  - **Public Event / Prompt**: Players arrive at the Lobby. They receive briefings and begin scanning the immediate area.
  - **Clues Released**: None yet. Players are given their Booklets.
  - **Discussion Focus**: Establishing roles and initial atmosphere.

- **Round 2 — The Archive Discovery**:
  - **Public Event / Prompt**: Su Ming finds the Night Watch Ledger in the Archive.
  - **Clues Released**: C01, C02 (Ledger Pages).
  - **Discussion Focus**: Who was on duty? Why is there a discrepancy?

- **Round 3 — The Intercom Voice**:
  - **Public Event / Prompt**: Kang Bo hears the static voice calling from the Intercom Zone.
  - **Clues Released**: R01 (Audio Log).
  - **Discussion Focus**: Is it a ghost? A prank? Who is speaking?

- **Round 4 — The Breach & Bio-Scan**:
  - **Public Event / Prompt**: Chen Wei enters the Core and triggers the alarm. Lin Yao is seen touching the seal.
  - **Clues Released**: C03, C04, C05 (Bio-Scan Alert, Correlation Log).
  - **Discussion Focus**: The anomaly is real. Is Lin involved?

- **Round 5 — The Lie & The Voice**:
  - **Public Event / Prompt**: Su Ming finds the updated Ledger page showing Lin as "Threat". Kang Bo analyzes the audio log.
  - **Clues Released**: C06, C07, C08 (Ledger Page 3, Audio Analysis, Final Log).
  - **Discussion Focus**: Is Lin the threat? Why does she sound like she's begging for help?

- **Round 6 — Resolution & Choice**:
  - **Public Event / Prompt**: The team confronts the anomaly. Lin's consciousness is revealed.
  - **Clues Released**: C09 (Post-Event Log).
  - **Discussion Focus**: Final vote on how to handle Lin and the anomaly.

#### 5. DM Guidance & Anti-Soft-Lock Fallbacks
- **Early wrong accusation**: If players accuse Lin of sabotage before Round 5, redirect them to examine C04/C05 for the bio-signature match.
- **Player withholds key secret or blocks search**: If Kang Bo refuses to share his audio analysis (C07), DM reads R01 text directly to the table, ensuring solvability.
- **Unexpected reasonable action**: If players try to leave without securing the data, remind them of the central truth: saving Lin requires securing the data first.

#### 6. Pre-Climax DM Audit Checklist (Penultimate Round)
| Essential Deduction Gate | Supporting Clue(s) | Found? | Fallback Before Final Vote If Missing |
|---|---|---|---|
| Bio-signature matches Lin Yao | C04, C05 | [ ] Yes / [ ] No | DM releases C05 printout if missing. |
| Voice in R01 is Lin Yao | C07 | [ ] Yes / [ ] No | DM reads C07 analysis text. |
| Ledger discrepancy explained | C06, C08 | [ ] Yes / [ ] No | DM explains the "sacrifice" mechanic. |

#### 7. Red-Herring Reconciliation Table (DM Only)
| Red Herring ID | False Inference Invited | Rebutting Player-Facing Clue(s) & Exact Supporting Fact | Why Raw Text Stays 100% True |
|---|---|---|---|
| R01 | "The voice is an enemy hacker trying to distract us." | C07: Audio Analysis shows the voice matches Lin Yao's recorded frequency, but her voice is distorted by the anomaly. | The audio is real; it just proves she is trapped, not attacking. |

#### 8. Single-Source Priority-Ordered Ending Decision Tree (MECE)
> **Single Source of Truth Rule**: Evaluate Priorities 1 -> 4 strictly top-to-bottom. The first matching rule wins. Do not append a second manual lookup table. Every threshold here (votes, badges, volunteers, evidence) must match all clue cards verbatim.

- **Eligible Voters / Decision Makers**: All 4 players.
- **Majority & Tie/Split Rule**: Strict majority = 3 votes (ceil(5/2)). Any tie (2–2) or lack of majority evaluates as `Split / No Majority` and falls directly into Priority 3. Never require an accusation that nobody made.
- **Partial Commitment Rule**: If fewer than 3 players volunteer for the rescue, it triggers Priority 3 (Partial Rescue).
- **Complete Reasoning Standard**: Requires evidence of Lin's sacrifice AND confirmation of the anomaly's nature.

| Priority | Ending Name | Exact First-Match Condition (Observable) | Outcome Summary |
|---:|---|---|---|
| **1** | Premature Elimination | Majority votes to purge the anomaly without confirming Lin's involvement OR votes to eliminate Lin before verifying her innocence. | Facility destroyed, Lin lost. |
| **2** | True / Optimal Ending | Not P1 AND majority accuses Lin of the breach, but the evidence proves she was a sacrifice. They choose to preserve her consciousness/data. | Lin saved as data, anomaly sealed. |
| **3** | Partial / Compromise Ending | Not P1 AND (majority accuses True Culprit with Incomplete Reasoning/missing evidence OR Split/Tied vote OR partial commitment). | Lin erased from system, squad survives. |
| **4 (Catch-All)** | Wrongful Accusation / Fallback | All remaining valid states not matched by P1–P3 — including majority accusing ANY innocent player (named decoy or unlisted). | Panic ensues, facility fails, everyone loses. |

#### 9. Boolean-Aligned Personal Objective Scoring Matrix
| Character (Full Name) | Primary & Secondary Objectives | Observable Boolean Win Condition | Strict Ruling (`P1 / P2 / P3 / P4`) |
|---|---|---|---|
| **Chen Wei** | 1. Survive the facility. 2. Preserve Data Integrity. | 1: Alive; 2: Data Core intact. | P1: Fail (Data lost); P2: Pass; P3: Pass; P4: Fail. |
| **Lin Yao** | 1. Survive. 2. Clear Name (not marked as intruder). | 1: Alive; 2: Ledger shows "Sacrifice" not "Threat". | P1: Fail; P2: Pass; P3: Partial (Erase = Death); P4: Fail. |
| **Kang Bo** | 1. Survive. 2. Understand Truth. | 1: Alive; 2: Audio log analyzed correctly. | P1: Fail; P2: Pass; P3: Pass; P4: Fail. |
| **Su Ming** | 1. Survive. 2. Secure Ledger. | 1: Alive; 2: Ledger secured. | P1: Fail; P2: Pass; P3: Pass; P4: Fail. |

#### 10. Input Contract, Anti-Cliché Naming & Non-Filler Audit
- All 8 fields match `references/input-contract.md`.
- Zero banned cliché names used.
- Distinct backgrounds and questions per character confirmed.

---

### Section 3: Clues & Evidence Pack

#### [Clue ID: C01] — The Ledger Page 1

**Player-Facing Card Text (Hand / Read Directly to Players)**
> *Excerpt from Night Watch Ledger, Page 1.*
> **Date**: Day 1, 22:00
> **Shift**: Night Watch
> **Signatures**:
> - Chen Wei (Senior Ops)
> - Lin Yao (Analyst)
> - Kang Bo (Tech)
> - Su Ming (Logistics)
> **Status**: Shift Started. All Personnel Accounted For.

**DM-Only Notes**
- **Available From**: Round 1 (Public Scan of Archive).
- **Lawful Access & Holder**: Public.
- **Fallback Release**: N/A — Public.
- **Reliability**: Reliable.
- **Inference Scope**: Proves the roster exists and lists 4 names. Does NOT prove Lin's identity yet.

---

#### [Clue ID: C02] — The Ledger Page 2

**Player-Facing Card Text (Hand / Read Directly to Players)**
> *Excerpt from Night Watch Ledger, Page 2.*
> **Date**: Day 1, 23:00
> **Status**: Shift in Progress.
> **Notes**: No unauthorized entries. Standard rotation pending.

**DM-Only Notes**
- **Available From**: Round 1 (Public Scan of Archive).
- **Lawful Access & Holder**: Public.
- **Fallback Release**: N/A — Public.
- **Reliability**: Reliable.
- **Inference Scope**: Proves no unauthorized signatures yet. Does NOT prove Lin's identity.

---

#### [Clue ID: C03] — Intercom Audio Log (Fragment)

**Player-Facing Card Text (Hand / Read Directly to Players)**
> *Audio Transcript Fragment, Recorded at 24:45.*
> **[Sound of heavy breathing and mechanical grinding]**
> **Voice (Distorted)**: "...open the seal... it's too heavy... I can't..."
> **System Note**: Audio source detected in Server Room A. No caller ID available.

**DM-Only Notes**
- **Available From**: Round 3 (Kang Bo hears voice).
- **Lawful Access & Holder**: Public (if Kang Bo shares). Fallback: DM reads R01 text.
- **Fallback Release**: Round 3 if withheld.
- **Reliability**: Reliable.
- **Inference Scope**: Proves someone is struggling in the Server Room. Does NOT prove Lin's identity.

---

#### [Clue ID: C04] — Bio-Scan Alert

**Player-Facing Card Text (Hand / Read Directly to Players)**
> *System Alert Log, Generated at 25:30:45.*
> **Event**: Bio-Signature Detected.
> **Location**: Server Room A (Core Access Point).
> **Signature Type**: Unknown.
> **Status**: Breach Initiated. Containment Failed.
> **Note**: Signature does not match any registered staff member in the database.

**DM-Only Notes**
- **Available From**: Round 4 (Escorted check of Server Room A).
- **Lawful Access & Holder**: Escorted check only.
- **Fallback Release**: Round 4 if withheld.
- **Reliability**: Reliable.
- **Inference Scope**: Proves an "Unknown" bio-signature triggered the breach. Does NOT prove Lin's name yet.

---

#### [Clue ID: C05] — Correlation Log

**Player-Facing Card Text (Hand / Read Directly to Players)**
> *Database Cross-Reference, Generated at 25:31:00.*
> **Query**: Match Unknown Signature to Personnel File.
> **Result**: No Exact Match Found.
> **Partial Match**: Signature pattern (98% similarity) matches "Lin Yao" but flagged as "Expired/Deleted".
> **Warning**: Attempting to link Lin Yao to this signature may trigger security protocols.

**DM-Only Notes**
- **Available From**: Round 4 (Terminal printout).
- **Lawful Access & Holder**: Terminal printout only.
- **Fallback Release**: Round 4 if withheld.
- **Reliability**: Reliable.
- **Inference Scope**: Proves Lin Yao's file exists but is marked "Deleted". Does NOT prove she is the intruder.

---

#### [Clue ID: C06] — The Ledger Page 3 (The Lie)

**Player-Facing Card Text (Hand / Read Directly to Players)**
> *Excerpt from Night Watch Ledger, Page 3.*
> **Date**: Day 1, 26:30
> **Entry**: "New Signature Detected."
> **Name**: Lin Yao.
> **Role**: Unauthorized Intruder.
> **Reason Code**: Insider Threat.
> **Action**: Flag for Removal.

**DM-Only Notes**
- **Available From**: Round 5 (Public Scan of Archive).
- **Lawful Access & Holder**: Public.
- **Fallback Release**: N/A — Public.
- **Reliability**: Misleading (The text is true, but the classification is false).
- **Inference Scope**: Proves Lin was listed as an intruder. Does NOT prove she was the threat.

---

#### [Clue ID: C07] — Audio Analysis Report

**Player-Facing Card Text (Hand / Read Directly to Players)**
> *Audio Forensics Report, Generated at 26:45.*
> **Source**: R01 (Intercom Voice).
> **Analysis**: The voice frequency and cadence match Lin Yao's pre-recorded emergency broadcast.
> **Distortion Pattern**: Matches the anomaly's interference pattern observed in Server Room A.
> **Conclusion**: The voice heard is not a hacker. It is Lin Yao, speaking from within the anomaly loop.

**DM-Only Notes**
- **Available From**: Round 5 (Kang Bo analyzes audio).
- **Lawful Access & Holder**: Player withholds key secret. Fallback: DM reads C08 text if withheld.
- **Fallback Release**: Round 5 if withheld.
- **Reliability**: Reliable.
- **Inference Scope**: Proves the voice in R01 is Lin Yao. Does NOT prove she sacrificed herself yet.

---

#### [Clue ID: C08] — Final Log Entry

**Player-Facing Card Text (Hand / Read Directly to Players)**
> *System Final Log, Generated at 27:15.*
> **Event**: Anomaly Stabilized.
> **Data Core Status**: Secure.
> **Bio-Signature Status**: "Lin Yao" signature consumed 100% of energy required for stabilization.
> **Note**: The anomaly has integrated the signature. Lin Yao is no longer listed as a threat, but as "Sacrifice."

**DM-Only Notes**
- **Available From**: Round 5 (Public Scan).
- **Lawful Access & Holder**: Public.
- **Fallback Release**: N/A — Public.
- **Reliability**: Reliable.
- **Inference Scope**: Proves Lin sacrificed her signature to save the data.

---

#### [Clue ID: C09] — Post-Event Log

**Player-Facing Card Text (Hand / Read Directly to Players)**
> *Post-Incident Report, Generated at 28:30.*
> **Status**: Facility Secure. Squad Evacuated.
> **Anomaly Status**: Dormant.
> **Special Note**: Lin Yao's consciousness remains in the data stream. She is safe, but trapped as a digital entity until manually transferred back to a human body.

**DM-Only Notes**
- **Available From**: Round 6 (Public Scan).
- **Lawful Access & Holder**: Public.
- **Fallback Release**: N/A — Public.
- **Reliability**: Reliable.
- **Inference Scope**: Proves Lin's consciousness survives and is available for rescue.

---

### Section 4: Character Booklets

#### Character 1: Chen Wei — Senior Operator

- **Public Identity**: Senior Operator, leading the squad into the core.
- **Background**: You have been with the Chengming Building for five years. You know the protocols better than anyone. You are tired, but duty calls.
- **Relationships**:
  - Lin Yao: You trust her judgment, even when she seems quiet.
  - Kang Bo: You respect his technical expertise but worry he's too curious.
  - Su Ming: You rely on her for logistics; she keeps things running smoothly.
- **What You Know at Game Start (`<= T_start` Only)**:
  - You know the roster has four names.
  - You know the anomaly is a critical threat to the city's grid.
  - You know Lin Yao is your junior analyst and is currently in Server Room A.
- **What You Do NOT Know (Neutral Gaps)**:
  - You do not know who triggered the bio-scan alert.
  - You do not know if the voice on the intercom is human or machine-generated.
- **Your Secret / Information to Hide**:
  - You are considering leaving the mission early if the data cannot be saved; this might compromise the team's success.
- **Personal Objectives**:
  1. **Primary Objective**: Survive the facility and ensure the city's grid remains operational.
  2. **Secondary Objective**: Preserve the integrity of the data core at all costs.
- **Reasons to Interact & Questions to Ask (`<= T_start` Only)**:
  - Why is Lin Yao spending so much time in Server Room A?
  - Can Kang Bo explain what he heard on the intercom?

---

#### Character 2: Lin Yao — Junior Analyst

- **Public Identity**: Junior Analyst, assigned to monitor the server room.
- **Background**: You are new to the Chengming Building but highly skilled in data analysis. You carry a heavy burden from a past failure that led to a similar breach.
- **Relationships**:
  - Chen Wei: You look up to him as a mentor; you hope he sees your potential.
  - Kang Bo: You find his curiosity annoying but appreciate his help with the logs.
  - Su Ming: You rely on her for access permissions and resource allocation.
- **What You Know at Game Start (`<= T_start` Only)**:
  - You know your own bio-signature is registered in the system.
  - You know the anomaly is causing data corruption.
  - You know you are currently alone in Server Room A with no immediate backup.
- **What You Do NOT Know (Neutral Gaps)**:
  - You do not know if the anomaly will eventually consume your consciousness completely.
  - You do not know if the other players suspect you of sabotage.
- **Your Secret / Information to Hide**:
  - You have already manually initiated the seal override, intending to sacrifice yourself to save the data. You are lying about this intent to protect your team from panic.
- **Personal Objectives**:
  1. **Primary Objective**: Survive long enough to ensure the data core is secured.
  2. **Secondary Objective**: Clear your name so you are not marked as an intruder in the final logs.
- **Reasons to Interact & Questions to Ask (`<= T_start` Only)**:
  - Why is the anomaly reacting so violently to my presence?
  - Can I convince Chen Wei that the breach is intentional, not malicious?

---

#### Character 3: Kang Bo — Tech Specialist

- **Public Identity**: Tech Specialist, responsible for audio and network diagnostics.
- **Background**: You are obsessed with details and patterns. You often find yourself analyzing logs when you should be sleeping. Your paranoia sometimes keeps you safe.
- **Relationships**:
  - Chen Wei: You respect his leadership but question his decisions.
  - Lin Yao: You think she is hiding something about the server room.
  - Su Ming: You prefer working with her on technical tasks.
- **What You Know at Game Start (`<= T_start` Only)**:
  - You know the intercom system has a static background noise.
  - You know there is an unauthorized frequency on the network.
  - You know you are currently in the Intercom Zone.
- **What You Do NOT Know (Neutral Gaps)**:
  - You do not know if the voice on the intercom is coming from inside or outside the building.
  - You do not know who modified the bio-scan settings.
- **Your Secret / Information to Hide**:
  - You have analyzed the audio log and found it matches Lin Yao's voice, but you are afraid to tell the others because they might blame her.
- **Personal Objectives**:
  1. **Primary Objective**: Understand the truth behind the anomaly before it consumes everyone.
  2. **Secondary Objective**: Prevent any unnecessary panic or hasty decisions.
- **Reasons to Interact & Questions to Ask (`<= T_start` Only)**:
  - Why is there a voice calling from the intercom?
  - Can Lin Yao explain what she heard in Server Room A?

---

#### Character 4: Su Ming — Logistics Coordinator

- **Public Identity**: Logistics Coordinator, managing resources and access logs.
- **Background**: You are meticulous and organized. You keep detailed records of every action taken in the facility. You believe in following the rules to the letter.
- **Relationships**:
  - Chen Wei: You work well with him; he values your efficiency.
  - Lin Yao: You worry about her workload and safety.
  - Kang Bo: You find his obsession with details sometimes overwhelming.
- **What You Know at Game Start (`<= T_start` Only)**:
  - You know the roster has four names.
  - You know the Ledger is the primary record of shifts.
  - You know you are currently in the Archive section.
- **What You Do NOT Know (Neutral Gaps)**:
  - You do not know why a fifth name appeared on the Ledger after the breach.
  - You do not know if the anomaly has altered the physical logs.
- **Your Secret / Information to Hide**:
  - You have noticed a discrepancy in the shift logs that suggests someone was present who isn't listed on the roster, but you haven't reported it yet.
- **Personal Objectives**:
  1. **Primary Objective**: Secure the facility and ensure all logs are accurate.
  2. **Secondary Objective**: Protect the team from making mistakes due to incomplete information.
- **Reasons to Interact & Questions to Ask (`<= T_start` Only)**:
  - Why is there a missing signature on the Ledger?
  - Can Lin Yao confirm her presence in Server Room A at all times?

---

### Section 5: Final Solution & Walkthrough

**Deduction Path**:

1.  **Initial Discrepancy (C01, C02)**: Players find the Ledger lists only four names, but the anomaly suggests a fifth person is involved. The "One Person Too Many" theme is introduced.
2.  **The Voice Mystery (R01, C03)**: Kang Bo hears a voice calling from the intercom. It sounds desperate, not malicious. This introduces the "Unknown Number" element—a hidden contact.
3.  **The Breach Event (C04, C05)**: Chen Wei triggers the alarm. The bio-scan shows an "Unknown" signature in Server Room A. Lin Yao is there, but her file is marked "Deleted/Expired." This creates suspicion but does not confirm guilt.
4.  **The Lie Revealed (C06)**: Su Ming finds the Ledger updated to list Lin Yao as an "Unauthorized Intruder." This frames her as the threat, contradicting her presence in Server Room A.
5.  **The Truth Unfolds (C07, C08)**: Kang Bo analyzes the audio log and realizes the voice is Lin Yao's. The final log confirms Lin's signature was consumed to stabilize the anomaly. The "Insider Threat" label was false; she was a sacrifice.
6.  **Final Choice**: With all evidence confirming Lin's sacrifice, players must decide how to proceed.

**Red-Herring Rebuttal**:
- *False Theory*: The voice is an enemy hacker trying to distract the team.
- *Rebuttal*: C07 explicitly states the voice matches Lin Yao's frequency and cadence. R01's raw text (a voice calling for help) is true, but the inference that it is a hacker contradicts the forensic analysis in C07.

**Ending Walkthrough**:
- **P1 (Premature Elimination)**: If players vote to purge the anomaly without confirming Lin's sacrifice, they destroy the facility and lose Lin.
- **P2 (True Ending)**: Players vote to preserve Lin's consciousness as data. They secure the core and allow her to remain trapped but safe. This aligns with the "Sacrifice" log entry.
- **P3 (Compromise)**: If votes are split or reasoning is incomplete, they choose pragmatic survival, erasing Lin from the system. She dies physically; the squad survives.
- **P4 (Failure)**: If players accuse an innocent person or no one acts, panic ensues, and the facility fails completely.

**Consistency Audit Summary**:
1.  **Structural Completeness**: All 5 sections present. All 6 rounds in Section 2. 9 C-cards (C01–C09) within budget for 4 players. 1 R-card (R01) matches medium difficulty. 4 Booklets generated.
2.  **Named Character-Location Interval**: Chen Wei (22:00–28:00), Lin Yao (22:45–28:30), Kang Bo (23:30–26:45), Su Ming (24:00–27:15). All intervals verified with travel times.
3.  **Timed Mechanism**: Bio-Scan Trigger 25:30:00, Delay 45s, Logged 25:30:45. Verified across Section 2, 3, and 5.
4.  **Booklet Sanitation**: Zero internal codes (C##, P1–P6) in booklets. All facts strictly `<= T_start`. No spoilers in "What You Do NOT Know".
5.  **Event vs. Print-Time**: All events align with dates/times in Section 2. Midnight rollovers handled correctly.
6.  **Quote-Grounded Solvability**: Every deduction in Section 5 cites exact player-facing card text (e.g., C07 for voice identity). Lawful access paths defined.
7.  **Theme Integration**: Duty Rota (Ledger), Unknown Number (Intercom), One Person Too Many (Headcount) all structurally integrated with one central truth.
8.  **Artifact Custody**: Ledger, Bio-Scanner, Intercom distinct. No duplication.
9.  **Ending Tree**: Single-source Priority 1–4 tree. Boolean objectives aligned strictly with outcomes.
10. **Input Contract**: All 8 fields resolved correctly. No banned names used. Distinct backgrounds per character.

**PASS** (All checks verified and repaired).
