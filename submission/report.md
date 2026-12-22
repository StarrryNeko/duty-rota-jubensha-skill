# Designing and evaluating a reusable Jubensha Skill
*Duty Rota / Unknown Number / One Person Too Many · Version 2.1*

# Q1. Design Philosophy

A player who says “I was on duty” may be telling the truth about the rota and lying about where they were. That distinction is the starting point of our design. A language model has to maintain what happened, what the records say and what each person believes. The game works when players can discover the differences by talking to each other and checking evidence.

We designed a guided mystery for four to six players and a separate Dungeon Master (DM). Each player receives a private booklet. Over four to six rounds the DM introduces events and evidence. The group has one central mystery to solve and four ordered rules for choosing an ending. Identifying the hidden cause and agreeing on what to do about it are separate achievements. A character can meet a personal objective even when the group reaches a costly ending.

**Fix the explanation first.** The generator starts with the user's constraints and assigns a function to each theme. It then records a cause, a motive, a sequence of events, the people and objects involved, and any numerical thresholds a solution needs. These facts constrain every later account. An investigator can discover a fact late, but that discovery cannot change the time of the underlying event.

**Write for several audiences.** The DM needs the full history, including the reason behind each lie. Players need enough information to act on a suspicion without seeing how the author expects it to be resolved. We separate the two audiences at the level of individual clue cards as well as whole documents.

**Make the process repeatable.** A simple request for a mystery leaves chronology, evidence access and scoring implicit. Seven stages, four planning tables and a final review give the model a way to coordinate these decisions across documents. The same text resources work with different inputs.

# Q2. What Makes It Fun?

## A reason to question someone

The fun begins with private information that is useful but incomplete. Stage 4 requires every character to have an exclusive starting fact or resource, an active secret or vulnerability, ties to at least two other players, and a decision or resource that matters at the climax. It also requires at least two plausible suspects. A first accusation can therefore attract support and opposition without the case collapsing into one obvious villain. Each relationship gives another player a reason to intervene, and the same conditions apply to every input.

## A reason to change one's mind

Table 4 records what each clue proves and where its limits lie. In our game, an archive log implicates Luo because her retired identifier opened a door at 21:47. The airlock record puts her first entry at 21:58. That clears her of being inside at the earlier time, yet she still has to explain the calls she concealed. True observations can therefore support a plausible suspicion and later overturn it. The DM tracks the release round, holder, permitted access and fallback for essential evidence. Players can bargain over when to talk without blocking the solution.

## A decision with consequences

Players must decide what to do about what they now understand. The host guide defines eligible voters, thresholds, tie rules and the required reasoning. The DM checks four priorities in order. In our game, the first and last both lead to Short-Handed. The middle two lead to Full Relief and Four Return. Personal objectives depend on observable actions or results. A player who expects to lose the vote can still negotiate for a personal goal.

## How the design carries across games

Stage 2 assigns each theme a function. Stage 4 distributes secrets and relationships. Stage 5 fixes what evidence proves, who can obtain it and how choices affect the ending. Stage 6 separates host instructions from handouts. Stage 7 checks the draft against the plan. Q6 tests how well this works when the setting and cast change.

# Q3. Game Concept and Theme Design

**Selected Theme Set: 15 — Duty Rota / Unknown Number / One Person Too Many**

**The Fifth Code: Back on Duty** is our proposed game, a contemporary supernatural investigation for four players and one DM. It is set in the decommissioned Chengming Building, a sealed municipal anomaly-response facility that the Grey Lamp squad is ordered to inspect overnight from 22:00 to 04:00, seven months after a previous evacuation. Its genre combines rule-based institutional horror, psychological suspense, and collaborative deduction. The tone is serious investigative tension with creeping dread, emotional weight, and ordinary administrative language that becomes threatening.

The central premise is a duty that has been forgotten. Five officers appear on a four-person rota. Minutes into the inspection, a caller from an unknown number tells a player, “You forgot to sign one person out during the last evacuation.” Players should first suspect an insider. Later, records they can obtain must establish that the fifth name belongs to a former teammate who died seven months earlier and whose residual presence maintains the seal. They must also be able to test the caller's identity. The investigation turns into a moral choice about who should carry the duty.

