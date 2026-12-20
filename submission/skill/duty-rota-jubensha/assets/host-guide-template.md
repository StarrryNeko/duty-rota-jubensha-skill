# DM / Host Guide Template (v2.1 — Single-Source Deterministic Rules)

## 1. Full Canonical Truth (DM Only)
- **Central Truth**: [One concise paragraph stating the single immutable reality]
- **Responsible Cause & Motive**: [Actor/force + underlying conflict]
- **Method / Causal Sequence**: [Step-by-step sequence with exact dated timestamps matching Section 2 & Section 3]
- **Theme-Item Structural Roles**: `Duty Rota`: [...]; `Unknown Number`: [...]; `One Person Too Many`: [...]

## 2. Dated Canonical Timeline (DM Only)
Always use **character full names** (never `P1`–`P6` codes) and include explicit dates across midnight.

| Date & Event Time | Distinct Log / Print Time | Canonical Event | Exact Location | Named Character Locations | Clue(s) |
|---|---|---|---|---|---|
| `[Day 1 HH:MM]` | `[None / Day 2 HH:MM]` | `[Event]` | `[Place]` | `[Full Name A: Loc; Full Name B: Loc; ...]` | `[C01]` |

## 3. Starting Situation & Read-Aloud Opening
> [Short atmospheric opening read aloud at the exact gameplay start timestamp `T_start` (which must be **at or after** any incident mentioned in this opening, and **strictly before** Round 2+ events). Clearly state any physical/procedural confinement rules and how lawful escorted checks or terminal requests work.]

## 4. Round-by-Round Progression (All `round_count` Rounds Required)
Repeat for every round `1` through `round_count` (never omit rounds; every `C##`/`R##` listed here must exist in Section 3 with the exact same `Available From` round):
- **Round [k] — [Title / In-World Timeframe]**:
  - **Public Event / Prompt**: [Public event and any scene-access update]
  - **Clues Released**: [Exact Clue IDs, recipient/method, lawful access]
  - **Discussion Focus**: [Key discrepancies to debate]

## 5. DM Guidance & Anti-Soft-Lock Fallbacks
- **Early wrong accusation**: [Neutral DM response]
- **Player withholds key secret or blocks search**: [Exact round and public fallback trigger preserving solvability]
- **Unexpected reasonable action**: [Fair adjudication within scene rules]

## 6. Pre-Climax DM Audit Checklist (Penultimate Round)
| Essential Deduction Gate | Supporting Clue(s) | Found? | Fallback Before Final Vote If Missing |
|---|---|---|---|
| `[Core Fact / Quantitative Threshold]` | `[C02, C07]` | `[ ] Yes / [ ] No` | `[Public prompt/printout DM releases]` |

## 7. Red-Herring Reconciliation Table (DM Only)
Every `R`-card promised here **must** exist as a real card in Section 3 and be rebutted by an **actual player-facing card quote**:

| Red Herring ID | False Inference Invited | Rebutting Player-Facing Clue(s) & Exact Supporting Fact | Why Raw Text Stays 100% True |
|---|---|---|---|
| `R01` | `[Suspect / false theory]` | `[C06: exact quote/fact that disproves it]` | `[Canonical explanation]` |

## 8. Single-Source Priority-Ordered Ending Decision Tree (MECE — Fixes F7)
> **Single Source of Truth Rule**: Evaluate **Priorities 1 -> 4 strictly top-to-bottom**. The **first matching rule wins**. Do **not** append a second manual lookup table. Every threshold here (votes, badges, volunteers, evidence) must match all clue cards verbatim.

- **Eligible Voters / Decision Makers**: [e.g., All `N` players; state exact rule if cooperative commitment is used]
- **Majority & Tie/Split Rule**: [Strict majority = `ceil((N+1)/2)`; any tie (`2–2`, `2–2–1`, `3–3`) or lack of majority evaluates as `Split / No Majority` and falls directly into the Priority row specified below — never require an accusation that nobody made]
- **Partial Commitment Rule** *(if cooperative action exists)*: [Explicitly state which Priority row triggers if fewer than required players volunteer]
- **Complete Reasoning Standard**: [Exact 2–3 verifiable facts required; missing any item = `Incomplete Reasoning`]

| Priority | Ending Name | Exact First-Match Condition (Observable) | Outcome Summary |
|---:|---|---|---|
| **1** | `[Ending 1 — Override / Suppression / Premature Purge]` | `[e.g., Majority adopts cover-up pact OR purge triggered — overrides accusation and splits]` | `[Outcome]` |
| **2** | `[Ending 2 — True / Optimal Ending]` | `[Not P1 AND majority accuses True Culprit (or full required commitment) AND Complete Reasoning AND required evidence secured]` | `[Outcome]` |
| **3** | `[Ending 3 — Partial / Compromise Ending]` | `[Not P1 AND (majority accuses True Culprit with Incomplete Reasoning/missing evidence OR Split/Tied vote OR partial commitment)]` | `[Outcome]` |
| **4 (Catch-All)** | `[Ending 4 / Failure — Wrongful Accusation / Fallback]` | `[All remaining valid states not matched by P1–P3 — including majority accusing ANY innocent player (named decoy or unlisted)]` | `[Outcome]` |

## 9. Boolean-Aligned Personal Objective Scoring Matrix
Define each objective as a **concrete Boolean condition** on observable outcomes, and verify every `P1 / P2 / P3 / P4` ruling obeys that exact condition (no contradictions such as scoring "no staff punished" as `PASS` under an ending that arrests staff):

| Character (Full Name) | Primary & Secondary Objectives | Observable Boolean Win Condition | Strict Ruling (`P1 / P2 / P3 / P4`) |
|---|---|---|---|
| `[Full Name]` | `1. ...` / `2. ...` | `1: [Boolean check]; 2: [Boolean check]` | `P1: ...; P2: ...; P3: ...; P4: ...` |
