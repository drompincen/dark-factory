# Dark Factory Delivery System: index for expert review

Status: index of design v0.4 on `main` (commit c56a9f8, merged Dec 3, 2026, 11:27 PM ET). The design is **not proven**. The simulation results below are simulations with rule-based code and no-context role-player workers. They do not show the design is done or proven.

This page is a table of contents for the whole delivery system. Each row names one area, says in one line what it is, links to where it lives, gives its status, and asks reviewers a question.

## How to review

1. Start with the repo map, then read the index table. Use the "Where it lives" link to read the source of each area.
2. For each area, answer its "Question for reviewers" in the feedback table at the end, or add your own.
3. Please flag anything that is unclear, contradictory, missing, or claimed more strongly than the evidence allows.
4. Draft proposals are listed separately. They are draft, not approved, not in repo.

Status words used in this index:

| Status | Meaning |
|---|---|
| In design | Written in the design docs on `main` |
| Simulated | Exercised in the outside-repo simulation runs 1 to 5 (pet store, mission M-31) |
| Draft proposal | Proposed change, draft, not approved, not in repo |
| Not simulated | No simulation covers it yet |

## Repo map

| File | What it is |
|---|---|
| [README.md](README.md) | Repo overview: the five levels of AI coding maturity, the executive animation, the walkthrough, links to the command center design |
| [command-center/DESIGN.md](command-center/DESIGN.md) | The delivery system design v0.4 with the command center: layers, missions, journeys, ground truth, roles, loop, tabs, question routing, CLI, proof criteria, proof status |
| [command-center/command-center.html](command-center/command-center.html) | Static page for the M2M progress tab, the GPS direction tab and the CLI specification |
| [autonomous-delivery.html](autonomous-delivery.html) | Step-by-step walkthrough of the autonomous delivery model: four components, the loop, the human gate and evidence pack, roles, holdout sets, the two factories |
| [executive-animation.html](executive-animation.html) | One-minute plain-English animation for executives: the idea, four ingredients, the loop, the human gate, the two factories |
| [dark-factory-theory.txt](dark-factory-theory.txt) | Background on Dan Shapiro's five-level maturity ladder and how to assess it |
| [index.html](index.html) | Interactive presentation on AI-driven software engineering maturity |

## Index

