# Run register · 19 December 2026

Role C · PR #3 · Beijing time (UTC+08:00)

## What was tested

- The [original archive](run-register.md) and [17 December scores](v1-evidence-review.md) remain the baseline. Its model and decoding settings were never recorded.
- The primary reruns used [v2.0 at 3e33b99](https://github.com/StarrryNeko/duty-rota-jubensha-skill/tree/3e33b99/submission/skill/duty-rota-jubensha), tree `7bfb36d8620b22607acda4a1f53e774f12833b02`. The [paired assessment](v1-v2-comparison.md) and [line evidence](v2-evidence-review.md) cover these first attempts.
- Three supplementary controls then used [v1.0 at 34bf3e0](https://github.com/StarrryNeko/duty-rota-jubensha-skill/tree/34bf3e0/submission/skill/duty-rota-jubensha), tree `d9717d3a563012e89b7462f49339973011320ed6`, with the same local model and decoding settings. They check specific features sensitive to a model change. They have no replacement B1–B6 scores and do not enter the baseline, averages or blind test.
- All six use the [same inputs](test-inputs.md) at `e201fd2` (blob `b3ad9c505e60435ba9196c19652e996410a966f1`). T1 L13–23, T2 L31–41 and T3 L49–59 respectively contain 708, 591 and 586 UTF-8 bytes including a final LF. Each matched its [recorded SHA-256](day-1-supplement.md). Both contracts accept all three themes, the requested 4/5/6 players, nonempty settings, tones, medium/hard/medium difficulty, supernatural/realistic/realistic mode, 6/5/5 rounds and the original constraints. No default or migration was needed.

## Capture procedure

Role C used local automated text inference and an AI-assisted evidence review. Each of the six samples used a fresh process with a single user message, no prior history, no tools available to the model, no example outputs, no feedback and no access to the other samples. All inference was local. No live tabletop session or independent reviewer score is claimed.

| Parameter | Value |
|---|---|
| Model | Qwen3.5-4B, Unsloth Q4_K_M GGUF, non-thinking chat format |
| Model SHA-256 | `00fe7986ff5f6b463e62455821146049db6f9313603938a70800d1fb69ef11a4` |
| Local runtime | llama.cpp b13489, Windows CUDA build, RTX 5080 |
| Token limits | 32,768 context, 18,000 generated, context shifting off |
| Sampling | Seed 1219, temperature 0.7, top-k 20, top-p 0.8, min-p 0, repetition penalty 1.05 over 64 tokens |
| Attempts | One per version and case, in the order below. All six reached the model's end marker. No continuation, selection or manual game edits. |

The runtime identifies the experiment only. The submitted Skill needs only the files and input. The operator instruction was the following, with the version number changed to v1.0 for controls.

> Execute the attached Skill v2.0 on the input below. Follow Stages 1 through 7 in order without skipping checks. Return the complete English game in Markdown, including all five sections and the consistency audit. Give full cards and individual booklets. No commentary outside the package.

After one blank line, each file was headed by `=== relative/path ===` on its own line. The order was `SKILL.md`, `references/input-contract.md`, `assets/canonical-ledger-template.md` (v2 only), `assets/host-guide-template.md`, `assets/clue-card-template.md`, `assets/character-booklet-template.md`, then `references/consistency-checklist.md`. File bodies came from the Git objects. One LF separated consecutive file blocks. The final block was followed by a blank line, `=== Input ===` and the exact YAML body without fences. The archive excludes the runtime's end marker and console padding, uses LF with one final newline and retains all response text, including extra execution logs, duplicated sections, spacing and unsupported PASS claims.

## Output identity

| Sample | Start–finish | Bytes | Lines | Git blob | SHA-256 (LF) |
|---|---|---:|---:|---|---|
| [v2 T1](v2-runs/T1-output.md) | 09:25:38–09:26:44 | 42498 | 648 | `758864c456ec917ab829d8c958cd47bbb76fb5a4` | `a924d67788f48cb7000ca8b723666ef030f2f059d435432d08f80875020d8e8d` |
| [v2 T2](v2-runs/T2-output.md) | 09:26:44–09:27:55 | 45051 | 610 | `0278cc1ad291391ae4e0b05775844a4b86d5d21d` | `efc294850f963e6cc2f6815a987196ff916e846bfb619ef76d43240cd6c67e0a` |
| [v2 T3](v2-runs/T3-output.md) | 09:27:55–09:29:08 | 43697 | 727 | `2cb876c5099f6a818d072c4a6b97e499bf9246f0` | `e07d8c15311ff99827db00e72e07da5b741309d03b7bd2d1f28d96c456fedf6e` |
| [Control T1](v1-control/T1-output.md) | 09:29:09–09:29:56 | 32829 | 474 | `7f2115c7838e4f9d6e52ff43cf48eea8a7ede73c` | `39b01ba1fd5cd6971edf8c8781bbb51a0cc20e90dc0353045b9cc49200253ab1` |
| [Control T2](v1-control/T2-output.md) | 09:29:56–09:30:42 | 32881 | 424 | `781ff4e6d10beae0c13616e6bf3c263602c8831b` | `1878ccbbc031a8c8710647a54b0e18847379c5a719237ff7eefa7a5a659caab7` |
| [Control T3](v1-control/T3-output.md) | 09:30:42–09:31:36 | 39039 | 568 | `0b8b3fe26e49c654e82e6778f2bdc5656f0ed201` | `51501d75b74d50020cf7568ca766381901361729de1927f0e970769890242d0b` |

## Same-model checks

Count actual card headings, excluding plans and repeated references. Count standalone C or R followed by two digits in only the actual booklet section, excluding the post-booklet audit. Repeated mentions count individually. For T2 v2, stop at L553. The R01 and R02 references at L569 are in the audit. The T2 relationship labels P1–P5 are recorded separately.

| Case | v1 control cards C + R | v2 cards C + R | v1 control / v2 booklet labels C or R | Host decision test |
|---|---|---|---|---|
| T1 | 8 + 1 (L238–336) | 12 + 0 (L223–483) | 0 / 0 | v1 L219–224 gives three choices without a split procedure. v2 L193 sends a tie to fallback but L201 requires a different condition. |
| T2 | 9 + 2 (L205–293) | 6 + 2 (L299–428) | 0 / 0 | v1 L185–190 offers narrative outcomes without an explicit split rule. v2 L263–273 resolves a split to Partial unless an overriding pact or purge applies. |
| T3 | 12 + 2 (L241–380) | 13 + 2 (L296–521) | 0 / 0 | v1 L218–223 leaves a split unspecified. v2 L259–278 resolves it but contradicts itself on an incomplete innocent accusation. |

For the controls the booklet ranges are L338–433, L295–368 and L382–513. The revised ranges are L487–590, L432–553 and L525–678. The absence of C/R labels also in the v1 controls limits the claim that v2 removed that pattern. The clearest same-model gain is the explicit hospital tie procedure. The clearest loss is that the hospital control has a five-round guide (L173–179) and the revision does not. No blind case was used. One seed and one model per version here do not establish a reliable average effect.
