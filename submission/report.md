# Designing and evaluating a reusable Jubensha Skill
*Duty Rota / Unknown Number / One Person Too Many · Version 2.1*

# Q1. Design Philosophy

A player who says “I was on duty” may be telling the truth about the rota and lying about where they were. That distinction is the starting point of our design. A language model has to maintain what happened, what the records say and what each person believes. The game works when players can discover the differences by talking to each other and checking evidence.

We designed a guided mystery for four to six players and a separate Dungeon Master (DM). Each player receives a private booklet. Over four to six rounds the DM introduces events and evidence. The group has one central mystery to solve and four ordered outcomes, including a fallback for failure. Identifying the hidden cause and agreeing on what to do about it are separate achievements. A character can meet a personal objective even when the group reaches a costly ending.

**Fix the explanation first.** The generator starts with the user's constraints and assigns a function to each theme. It then records a cause, a motive, a sequence of events, the people and objects involved, and any numerical thresholds a solution needs. These facts constrain every later account. An investigator can discover a fact late, but that discovery cannot change the time of the underlying event.

**Write for several audiences.** The DM needs the full history, including the reason behind each lie. Players need enough information to act on a suspicion without seeing how the author expects it to be resolved. We separate the two audiences at the level of individual clue cards as well as whole documents.

**Make the process repeatable.** A request for a mystery leaves the model to coordinate chronology, access rules, handouts and endings while writing a long story. We give it seven stages with four compact planning tables, templates for the finished materials and a final comparison procedure. When a test fails, we can locate the earliest decision that permitted the error. The materials are static text so another instruction-following model can follow the same process with a different setting or cast size.

# Q2. What Makes It Fun?

## A reason to question someone

The Skill gives every character a private fact or resource, a vulnerability, a connection to at least two others and a consequential decision. Consider a person who can verify a colleague's alibi only by admitting they broke a rule. They can bargain for support, volunteer part of the truth or wait for someone else to challenge the alibi. The second relationship gives a third player a reason to intervene. The generator must create at least two plausible early suspects so that the first accusation can attract both support and opposition.

## A reason to change one's mind

Each scenario puts an official record beside another source of evidence. A name on a rota can establish an assignment. A call can show who sought help or which line was active. Neither necessarily places a person in a room. The generator specifies what an observation can prove and what remains uncertain. For each misleading trail the host must be able to point to a true observation, a tempting interpretation and a quotation from a later player card that undermines it. Players can revisit a confident accusation and explain which assumption failed.

The timing of disclosure matters too. A player who volunteers a secret can shape how the group hears it. If they stay silent, the DM has a scheduled way to release any fact needed for the solution. The choice still affects trust and personal success without giving one silent player control over the entire mystery.

## A decision with consequences

The generator pairs a shared decision with observable personal goals. The group may have enough evidence to act but disagree about the cost. The DM announces the available choices and rules before the decision, then applies the ending conditions in order, stopping at the first match. Personal objectives are assessed separately. This gives a player who has already lost an argument a reason to keep negotiating through the final round.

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
| 3. Facts | Record the cause, motive, thresholds and counting rule in Table 1. Table 2 separates dated events from logs and checks travel between named stays. Table 3 tracks device delays and the custody of unique objects. |
| 4. Cast | Record each character's starting knowledge and authorised lies in Table 4. Set the cutoff for private facts before play. Link each secret to a relationship and a reason to disclose or conceal it. |
| 5. Evidence and outcomes | Complete Table 4 with the exact scope, release and fallback for each deduction and rebuttal. Define one decision tree with four priorities and observable personal goals. |
| 6. Game | Use the host, clue and booklet templates to write the overview, DM guide, evidence pack, individual booklets and solution. The DM can see both sides of each information boundary. |
| 7. Review | First count actual sections, rounds, cards and booklets. Run the remaining checks against the handouts. Repair the source and dependent passages, repeat failed checks and append the ten results to the solution. |

The order keeps a later writing choice from silently redefining an earlier event. For example, moving a call earlier to improve the opening may change who could answer it, what the first booklet may say and which alibi can be challenged. The review must follow all three dependencies.

# Q5. How Do You Maintain Consistency?