| Theme item | Structural mechanism | Effect on clues and endings |
|---|---|---|
| **Duty Rota** | The current five-line rota is compared with the archived May evacuation register and the fixed clearance protocol. | The roster identifies the vacant post and the officers authorised to carry out the handoff or purge. |
| **Unknown Number** | The call transcript, a voiceprint comparison, and a retired-challenge protocol bulletin test the caller. | Concealed contact creates a fair suspect. The voiceprint and the retired challenge expose impersonation. |
| **One Person Too Many** | Five-in/four-out records, a sealed death certificate and hold statement, and an anchor continuity readout reconstruct the erased officer. | The count establishes the dead fifth officer's residual presence as the load-bearing anchor and drives the choice between sealing him away and releasing him. |

Four priorities map to three endings. **Short-Handed** follows premature elimination or ordinary sign-out (Priority 1) and covers failed clearance (Priority 4). In **Four Return** (Priority 3), a direct purge requires at least three votes and leaves the fifth officer permanently sealed. **Full Relief** (Priority 2) requires verified contact, proof of the officer's identity and sacrifice, and a coordinated handoff by all four players. A three-person majority cannot authorise it. The team must register clearance by 03:45 for the 04:00 exit. Relief frees the officer from the seal without restoring him to life.

The distinctive question is whether the four will put their names against a duty they now understand. The rota defines the duty, the call makes the order suspect, and the extra name gives their decision a human cost.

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

Moving a call earlier can change who could answer it, what the first booklet may say and which alibi can be challenged. A repair must follow all three dependencies.

# Q5. How Do You Maintain Consistency?

**Lock the ledger in Stages 3–5.** Before any player-facing prose, the Skill fills a compact four-table Canonical Ledger. Table 1 fixes one central truth, the responsible cause and motive, quantitative thresholds, and the structural role of each theme item. Table 2 is a dated timeline that separates event time from log or print time, uses character full names, and requires `end + minimum travel <= next start` for every factual stay. Table 3 records trigger time, delay, logged time, duration, and the identifier, physical carrier, and system state of each unique object. Table 4 records each clue's release round, lawful access and fallback, what it proves and does not prove, and which booklet may know it at the start. The ledger is the authority for the cards, booklets, host guide, and solution.

**Recount and recompute in Checks 1–3 and 5.** Stage 7 runs ten checks in order. Check 1 compares the actual sections, rounds, ordinary cards, red herrings and booklets with the plan. Check 2 sorts each character's factual intervals with explicit dates across midnight and rejects overlaps or impossible travel. Check 3 verifies that adding the delay to each trigger gives the logged time. A delayed response cannot be described as immediate. Check 5 aligns key events, report times, and process durations across Sections 2-5. A failed check is repaired in place, starting from the ledger and then the affected text, and the affected check is repeated before the audit summary is written.

**Read the handouts in Check 4.** Stage 4 fixes each character's ties, active secret, and starting knowledge before the booklets. Every private fact is tagged as available at or before the start or as a later-round release. Check 4 uses Table 4 to read each booklet from the player’s perspective. It removes internal identifiers and premature disclosures from every field, including relationships, objectives and questions. An authorised lie is tagged, paired with a rebutting clue, and given a true counterpart in the ledger. Check 7 holds Sections 2, 3, and 5 to the same central truth, cause, motive, and mechanism. To cross-check a relationship, trace the shared event in both accounts back to the same ledger entry and distinguish deliberate concealment from accidental disagreement. Version 2.1 does not require an exhaustive pairwise comparison.

**Quote the cards in Check 6.** Check 6 requires a quotation from a player card for every deduction and rebuttal. Each red herring's raw text must stay true. A single badge scan records an instant. Establishing someone's continuous presence requires additional evidence. Each clue's release, holder, and lawful access must fit the setting, with a scheduled fallback before the final vote. The Pre-Climax DM Audit lists each essential deduction and its fallback.

**Test the decision rules in Check 9.** The host guide contains one decision tree with four priorities. The first matching rule wins. The tree defines eligible voters, the majority threshold, the tie and no-majority rule, and the partial-commitment rule. Objectives are Boolean conditions scored against the ending reached. A conflict between a card and a rule is repaired in the ledger first and then in the text. Check 8 follows each object's custody and Check 10 revisits input constraints and each role's contribution.

