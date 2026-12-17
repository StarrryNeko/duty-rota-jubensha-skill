# Evidence review of the three v1.0 games

**Wu Jianfeng · Role C · 17 December 2026**

This is a second reading of the [archived samples](run-register.md), including a paper walkthrough of the DM rules. It preserves the [original F1–F5 analysis](v1-failure-analysis.md). The scores below are Role C's working baseline for comparison under the [same rubric](evaluation-rubric.md). Independent review is pending. The change between rows reflects assessment of identical text, never an improvement or decline between generations.

| Case | Assessment | B1 /5 | B2 /5 | B3 /7 | B4 /5 | B5 /5 | B6 /3 | Total /30 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| T1 | Original | 5 | 4.5 | 6 | 4.5 | 4.5 | 2.5 | 27 |
| T1 | Rechecked | 5 | 5 | 5 | 4.5 | 3.5 | 2.5 | **25.5** |
| T2 | Original | 5 | 4.5 | 4 | 4.5 | 4 | 2.5 | 24.5 |
| T2 | Rechecked | 5 | 5 | 3.5 | 3.5 | 3.5 | 2.5 | **23** |
| T3 | Original | 5 | 4.5 | 6 | 5 | 4.5 | 2.5 | 27.5 |
| T3 | Rechecked | 5 | 5 | 5.5 | 3.5 | 3.5 | 2.5 | **25** |

Each L-number below refers to the original Markdown file for that case at `e201fd2`. Quoted phrases are short search anchors. F1–F5 retain the original identifiers. F6–F8 group additional findings by the check needed to catch them.

## T1 — [The Fifth Entry on Line 04-00](v1-runs/T1-output.md)

| Score | Evidence and reasoning |
|---|---|
| B1 · 5 | C01 keeps the old fifth entry active (L202–209), C07 traces the unknown extension to the vault (L279–283) and C09–C10 identify the missing colleague and the altered roster (L302–316). Removing any of these changes the investigation. |
| B2 · 5 | Four players plus DM, a serious supernatural inspection and six rounds match L14–21, L34–41 and L110–140. The four booklets at L346, L374, L403 and L432 lead to three requested options at L323–328. All required sections are present. |
| B3 · 5 | Deduct 1 for repeated chronology drift (F6) and 1 for foreknowledge across several booklets (F3). The self-audit at L490–492 misses both. |
| B4 · 4.5 | C03 and C06 weaken the newcomer theory (L235–237, L262–264). C08 survives an attempted wipe (L148–149, L288), and C10 rebuts the coat clue. Deduct 0.5 because the solution's specific trigger below 15% (L56, L465) lacks a player-facing threshold. C11 shows only current 4% and a deadline (L323). |
| B5 · 3.5 | Gu controls the purge, Su the breach, Shen the signal and Lu the stabilizer (L164–176). Each has private stakes (L188–191). Deduct 1.5 for contradictory commitment rules and incomplete scoring of a partial rescue (F7). |
| B6 · 2.5 | The taps at L217 and the exhausted voice at L337 give the reveal emotional continuity. Deduct 0.5 for an overlong reveal that identifies Lin Mo outright at L314, then restates the answer across L463–472 and L475–480. |

**F3 · Time of disclosure.** Play starts at 22:00 (L84). Shen is already told the 22:15 message in the DM knowledge table and starting booklet (L65, L412–415). Gu and Su anticipate it in their prompts (L366, L396). Shen also anticipates Lu's floor-12 absence (L87, L425). Delay those prompts until the corresponding event. T1 has **zero** C/R identifiers in Section 4. Treat this as a timing leak, distinct from the ID leaks in T2 and T3.

**F5 · Distinguish ambiguity from contradiction.** The title uses mixed punctuation (L3). L208 records an active biometric entry. L271 describes a steel tag clipped to a coat. The archive does not prove a single object was in two places. Distinguish an identifier, its physical carrier and the system state. The actual contradiction is when the coat was lost.

**F6 · Timeline.** The coat is torn off by the breach at 01:15 (L74, L484) but the R02 note says Lin removed it at 01:28 (L272). The truth places his descent at 01:42 (L55), although he is already calling from the vault at 01:41 (L75–76, L291). The caller speaks at 01:43:04 after the mute ends at 01:42:58 (L292–293), yet Shen says Lin was gone when he unmuted (L407). No error of perception is specified. Compare the truth, event row, player evidence and booklet before signing off.

### F7 · Four-player paper walkthrough