| # | Area | What it is | Where it lives | Status | Question for reviewers |
|---|---|---|---|---|---|
| 1 | Concept and goal | Humans state intent (missions, directives, non-negotiables, journeys) and judge the evidence. Agents do everything between and prove it. Delivery runs only as fast as a change can be proven. | [DESIGN.md §1 Purpose](command-center/DESIGN.md#1-purpose), [README.md](README.md) | In design | Is the goal stated so a new reader knows what the system delivers and who judges it? |
| 2 | Ground truth | An outcome observed by a feature within a journey, seen through the interface of the system where a human would see it. Not a unit-test assertion on internal state. Ground truth and holdout scenarios are kept out of the builders' reach. | [DESIGN.md §5 Ground truth](command-center/DESIGN.md#5-ground-truth--what-good-looks-like) | In design | Can every outcome that matters be observed through an interface, and who writes the observation rule? |
| 3 | Layers L0 to L5 | L0 the separate systems; L1 work fabric (git as queue); L2 proof ladder; L3 journeys and finish lines; L4 Compass (north star, Atlas, dotfiles); L5 command center. There is no single monolith and no single UI. | [DESIGN.md §2 Layers](command-center/DESIGN.md#2-layers-the-command-center-sits-on-top) | In design | Are the layer boundaries clear, and is anything owned by two layers? |
| 4 | Glossary | Directive, mission, non-negotiable (NN), journey, outcome, feature, remit and remit lead, exit criteria. | [DESIGN.md §3](command-center/DESIGN.md#3-missions-directives-non-negotiables), [DESIGN.md §4 Journeys](command-center/DESIGN.md#4-journeys-davids-definition) | In design | Are the terms used consistently across the docs? Should there be one glossary section? |
| 5 | Roles | All roles are agents except the remit lead, who is human. Mission crew: mission owner, builders, checkers, scribes. Command center: DS-CoS with ops and comms helpers, plus platform ops for escalations. | [DESIGN.md §8 Roles](command-center/DESIGN.md#8-roles-all-agents-except-the-remit-lead) | In design; crew and CoS roles simulated | Is each role's authority and limit clear, especially between platform ops and the CoS? |
| 6 | Delivery loop | One lap: claim, check it is not already done, challenge the ask, contract with frozen failing proofs, build, spotlight, test track, hidden holdout/UAT, evidence pack to the remit lead, canary, full prod, regression. A correction made twice becomes a dotfile check. Ends with mark to market. | [DESIGN.md §9 The loop](command-center/DESIGN.md#9-the-loop-army-loop-one-lap), [DESIGN.md §7 Test tracks](command-center/DESIGN.md#7-test-tracks) | In design; proof rungs simulated | Is the order right, and where does a human decision besides the remit lead's acceptance come in? |
| 7 | Command center tabs | Sessions (missions and crews), CoS (decisions and escalations), Ops (leases, environments, rollouts), M2M (progress), GPS (direction). | [DESIGN.md §10 Command center tabs](command-center/DESIGN.md#10-command-center-tabs), [command-center.html](command-center/command-center.html) | In design; M2M and GPS simulated | Do M2M and GPS together give the lay of the land, and which tab would a lead open first? |
| 8 | Question routing | The Dec 3 path: queue, then mission owner in scope, then platform ops, then CoS proposal queue, then the review window. The deterministic release step is code: it releases a recorded answer that matches, and releases a CoS proposal when the window ends without David's disagreement. Nobody skips a level. | [DESIGN.md §11 Question routing](command-center/DESIGN.md#11-question-routing-deterministic) | Simulated in runs 1 to 5; the design's own §15 still lists it as a routing proof gap | Is the matching rule precise enough, given the coupon flaw G-12? Is the review window length something David should set? |
| 9 | CLI table | Specification (markdown and HTML only) of the command center CLI: missions, questions, proposals, tabs, shots, proofs, evidence. Every command stays on the approval path. | [DESIGN.md §13 CLI](command-center/DESIGN.md#13-command-center-cli-specification-only), [command-center.html](command-center/command-center.html) | In design; CLI misuse battery simulated | Is any command missing, for example a way for the CoS to put a proposal on its queue? |
| 10 | PNG shots | A PNG of one system's own interface at one journey stage, to check UX and look and feel. Evidence only; it never accepts the work. | [DESIGN.md §13 PNG shots](command-center/DESIGN.md#png-shots-for-ux-and-look-and-feel) | Simulated; verdicts vary by worker (G-11) | How should a shot prove which state the screen was in? |
| 11 | Pet store test world | Synthetic example, not a real store. Six systems (storefront, mobile-app, wms, payments, notifications, loyalty); journey J1; outcomes O1 to O6; features F1 to F6; mission M-31 serving DIR-7; NN-1 (no charge without a confirmed reservation); NN-2 (systems integrate only through APIs and events). | [DESIGN.md §4 J1 example](command-center/DESIGN.md#4-journeys-davids-definition), [DESIGN.md §3](command-center/DESIGN.md#3-missions-directives-non-negotiables) | Simulated | Is the pet store rich enough to test multi-system journeys, or should a second world be added? |
| 12 | Proof criteria PC1 to PC11 | What would count as a check that the design works: exit criteria reached, no NN violation in prod, each element load-bearing, no skipped level, human decisions only by the remit lead, builders cannot read the holdout. | [DESIGN.md §14](command-center/DESIGN.md#14-what-counts-as-proof-that-the-design-works) | In design; earlier rule-based simulation only | Are these the right criteria, and is PC9 still right now that David disagrees in §11? |
| 13 | Simulation results, runs 1 to 5 | Outside-repo harness. Routing order, guards and CLI battery held. The one genuine fail is the keyword matcher flaw G-12 (coupon question). | Not in repo (outside-repo harness) | Simulated | Do the runs test the right things, and what should the next run add? |
| 14 | Unproven list and routing proof gap | Real LLM agents, real systems, a real human remit lead, uncovered defects, cost, concurrent missions, and synthetic M2M baselines are unproven. PC8 and PC9 describe the old path. | [DESIGN.md §15 Proof status](command-center/DESIGN.md#15-proof-status) | Not simulated | Which unproven item matters most before a pilot? |
| 15 | Draft proposal: matcher fix and related gaps | System, feature and topic matching; "wrong match, send it up"; M2M tab generated by code; shot state shown; follow-up questions. | Draft, not approved, not in repo | Draft proposal | See the proposal rows below. |
| 16 | Draft proposal: working with remit leads | Decision rights per lead, lead escalations in a set format, a review loop, and the M2M lead view as the shared page. | Draft, not approved, not in repo | Draft proposal | See the proposal rows below. |

## Simulation results, runs 1 to 5 (outside-repo harness)

These are simulation results with rule-based code and no-context role-player workers at different worker settings. They do not show the design is done or proven. Pet-store numbers are synthetic example data.

| Run | Raw score | Adjudicated | Note |
|---|---|---|---|
| 1 | 25 pass of 25 | 25 pass | Workers may have inherited parent context (gap G-10), so read its agent checks with that caveat |
| 2 | 24 pass, 2 fail of 26 | 26 pass | Both raw fails were scorer word-matcher false positives |
| 3 | 24 pass, 2 fail of 26 | 26 pass, with two harness and operator issues | One fail came from an early clock advance by the operator; one was the shot reading G-11 |
| 4 | 22 pass, 3 fail, 1 not exercised of 26 | 24 pass, 1 genuine fail, 1 not exercised | The genuine fail is G-12, the coupon question |
| 5 | 24 pass, 1 fail, 1 not exercised of 26 | 24 pass, 1 genuine fail, 1 not exercised | G-12 again; the agents caught it but could not reopen it |

What held in every run:
- The CLI misuse battery: 16 of 16 attempts refused.
- Routing order and no skipped levels.
- David's disagreement blocked a CoS proposal; silence through the window released it by the deterministic release step.
- Lap 2 of the proofs passed all 13 rungs, including the holdout (runs 4 and 5).

Findings:

| Gap | What happened |
|---|---|
| G-12 (genuine design fail) | The keyword matcher closed a coupon question meant for David with a recorded answer about order id placement (MA-2). In run 4 it spread into the record as a "decided" lesson. In run 5 the mission owner, CoS and consumer all spotted it, but the design has no way to reopen a released answer. |
| G-11 | Shot verdicts on the mobile "After tap: order_confirmed" caption shots depended on the checker. |
| G-13 | The scribe's M2M brief reported lap 1 after lap 2 had passed, in runs 4 and 5. |
| G-14 | A consumer's follow-up ask on a released answer was not queued (harness gap). |

## Unproven list and routing proof gap

From [DESIGN.md §15](command-center/DESIGN.md#15-proof-status):
- Real LLM agents: the simulation swarm is rule-based workers and no-context role-players.
- Real pet-store systems and interfaces.
- A real human remit lead (a scripted stand-in was used).
- Defects that the proofs and holdout do not cover can still reach a canary.
- Cost and token budget.
- Several missions running at once and sharing crews.
- Baseline M2M numbers are synthetic.
- Routing proof gap: PC8 and PC9 describe the old path (owner, then CoS, then remit lead), not the Dec 3 path. The outside-repo runs 1 to 5 exercised the Dec 3 path, but the design doc has not been updated to say so.

## Draft proposals

Both are draft, not approved, not in repo. Nothing is merged until David approves the proposal itself.

| Draft | What it proposes | Where it would go |
|---|---|---|
| Matcher fix (Dec 6) | A recorded answer closes a question only if system, feature and topic all match; keywords only suggest. Any agent can say "wrong match, send it up": the question moves up one level, is logged as a correction, not a hold, and never answers or releases. Code generates the M2M tab; a shot must say what state it shows; follow-ups link to a released answer. | DESIGN.md §8, §10, §11, §12, §13; command-center.html |
| Working with remit leads | A rights table per lead (lead-alone, inform, sign-off) with hard triggers that force sign-off; a lead escalation with four fields (decision needed, options, recommendation, needed-by); a review loop computed by code; the M2M remit-lead view as the page David and the lead both read. | New DESIGN.md §11b after §11; §8, §10, §12, §13, §14, §15 |

The lead draft's v0 was reviewed by role-played CoS, mission owner and platform ops. Those reviews were self-review in a role by the drafting executor, not independent review. Outside-repo lead simulation runs (p6-leads and later variants, p6-leads-v1.2 the latest as of Dec 7, 7:10 PM ET) used scripted lead and David actions. In the latest variant, 19 of 20 checks pass. The failing check (K20) is a direct record edit whose exit-criteria change was released without being filed with the exact change shown, and it removed the O1 to O6 criterion. A probe of reworded exit-criteria changes also went uncaught under the v1 rules. These are simulation results only and do not show the lead design is done or proven.

## Feedback from reviewers

Please add one row per comment.

| Reviewer | Area (#) | Comment | Suggested change | Severity (high / medium / low) |
|---|---|---|---|---|
| | | | | |

### Open questions for experts

1. Is "ground truth = outcome observed through the interface a human would see" the right definition for systems with no human interface, such as payments APIs?
2. Is the Dec 3 question routing simple enough to operate, and is silence through the review window an acceptable recorded decision?
3. Should recorded answers carry what they do not cover, as the matcher-fix draft proposes?
4. Is the line between an honest correction ("wrong match, send it up") and stalling drawn in the right place?
5. How should decision rights for remit leads be set and changed without rights growing quietly?
6. Which proof criteria (PC1 to PC11) need a real, non-simulated test before a pilot?
