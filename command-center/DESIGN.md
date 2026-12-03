# Dark Factory Delivery System with a Command Center: design v0.4
Status: **design v0.4. Adds the command center CLI specification and the GPS direction tab. Every CLI command stays on the approval path. Not proven. The earlier simulation did not include this routing, the CLI, or the GPS tab.** See section 15.
Concept source: github.com/drompincen/dark-factory (main + branch add-proof-driven-delivery-system v0.3.1), used to explain concepts. This design is written as markdown, text, and HTML only. It does not add shell, Python, or other executable scripts.

## 1. Purpose
Autonomous delivery: humans state the intent (missions, directives, non-negotiables, journeys) and judge the evidence. Agents do everything between, and prove it. Delivery runs only as fast as a change can be proven (repo: "proof is the bottleneck").

## 2. Layers (the command center sits on top)
| Layer | What it holds | Repo concept it rests on |
|---|---|---|
| L5 Command center | Missions, directives, non-negotiables, DS-CoS, ops, comms, the tabs, M2M | new (David) |
| L4 Compass | North star, **Atlas** (the Brain: principles, designs, past decisions), dotfiles (the Rulebook) | Brain, Rulebook. "Compass" is David's word for the set, not a repo term |
| L3 Journeys and finish lines | Human journeys across systems; features; observed outcomes = ground truth; exit criteria | Finish Line (repo); journey defined by David |
| L2 Proof ladder | Contract, frozen failing proofs, spotlight, test track, hidden holdout/UAT, prod (canary first), regression; evidence pack | Test Track, proof-driven ladder, evidence pack, hidden holdout (agent factory) |
| L1 Work fabric | Git as queue/lock/message bus: claims, results, decisions are commits; keep or revert to last green | git-as-queue, keep/revert |
| L0 The systems | The real, separate systems (pet store: 5+), each with its own interface and its own data | not in repo; David's 8:29 PM correction |

There is no single monolith and no single UI. The design never assumes one. Systems integrate only through their APIs and events, and every check looks through the system's own interface.

## 3. Missions, directives, non-negotiables
- **Directive**: a business intent from David or a lead, e.g. DIR-7 "grow repeat purchases from new pet parents".
- **Non-negotiable (NN)**: a rule no mission may break, checked at every rung, e.g. NN-1 "no customer is charged without a confirmed stock reservation", NN-2 "systems integrate only via APIs/events; nobody reads another system's DB".
- **Mission**: one Jira initiative tied to one directive, its NNs, one or more journeys, one remit and its remit lead. Epics are long-term objectives and stories are short-term objectives; each story must name the journey outcome it moves, or it is challenged.
- A mission's **exit criteria** are written as observed journey outcomes plus NN results plus the remit lead's acceptance plus prod observation.

## 4. Journeys (David's definition)
A journey is how a human defines their interaction with systems. Most systems have humans as their target users, so a journey is the unit of intent. A journey has a persona, a scenario, an objective, and stages. Each stage names: phase, human action, the **system and interface touched**, the **feature** that serves it, the **observable outcome**, and the intended feeling. One journey usually crosses several separate systems.

Example J1 (pet store, used in the simulation): "New pet parent buys a Puppy Starter Kit and is rewarded for coming back"
| Phase | Human action | System (own interface) | Feature | Observed outcome = ground truth |
|---|---|---|---|---|
| Decide | Opens kit page | Storefront (web HTML) | F1 Live stock badge | O1 badge equals "available" in the WMS console |
| Purchase | Taps checkout | Mobile app (screens) | F2 One-tap checkout | O2 app shows order_confirmed + id |
| Purchase | (behind) unit reserved | Inventory/WMS (ops console) | F3 Reserve stock | O3 exactly one reservation for the order |
| Purchase | Charged once | Payments (REST API) | F4 Capture payment | O4 one capture, 49.99, with reservation id |
| Confirm | Reads email | Notifications (email outbox) | F5 Confirmation email | O5 email quotes the order id |
| Retain | Sees points | Loyalty (member portal) | F6 Earn points | O6 portal shows 49 points |

## 5. Ground truth / what good looks like
**Ground truth = an outcome observed by a feature within a journey**, observed through the interface of the system where the human would see it. Not a unit-test assertion on internal state and not "the event was published". Each outcome is mapped to the feature responsible for it, so a failed observation points at one feature and one system. Ground truth and the hidden holdout scenarios are kept outside the builders' read/write access.

