# Designing and evaluating a reusable Jubensha Skill
*Duty Rota / Unknown Number / One Person Too Many · Version 2.0*

# Q1. Design Philosophy

A player who says “I was on duty” may be telling the truth about the rota and lying about where they were. That distinction is the starting point of our design. A language model has to maintain what happened, what the records say and what each person believes. The game works when players can discover the differences by talking to each other and checking evidence.

We designed a guided mystery for four to six players and a separate Dungeon Master (DM). Each player receives a private booklet. Over four to six rounds the DM introduces events and evidence. The group has one central mystery to solve and three possible outcomes. Identifying the hidden cause and agreeing on what to do about it are separate achievements. A character can meet a personal objective even when the group reaches a costly ending.

**Fix the explanation first.** The generator starts with the user's constraints and assigns a function to each theme. It then records a cause, a motive, a sequence of events, the people and objects involved, and any numerical thresholds a solution needs. These facts constrain every later account. An investigator can discover a fact late, but that discovery cannot change the time of the underlying event.

**Write for several audiences.** The DM needs the full history, including the reason behind each lie. Players need enough information to act on a suspicion without seeing how the author expects it to be resolved. We separate the two audiences at the level of individual clue cards as well as whole documents.

**Make the process repeatable.** A request for a mystery leaves the model to coordinate chronology, access rules, handouts and endings while writing a long story. We give it seven stages with named intermediate tables, templates for the finished materials and a final comparison procedure. When a test fails, we can locate the earliest decision that permitted the error. The materials are static text so another instruction-following model can follow the same process with a different setting or cast size.

# Q2. What Makes It Fun?

## A reason to question someone

The Skill gives every character a private fact or resource, a vulnerability, a connection to at least two others and a consequential decision. Consider a person who can verify a colleague's alibi only by admitting they broke a rule. They can bargain for support, volunteer part of the truth or wait for someone else to challenge the alibi. The second relationship gives a third player a reason to intervene. The generator must create at least two plausible early suspects so that the first accusation can attract both support and opposition.

## A reason to change one's mind

Each scenario puts an official record beside another source of evidence. A name on a rota can establish an assignment. A call can show who sought help or which line was active. Neither necessarily places a person in a room. The generator specifies what an observation can prove and what remains uncertain. For each misleading trail the host must be able to point to a true observation, a tempting interpretation and a later clue that undermines it. Players can revisit a confident accusation and explain which assumption failed.

The timing of disclosure matters too. A player who volunteers a secret can shape how the group hears it. If they stay silent, the DM has a scheduled way to release any fact needed for the solution. The choice still affects trust and personal success without giving one silent player control over the entire mystery.

## A decision with consequences

The generator pairs a shared decision with observable personal goals. The group may have enough evidence to act but disagree about the cost. The DM announces the available choices and rules before the decision, then applies the ending conditions in order. Personal objectives are assessed separately. This gives a player who has already lost an argument a reason to keep negotiating through the final round.

# Q3. Game Concept and Theme Design

**Selected Theme Set: 15 — Duty Rota / Unknown Number / One Person Too Many**

Our proposed game, *The Fifth Code: Back on Duty*, is a contemporary supernatural investigation. Four members of a municipal anomaly-response squad return to the decommissioned Chengming Building for an inspection from 22:00 to 04:00. There are five names on tonight's rota. A caller says that on the last evacuation the team forgot to sign someone out.

We want to move the players from suspicion of an insider to a question of responsibility. At first, a colleague who concealed a call looks like a threat. Later, records from the previous mission should let the team reconstruct how a fifth officer stayed behind to maintain containment. Proving that contact was concealed still leaves open whether the caller was genuine and whether the colleague intended harm.

| Theme item | What players can compare | How it changes the decision |
|---|---|---|
| Duty Rota | The current assignment, an archived roster and the terms of relief | A signature can transfer a duty. Players have to decide who will accept the burden. |
| Unknown Number | Contact history, a separate recording and the procedure for verifying a caller | The team can challenge a denial of contact and test the caller's identity separately. |
| One Person Too Many | The entry and exit counts, a badge and a containment record | An apparent intruder may be a missing colleague whose continued service explains the discrepancy. |

