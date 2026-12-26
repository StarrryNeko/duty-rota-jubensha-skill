# Input Contract (v2.1)

Defines all 8 supported input fields, default resolution, scaling budgets, and unsupported inputs for `duty-rota-jubensha`.

## 1. Field Specification

| Field | Required | Meaning | Accepted Values / Type | Default If Omitted |
|---|---|---|---|---|
| `theme_items` | Yes | Mandatory Theme Set 15 items | All three: `Duty Rota`, `Unknown Number`, `One Person Too Many` | Refuse and request Theme Set 15 |
| `number_of_players` | Yes | Human players (excluding DM) | Integer: `4`, `5`, or `6` | Refuse and request `4`–`6` |
| `setting` | Yes | Place, institution, timeframe | Non-empty free text | Refuse and request a setting |
| `tone` | No | Narrative register and mood | Free text (e.g., `serious`, `oppressive`, `darkly comic`) | `serious suspense` |
| `difficulty` | No | Deductive and deception depth | Enum: `easy`, `medium`, `hard` | `medium` |
| `genre_mode` | No | World-logic causal boundary | Enum: `realistic`, `supernatural`, `sci-fi`, `mixed` | `realistic` |
| `round_count` | No | Structured playable rounds | Integer: `4`, `5`, or `6` | `5` |
| `special_requirements` | No | Extra valid user constraints | Free text (roles, forbidden tropes, timing/tie rules) | `none` |

## 2. Default Resolution & Clue Scaling

- Stage 1 must explicitly print all 8 resolved fields at the top of Section 1. Never let `setting` silently override omitted `genre_mode` (which stays `realistic`).
- **Ordinary Clues (`C`-series)**: `4 players` = `9–11`; `5 players` = `11–13`; `6 players` = `13–15`.
- **Red Herrings (`R`-series)**: `easy` = `1`; `medium` = `1–2`; `hard` = `2` (or follow an explicit valid count in `special_requirements`).
- **Difficulty Profile**: `easy` (direct links, 1 gentle RH); `medium` (2–3 clue cross-refs, >=2 suspects); `hard` (multi-clue synthesis, >=1 verifiable deliberate lie, strict trade-offs).

## 3. Unsupported Inputs (Refuse in Stage 1)

Missing/altered Theme Set 15 items; `number_of_players` or `round_count` outside `4`–`6`; empty `setting`; invalid `difficulty` or `genre_mode`; requests to omit the DM, write single-ending linear fiction, or rely on images, audio, URLs, APIs, plugins, or code.
