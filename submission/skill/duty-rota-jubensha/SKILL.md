---
name: duty-rota-jubensha
version: "2.1"
description: Lightweight, reusable pure-text LLM Skill for generating complete, deterministically verified 4–6 player Jubensha-style tabletop RPGs with a dedicated DM role, grounded in Theme Set 15 (Duty Rota / Unknown Number / One Person Too Many).
---

# Duty Rota Jubensha Generator Skill (v2.1)

## 1. Purpose, Scope & Compliance

This Skill guides any general-purpose instruction-following LLM (approx. 70B parameters or fewer, including compact 4B–14B models) to generate a complete, playable, logically verified **Jubensha-style tabletop RPG** for **4–6 players plus 1 non-playing DM**.

- **Zero external dependencies**: Uses only the Markdown files in this directory and user input. Zero scripts, tools, APIs, web browsing, plugins, or vendor-specific features.
- **Zero hard-coded story**: Construct every scenario fresh from the user's input. Never reuse a fixed cast, setting, or plot.
- **Output budget discipline**: Keep internal Stage 3–5 planning compact (do not dump verbose duplicate planning tables before Section 1) so the full output budget goes to complete, richly playable **Sections 1–5** and the **Stage 7 Audit Summary**.
- **Supporting files**:
  - `references/input-contract.md` — 8-field schema, defaults, clue/RH budgets, unsupported inputs.
  - `references/consistency-checklist.md` — 10-check deterministic audit (starting with Structural Completeness) and in-place repair protocol.
  - `assets/canonical-ledger-template.md` — Compact 4-table planning ledger (Stages 3–5).
  - `assets/host-guide-template.md` — DM guide with Pre-Climax Audit, Red-Herring Table, single-source Priority 1->4 MECE Ending Tree, and Boolean objective scoring.
  - `assets/clue-card-template.md` — Strictly fenced Player-Facing vs. DM-Only clue card template.
  - `assets/character-booklet-template.md` — Player-safe booklet template enforcing zero internal IDs/P-codes and `<= T_start` fencing.

---

## 2. Seven-Stage Generation Workflow

Execute Stages 1–7 **in strict order**. Do not draft Section 3 (Clue Cards) or Section 4 (Character Booklets) before locking Stages 1–5.

### Stage 1 — Parse & Validate Input
1. Validate all fields against `references/input-contract.md`. Confirm all three Theme Set 15 items (`Duty Rota`, `Unknown Number`, `One Person Too Many`), integer `number_of_players` in `{4, 5, 6}`, and non-empty `setting`. Refuse invalid/unsupported inputs immediately, naming the invalid field.
2. Fill omitted optional fields with exact defaults (`tone: serious suspense`, `difficulty: medium`, `genre_mode: realistic`, `round_count: 5`, `special_requirements: none`). Never let `setting` override `genre_mode`.
3. Print all 8 fields in a concise `Resolved Input Configuration` block at the top of Section 1.

### Stage 2 — Structural Mapping of Theme Set 15
Bind all three theme items to **setting-authentic functional roles** (at least two—ideally all three—structurally essential):
- **Duty Rota**: Schedule, shift log, watch roster, or sign-in sheet anchoring chronology and accountability.
- **Unknown Number**: Unverified phone/extension/radio/pager/terminal source creating hidden contact, routing deception, or verifiable timing.
- **One Person Too Many**: Headcount or identity discrepancy whose explanation reframes earlier clues. Define the headcount scope unambiguously (e.g., logged night staff vs. non-participant occupants).

### Stage 3 — Lock Compact Canonical Ledger (Tables 1–3)
Use `assets/canonical-ledger-template.md` (Tables 1–3) **compactly** using **character full names only (never bare `P1`–`P6` codes)**:
1. **Truth & Causal Diversity**: Fix one coherent central truth, responsible cause, motive, step-by-step causal sequence, and any quantitative thresholds. Ground the cause in `setting`, `tone`, and `genre_mode`—do not default to a generic "lockdown + embezzlement + silenced whistleblower" plot unless requested.
2. **Dated Timeline & Named Intervals (Table 2)**: Carry explicit dates across midnight (`Day 1` -> `Day 2`) and fix one exact gameplay start timestamp **`T_start`** (strictly at or after any pre-game incident mentioned in the opening, and strictly before Round 2+ events). Keep **event time** distinct from **log/print time**. For every character's factual stays (excluding tagged lies), verify `end_i + min_travel <= start_{i+1}` with zero overlaps or negative margins.
3. **Timed Devices & Artifact Custody (Table 3)**: For any timed device, lock **one** trigger time and verify `trigger + delay == logged_time` (separating delay from duration; never calling a non-zero delay "immediate"; ensuring any claimed delayed log appears on a player card). Separate each unique artifact's **identifier**, **physical carrier**, and **system state**.