The intended tone is serious, with ordinary administrative language taking on a threatening meaning. The intended climax offers premature elimination, a safer withdrawal and a collective attempt to relieve the fifth officer. The distinctive choice is whether the four will put their names against a duty they now understand. The roster, contact and count each supply part of the reasoning needed to make that choice. These are aims for the submitted scenario. A different valid input can give the discrepancy a mundane cause and the players an entirely different decision.

# Q4. Generation Workflow

```text
1  Validate fields and resolve defaults
                  |
2  Assign the three themes their functions
                  |
3  Record truth, chronology, movement, delays and custody
                  |
4  Allocate relationships, knowledge, secrets and lies
                  |
5  Map evidence, release conditions, endings and objectives
                  |
6  Write the five parts of the game
                  |
7  Compare each part against the planning tables
       |                               |
   Check fails                     Checks complete
       |                               |
   Repair the source fact          Return the game
   and affected passages           and audit summary
       |
   Repeat the affected checks
```

| Stage | What the model produces and why the next stage needs it |
|---|---|
| 1. Input | Apply the contract and stop on invalid fields. The resolved configuration fixes the cast size, world rules, round budget and special constraints. |
| 2. Themes | Identify a record of responsibility, a communication whose origin needs checking and a discrepancy in identity or count. Specify who is counted before using the discrepancy as evidence. |
| 3. Facts | Complete tables 1–5 of the DM ledger. Record the explanation and thresholds, dated events, individual stays and travel, device delays and the history of each unique object. These define what the cast could have witnessed. |
| 4. Cast | Table 6 assigns the source and earliest release of each fact, authorised lies and ways to challenge them. Relationships and objectives give those facts a reason to matter. |
| 5. Evidence and outcomes | Table 7 connects each necessary deduction to an obtainable clue and a fallback. Set the three endings, decision priorities and personal scoring rules before writing options for players. |
| 6. Game | Use the host, clue and booklet templates to write the overview, DM guide, evidence pack, individual booklets and solution. The DM can see both sides of each information boundary. |
| 7. Review | Apply the ten checks to the whole draft. Correct the ledger first if its facts are impossible, synchronise dependent text and repeat the failed check. Report the results with the solution. |

The order keeps a later writing choice from silently redefining an earlier event. For example, moving a call earlier to improve the opening may change who could answer it, what the first booklet may say and which alibi can be challenged. The review must follow all three dependencies.

# Q5. How Do You Maintain Consistency?

**Reconstruct the incident.** Compare the DM account, evidence and solution for one responsible person or cause, one motive and one mechanism. For each key event distinguish occurrence, recording, printing and discovery. Use dated times across midnight. Sort each person's factual stays and require the previous departure plus minimum travel time to be no later than the next arrival. A stated alibi enters this calculation only if it is true. For a delayed device, add the documented delay to the trigger and compare the result with the logged time at the stated precision. Call duration is a separate quantity.

**Follow the objects and the people.** Track a credential's identifier, physical carrier and digital status independently. For each transfer, check that the person handing over the item could hold it there and that the next account starts with the correct owner. Compare both sides of a relationship across booklets. A character can misunderstand another person's intentions, but the DM needs a consistent account of their shared history.

**Read each handout as its recipient.** For every private fact ask who supplied it and when. Check the relationship notes, objectives, questions and statements of ignorance as well as the opening knowledge list. Remove internal card identifiers and terms that reveal a decoy. An authorised lie has a true counterpart in the DM table, a reason to conceal it and evidence another player can use to challenge it. Unexplained inconsistencies require repair.

**Solve the case from the table.** Trace each step of the proposed solution back to text players can actually receive. Check the holder, release round, scene permissions and alternative route if the holder refuses. A time-stamped entry establishes a moment of contact. A longer alibi requires additional support. For each red herring, retain the factual observation and identify the evidence that rules out the misleading inference. Before the climax the host checks for missing evidence and releases scheduled backups.

