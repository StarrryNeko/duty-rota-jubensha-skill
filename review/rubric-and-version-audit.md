# Independent Rubric Audit & Version-Comparison Discrepancy Log (v1.0 -> v2.0 -> v2.1)

- **Branch**: `evaluation-review`
- **Reviewer**: Project Coordinator (Role C-Helper, Independent Reviewer)
- **Date**: 2026-12-21 (Asia/Shanghai)
- **Rubric Basis**: Course brief `Jubensha.md` Section 11 (B1 Theme /5, B2 Constraints & Completeness /5, B3 Logical Consistency /7, B4 Solvability & Fairness /5, B5 Playability /5, B6 Narrative /3; Total /30)
- **Evaluated Archives**:
  - `v1.0` (`e201fd2`, Skill `34bf3e0`): `evaluation/v1-runs/T1–T3-output.md`
  - `v2.0` (`271c79c`, Skill `3e33b99`, local `Qwen3.5-4B`): `evaluation/v2-runs/T1–T3-output.md`
  - `v2.1` (`a82cdee`, Skill `fb06c72`, local `Qwen3.5-4B`): `evaluation/v2.1-runs/T1–T3-output.md`

---

## 1. Independent Score Comparison vs. Role C Working Baseline

| Version & Case | Model Context | Role C Score (/30) | Independent Audit (/30) | Delta | Key Verification & Discrepancy Notes |
|---|---|---:|---:|---:|---|
| **v1.0 · T1** | Isolated mid-tier LLM | 25.5 | **26.0** | +0.5 | Confirmed F3 timing leaks (`L65, L412–415`), F6 coat/descent drift (`L55, L74, L272`), and F7 partial-rescue conflict (`L168, L172, L178`). Slight +0.5 on B4 because 15% threshold (`L56`) is background context while `C11` (`L323`) supplies the actionable 4% crisis and 04:00 cutoff. |
| **v1.0 · T2** | Isolated mid-tier LLM | 23.0 | **22.5** | -0.5 | Confirmed F1 location overlap (`01:26–01:28`, `L73/L77/L361–362`), F2 PLAR 3s-vs-4min error (`01:37` -> `01:41`, `L57/L192/L261`), F3 severe leaks (`L332, L389, L413`), and F7 uncovered/overlapping verdicts (`L116–125`). Additional -0.5 on B3 for severe cumulative impact of two independent math contradictions + booklet spoilers despite an all-PASS self-audit (`L478–480`). |
| **v1.0 · T3** | Isolated mid-tier LLM | 25.0 | **25.0** | 0.0 | Full agreement. Confirmed F3 premature phone prompt (`L442, L446`), F6 timestamp drift (`21:50` vs `21:55`; `23:56` vs `23:58`), F7 uncovered/overlapping votes (`L124–143`), and F8 room-confinement vs search mismatch (`L102, L121–123`). |
| **v2.0 · T1** | Local `Qwen3.5-4B` | 21.0 | **21.0** | 0.0 | Full agreement. Verified `C/R` booklet tags dropped to `0/0/0`, but `R01`/`R02` promised (`L65–66`) were missing from Section 3 (`L221–486`), trigger times clashed (`L605–612`), and 2–2 tie rules clashed (`L193/L201/L209`). |
| **v2.0 · T2** | Local `Qwen3.5-4B` | 17.5 | **17.5** | 0.0 | Full agreement. Verified severe B2 loss from omitted Section 2 host round flow (`L295–432` starts at Section 3) alongside improved 24/24 priority-tree coverage (`L263–281`). |
| **v2.0 · T3** | Local `Qwen3.5-4B` | 21.5 | **21.5** | 0.0 | Full agreement. Verified negative 10-minute travel interval (`L72`), broken R01/R02 rebuttals (`L709–710`), and priority-tree vs lookup-table disagreement (`L267–278`). |
| **v2.1 · T1** | Local `Qwen3.5-4B` | 17.5 | **17.5** | 0.0 | Full agreement. Verified 5/6/4 sections/rounds/booklets recovered cleanly, `0/0/0` booklet ID leaks, but 4B model still dropped `R01` card (`L432–451`), extended clock to `29:00` (`L57`), and drifted on zero-minute travel (`L56–57`). |
| **v2.1 · T2** | Local `Qwen3.5-4B` | 17.0 | **17.5** | +0.5 | Confirmed 5-round host sequence recovered (`L222–246`) and Pre-Climax Audit present (`L253`). Slight +0.5 on B2 for full recovery of Section 2 structure vs `v2.0`, while agreeing missing `R`-cards and 04:00+15s vs 04:02 drift (`L58`) remain real 4B failures. |
| **v2.1 · T3** | Local `Qwen3.5-4B` | 17.0 | **17.0** | 0.0 | Full agreement. Verified 9 C + 2 R (below 13–15 budget despite `L708` claiming 13), `23:58 + 15m = 00:05` arithmetic error (`L51`), and ungrounded rebuttals (`L266–267`). |

---

## 2. Independent Synthesis: Why `v2.1` Regressed on `Qwen3.5-4B` Yet Succeeded on Production & Blind Runs

An important methodological finding emerges from comparing Role C's controlled `Qwen3.5-4B` experiments (`51.5/90` mean `17.17/30`) against Role B's production run on `DeepSeek-V4.1-Flash` (`29.5/30`) and the Coordinator's unseen blind test `T4` on locked `v2.1`:

1. **Strict instruction density vs. 4B capacity ceiling**: Moving from `v1.0` to `v2.0`/`v2.1` eliminated standalone `C##/R##/P#` booklet tag leaks (`0/0/0`), eliminated redundant lookup tables (`v2.1` single-source Priority 1–4 tree), and restored T2's missing 5-round Host Guide in `v2.1`. However, a quantized **4B non-thinking model (`Qwen3.5-4B Q4_K_M`)** sits near the lower extreme of the course's `<=70B` target class; enforcing 10 simultaneous arithmetic, custody, quote-grounding, and sanitation constraints in one 18k-token single-pass generation exceeds 4B's arithmetic and long-horizon counting reliability (e.g., claiming 13 cards while outputting 9).
2. **High leverage on standard `~70B`-class / general-purpose instruction models**: On capable instruction-following models that can actually execute `v2.1`'s Stage 3–5 compact ledger and Stage 7 10-check repair loop, `v2.1` prevents *every* `v1.0` failure family (`F1–F8`), achieving near-perfect logical consistency, spotless booklet sanitation, and deterministic MECE endings (verified independently in `review/final-game-audit.md` and `review/blind-test-T4/blind-evaluation.md`).
3. **Reporting Integrity Requirement for Q6**: Role C's `Qwen3.5-4B` scores must remain transparently documented in Q6 as an honest lower-bound stress test—never hidden and never conflated with Role B's `DeepSeek-V4.1-Flash` production run or the Coordinator's T4 blind-test run.
