---
name: duty-rota-jubensha
version: "2.0"
description: Reusable pure-text LLM Skill for generating complete, logically verified 4–6 player Jubensha-style tabletop role-playing games with a dedicated DM role, grounded in Theme Set 15 (Duty Rota / Unknown Number / One Person Too Many).
---

# Duty Rota Jubensha Generator Skill (v2.0)

## 1. Purpose, Scope & Compliance

This Skill guides any general-purpose instruction-following LLM (approx. 70B parameters or fewer) to generate a complete, playable, deterministically verified **Jubensha-style tabletop role-playing game** for **4–6 players plus 1 non-playing DM**.

- **Zero external dependencies**: Uses strictly the Markdown files in this Skill directory and the user's structured input. No scripts, tools, APIs, web browsing, plugins, or vendor-specific features are permitted.
- **Zero hard-coded story**: Every game must be constructed fresh from the user's input fields. Never reuse a fixed cast, location, causal plot, or solution across different inputs.
- **Supporting resources in this directory**:
  - `references/input-contract.md` — Input schema, default resolution, clue scaling budgets, and unsupported input rules.
  - `references/consistency-checklist.md` — Deterministic 10-check audit and in-place repair protocol.
  - `assets/canonical-ledger-template.md` — DM-only planning ledger (truth, dated timeline, character intervals, timed-device math, artifact custody, knowledge boundaries, clue access & inference scope).
  - `assets/host-guide-template.md` — Reusable DM guide with Pre-Climax Audit Checklist, Red-Herring Reconciliation Table, and priority-ordered MECE ending rules.
  - `assets/clue-card-template.md` — Reusable clue and red-herring template enforcing a strict DM-only vs. player-facing fence.
  - `assets/character-booklet-template.md` — Reusable player booklet template enforcing full-booklet sanitation and `T_start` temporal fencing.

---

## 2. Multi-Stage Generation Workflow

Execute all seven stages **in strict order**. Do **not** draft Section 3 (Clue Cards) or Section 4 (Character Booklets) until Stages 1–5 are complete.

### Stage 1 — Parse & Validate User Input
1. Validate every provided field against `references/input-contract.md`.
2. Confirm `theme_items` contains all three required items (`Duty Rota`, `Unknown Number`, `One Person Too Many`), `number_of_players` is an integer in `{4, 5, 6}`, and `setting` is non-empty. If any field is invalid or unsupported, stop immediately and explain which field failed.
3. Fill every omitted optional field using its exact documented default (`tone: serious suspense`, `difficulty: medium`, `genre_mode: realistic`, `round_count: 5`, `special_requirements: none`). Never allow `setting` alone to silently override `genre_mode`.
4. Output a concise **Resolved Input Configuration** block at the top of Section 1 showing all eight resolved fields.

### Stage 2 — Structural Mapping of Theme Set 15
Before inventing characters or plot prose, bind all three theme items to **setting-authentic functional roles** (at least two—and ideally all three—must be structurally load-bearing so deleting any of them breaks the mystery):
- **Duty Rota**: An official schedule, roster, shift log, watch list, or sign-in record whose entries, omissions, swaps, or alterations anchor chronology and accountability.
- **Unknown Number**: An unverified communication source (extension, pager, radio channel, phone log, dispatch terminal, or message trail) that creates hidden contact, routing deception, or verifiable timing evidence.
- **One Person Too Many**: A headcount or identity discrepancy (extra logged name, unaccounted entrant, erased predecessor, or unscheduled occupant) whose explanation forces mid-to-late reinterpretation of earlier clues. *(Ensure headcount phrasing is unambiguous—e.g., clearly separate staff count from non-participant occupants/patients/guests.)*

### Stage 3 — Lock the Canonical Truth & Verification Ledger (DM-Only Foundation)
Complete **Tables 1–5** of `assets/canonical-ledger-template.md` before designing prose:
1. **Central Truth & Causal Diversity**: Fix one coherent central truth, responsible cause/actor, motive, exact causal sequence, and any quantitative thresholds needed by the solution. Ground the causal structure authentically in `setting`, `tone`, and `genre_mode`—do not default to a generic "lockdown + financial fraud + silenced whistleblower" template unless requested.
2. **Dated Canonical Timeline (Table 2)**: Record explicit dates whenever events cross midnight (`Day 1` -> `Day 2`) and keep **event time** strictly separate from **log/print/discovery time**.
3. **Character-Location Interval Table (Table 3)**: Sort each player's canonical factual locations chronologically (excluding tagged deliberate lies) and verify `end_i + min_travel_time <= start_{i+1}` with zero overlaps.
4. **Timed Mechanism & Latency Arithmetic Table (Table 4)**: For every timed device, auto-dial, forwarding rule, alarm, or delayed log, verify `trigger_time + documented_delay == logged_event_time` within stated precision. Explicitly separate **delay** from **event duration** and **print time**.
5. **Unique Physical Artifact Custody Table (Table 5)**: Distinguish each **identifier** (code/ID), its **physical carrier** (paper/tag/keycard/device), and its **digital/system state** so no unique physical item is placed in two locations simultaneously.

### Stage 4 — Design Cast, Relationships & Knowledge Boundaries
Create exactly `number_of_players` distinct player characters and complete **Table 6** of `assets/canonical-ledger-template.md`:
1. **Setting-Grounded Naming & Anti-Cliché Rule**: Choose culturally and setting-appropriate names tailored to the scenario. Avoid overused thriller stock names (e.g., `Elena Rostova`, `Marcus Webb/Cole`, `Arthur Bell/Pendelton`, `Julian Vance`, `Victor Sterling`) and avoid repeating names across runs.
2. **Zero Filler Characters Invariant**: Every character must hold all four elements:
   - At least one **exclusive starting fact or resource** (`<= T_start`);
   - At least one **active secret or vulnerability** making them a plausible suspect or conflicted ally;
   - Direct **relational ties to at least two other players**;
   - One **irreplaceable role, vote, or action lever** in the climax.
