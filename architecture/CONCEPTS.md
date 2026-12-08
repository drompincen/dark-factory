# Anchor concepts

Date: 2026-12-08. Status: **Current.** Read this first. These are the concepts the whole design is built on. Every other document uses these terms with exactly these meanings. Requirements are in [`REQUIREMENTS.md`](REQUIREMENTS.md), contracts in [`SCHEMA.md`](SCHEMA.md), the `cc` verbs for each concept in [`CLI.md`](CLI.md), and the relationships are drawn in [`data-model.html`](../data-model.html).

The command center is **the manager's tool alone** (P-13). It is implemented in **Java**, strongly typed end to end (MX-09). Its shared state lives in **DuckDB** (P-12).

## 1. Intent: what the business is buying

| Concept | Meaning | Lives in | Shown in | IDs |
|---|---|---|---|---|
| **Directive** | A business intent from the manager, written in his own words, with a metric, target, horizon, rank and owning lead. A Jira initiative maps to a directive once the manager confirms it. | Reference data | GPS, Home | I-01, EX-01 |
| **Business outcome** | The outcome definition of a directive: metric, baseline, target, measurement window, source. | Reference data | GPS | RD-06 |
| **Objective** | A lead's commitment that serves one directive. It is **long-term** (a Jira epic) or **short-term** (a Jira story), and a short-term objective may serve a long-term one. Accepted by the manager in M2M. | Reference data | M2M, GPS | I-02, EX-01 |
| **Contributing outcome** | The outcome definition of an objective: the measurable change through which it moves its directive's outcome, with its expected effect and attribution. | Reference data | GPS, M2M | RD-06 to RD-08 |
| **Non-negotiable (NN)** | A rule that applies to every mission and is checked at every rung. Its state is holding, at risk or breached. | Reference data | GPS | I-04 |

## 2. People and accountability

| Concept | Meaning | Lives in | Shown in | IDs |
|---|---|---|---|---|
| **Manager** | The only user of the command center. Sets directives, NNs and rights, and steers through the leads. | (Person) | All tabs | P-04, P-13 |
| **Remit lead** | Accountable for a remit's progress and outcomes, and the only one who releases. Runs their own delivery system, does not use the command center, and is reached through their own channels or in M2M. | Reference data | M2M | P-01, P-13 |
| **Remit** | An area of accountability with exactly one lead. It owns systems. | Reference data | M2M, GPS | P-01, M-11 |
| **Team member** | A person on the roster. Works mainly with one lead in one remit (primary membership) and sometimes across remits. Linked to Jira and git by aliases. Attribution only, never a productivity score. | Reference data | M2M | RS-01 to RS-05 |

## 3. Work

