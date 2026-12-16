# Reusable Jubensha Gameplay & Template Design Draft (B -> A Handoff)

- **Branch**: `game-design`
- **Owner**: Cui Jianyu (Role B)
- **Purpose**: Domain-agnostic structural templates and playability mechanisms to be integrated into `duty-rota-jubensha` Skill (`v2.0`). Contains zero pre-written story content from *The Fifth Code*.

---

## 1. Core Structural Guarantees (Playability & Solvability)

To prevent LLM-generated Jubensha scripts from collapsing into linear fiction or unsolvable mysteries, every generated game must enforce five reusable invariants:

1. **Canonical-First Ledgering**: Lock the central truth, timeline, character locations, knowledge boundaries, and deliberate lies in explicit tables *before* drafting player booklets.
2. **Non-Blocking Evidence Guarantee (Anti-Soft-Lock)**: Every piece of evidence required for the core solution must have either (a) a public/location-based acquisition path or (b) a scheduled fallback release in the DM Guide if a secret-holding player refuses to confess.
3. **Zero Filler Characters (4–6 Player Scaling)**: Every player character must hold at least:
   - One exclusive starting fact or resource;
   - One active secret or vulnerability making them a plausible suspect or conflicted ally;
   - Direct relational ties to at least two other players;
   - One irreplaceable role or vote/action lever in the climax.
4. **Controlled Friction & Staged Reinterpretation**: Early rounds should present a plausible surface hypothesis (e.g., an insider traitor or simple accident); mid-to-late clues must reframe earlier evidence rather than merely adding disconnected trivia.
5. **Deterministic Multi-Ending Tree + Personal Objective Matrix**: The DM must never guess who won. Endings are determined by observable player choices and verified evidence checklists, and each player's personal objective has explicit pass/fail criteria independent of or intersecting with the main ending.

---

## 2. Reusable Canonical Ledger Templates (Recommended for `assets/canonical-ledger-template.md`)

### 2.1 Central Truth & Mechanism Box
- **Central Truth (1 sentence)**: `[Immutable core reality]`
- **Responsible Party / Hidden Cause**: `[Actor / Force / Institutional Failure]`
- **Motive / Underlying Conflict**: `[Why it began and why it escalates tonight]`
- **Mechanism / Exact Sequence**: `[Step 1 -> Step 2 -> Step 3]`
- **Theme-Item Structural Roles**:
  - `Duty Rota`: `[Exact structural role in timeline / accountability / handoff]`
  - `Unknown Number`: `[Exact structural role in secret contact / deception / verification]`
  - `One Person Too Many`: `[Exact structural role in hidden identity / missing record / reinterpretation]`

### 2.2 Canonical Timeline & Character-Location Matrix
| Time | Canonical Event | Exact Location | Character Locations (All Players P1–Pn) | Supporting Clue ID(s) |
|---|---|---|---|---|
| `[T-1]` | `[Pre-game origin event]` | `[Loc]` | `P1:..., P2:..., ...` | `[C01, C02]` |
| `[T-2]` | `[Triggering incident]` | `[Loc]` | `P1:..., P2:..., ...` | `[C03, C04]` |
| `[T-3]` | `[Cover-up / aftermath]` | `[Loc]` | `P1:..., P2:..., ...` | `[C05]` |

### 2.3 Knowledge Boundary & Deliberate-Lie Matrix
| Character | Known Facts (Verified) | Explicitly Unknown Facts (Forbidden in Booklet) | Deliberate Lie / Concealment (Tagged) | Truth Behind the Lie |
|---|---|---|---|---|
| `P1` | `[Facts]` | `[Facts]` | `[Exact cover story or omission]` | `[Canonical truth]` |

### 2.4 Clue-to-Solution Dependency Map
| Solution Fact | Required Supporting Clues (Min 1 Player-Accessible) | Earliest Round | Fallback Path If Player Withholds |
|---|---|---|---|
| `[Core Fact 1]` | `[C01 + C05]` | `Round 2` | `[DM public broadcast / audit log in Round 3]` |

---

## 3. Recommended Upgrades for Skill v2.0

Based on tabletop playtesting principles, the following additions should be merged into `skill-development` after v1.0 testing:

1. **Strict DM-Only vs. Player-Facing Fence**: Wrap player-facing clue card text in explicit quote blocks with zero interpretive spoilers; place reliability labels, probing questions, and fallback release rules strictly inside a DM-only subsection.
2. **Pre-Climax DM Audit Checklist**: Add a structured penultimate-round checklist in the Host Guide so the DM can track which clues have been found and announce remaining open choices without giving away the answer.
3. **Explicit Red-Herring Reconciliation Table**: Require every red herring (`R01`, `R02`) to state (a) the false inference it invites, (b) the exact clue that disproves or reframes it, and (c) why its raw physical text remains 100% true under the Canonical Truth.
4. **Scaled Clue & Location Budgets**:
   - 4 players: 9–11 clues + 1–2 red herrings
   - 5 players: 11–13 clues + 2 red herrings
   - 6 players: 13–15 clues + 2 red herrings