# Q6. Evaluation and Failure Analysis

## Tests and method

We ran three fixed eight-field inputs through three versions. T1 requested four players, six rounds and a supernatural Chengming Building investigation at medium difficulty, with insider suspicion giving way to a rescue decision. T2 requested a realistic five-player hospital cover-up on hard difficulty, with a verifiable shift lie and two competing suspects. T3 requested a realistic mall audit at medium difficulty with six active roles, conflicting alibis and multiple endings. T2 and T3 each specified five rounds.

We preserved first responses, counted actual handouts, read them in release order and tried to solve each case without the DM explanation. We checked movement and device arithmetic, simulated disputed votes and scored the six Section 11 criteria. Each cell shows **v1.0 → v2.0 → v2.1**. These are internal assessments. We deducted 0.5 for local ambiguities, 1 for material or recurring defects and 1.5 for broken essential inferences or unresolved decisions.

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

Five mall booklets repeat the same last sighting, giving players little to exchange. The host guide retains discarded explanations, leaving the DM to choose which story to tell.

The v2.0 hospital rules settled 24 of 24 tested decisions, up from 16 in v1.0. To avoid disagreement between decision tables we replaced the additional lookup with one ordered tree in v2.1 and tested its branches separately. The tower now sends a 2–2 tie to compromise, but no votes mean compromise under the host's no-majority rule and failure in the solution. The mall permits concealment with three votes in one rule and requires four in another. The hospital marks Sarah's condition true when she is exposed yet awards failure.

## Independent review and held-out test

The coordinator independently reviewed all nine games against B1–B6. Six totals matched. In v1.0 the reviewer raised T1 to 26 because players could find the required threshold and lowered T2 to 22.5 for combined timing and disclosure errors. In v2.1 the reviewer raised T2 to 17.5 for restoring the host sequence. Each difference was half a point. The table retains our original scores.

For the submitted game we expanded T1 to specify the fifth officer, ending conditions and voting procedure. DeepSeek-V4.1-Flash generated the game and performed Stage 7 repairs after review. The coordinator scored it **29.5/30**, deducting half a point for limited exploration along a fixed group route. In this version a 2–2 split or four blank ballots lead to Short-Handed. Three votes can authorise a purge. The handoff requires all four.

For T4 the coordinator supplied only the locked v2.1 files and a new input to a third model in a fresh, tool-free session. The review does not identify that model by name. Five players investigated data sabotage at Cape Halcyon, a weather station, in a realistic dark comedy. A photographed watch board exposed a forged alibi, two devices shared a contact label and the extra person was a stowaway concealed by a relative. This changed the cause, relationships and evidence route. T4 scored **29.5/30** internally. The reviewer deducted half a point for timing. Tomasz left at 23:55 and needed five minutes to reach the annex. His card registered at 23:58:44, 76 seconds before his earliest possible arrival. These two scores describe separate runs. Differences in inputs, models and repair procedures prevent attributing the gain to the Skill alone.

# Q7. Skill Usage Guide

## Files to supply

Supply all seven Markdown files with one input.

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

1. Start a fresh session with a general-purpose instruction-following model of approximately 70B parameters or fewer. Disable tools, browsing and plugins. Paste all seven files under their relative paths, followed by the input. Exclude prior games and test results.
2. Request stages 1–7 in order, all checks and the complete game in English Markdown. If interrupted, ask for a continuation through Section 5 and the audit without repetition. Save the exact input and full response.
3. Expect an overview with eight resolved fields, a DM guide, evidence cards, individual booklets and a solution with ten checks. Only the DM sees the truth, rules, solution and card notes. Read the opening, distribute private booklets and release only the player text of scheduled cards.
4. Check the actual handouts, travel times, rebuttals and split votes before play. Preserve failures. If substantive changes are needed, revise the Skill and regenerate.

The Skill excludes other theme sets, games without a DM, single-ending stories and dependencies on external media, tools or services. Long games may exceed response limits. A model can report success despite missing cards or contradictory evidence.