**Reconstruct the incident.** Compare the DM account, evidence and solution for one responsible person or cause, one motive and one mechanism. For each key event distinguish occurrence, recording, printing and discovery. Use dated times across midnight. Sort each person's factual stays and require the previous departure plus minimum travel time to be no later than the next arrival. A stated alibi enters this calculation only if it is true. For a delayed device, add the documented delay to the trigger and compare the result with the logged time at the stated precision. Call duration is a separate quantity.

**Follow the objects and the people.** Track a credential's identifier, physical carrier and digital status independently. For each transfer, check that the person handing over the item could hold it there and that the next account starts with the correct owner. Compare both sides of a relationship across booklets. A character can misunderstand another person's intentions, but the DM needs a consistent account of their shared history.

**Read each handout as its recipient.** For every private fact ask who supplied it and when. Check the relationship notes, objectives, questions and statements of ignorance as well as the opening knowledge list. Exclude discoveries after the opening cutoff. Remove internal card and player identifiers and terms that reveal a decoy. An authorised lie has a true counterpart in the DM table, a reason to conceal it and evidence another player can use to challenge it. Unexplained inconsistencies require repair.

**Solve the case from the table.** Trace each step of the proposed solution back to text players can actually receive. Check the holder, release round, scene permissions and alternative route if the holder refuses. A time-stamped entry establishes a moment of contact. A longer alibi requires additional support. For each red herring, retain the factual observation and quote the actual player text that rules out the misleading inference. Before the climax the host checks for missing evidence and releases scheduled backups.

**Try to break the ending rules.** Identify who can vote, how many votes are needed, what counts as sufficient reasoning and which evidence must be retained. Try a correct and an incorrect target, an unlisted innocent, a tie, partial cooperation and a cover-up paired with another decision. Work down the four priorities, stopping at the first match. The final rule must settle every remaining state. For each character, score the stated condition as true or false from observable actions. A conflict between a card and a rule requires changes to both accounts during generation. Once an evaluation sample has been recorded, we preserve its faults and revise the generator for the next run.

# Q6. Evaluation and Failure Analysis

## Tests and method

We kept the same eight-field inputs through three versions. T1 requested a serious supernatural investigation at Chengming Building for four players over six rounds at medium difficulty. Suspicion of an insider had to give way to evidence of a past colleague's sacrifice and a risky rescue decision. T2 requested a realistic hospital cover-up for five players over five rounds on hard difficulty. It required a verifiable shift lie and two competing suspects. T3 requested a realistic overnight mall audit with six active roles, conflicting alibis and multiple endings over five rounds at medium difficulty.

We preserved first responses, counted actual handouts, read them in release order and tried to solve each case without the DM explanation. We checked movement and device arithmetic, simulated disputed votes and scored the six Section 11 criteria. Each cell shows **v1.0 → v2.0 → v2.1**. These are internal assessments.

| Case | Themes /5 | Constraints and completeness /5 | Logic /7 | Fairness /5 | Playability /5 | Narrative /3 | Total /30 |
|---|---|---|---|---|---|---|---|
| T1 | 5 → 5 → 4 | 5 → 3.5 → 2.5 | 5 → 3 → 3 | 4.5 → 4 → 3 | 3.5 → 3 → 2.5 | 2.5 → 2.5 → 2.5 | 25.5 → 21 → 17.5 |
| T2 | 5 → 3.5 → 4 | 5 → 1.5 → 3 | 3.5 → 3.5 → 2.5 | 3.5 → 2.5 → 2 | 3.5 → 4 → 3.5 | 2.5 → 2.5 → 2 | 23 → 17.5 → 17 |
| T3 | 5 → 4.5 → 4 | 5 → 5 → 3 | 5.5 → 4.5 → 3.5 | 3.5 → 2.5 → 2.5 | 3.5 → 3 → 2.5 | 2.5 → 2 → 1.5 | 25 → 21.5 → 17 |

The means were **24.5, 20 and 17.17 out of 30**. The original model was undocumented. We used Qwen3.5-4B Q4_K_M for v2.0 and v2.1 with seed 1219, temperature 0.7, the same sampling settings and one fresh tool-free context per input. Three supplementary v1.0 runs on that model remain separate from the original scores. We used AI-assisted review and paper walkthroughs. One sample per condition cannot establish a general effect across models or predict live play.

