---
name: duty-rota-jubensha
version: "1.0"
description: Reusable pure-text LLM Skill for generating complete 4–6 player Jubensha-style tabletop role-playing games with a dedicated DM role, grounded in Theme Set 15 (Duty Rota / Unknown Number / One Person Too Many).
---

# Duty Rota Jubensha Generator Skill (v1.0)

## 1. Purpose & Scope

This Skill guides any general-purpose instruction-following LLM (approx. 70B parameters or fewer) to generate a complete, playable, logically consistent **Jubensha-style tabletop role-playing game** for **4–6 players plus 1 non-playing DM**.

- **Zero external dependencies**: Uses only the Markdown files in this Skill directory and the user's structured input. No scripts, tools, web browsing, APIs, or vendor-specific features are required.
- **No hard-coded story**: Every scenario must be created fresh from the user's input fields. Never reuse a fixed cast, location, or plot across different inputs.
- **Supporting resources**:
  - `references/input-contract.md` — Input schema, defaults, and validation rules.
  - `references/consistency-checklist.md` — Consistency verification checklist.
  - `assets/character-booklet-template.md` — Reusable player character booklet template.
  - `assets/host-guide-template.md` — Reusable DM guide and ending resolution template.
  - `assets/clue-card-template.md` — Reusable clue and red-herring template.

---

## 2. Multi-Stage Generation Workflow

Execute the following seven stages **in strict order**. Do not write player booklets before completing Stages 1–5.

### Stage 1 — Parse & Validate User Input
1. Read all fields against `references/input-contract.md`.
2. Confirm `theme_items` contains all three required items (`Duty Rota`, `Unknown Number`, `One Person Too Many`) and `number_of_players` is `4`, `5`, or `6`. If unsupported, stop and explain which field is invalid.
3. Fill any omitted optional fields using their documented defaults (`tone`, `difficulty`, `genre_mode`, `round_count`, `special_requirements`).
4. State the resolved input configuration briefly at the top of the Game Overview.

### Stage 2 — Structural Mapping of the Three Theme Items
Before inventing characters, bind all three theme items to **setting-authentic functional roles** so none of them is mere decoration (at least two must be structural to the central mechanism, timeline, or solution; ideally all three):
- **Duty Rota**: An official schedule, roster, shift register, or sign-in record whose entries, omissions, or alterations anchor the timeline and accountability.
- **Unknown Number**: An unverified communication source (phone call, internal extension, radio channel, pager, or message log) that introduces hidden contact, suspicion, deception, or a verifiable communication trail.
- **One Person Too Many**: A headcount or identity discrepancy (an extra name, unaccounted individual, erased predecessor, or hidden occupant) that forms the core mystery and forces reinterpretation of earlier clues.

### Stage 3 — Establish the Canonical Truth & Timeline (DM-Only Foundation)
Create a single, fixed **Canonical Truth Ledger** before drafting any narrative prose:
1. **Central Truth**: Exactly one coherent explanation of what really happened.
2. **Responsible Party / Hidden Cause**: Who or what caused the central incident (consistent with `genre_mode`).
3. **Motive / Underlying Conflict**: Why it happened and what stakes remain during the game.
4. **Method / Mechanism**: Exact sequence of actions or rules that produced the current situation.
5. **Canonical Timeline**: Chronological table of key events (both pre-game backstory and in-game rounds) with unambiguous timestamps and character locations.

### Stage 4 — Design Cast, Relationships & Knowledge Boundaries
Create exactly `number_of_players` distinct player characters (no filler roles; every player must have a reason to talk, suspect, defend, and decide):
1. Assign each character a distinct public role tailored to `setting`, a personal secret, a hidden relationship to at least two other characters, and at least one personal objective (create natural tension between some objectives).
2. Ensure **at least two characters** are plausibly suspicious during the early/mid game.
3. Build a **Knowledge Boundary Table** specifying:
   - What each character knows at game start.
   - What each character explicitly does NOT know.
   - Any deliberate lies or concealments (explicitly tagged as intentional deception, distinct from facts).

### Stage 5 — Design Clue System, Red Herrings & Multiple Endings
1. Create a numbered clue list (`C01`, `C02`, ...) scaled to `number_of_players` and `difficulty` (minimum 8 clues for 4 players, 10 for 5 players, 12 for 6 players).
2. For each clue, specify: title, round available, location/holder, player-facing text, reliability (`Reliable`, `Incomplete`, `Misleading`, or `Deliberately False`), and what deduction it supports.
3. Include **1–2 Red Herrings** (`R01`, ...) that create plausible alternative suspicion while remaining **100% logically compatible** with the Canonical Truth and Timeline.
4. Design **3 distinct story endings** (e.g., Bad / Failure Ending, Partial / Compromise Ending, True / Optimal Ending) plus clear rules for evaluating each character's personal objectives. The central truth stays fixed across all endings; endings diverge based on player choices, accusations, alliances, and evidence uncovered.

### Stage 6 — Generate the Complete Playable Game Package
Using the templates in `assets/`, output the full game in the following order:
1. **Section 1: Game Overview** (Title, Resolved Input, Setting, Basic Background, Central Incident, Cast List, Overall Tone, Structural Role of the Three Theme Items).
2. **Section 2: DM / Host Guide** (Full Canonical Truth, Canonical Timeline, Starting Situation, Round-by-Round Flow across `round_count` rounds, Clue Release Schedule, DM Response Rules for key player decisions, Ending Trigger Conditions, Personal Objective Scoring Rules).
3. **Section 3: Clues & Evidence Pack** (All numbered clues and red herrings formatted via `assets/clue-card-template.md`, clearly separating player-facing card text from DM-only notes).
4. **Section 4: Character Booklets** (One complete, self-contained booklet per player formatted via `assets/character-booklet-template.md`; no booklet may leak DM-only truth or another player's secret unless listed in the Knowledge Boundary Table).
5. **Section 5: Final Solution & Walkthrough** (Complete explanation of the central truth, responsible cause, motive, mechanism, timeline, how every major clue leads to the conclusion, and why every red herring is compatible with the truth).

### Stage 7 — Final Consistency Audit & Repair
Before finalizing your output, run every item in `references/consistency-checklist.md`. If any contradiction, inaccessible clue, timeline mismatch, or knowledge leak is found, fix the offending text directly before outputting the final game. Include a concise **Consistency Audit Summary** at the end confirming the checks passed.