**Try to break the ending rules.** Identify who can vote, how many votes are needed, what counts as sufficient reasoning and which evidence must be retained. Try a correct and an incorrect target, an unlisted innocent, a tie, partial cooperation and a cover-up paired with another decision. Apply the first matching rule and compare it with the coverage table. Check each character's objectives under the resulting ending. A conflict between a card and a rule requires changes to both accounts during generation. Once an evaluation sample has been recorded, we preserve its faults and revise the generator for the next run.

# Q6. Evaluation and Failure Analysis

## Method and results

We tested three eight-field inputs with the same themes. T1 asked four players to revisit Chengming Building in a serious, supernatural six-round mystery at medium difficulty. It required a change from insider suspicion to a costly rescue decision. T2 requested an oppressive, realistic hospital cover-up for five players over five rounds, with a verifiable shift lie and two competing misleading trails on hard difficulty. T3 asked for six distinct roles, conflicting alibis and multiple endings in a realistic five-round mall audit at medium difficulty.

We kept the original v1.0 responses and checked the same inputs against v2.0. For each sample we read the handouts in release order, traced the proposed solution to accessible card text and applied the DM rules to disputed decisions on paper. We scored the six Section 11 criteria separately. Each cell shows **v1 → v2**. These are our internal assessments.

| Case | Themes /5 | Constraints and completeness /5 | Logic /7 | Fairness /5 | Playability /5 | Narrative /3 | Total /30 |
|---|---|---|---|---|---|---|---|
| T1 | 5 → 5 | 5 → 3.5 | 5 → 3 | 4.5 → 4 | 3.5 → 3 | 2.5 → 2.5 | 25.5 → 21 |
| T2 | 5 → 3.5 | 5 → 1.5 | 3.5 → 3.5 | 3.5 → 2.5 | 3.5 → 4 | 2.5 → 2.5 | 23 → 17.5 |
| T3 | 5 → 4.5 | 5 → 5 | 5.5 → 4.5 | 3.5 → 2.5 | 3.5 → 3 | 2.5 → 2 | 25 → 21.5 |

The mean fell from 24.5 to 20 out of 30. The largest loss was completeness. T2 returned six ordinary cards against a budget of 11–13, repeated the booklets and omitted the five-round host sequence. It supplied a false location claim without a verifiable shift assignment. T1 promised two misleading cards but supplied neither separately. T3 supplied all 15 cards, though several characters had nearly identical backgrounds and questions.

## Why the timeline failed

In the original hospital game Elena stayed behind a curtain until 01:28 and entered a different corridor at 01:26. Both were described as facts. The designer's intentional shift lie belonged to Julian. The original checker asked about locations without requiring a calculation. We added a sorted interval table with minimum travel time. In the revision, the 22:30 event places Thorne in Room 4B while the same row places P1, Thorne himself, in the generator room. In T3, David finishes at 23:58 and needs two minutes to travel. The table approves a 23:50 start. The model could fill in a verification column without comparing its operands.

Timing also affected fairness. In v1 T2, a three-second auto-dial triggered at 01:37 could not explain the 01:41 call required for the best ending. We separated trigger, delay, duration and recording time. The revised hospital ledger correctly adds 45 seconds to 23:15, but the cards omit the computed time. In revised T1 the audit uses 22:00 plus three seconds while the solution also names 21:55 and 22:01. The arithmetic can be locally correct even when the documents disagree on its inputs.

## Where play improved and where it still breaks

The original ending rules lacked precedence. We varied majority target or split, completeness of reasoning and whether the group suppressed evidence. Only 16 of 24 hospital decisions and nine of 12 mall decisions had one ruling. We added explicit thresholds, first-match priority and a fallback. In analogous revised cases the hospital rules resolved all 24, including a split with a cover-up. The mall tree resolved all 12, but its table gave Partial Justice for a weak accusation against an innocent suspect where the tree gave Wrongful Accusation. In T1 a two-against-two vote still points to a fallback requiring an accusation that nobody made.

We extended disclosure checks to every booklet field and separated evidence from host interpretation. The archived hospital and mall booklets each exposed 27 C/R identifiers. The revised booklets exposed none, yet Sarah's hospital list of unknowns names the killer. The mall added alternative access through terminals and the DM. Its proposed rebuttal of Marcus's presence near the vault still points to an anonymous hallway photograph taken three minutes later. Access improved without establishing the claimed alibi.