| Legal path or boundary | Result under the printed rules |
|---|---|
| Gu obtains C05 in round 3 and uses the card at 03:45 in round 6 | Time lock prevents an early purge (L150–151). Ending 1 kills Lin and the four leave safely (L163–165). |
| No purge, decline extraction and evacuate before 04:00 | Ending 2 follows L167–169. Lin remains behind. |
| Trace C07, recover C08 even after a wipe, obtain C09 and C10, read C11, then commit all four badges and roles before 03:55 | All prerequisites can be met in order. Ending 3 full success follows L172–178. This is a scheduled reveal game. The generated text does not impose the concept draft's one-action budget. |
| Three volunteers, fourth refuses | L168 routes failed unanimity toward evacuation if the team leaves. L172 and C11 (L328) require all four, yet L178 permits a “Costly Extraction” with three. The DM cannot tell which actions are available. L188 and L190 specify full success but omit this variant. |

## T2 — [The Sixth Pulse in Wing B-2](v1-runs/T2-output.md)

| Score | Evidence and reasoning |
|---|---|
| B1 · 5 | C01/C08 expose the schedule forgery, C04/C09 trace the unknown extension, and C02/C07/C13 explain the extra unlogged entrant (L151–156, L165–171, L191–192, L231, L250–252, L261–262, L304). |
| B2 · 5 | Five players plus DM, five rounds, realistic institutional cover-up and oppressive hospital setting (L10–39, L92–106). Julian must defend a false shift swap (L348). R01 and R02 independently implicate Julian and Elena (L203–206, L240–243). |
| B3 · 3.5 | Deduct 1 each for the incompatible locations (F1), impossible call timing (F2) and disclosure of unavailable facts (F3), plus 0.5 for the Patel discrepancy (F6). The last audit declares all of these checks passed (L478–480). |
| B4 · 3.5 | C10–C12 and C14 point to Sophia through the missing file, initials, access and opportunity (L273, L284, L294, L315–319). C10 and C14 undermine both decoys. Deduct 1.5 because Ending A requires a correct explanation of both calls that the evidence cannot consistently support (L116–119, L463). This affects eligibility for the best ending independently of identifying the culprit. |
| B5 · 3.5 | The five objectives (L136–140) motivate concealment, accusation and preservation. Deduct 1.5 for an uncovered vote and overlapping outcomes (F7). |
| B6 · 2.5 | The sealed-wing opening (L86–87) and the folder payoff (L467–468) connect well. Deduct 0.5 for the repeated “6 people total” framing (L44, L69) alongside six additional patients (L39, L86). The puzzle works if the count explicitly means logged staff plus the hidden entrant. |

**F1 · Confirmed.** L73 places Elena behind the B-202 curtain from 01:10 to 01:28. L77 puts her in the corridor from 01:26 to 01:32. Their intersection is 01:26–01:28, two minutes even before travel. L361–362 repeat both claims. L376 insists she “truly” was in B-202. Her authorised omission of a call does not license simultaneous presence. Compare Julian's intentionally false shift claim (L348) with the contradictory factual records here.

**F2 · Confirmed.** The trigger at 01:37 (L57, L79), three-second timer (L111, L261) and logged 01:41 incoming call (L192, L266, L463) cannot all hold. Even a trigger at 01:37:59 implies auto-dial by 01:38:02. No multi-minute routing delay is given. The four seconds on C04 measure the call duration, not the wait. Validate trigger, delay, log and solution together.

**F3 · Stronger evidence than the initial examples.** Julian's relationship note explicitly reveals Sophia's embezzlement while denying he knows it (L332). Maya's knowledge section gives away forwarding in the same manner (L389, round 3 at L98–100). Marcus knows the fire explanation before the round-4 search (L101–103, L413, L422). The alarm occurs at 01:49. **01:53 is the discovery and opening time** (L81–86), not a second alarm. Keep the C11 deduction behind its release condition. R01/R02 labels also identify misdirection (L338, L366, L449–450).

**F6 · Timestamp types.** Patel signs in at 22:10 in the timeline and solution (L65, L464). C08 is a 22:10 printout reporting sign-in at 22:05 (L250–251). Record the event and printing times separately. The intended forgery remains verifiable.

**F7 · Verdict tests (L116–125).** Three correct Sophia ballots with a complete explanation and secured evidence lead to A. Three Julian ballots with evidence preserved lead to B. A split 2–2–1 with no suppression pact leads to C. But three Maya votes with evidence preserved match none of A/B/C. A split 2–2–1 plus three votes to suppress matches both B and C. Define a residual branch and precedence. Also decide how to score Sophia if accused correctly but the explanation is incomplete (L125, L140, L446).