## Did the shorter planning stage improve completeness?

In v2.0 the hospital game omitted the five-round host sequence and supplied six ordinary cards. The tower game promised two misleading cards and supplied neither. For v2.1 we condensed seven planning tables into four and put an inventory check first. All three responses finished naturally with five sections, the requested rounds and the right number of booklets. The hospital regained its host sequence and a deliberate, checkable lie about who was on duty.

| v2.1 case | Required ordinary + misleading | Self-reported | Delivered |
|---|---|---|---|
| Tower | 9–11 + 1–2 | 9 + 1 | 9 + 0 |
| Hospital | 11–13 + 2 | 10 + 2 | 10 + 0 |
| Mall | 13–15 + 1–2 | 13 + 2 | 9 + 2 |

All three inventories received a pass. In the tower, round three asks the DM to distribute the missing R01. In the mall, four ordinary cards disappeared compared with v2.0. The reported totals closely resemble planning targets. We suspect the model reused its plan instead of recounting the completed text. The next check should list every delivered heading beside its scheduled release and flag any unmatched entry.

## Why the timeline still fails

In the original hospital game Elena stayed behind a curtain until 01:28 and entered a corridor at 01:26. Both were factual stays. We added intervals and travel time, but v2.0 still put Thorne in two rooms under his name and player number. We suspected that switching between player codes and names obscured the duplication. The v2.1 ledger uses names. Sarah's lobby stay now ends at midnight, when she is already in the Annex despite a twenty-minute walk. Her earliest arrival is 00:20. Likewise the printer's 04:00 trigger plus fifteen seconds gives 04:00:15, outside the claimed 04:02 print minute. A useful check must compare the computed arrival or log time with the next row and the player card.

## Can the players prove the solution and settle the vote?

The tower's forty-five-second scanner delay now adds up, yet the host places the breach at both 03:00 and 25:30, equivalent to 01:30 the next day. Kang's opening secret already identifies the speaker whose voice he analyses in round five. All three v2.1 booklet sets omit internal card and player identifiers. The tower's C07 still prints R01 on its player face. The earlier same-model v1.0 controls also omitted booklet card identifiers, limiting what that count alone tells us.

In the hospital, C06 and C07 make the schedule change visible even if Sarah stays silent. They cannot tell players who typed it. In the mall, David's 23:52 sign-out and a 00:02 lock do not place him in the maintenance hub at 00:01. The host also explains a seventh body through a killing, while the solution offers a false sign-out. A player needs evidence that accounts for the body.

The mall also repeats the same last sighting in five booklets and leaves several discarded explanations in the host guide. The repetition gives players little new information to exchange and the competing accounts leave the DM to decide which story to tell.

The v2.0 hospital rules settled 24 of 24 tested decisions, up from 16 in v1.0. To avoid disagreement between decision tables we replaced the additional lookup with one ordered tree in v2.1 and tested its branches separately. The tower now sends a 2–2 tie to compromise, but no votes mean compromise under the host's no-majority rule and failure in the solution. The mall permits concealment with three votes in one rule and requires four in another. The hospital marks Sarah's condition true when she is exposed yet awards failure. Before release we would test abstention, an exact half vote and each personal objective against the same decision record. A self-reported pass alone cannot establish readiness.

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
3. Expect five sections covering an overview with eight resolved fields, a DM guide, a pack of evidence cards, one private booklet per player and a final solution with a ten-check summary. The DM keeps the truth, decision rules, solution, card notes and checks private. Read the designated opening, distribute each booklet separately and reveal only the player text of each card at the assigned time.
4. Before play, count the delivered parts, verify each release against its card, recalculate travel and device times, and walk through a split vote. Compare each claimed rebuttal with a public quotation. Keep a failed sample intact. Revise the Skill and regenerate if the submission needs substantive changes.

The Skill excludes other theme sets, missing DMs, single-ending stories and tasks requiring external media, code, links or services. Long games may exceed a model's response limit. A summary can help locate a check, but its presence does not establish that the game passed it.