| Concept | Meaning | Lives in | Shown in | IDs |
|---|---|---|---|---|
| **Mission** | A unit of work serving one objective in one remit. It has a **kind** (journey change, quality, refactor, documentation, planning), a **mode** (delivery or watcher), a **state** (active, asleep, merged, closed) and a **finish line** suited to its kind. Most missions are asleep at any time. | Reference data | Mission board | I-03, I-08, PF-01 |
| **Finish line** | The observable result that shows a mission is done. It depends on the mission's kind. | Reference data | Mission board | I-03 |
| **Journey** | An end-to-end map of how people use the systems today, stage by stage. Journeys cross systems and remits. The manager owns each journey; each stage's remit lead confirms it. Standing context and a regression guard. Not what missions produce. | Compass, `journeys/J-<nnn>-<slug>/` (index in reference data) | Mission board, GPS | P-06, I-07, JM-01 to JM-05 |
| **Stage** | One step of a journey on one system, through that system's own interface. | Compass | Mission board | JM-04 |
| **Segment** | A run of stages shared by several journeys (for example, checkout), defined once and referenced. | Compass | Mission board | JM-01 |
| **Feature** | A capability owned by one system that serves one or more stages, possibly in several journeys. | Compass (system catalogue) | Mission board | JM-04, JM-13 |
| **Observed outcome** | What is seen at a stage, bound to the one feature responsible for it. Ground truth. Not to be confused with a directive or objective outcome. | Compass | GPS, evidence pack | JM-04, D§5 |
| **Scenario** | One concrete run of a journey: variant, seed data, the expected observed outcome at each stage, the NNs it exercises. Visible scenarios are in Compass; holdout scenarios are only in the holdout store. | Compass; holdout store | GPS (counts) | JM-06, T-05 |
| **Observation** | How an observed outcome is checked: method, interface, environments, automation status (manual, assisted, automated), last result. A lead's own test can be registered as one by reference. | Compass (definition); command center store (runs) | GPS (coverage) | JM-07 to JM-11 |
| **Delivery mode / watcher mode** | In delivery mode the delivery system does the work on a test track. In watcher mode a lead's team delivers with its own system, and the command center only monitors. A mission can move from one mode to the other. | Reference data | Mission board | I-08, I-09 |
| **Question** | Something a builder, checker or scribe needs answered before work can continue. It follows a fixed route: the mission owner in scope, then platform ops, then the CoS proposal queue. | Delivery record | Mission board | R-01 |
| **Answer queue and review window** | The CoS's proposed answers, shown on the CoS tab. Each one is released by code when its review window expires, unless the manager disagrees. Proposals touching a right, an NN or a directive are never released by expiry. | Delivery record | CoS tab | R-01, R-06, P-09 |
| **Resolution** | Before creating a mission, Ops searches existing missions and conversations and then resumes, adds, merges or creates, in that order of preference. | Command center store | CoS, Ops | PF-02, MX-03 |
| **Sweep** | Ops weekly and the DS-CoS monthly look for duplicate, superseded, off-focus and idle missions, and propose merges and closures. | Command center store | Ops | PF-05 |

## 4. Agents and their lanes

| Concept | Meaning | Manager asks it to | IDs |
|---|---|---|---|
| **Ops** | Runs environments, test track instances and leases, and creates, resumes, merges and closes missions. | Create missions; manage tracks | MX-00, TT-02 |
| **DS-CoS** | Helps the manager with directives and with leads, keeps decisions moving, and asks Ops for missions. | Help with directives and leads | MX-00 |
| **M2M agent** | Measures progress and outcomes per lead from the leads' own sources, prepares briefs, and shows who is working on what. | Report on leads | M-01 to M-06, RS-03 |
| **Mission owner, builders, checkers, scribes** | The crew of a delivery-mode mission. The scribe publishes the signal record. | Talk to the owner on the mission board | ROLES.md |
| **Watcher** | Monitors a watcher-mode mission's repositories, branches and contributors. | (Through the mission board) | I-08 |

## 5. Environments and release

| Concept | Meaning | Lives in | IDs |
|---|---|---|---|
| **Test track instance** | One of TT1 to TTn, a production-equivalent environment with synthetic data. | Reference data | TT-01 |
| **Track runbook** | How an instance works: topology, real and stubbed systems, reset to seeded baseline, seed data sets, deployment of a manifest, stubs and their contract checks, observation adapters. Live state (leases, what is deployed) is not here. | Compass | | JM-14 |
| **System catalogue** | Each system's interfaces, the repositories that build it, how it is built and deployed to a track, and its features. Remit and lead stay in reference data; branch state stays in the command center store. | Compass | | JM-13 |
| **Lease** | A dated, often long-lived assignment of an instance to a lead, or to a mission. Ops writes it. | Reference data | TT-02 |
| **Track activity** | Which lead's team is working on which feature in which instance. Inferred by rule from pipeline configuration, Jira development links, commit messages and leases, with evidence and confidence. There is no branch naming convention. Deployment logs take precedence. | Command center store | TT-04, TT-05 |
| **Spotlight (proof rung)** | One system plus stubs, the first rung of the proof ladder. Not to be confused with the lead spotlight. | Delivery record | T-01 |
| **Evidence pack** | What the remit lead releases on: manifest, finish line as met, holdout result, track fidelity, gaps. | Evidence store | E-01 |