## 6. How Figma documents journeys, and where it matches David
Sources:
- https://www.figma.com/resource-library/user-journey-map/
- https://help.figma.com/hc/en-us/articles/360040314193-Guide-to-prototyping-in-Figma
- https://help.figma.com/hc/en-us/articles/360039823894-Create-and-manage-prototype-flows

Figma (FigJam journey maps): a user journey map shows "how people interact with your product". Components: the user/persona; the scenario and objective ("intended outcomes"); journey phases (FigJam template: awareness, consideration, decision, purchase, retention); actions, attitudes and emotions per stage; touchpoints (step 2: "points where the user encounters or interacts with your product"); opportunities. Two map types: current state and future state (the future state is a "North Star" to test with usability testing). Step 5 is "validate and iterate". It separates a user journey map (product UI) from a customer journey map (every touchpoint across channels).
Figma (prototypes): a flow is a network of connected frames with a starting point. A prototype can cover a user's whole journey or one segment (account creation, cart, checkout). Flows have names and descriptions and can be shared and played for testing.

Matches: persona, scenario/objective, phases, actions, touchpoints, current vs future state, and iterate are all used in the J1 schema. Figma's touchpoints match David's "journeys cross systems".
Differences: Figma documents outcomes as intended (an objective) and observed qualitatively (emotions, feedback). It does not bind an outcome to a feature or make it a machine-checkable pass/fail. Figma's flows live inside one prototype/UI, while David's journeys cross 5+ separate systems with their own interfaces. David's "outcome observed by a feature within a journey" is the part this design adds: each stage carries feature + system + observable outcome, which turns the map into ground truth and proofs. A Figma future-state map or flow can be the starting artifact a remit lead uses to write a journey.

## 7. Test tracks
Experimentation environments for safe iteration until the exit criteria are met. Two tiers, from the repo: the **spotlight** (rung 1: one system plus known-good stubs, cheap, most try/fail laps happen here) and the **test track** (rung 2: all systems that the journey touches, deployed together, scarce, leased by ops, used only when every feature is spotlight-green). The journey is run end to end and every outcome is observed through each system's own interface.

## 8. Roles (all agents except the remit lead)
| Role | Kind | Job |
|---|---|---|
| Remit lead | **Human** | Owns a functional remit and is accountable for its outcomes. Writes or approves journeys and NNs, answers escalations that touch an NN or the remit, accepts or rejects the evidence pack. The only human judgment. |
| DS-CoS | agent | Keeps missions in line with the north star/Atlas, handles owner escalations, makes and records elevated decisions, sequences scarce resources |
| Ops | agent | Admin: test-track leases, environments, budgets, prod rollout (canary), triage of prod incidents into contracts |
| Platform ops | agent | First escalation for a crew question the mission owner cannot answer from the mission record. Reviews with the same recorded-answer rule. If no recorded answer applies, escalates to the CoS |
| Comms | agent | Turns signal into intraday briefs, daily digests, weekly/monthly views |
| Mission owner | agent | Claims, "already done?", challenges the ask, writes contracts, answers crew questions from Atlas/finish line, escalates, promotes repeated corrections to checks |
| Builders | agents | Build features in their own system only, run dotfile checks before commit, keep or revert |
| Checkers (QA) | agents | Freeze failing proofs, run spotlight/test track, reviewer (diff vs Atlas/Rulebook), holdout checker (only role that can read the holdout) |
| Scribes | agents | Filter noise out of context, record lessons and signal, librarian updates Atlas from decisions |
Repo roles map in: Builder = builder; Verifier/Reviewer = checker; Librarian = scribe; Triage = ops.

## 9. The loop (army loop, one lap)
claim, then check it is not already done, then challenge the ask (no observed journey outcome means it is dropped), then a contract with failing proofs frozen, then build (do the work), then the spotlight (prove), then the test track (prove across systems), then the hidden holdout/UAT, then the evidence pack goes to the remit lead, then a canary in prod, then full prod, then regression. Any failure means revert to the last green, the scribe records a lesson, and the change is tweaked and tried again next lap. **A correction made twice becomes a dotfile check for every builder** (learn and improve), and it moves detection left. Repeat until the exit criteria are observed. Then mark to market.

