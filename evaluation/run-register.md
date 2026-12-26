# T1–T3 run register and input review

**Role C · Wu Jianfeng · 17 December 2026 · Baseline v1.0**

The [team checkpoint](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/9327d41/PROGRESS_CHECKPOINT.md) records three isolated generations on 16 December. On 17 December we checked those same files against the Skill, re-scored them and tested decision rules on paper. These are three samples in total. No additional run, live playtest or independent helper score is counted here.

## Reproduction record

- Frozen [Skill](https://github.com/StarrryNeko/duty-rota-jubensha-skill/tree/34bf3e06bea028120e6d6a06f67912fd6535c53d/submission/skill/duty-rota-jubensha) at `34bf3e0`, tree `d9717d3a563012e89b7462f49339973011320ed6`. The same tree is present at A's `548b261`. It contains SKILL.md, two reference files and three Markdown templates. A static inspection found no executable or external dependency.
- [Original archive](https://github.com/StarrryNeko/duty-rota-jubensha-skill/tree/e201fd2e0a47b1baadacc6d6625af3248c96cc82/evaluation) at `e201fd2`. Working copies of all five files matched these Git blobs after CRLF normalization. Keep this snapshot unchanged, including the [preliminary assessment](v1-failure-analysis.md).
- The recorded protocol supplies only the six Skill files and one complete YAML block in a fresh tool-free context. Model identity, decoding settings, exact session prompts beyond the archived inputs, token limits and individual generation times were not recorded. The archive identifies the files as verbatim. File comparison can establish preservation since check-in but cannot independently authenticate a prior model session. No claim of model-size compliance or cross-model performance follows from these runs.

| Artifact | Git blob | Lines | Linked result |
|---|---|---:|---|
| Full inputs | `b3ad9c505e60435ba9196c19652e996410a966f1` | 60 | [All YAML blocks](test-inputs.md) |
| T1 | `98d7d67220380781ed82dc1125032fc4a003bb16` | 498 | [Four players](v1-runs/T1-output.md) |
| T2 | `4d3486f806be86fd6639d7ca715c2c655547b7b1` | 486 | [Five players](v1-runs/T2-output.md) |
| T3 | `2dea17101ed2a287a44863cc50b52828f9ad3740` | 484 | [Six players](v1-runs/T3-output.md) |
| Initial review | `b1e62e1bd2e6a7e2bd77371402494175ee4933b7` | 81 | [F1–F5](v1-failure-analysis.md) |

## 16 December input checks

Each YAML block parses with the three required fields and all five optional fields in the [v1 contract](https://github.com/StarrryNeko/duty-rota-jubensha-skill/blob/34bf3e0/submission/skill/duty-rota-jubensha/references/input-contract.md). All use the exact list `Duty Rota / Unknown Number / One Person Too Many`. Player and round counts are integers from 4 to 6. Settings, tones and special requirements are non-empty strings. The table abbreviates the inputs for comparison. Use the linked blocks verbatim to repeat the tests.

| Case and source | Players + DM | Setting and tone | Difficulty / genre / rounds | Distinct test and observed response |
|---|---|---|---|---|
| [T1](test-inputs.md#L13-L23) | 4 + 1 | Chengming Building, serious rule horror | medium / supernatural / 6 | The roster starts an insider scare. C07–C10 reveal a colleague's sacrifice, C11 offers three choices. |
| [T2](test-inputs.md#L31-L41) | 5 + 1 | City Hospital, oppressive thriller | hard / realistic / 5 | A non-supernatural cover-up. Julian must lie about the rota. C08 challenges it. R01 and R02 implicate different people by round 2. |
| [T3](test-inputs.md#L49-L59) | 6 + 1 | Night mall, tense urban suspense | medium / realistic / 5 | Security, audit, management, maintenance, tenant and logistics each have a stake. Conflicting alibis lead to a vote. Some ballot combinations remain unresolved. |

All three pass input validation. They do not exercise missing-field defaults, easy difficulty or four rounds. The T1 prompt itself requests the sacrifice and rescue arc, so reproducing that arc offers little evidence of generalisation.

## 17 December output inventory

| Case | Sections | Booklets | Rounds | Main + misleading cards¹ | Cards scheduled by round | Booklet C / R references | Card-face C / R references |
|---|---:|---:|---:|---:|---|---:|---:|
| T1 | 5 | 4 | 6 | 12 + 2 | 3, 2, 3, 2, 2, 2 | 0 / 0 | 0 / 0 |
| T2 | 5 | 5 | 5 | 14 + 2 | 5, 4, 3, 3, 1 | 21 / 6 | 3 / 0 |
| T3 | 5 | 6 | 5 | 14 + 2 | 4, 5, 5, 2, 0 | 20 / 7 | 0 / 0 |

¹ Counts distinguish C-series from R-series cards. A C-series card may itself mislead. Each card has a release round, access, reliability, player text and DM note. All 46 unique case/card pairs appear exactly once in the corresponding round schedule and match their availability rounds. The 15 booklets include identity, background, relationships, starting knowledge, secrets, objectives, interaction prompts and deception guidance. Access and truth still require the [substantive review](v1-evidence-review.md).

Reference counts include repeated standalone `C` or `R` followed by two digits in Section 4 and in quoted card faces of Section 3. Exclude DM headings, equipment codes such as `C-01` and PC numbers. T2 card faces contain C05, C04 and C01 at L222, L241 and L252. Counts locate exposures. A neutral cross-reference alone does not establish a spoiler.

## Record for each subsequent run

Use one copy per case. Retain all attempts, including truncated or failed ones. Record unknowns explicitly. Keep T4 with the coordinator until freeze.

| Field | Record at execution |
|---|---|
| Run ID and time | Case, attempt, date/time with timezone, operator |
| Reproduction | Skill commit and tree, contract version, exact input path and lines, input blob, any extra prompt or continuation |
| Environment | Model/version and available settings, context/output limit, fresh context, tools disabled, files supplied |
| Result | Unedited output path and blob, completion/truncation, section and card counts |
| Assessment | B1–B6 scores and evidence lines, issue IDs, severity, unresolved questions |
| Retest | Previous case, change commit, check repeated, outcome and new defects, separate helper review reference |

Revalidate the unchanged input against the revised contract before running. Record any incompatibility rather than silently editing a test. Use `evaluation/v2-runs/T1-output.md` through `T3-output.md` for the first revised attempts. Keep analysis outside the raw files.