### Stage 4 — Design Cast, Relationships & Knowledge Fence
Create exactly `number_of_players` distinct characters:
1. **Anti-Cliché Naming Rule**: Use fresh, setting-grounded names. **Strictly forbid** overused thriller stock names (first or last): `Elena`, `Rossi`, `Rostova`, `Marcus`, `Cole`, `Webb`, `Arthur`, `Bell`, `Pendelton`, `Thorne`, `Vance`, `Sterling`.
2. **Zero Filler & Anti-Boilerplate Rule**: Every character must have a **unique, role-specific background and unique `T_start` questions** (never clone boilerplate text across booklets) plus: (a) >=1 exclusive starting fact/resource (`<= T_start`), (b) >=1 active secret/vulnerability, (c) ties to >=2 other players, and (d) an irreplaceable climax lever. Ensure >=2 plausible suspects.
3. **Temporal & Spoiler Fence (Table 4)**: Tag every fact with its release round (`<= T_start` vs. `Round 1+`). Keep intentional cover stories explicitly tagged as authorized lies paired with a rebutting clue. Never contradict a culprit's own knowledge of their crime outside the tagged lie note.

### Stage 5 — Design Clue System, Access Guarantees & Single-Source MECE Endings
Complete Table 4 and lock resolution rules:
1. **Clue & Red-Herring Budgets**: `4p`: `9–11` `C`-cards; `5p`: `11–13`; `6p`: `13–15`. `R`-cards: `easy: 1`, `medium: 1–2`, `hard: 2` (or honor `special_requirements`). Every `R`-card's raw player text must be 100% factually true and rebutted by an **actual player-facing card** (never DM-only assertions).
2. **Lawful Access, Anti-Soft-Lock & Inference Precision**: Every core deduction and quantitative threshold must map to >=1 player-accessible clue whose acquisition obeys active confinement rules (e.g., escorted check, terminal printout, or scheduled DM fallback if a player withholds). Never overstate what a clue proves (an anonymous figure, port log, or badge scan alone does not prove a named body's continuous presence).
3. **Single-Source Priority Ending Tree (MECE)**: Define Eligible Voters, Majority Threshold, Tie/Split Rule, Partial-Commitment Rule (matching all card prerequisites verbatim), and **Priority 1 -> Priority 4 (Catch-All)** evaluated strictly top-to-bottom (first match wins). Do **not** add a redundant second lookup table that could contradict the tree. Express every character's personal objective as an observable Boolean condition aligned identically with each `P1/P2/P3/P4` outcome.

### Stage 6 — Generate the Complete 5-Section Playable Game Package
Output all five sections in clean, consistent English (no mixed-script CJK brackets), using the `v2.1` templates in `assets/`, without omitting any section, round, card, or booklet:
1. **Section 1: Game Overview** — Title, 8-field `Resolved Input Configuration`, Setting, Background, Central Incident, Cast List, Tone, and Theme-Item Structural Roles.
2. **Section 2: DM / Host Guide** (`assets/host-guide-template.md`) — Canonical Truth, Dated Timeline (named characters only), Read-Aloud Opening, complete Round-by-Round Progression (`Round 1`–`Round N`), DM Guidance & Fallbacks, Pre-Climax DM Audit Checklist, Red-Herring Reconciliation Table, Single-Source Priority 1->4 Ending Tree, and Boolean-Aligned Personal Objective Matrix.
3. **Section 3: Clues & Evidence Pack** (`assets/clue-card-template.md`) — Every `C01..Ck` and `R01..Rm` promised in Section 2, strictly fencing Player-Facing Card Text (zero `C##`/`R##`/`P#`/spoilers) from DM-Only Notes.
4. **Section 4: Character Booklets** (`assets/character-booklet-template.md`) — Exactly `number_of_players` unique, player-safe booklets (zero `C##`/`R##`/`P1`–`P6`/`PC#`, zero `Round 1+` facts or identity spoilers in *any* field including `Relationships`, `Personal Objectives`, `What You Do NOT Know`, and `Questions to Ask`).
5. **Section 5: Final Solution & Walkthrough** — Concise, non-repetitive explanation citing exact timestamps and player-facing card quotes for every deduction and red-herring rebuttal.

### Stage 7 — Deterministic Consistency Audit & In-Place Repair
1. Run **Checks 1–10** in `references/consistency-checklist.md` (starting with the **Check 1 Structural Completeness & Heading Inventory Gate**).
2. Repair any missing section/round/card/booklet, arithmetic error, leak, overstated inference, or verdict/scoring mismatch **directly in place** before finalizing.
3. Append a concise 10-line **Consistency Audit Summary** at the end of Section 5 reporting exact verified counts (sections, rounds, `C`-cards, `R`-cards, booklets) and `PASS` (or `Not exercised` for Check 3 if no timed devices exist).