## Limits and next revision

The original model and sampling settings were unrecorded. We ran v2 and three additional v1 controls locally on Qwen3.5-4B (Q4_K_M), with one fresh tool-free context per input, seed 1219 and temperature 0.7. The controls also showed no C/R booklet identifiers, so we cannot attribute that difference to the revision alone. The control hospital guide had five rounds but no explicit tie procedure. These controls do not replace the original scores. One sample per condition and paper walkthroughs cannot measure performance across models or live player behaviour.

We would next require the model to list the actual section and card headings, recompute times from quoted source rows and cite the exact words that rebut each decoy. The host lookup should be derived from the ordered rules. All three revised samples reported successful checks despite the counterexamples above.

# Q7. Skill Usage Guide

## Files to supply

Use the following directory in full. The main file gives the order of work. The references define the input and the ten checks. The four templates organise the DM's planning notes and the materials to distribute.

```text
duty-rota-jubensha/
  SKILL.md
  references/
    input-contract.md
    consistency-checklist.md
  assets/
    canonical-ledger-template.md
    host-guide-template.md
    clue-card-template.md
    character-booklet-template.md
```

## Input contract

Supply one YAML block or equivalent labelled fields. The first three fields are required. The model should stop and identify a missing required field or an invalid value. Defaults apply only to omitted optional fields.

| Field | Meaning and accepted values | If omitted |
|---|---|---|
| `theme_items` | List or text containing Duty Rota, Unknown Number and One Person Too Many | Request all three items |
| `number_of_players` | Integer 4, 5 or 6, excluding the DM | Request a valid count |
| `setting` | Non-empty text describing the place, institution or period | Request a setting |
| `tone` | Free text describing the desired atmosphere | serious suspense |
| `difficulty` | easy, medium or hard | medium |
| `genre_mode` | realistic, supernatural, sci-fi or mixed | realistic |
| `round_count` | Integer 4, 5 or 6 | 5 |
| `special_requirements` | Free text with compatible constraints on roles, events, exclusions or voting | none |

An eerie setting alone leaves the default realistic explanation in force. The clue ranges are 9–11, 11–13 and 13–15 ordinary cards for four, five and six players respectively. The separate misleading trails number one on easy, one or two on medium and two on hard, subject to a compatible explicit request. Hard mode also requires a verifiable deliberate lie.

## Complete example input

```yaml
theme_items:
  - Duty Rota
  - Unknown Number
  - One Person Too Many
number_of_players: 5
setting: Coastal municipal water-treatment plant sealed overnight during a typhoon warning from 21:00 to 03:00
tone: grounded investigative suspense with escalating institutional tension
difficulty: medium
genre_mode: realistic
round_count: 5
special_requirements: Non-supernatural. Give all five staff distinct plant roles (operations, lab chemistry, security, maintenance, compliance). Include one verifiable shift-log discrepancy and an explicit tie-breaking rule for final voting.
```

## Running and distributing the game

1. Start a fresh session with a general-purpose instruction-following model in the intended size range of approximately 70B parameters or fewer. Disable tools, browsing and plugins. Paste the seven files as text, each headed by its relative path, then supply one input. Keep previous generations, design notes and test results out of the session.
2. Ask the model to execute stages 1–7 in order, run every check and return the complete English Markdown game. If the response is cut off, request continuation from the last line through the solution and audit without repeating earlier sections. Save the complete input and original response together.
3. Expect an overview with eight resolved fields, a DM guide, a pack of evidence cards, one private booklet per player and a final solution with a ten-check summary. The DM keeps the truth, decision rules, solution, card notes and checks private. Read the designated opening, distribute each booklet separately and reveal only the player text of each card at the assigned time.
4. Before play, compare the scheduled clues with the cards and walk through a disputed vote. A model can report a pass while leaving an inconsistency in the text. Preserve an unsuccessful sample for evaluation. For a submission, revise the Skill and generate again if content changes are needed.

The Skill excludes other theme sets, missing DMs, single-ending stories and tasks requiring external media, code, links or services. Long games may exceed a model's response limit. A summary can help locate a check, but its presence does not establish that the game passed it.