3. **Multi-Suspect Friction**: Ensure at least two characters appear plausibly suspicious during early/mid rounds, and create constructive tension among personal objectives.
4. **Knowledge Boundary & Temporal Fence (Table 6)**: Tag every fact with its **source** and **earliest release round** (`<= T_start` vs. `Round k`). Separate verified starting knowledge, explicitly unknown facts (DM reference only), and **authorized deliberate lies/concealments** (each paired with its canonical truth and a rebutting clue).

### Stage 5 — Design Clue System, Access Guarantees & Deterministic Endings
Complete **Table 7** of `assets/canonical-ledger-template.md` and lock the full clue & resolution architecture:
1. **Scaled Clue & Red-Herring Budgets** (per `references/input-contract.md`):
   - `4 players`: `9–11` clues (`C01+`); `5 players`: `11–13` clues; `6 players`: `13–15` clues.
   - Red herrings (`R01+`): `1` (`easy`), `1–2` (`medium`), `2` (`hard`)—or honor an explicit valid count in `special_requirements`.
   - Every red herring's raw player-facing text must remain **100% factually true** under the Canonical Truth while inviting a disprovable false inference.
2. **Lawful Access, Anti-Soft-Lock & Exact Inference Scope (Table 7)**:
   - Every core solution fact and every quantitative threshold cited in Section 5 must be backed by >=1 player-accessible clue.
   - Every clue's acquisition method must be **lawful under current scene rules** (e.g., if characters are confined to a room, specify an authorized escort, proxy delivery, terminal access, or scheduled broadcast rather than contradicting confinement).
   - Every essential secret held by a player must have a **scheduled DM fallback release** if that player refuses to confess.
   - State each clue's **exact inference scope** (e.g., a single timestamped PIN or dropped tool proves point-in-time contact, never continuous presence over a wider window unless corroborated).
3. **Priority-Ordered MECE Ending Decision Tree & Objective Matrix**:
   - Design **3 distinct endings** (plus a clearly scoped variant only if fully specified in prerequisites and objective scoring) while keeping the central truth immutable.
   - State exact **eligible voters/participants**, **quorum/majority thresholds**, **tie-breaking / dissent rules** (including `2–2`, `2–2–1`, `3–3` splits and partial volunteer commitments), and **strict top-to-bottom priority (`Priority 1 -> Priority 2 -> Priority 3 -> Catch-All Fallback`)** so **every** valid decision state maps to **exactly one** ending (zero gaps, zero overlaps).
   - Ensure every player's personal objective has observable Pass/Fail scoring criteria under **every** reachable ending.

### Stage 6 — Generate the Complete Playable Game Package
Render the complete game cleanly in consistent output language and punctuation (no mixed-script CJK brackets or stray non-ASCII punctuation inside English text), using the `v2.0` templates in `assets/`, in this exact 5-section order:
1. **Section 1: Game Overview** — Title, Resolved Input Configuration (all 8 fields), Setting, Basic Background, Central Incident, Cast List (`number_of_players` roles), Overall Tone, and Structural Role of the Three Theme Items.
2. **Section 2: DM / Host Guide** — Formatted via `assets/host-guide-template.md`, including Full Canonical Truth, Dated Canonical Timeline (with separate log/print time where relevant), Starting Situation & Read-Aloud Opening, Round-by-Round Progression (`round_count` rounds), DM Guidance & Fallback Paths, **Pre-Climax DM Audit Checklist**, **Red-Herring Reconciliation Table**, **Priority-Ordered Ending Decision Tree + Decision-State Coverage Table**, and **Complete Personal Objective Scoring Matrix**.
3. **Section 3: Clues & Evidence Pack** — All numbered `C`-series and `R`-series cards formatted via `assets/clue-card-template.md`, enforcing a strict **DM-Only vs. Player-Facing Fence** (zero internal IDs `C##`/`R##`/`PC#` or spoilers inside the player-facing quote block).
4. **Section 4: Character Booklets** — Exactly `number_of_players` self-contained booklets formatted via `assets/character-booklet-template.md`. Enforce **Full-Booklet Sanitation**: zero internal IDs (`C##`/`R##`/`PC#`), zero Round 1+ discoveries or future prompts in *any* subsection (`Relationships`, `What You Know`, `Questions to Ask`, etc.), and neutral non-spoiler phrasing in `What You Do NOT Know`.
5. **Section 5: Final Solution & Walkthrough** — Concise, non-repetitive explanation of the central truth, responsible cause, motive, step-by-step mechanism (matching exact arithmetic from Table 4), chronological recap, clue-by-clue proof chain (respecting Table 7 inference limits), and red-herring reconciliation.

### Stage 7 — Deterministic Consistency Audit & In-Place Repair
1. Execute **Checks 1–10** in `references/consistency-checklist.md` against your completed Sections 1–5 and Canonical Ledger.
2. If any check fails (interval overlap, device-delay math error, booklet ID/foreknowledge leak, timestamp drift, ending gap/overlap, unlawful clue access, or overstated inference), repair the offending passage **directly in place** before finalizing (fixing arithmetic in the ledger first if needed, then syncing downstream sections).
3. Append a concise **Consistency Audit Summary** at the end of Section 5 listing `PASS` (or `Not exercised` for Check 3 if no timed device is used) for Checks 1–10 and briefly stating any repairs made.
