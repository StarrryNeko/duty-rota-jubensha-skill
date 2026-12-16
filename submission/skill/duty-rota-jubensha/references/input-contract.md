# Input Contract (v1.0)

This document defines all supported input fields, their validation rules, and default behaviour for the `duty-rota-jubensha` Skill.

## Field Specification Table

| Field Name | Required | Accepted Values / Type | Default Behaviour (If Omitted) |
|---|---|---|---|
| `theme_items` | Yes | Must include all three items from Theme Set 15: `Duty Rota`, `Unknown Number`, `One Person Too Many` | None — stop and ask for the required theme set |
| `number_of_players` | Yes | Integer: `4`, `5`, or `6` | None — stop and ask for a valid player count (4–6) |
| `setting` | Yes | Free-text description of place, institution, or environment | None — stop and ask for a setting |
| `tone` | No | Free-text description (e.g., `serious`, `oppressive`, `suspenseful`, `darkly comic`, `emotional`) | `serious suspense` |
| `difficulty` | No | Enum: `easy`, `medium`, `hard` | `medium` |
| `genre_mode` | No | Enum: `realistic`, `supernatural`, `sci-fi`, `mixed` | `realistic` |
| `round_count` | No | Integer: `4`, `5`, or `6` | `5` |
| `special_requirements` | No | Free-text constraints (narrative focus, tone boundaries, forbidden elements, ending preferences) | `none` |

## Difficulty Scaling Guidelines

- **easy**: Direct clues, clear timeline markers, 1 gentle red herring, explicit prompts in character booklets.
- **medium**: Moderate cross-referencing across 2–3 clues, 1–2 plausible red herrings, balanced suspicion across at least 2 characters.
- **hard**: Layered deductions requiring multi-clue synthesis, deliberate deception by at least one character, 2 tightly integrated red herrings, stricter decision trade-offs.

## Unsupported Inputs

The Skill explicitly does **not** support:
- Player counts below `4` or above `6`.
- `round_count` values outside `4`–`6`.
- Requests to omit the DM role or generate single-ending linear fiction.
- Requests requiring external images, audio files, web links, or executable code.
