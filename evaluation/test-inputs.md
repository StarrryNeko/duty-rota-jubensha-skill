# Evaluation Test Suite Inputs (T1–T3)

- **Branch**: `evaluation`
- **Owner**: Wu Jianfeng (Role C)
- **Theme Set**: 15 — `Duty Rota` / `Unknown Number` / `One Person Too Many`
- **Protocol**: All three inputs strictly conform to `references/input-contract.md`. Each input is executed in a clean, isolated, tool-free LLM context given only the Skill directory files and the input block below.

---

## Test Case T1 — 4 Players / Chengming Building / Serious / Medium (Supernatural)

```yaml
theme_items:
  - Duty Rota
  - Unknown Number
  - One Person Too Many
number_of_players: 4
setting: Decommissioned Chengming Building, a sealed municipal anomaly-response facility inspected overnight from 22:00 to 04:00
tone: serious investigative with creeping rule-horror tension and emotional weight
difficulty: medium
genre_mode: supernatural
round_count: 6
special_requirements: Frame the players as a four-person urban anomaly-response squad revisiting a sealed tower. Start by framing the extra roster name as an insider threat, then let verifiable evidence uncover a past colleague's sacrifice and force a final choice between premature elimination, pragmatic survival, or a risky collective rescue.
```

---

## Test Case T2 — 5 Players / City Hospital / Oppressive / Hard (Realistic)

```yaml
theme_items:
  - Duty Rota
  - Unknown Number
  - One Person Too Many
number_of_players: 5
setting: Late-night emergency annex and medical records wing of a storm-locked City Hospital during a power rationing blackout
tone: oppressive psychological thriller
difficulty: hard
genre_mode: realistic
round_count: 5
special_requirements: Strictly non-supernatural medical institutional cover-up. At least one player character must maintain a deliberate, verifiable lie about the overnight shift schedule, and at least two red herrings must create competing plausible suspects before the climax.
```

---

## Test Case T3 — 6 Players / Night Mall / Suspenseful / Medium (Realistic)

```yaml
theme_items:
  - Duty Rota
  - Unknown Number
  - One Person Too Many
number_of_players: 6
setting: Flagship downtown shopping mall locked overnight for quarterly high-value inventory audit and security system maintenance
tone: tense urban suspense
difficulty: medium
genre_mode: realistic
round_count: 5
special_requirements: Non-supernatural. Every player must hold a distinct mall role (e.g., security, audit, management, maintenance, tenant, logistics) with an active personal stake so no character feels like filler. Include conflicting alibis and a clear multi-ending resolution.
```