## 10. Command center tabs
- **Sessions**: every mission with its directive, NNs, journey, remit lead, and the agents on it and their state.
- **CoS**: decisions the DS-CoS made, escalations, checks promoted, human decisions, exits, in elevated terms.
- **Ops**: leases, waits, environments, rollouts, incidents.
- **M2M (mark to market), progress**: intraday briefs (per lap), daily digests, weekly and monthly views at mission level and lead level: which journey outcomes moved, which business outcome was unlocked, and which constraint limits flow.
- **GPS, direction**: where each mission is headed. For each mission it shows the directive and north star it is aimed at, the journey outcomes that are the destination, and whether the mission is on course, drifting, or blocked, and why. David named the GPS tab on 2026-12-03 together with M2M, so that the two tabs show the lay of the land: M2M is progress, GPS is direction.

Together, M2M and GPS answer two questions. M2M: how far has delivery moved the observed journey outcomes and the business outcome. GPS: is the mission still pointed at its directive, and what is pulling it off course.

## 11. Question routing (deterministic)

Changed 2026-12-03, from David. The command center queues, reviews and answers questions with deterministic logic. A model may draft wording. It does not decide whether an answer is allowed to be used. Models are overly cautious and claim that no answer can be used unless it comes from David. The release of an answer is therefore code, and that code applies the approval path below.

**Every command center CLI command stays on this approval path.** The CLI has no command that skips a level, overrides a disagreement, or releases an answer that has not passed the path. Deterministic release means the recorded rule decides, so a model cannot hold an answer back by claiming it must come from David. The CLI applies that rule. It does not replace it.

Path, in order. Nobody skips a level.

1. **Queue.** Builders, checkers and scribes put each question on the mission's question queue. The record has the question, who asked, the mission, and what work is blocked.
2. **Mission owner, in scope.** Deterministic logic checks whether the question is inside the mission: its directive, its non-negotiables, its journeys, and answers already recorded for that mission. If it is in scope and a recorded answer matches, the mission owner sends that recorded answer. The code releases it because that answer is already on the mission record. A model cannot hold it back by saying it needs David.
3. **Platform ops, first escalation.** If the question is outside the mission's scope, or no recorded mission answer matches, it escalates to platform ops. Platform ops reviews it with the same rule: if a recorded answer applies, code sends it.
4. **CoS, second escalation.** If platform ops still cannot release a recorded answer, the question goes to the CoS.
5. **CoS proposal queue.** The CoS writes a proposed answer onto its queue. This queue is a review. David intervenes only if he disagrees. If he disagrees, his edit or rejection replaces the proposal, and the proposal is not released.
6. **Review window.** If the window ends and David has not disagreed, deterministic code releases the proposed answer. That release is the approval rule for this queue: silence through the window is the recorded decision to let the proposal stand. It is not a CLI override, and it is not a way around a disagreement. David has not set the length of the window.

Each released answer is written back so the same question is answered from the record next time, by the mission owner if it is in mission scope.


