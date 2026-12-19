# Input Contract (v2.0)

This document defines all supported input fields, validation rules, default behaviours, scaling budgets, and unsupported input boundaries for the `duty-rota-jubensha` Skill.

---

## 1. Field Specification Table

| Field Name | Required | Meaning | Accepted Values / Type | Default Behaviour (If Omitted) |
|---|---|---|---|---|
| `theme_items` | Yes | The three mandatory theme items anchored to the scenario | List/string containing all three items from Theme Set 15: `Duty Rota`, `Unknown Number`, `One Person Too Many` | None — stop and ask for all three required theme items |
| `number_of_players` | Yes | Number of human player characters (excluding the dedicated non-playing DM) | Integer: `4`, `5`, or `6` | None — stop and ask for a valid player count (`4`–`6`) |
| `setting` | Yes | Physical place, institution, timeframe, or environment of the scenario | Non-empty free-text description | None — stop and ask for a setting |
| `tone` | No | Emotional atmosphere and narrative register | Free-text description (e.g., `serious`, `oppressive`, `suspenseful`, `darkly comic`, `emotional`) | `serious suspense` |
| `difficulty` | No | Deductive complexity, red-herring density, and deception depth | Enum: `easy`, `medium`, `hard` | `medium` |
| `genre_mode` | No | World-logic boundary governing permissible causes and mechanisms | Enum: `realistic`, `supernatural`, `sci-fi`, `mixed` | `realistic` |
| `round_count` | No | Number of structured playable rounds from opening to climax/verdict | Integer: `4`, `5`, or `6` | `5` |
| `special_requirements` | No | Optional user constraints (character types, tone bounds, forbidden elements, ending preferences, custom timed events, tie rules) | Free-text constraints | `none` |

---

## 2. Default Resolution & Genre Isolation Rule

- Whenever an optional field is omitted, Stage 1 **must explicitly state the resolved default value** in the `Resolved Input Configuration` block at the top of Section 1 (Game Overview).
- **Do not let `setting` silently override `genre_mode`**: If `genre_mode` is omitted (defaulting to `realistic`), the central cause and mechanism must remain strictly non-supernatural and non-sci-fi even if the setting sounds eerie, abandoned, or institutional.
- Honor every valid constraint in `special_requirements` (such as explicit timestamp delays, tie-vote rules, forbidden elements, or role distributions) provided it does not violate Section 4 (Unsupported Inputs).

---

## 3. Player-Count & Difficulty Scaling Budgets

| Parameter | Clue Budget (`C`-Series Core/Supporting Clues) | Red Herring Budget (`R`-Series) | Deductive Profile |
|---|---|---|---|
| **4 players** | `9–11` clues | Per `difficulty` below | Tight four-way interdependence; every player holds a critical lever |
| **5 players** | `11–13` clues | Per `difficulty` below | Layered cross-referencing across overlapping shifts/records |
| **6 players** | `13–15` clues | Per `difficulty` below | Six distinct roles and stakes; zero filler characters |
| **`easy`** | Within player-count range | `1` gentle red herring | Direct clue links, clear timeline anchors, straightforward rebuttal |
| **`medium`** | Within player-count range | `1–2` plausible red herrings | Cross-referencing across 2–3 clues; >=2 plausible suspects |
| **`hard`** | Within player-count range | `2` tightly integrated red herrings | Multi-clue synthesis, >=1 verifiable deliberate lie, strict trade-offs |

*(If `special_requirements` explicitly requests a specific valid red-herring count such as "one gentle red herring", follow `special_requirements`.)*

---

## 4. Unsupported Inputs

The Skill explicitly does **not** support—and must politely refuse with an explanation of which field failed—any input containing:
- Missing or altered `theme_items` (must include all three items from Theme Set 15).
- `number_of_players` below `4` or above `6` (or non-integer).
- Empty or missing `setting`.
- `difficulty` outside `{easy, medium, hard}` or `genre_mode` outside `{realistic, supernatural, sci-fi, mixed}`.
- `round_count` below `4` or above `6` (or non-integer).
- Requests to omit the dedicated DM role or generate single-ending linear fiction.
- Requests requiring external images, audio files, web links, external APIs, or executable code.