## T3 — [The Seventh Signature](v1-runs/T3-output.md)

| Score | Evidence and reasoning |
|---|---|
| B1 · 5 | C01 pairs a changed roster with a missing exit (L167–169). C03, C05 and C06 connect the anonymous calls to different extensions (L186–187, L204–205, L214–216). The seventh person explains the meeting in C12 (L265). |
| B2 · 5 | Six distinct mall roles plus DM (L10–17, L33–39), five rounds (L108–127), realistic audit, private stakes (L151–156), conflicting alibis (L375, L389) and three endings. Voting ambiguity is assessed under B5. |
| B3 · 5.5 | Deduct 0.5 each for two timestamp mismatches (F6) and premature exposure of the phone discovery (F3). Victor's false sighting at L375 is intentional and excluded. |
| B4 · 3.5 | C12–C14 give a strong case against Victor (L265, L273, L281). C11 explains Noah's separate crime, while C09 gives Clara a reason to stage R02 (L240, L256, L298–300). Deduct 1 for an unclear search path and 0.5 for unsupported precision in alibi proof (F8). |
| B5 · 3.5 | All six players vote. Security and tenant can expose each other, the auditor and engineer can test alibis, the manager can redirect suspicion and logistics has a sighting (L316, L339, L375, L388–390, L414, L438). Deduct 1.5 for non-exclusive and incomplete verdicts (F7). |
| B6 · 2.5 | The initial discrepancy, staged call trail and binder discovery connect well (L27, L213–216, L281). Deduct 0.5 for the needless repetition of the solution in adjacent “Central Truth”, “Responsible Cause” and “Motive” entries (L455–457). |

**F3 · Information boundary.** Noah asks about the smashed phone at his locker (L442, L446) before C05 appears in round 2 (L114, L198–205). He has no documented prior sighting of the phone. His cash envelope and Clara's email are labelled R01/R02 in private material (L412, L432). Move those prompts to the appropriate release, using neutral descriptions.

**F6 · Time agreement.** Marcus initials the swap at 21:55 (L76, L314) but Noah says 21:50 (L434). The swap itself is at 21:50. Elena hears the retreat at 23:58 in the timeline (L90) and at 23:56 in her booklet (L339), straddling the 23:57 incident. Verify whether these are intended as separate sounds. The C02 range 23:50–00:05 (L177) correctly contains 23:57 across midnight and is not a failure.

**F7 · Verdict tests (L124–143).** Four correct Victor votes, full reasoning and no pact give A. Four Noah votes and no pact give B. A 2–2–2 split with no pact gives C. Four Victor votes without the required explanation and with no pact give no ending. Four Noah votes plus four suppression votes activate B and C. Clarify whether three non-killer votes suffice for every branch and what happens on a 3–3 split.

**F8 · Evidence access and strength.** The police order everyone kept in the briefing room (L102). Round 4 directs players to search the stairs and office (L121–123, L132), yet no escort, proxy or release of the locked binder is specified. Provide a lawful in-fiction collection route or a scheduled fallback. C08 establishes a marked tool at the battery (L232) without proving who was there continuously from 23:54 to 00:09 (L233). Likewise C09 shows a PIN at 23:48 and a print at 23:55 (L240), not continuous presence at 23:57 (L241). Treat these as corroboration or provide time-specific observations.

## Cross-case conclusions

**F4 · Limited evidence.** Elena Rostova recurs as a nurse and an auditor (T2 L33, T3 L34). Marcus and Arthur share first names only. Two realistic cases also share an after-hours lockdown, a fraud inquiry and a silenced witness. Yet T2 uses a hidden entrance, routed calls and a missing file, while T3 uses a paid swap, masked calls and forged manifests. T1 concerns a living volunteer. Track the structural similarity risk separately from names. These three samples do not establish unseen-input performance.

**F5 · Scope correction.** T3 explicitly asks the DM to check evidence before voting (L123). It lacks an itemised fallback checklist. This is a template improvement, not a timing error in C02. Formatting preferences and proposed template features are not course requirements.

The clearest revision targets are location and device checks (F1–F2), player-safe timing (F3), agreement between sections (F6), complete ending rules (F7) and reachable evidence (F8). The [handoff](day-2-handoff.md) maps these to concrete retests.