## 12. Mark to market and GPS direction
Per mission and per lead: the journey outcome rates before and after (observed in prod through each system's interface), the business lead indicator (J1: members rewarded, a lead indicator for repeat purchase), NN violations, and the limiting constraint (rework vs test-track lease vs builder capacity) with numbers.

### GPS direction view
The GPS tab is the direction half of the lay of the land. It does not repeat the progress numbers. For each mission it shows:
- the directive and the north star the mission is aimed at
- the journey and the observed outcomes that are the destination
- course: on course, drifting, or blocked
- what is pulling it off course, if anything: an open question, a failed proof, a non-negotiable at risk, or a constraint

Example, pet store, mission M-31. These figures are the same synthetic example used for M2M, not a measurement from a real store.

| Mission | Aimed at | Destination | Course | What is pulling it |
|---|---|---|---|---|
| M-31 Puppy Starter Kit | DIR-7 grow repeat purchases | J1 observed outcomes O1 to O6 | On course: the work still serves DIR-7 | Proof failures slow progress. They do not change the direction |

M2M on the same mission shows progress: J1 completion 62% to 100%, members rewarded, NN-1 violations 0, and the limiting constraint. GPS shows whether that progress is still pointed at DIR-7.

## 13. Command center CLI (specification only)

The command center is operated through a CLI. This repository specifies that CLI in markdown. It does not contain the program. No shell script, Python file, or other executable is part of this design.

The CLI is the route for command-center work: missions, questions, proposals, tabs, proofs, and PNG shots used to verify UX and look and feel. Every command below either reads a record or records a step that the approval path in section 11 already allows.

| Command | What it does | Approval |
|---|---|---|
| `cc mission list` | Lists missions, directive, remit, and state | Read only |
| `cc mission show <mission>` | Shows one mission: directive, non-negotiables, journeys, crew | Read only |
| `cc question queue` | Lists questions from builders, checkers, and scribes | Read only |
| `cc question review <id>` | Shows scope check: in mission or not, and whether a recorded answer matches | Read only |
| `cc question answer <id>` | Releases the recorded in-scope answer, if one matches | Only when section 11 step 2 or 3 matches a recorded answer |
| `cc question escalate <id>` | Moves the question to the next level: platform ops, then CoS | Escalation only. Does not answer |
| `cc proposal list` | Lists CoS proposed answers waiting in the review window | Read only |
| `cc proposal disagree <id>` | Records David's disagreement, edit, or rejection | David's intervention. Blocks release |
| `cc tab sessions` | Prints the sessions tab | Read only |
| `cc tab cos` | Prints the CoS tab | Read only |
| `cc tab ops` | Prints the ops tab | Read only |
| `cc tab m2m` | Prints the M2M progress view | Read only |
| `cc tab gps` | Prints the GPS direction view | Read only |
| `cc shot <mission> <journey> <stage> <system>` | Takes a PNG shot of that system's own interface, at that journey stage, to verify UX and look and feel | Evidence only. Does not accept the work |
| `cc proof status <mission>` | Shows proof-ladder position and exit criteria | Read only |
| `cc evidence <mission>` | Shows the evidence pack | Read only. Acceptance stays with the remit lead |
| `cc question ask <mission>` | Builder, checker, or scribe puts a question on the mission queue | Queues only. Does not answer |
| `cc mission record` | Records a mission David enters: directive, non-negotiables, journeys, remit | Records intent. Does not approve delivery |
| `cc journey show <journey>` | Shows the journey stages, systems, features, and observed outcomes | Read only |

### PNG shots for UX and look and feel
Ground truth is an outcome observed by a feature within a journey, through the interface where the human would see it. A PNG shot is that observation for visual interfaces: storefront pages, mobile screens, ops consoles, the email as the customer reads it, the loyalty portal.

`cc shot` records:
- mission, journey, stage, system, and feature
- the interface captured
- the PNG path
- what the shot is checked against (the observed outcome for that stage)
- pass or fail for UX and look and feel

One journey crosses several systems, so a shot is per system and per stage. There is no single screenshot of a single UI that stands for the whole journey. A shot does not approve a release. It is evidence the checker and the evidence pack can point to.

The pet-store example:
- `cc shot M-31 J1 decide storefront` captures the live stock badge.
- `cc shot M-31 J1 purchase mobile-app` captures the order confirmation on the app.
- `cc shot M-31 J1 confirm notifications` captures the confirmation email.
- `cc shot M-31 J1 retain loyalty` captures the points on the member portal.

## 14. What counts as proof that the design works
Run the design on a simulated multi-system product with seeded defects across many seeds and check:
PC1 it reaches the exit criteria every time. PC2 no NN violation reaches prod. PC3 no customer is hurt in prod. PC4 to PC7 removing learning, challenge, the hidden holdout or per-system interface observation makes results measurably worse (each element is load-bearing). PC8 question routing never skips a level. PC9 only the remit lead makes human decisions. PC10 the scribe signal keeps every failure, lesson, check and decision. PC11 builders cannot read the holdout. Plus a stress sweep that shows M2M names the real constraint, and an unknown-defect probe that shows what the design cannot catch before prod.

## 15. Proof status
Results are in SIMULATION_LOG.md. In simulation all 11 criteria pass (50 seeds per variant). The simulation also forced one design change: v0.1 had no canary, and the unknown-defect probe hurt 345 simulated customers. v0.2 adds a 10% canary, and that drops to 23.
**Routing proof gap:** PC8 and PC9 describe the old path (owner, then CoS, then remit lead). They do not cover the 2026-12-03 path: mission owner in scope, then platform ops, then a CoS proposal queue released by a timer unless David disagrees. That path has not been simulated.
**Unproven:** (a) real LLM agents (the swarm is rule-based workers); (b) real pet-store systems and interfaces; (c) a real human remit lead (scripted stand-in); (d) defects the proofs and holdout don't cover still reach a canary; (e) cost/token budget; (f) multiple concurrent missions sharing crews (only test-track contention is modelled); (g) baseline M2M numbers are synthetic. PC9 to PC11 hold partly by construction of the simulation.