## 6. Sources and signals

| Concept | Meaning | Lives in | IDs |
|---|---|---|---|
| **Registered source** | A lead's tracker, repository, release record or dashboard that the command center reads. | Reference data | RD-01, M-01 |
| **Repository and branch** | Modelled in DuckDB and kept current by a read-only sync. Branch state drives inference. | Command center store | RB-01 to RB-05 |
| **Jira mapping** | Initiative to directive, epic to long-term objective, story to short-term objective, task by a per-lead rule. | Reference data | EX-01, EX-03 |
| **Git commit** | Evidence of change: attribution, changes by others, untraced work. Never progress. | Command center store | EX-04 |
| **Progress item** | A unit of movement against an objective, with its source. It is delivered only when released with its result observed, or when a non-journey mission meets its finish line. | Atlas | M-01 to M-03 |
| **Outcome measurement** | A dated value of an outcome definition, read from its source by its rule. | Atlas | RD-09 |
| **Signal record** | A mission's typed, size-capped status. The only mission content the DS-CoS and Ops read. | Delivery record | G-06, G-07 |

## 7. Stores

| Store | Nature | Holds |
|---|---|---|
| **Reference data** | DuckDB, versioned, never deleted | Identities and mappings: directives, objectives, outcome definitions, leads, remits, roster, systems, sources, missions, instances, leases, Jira mapping rules |
| **Command center store** | DuckDB, the only shared scratch across sessions | Messages, file drops, resolutions, sessions, checkpoints, conversations, repositories and branches, track activity, the lead spotlight |
| **Atlas** | Temporal repository of dated records | Commitments, M2M briefs, weekly reports, progress items, outcome measurements, decisions |
| **Compass** | Static repository | Principles, designs, technical decisions, rulebook, journeys with scenarios and observations, the system catalogue (systems, interfaces, repositories) and the track runbook |
| **Delivery record and evidence store** | Git and the evidence store | Laps, signal records, evidence packs |

## 8. Sessions and records

| Concept | Meaning | IDs |
|---|---|---|
| **Single writer** | The one process that writes state, validates every record and enforces write authority. DuckDB allows one writer per file. | C-02 |
| **Session** | One Claude session in a role. Sessions rotate on a cadence and hand over. | G-08 |
| **Handover and checkpoint** | The distilled record a session leaves, read back by the next one. A checkpoint is what an asleep mission keeps. | SESSIONS.md |
| **Conversation** | An ingested Claude session, with a summary, indexed by reference-data IDs so it can be found again. | CV-01 |

## 9. Views

| View | Answers | Dialog | IDs |
|---|---|---|---|
| **Home** | What needs me today, are we moving, how are the leads | None | M-07 |
| **GPS** | Read only, per mission and per directive: how work is doing against directives and NNs | None | MX-08, M-10 |
| **M2M** | The per-lead view: commitments, delivered work, results, who is working on what, track activity, and the weekly report export | M2M agent | MX-01a, M-04, EX-07 |
| **CoS** | The answer queue (proposals in their review window, with disagree), decisions, escalations, help with directives and leads | DS-CoS, Ops, M2M agent | MX-01, R-06 |
| **Mission board** | The mission owner view: every mission, active or asleep | Each mission owner | MX-02 |
| **Ops** | Test track instances and leases, sessions, sweeps, incidents | Through the CoS tab | D§10, TT-06 |
| **Lead spotlight** | The manager's per-lead working views in DuckDB | None | EX-06 |
| **Weekly report** | A dated report per lead and for the portfolio, showing how the lead is doing against each directive. It is exported from the M2M tab to Confluence, Jira, Markdown or PDF for the manager to send to the lead. | Export on the M2M tab | EX-05, EX-07 |
