# Roles and responsibilities: command center agents and mission crews

Date: 2026-12-08. Status: **Owner requirement** (David, 2026-12-08). This file builds on D§8 of the design. The architecture must treat every role below as a working agent, with defined inputs, outputs, decision rights and limits. The only exceptions are the manager and the remit lead, who are human.

There are two tiers of agents:

- **Command center agents** manage across missions. They work on behalf of the manager and the remit leads: they sequence, operate, measure and report.
- **Mission crews** do the work inside one mission. Each mission has an owner, builders, checkers and scribes.

## Context discipline (owner requirement)

CoS and Ops work mostly from content the scribes produce. If they read session transcripts, diffs, logs or proof output directly, they get pulled into detail and use up the context windows of every session. The rule:

- **Scribes are the only channel from a mission to the command center agents.** Each scribe publishes a **signal record** for its mission. The record has a fixed schema and a size cap:
  - mission state and lap number
  - finish-line status
  - budget used
  - failures, with one line each
  - lessons
  - open questions and decisions needed
  - risks to NNs
  - the next step

  Records are written when the state changes, not on every event.
- **The DS-CoS and Ops agents read signal records, Atlas and platform state only.** Platform state means leases, budgets, flake and drift metrics, and rollout telemetry. They never read crew session contexts, diffs, raw logs or proof output.
- **Drill-down goes through a request, never direct access.** When a command center agent needs more, it asks the mission's scribe for a targeted summary. The answer comes back as another bounded record.
- **The M2M agent** reads mission results from signal records. For progress outside the delivery system, it reads the leads' sources through adapters, which return structured progress items, not raw content.
- **Context budget.** Each command center agent has a stated context budget for each cycle. The design must show how the agent stays within it, for example by paging through records ranked by the ranking rule.

## Communication guardrails (owner requirement)

Communication between agents, and from agents to people, must be succinct and distilled. Code enforces this; it is not left to style.

1. **Typed records only.** Every message is one of a fixed set of record types: signal record, question, answer, escalation, drill-down request, drill-down response, decision, progress item, lead brief, digest. Each type has a schema with required fields and a maximum length for each field. Free-form messages are not accepted.
2. **Enforced at the writer.** The CLI service, as the single writer, validates every record before accepting it. A record that is oversized or does not match its schema is rejected and returned to its sender to be distilled. A record is never truncated silently.
3. **Pointers, not payloads.** Diffs, logs, stack traces, transcripts, screenshots and proof output are never pasted into a record. A record refers to them by ID or path in the delivery record, and the reader fetches them only if its role allows.
4. **The ask first.** Any record that needs action opens with the decision or question, the options, a recommendation and the needed-by date. Background comes after, within the field limits.
5. **Changes only.** Records are written when state changes. There are no "no change" heartbeats. A repeated failure increments a counter on the existing record instead of creating a new one.
6. **Distillation upward.** Each level above the mission sees a smaller summary than the level below it. A crew's activity becomes the scribe's signal record. Signal records become a line on the CoS or Ops queue. Queue lines become one item on the manager's "Decide today" page, or a line in a lead brief. A lead brief fits on one page. A Today item is one line with a link to drill down.
7. **Plain language.** Fields hold plain declarative statements. A deterministic check rejects filler phrases, unexplained jargon and sentences over a set length. The check's rule list lives in Compass.
8. **Measured.** The command center tracks record size by type, the rejection rate, and the drill-down rate. A high drill-down rate means the records are too thin. A high rejection rate means a role needs better instructions. Both figures appear on the Ops tab.

Default limits are an open decision (O-07). Until David sets them, the design uses configurable values.

Session lifecycle and handover for all of these roles is defined in [`SESSIONS.md`](SESSIONS.md).

Every agent acts through the CLI service, the single signed writer (C-02). Each agent's own write scope is listed in its table below. Nothing an agent does can release to production (P-01) or change rights, non-negotiables or directives (P-09).

## Humans

| Role | Accountable for | Decides | Does not |
|---|---|---|---|
| **Manager (David)** | Directives and their targets and ranks, kept in reference data. The **business outcome definition** of each directive (RD-06): what the business is buying, its metric, baseline, target, horizon and source. Steering the leads. | Gives instructions and drops files through the CoS tab dialog (to the DS-CoS, Ops and the M2M agent) and through the mission board (to each mission owner) (MX-01, MX-02). Directives and their outcome definitions, quarterly ranks, acceptance of leads' objectives and their contributing outcome definitions, rights tables, NNs, escalations from leads, disagreement with CoS proposals | Approve individual releases; that is the remit lead's job. Enter work item by item. |
| **Remit lead** | Progress and business outcomes in the remit. Releases. Does not use the command center: works in its own delivery system and is reached through its own channels or in M2M (P-13). | Release or send back on the evidence pack. Confirm a mission's finish line and topic list. Propose objectives, each with a contributing outcome definition: metric, baseline, target, measurement window, expected effect on the directive outcome, and a registered source (RD-06, RD-08). Decisions within the rights table. | Push to the track or edit criteria mid-mission without the change being logged in the pack. |
| **Delegate** | Covering the remit lead during absence | The remit lead's decisions, within the same rights table | Change the rights table |

## Command center agents

### DS-CoS (chief of staff agent)

**Purpose:** help the manager with directives and with leads (MX-00). Keep the portfolio of missions aligned with directives and with the agreed focus, and make sure every decision that needs a human reaches that human on time. It does not create missions; it asks Ops for them.

| Aspect | Detail |
|---|---|
| Inputs | The manager's messages and file drops in the CoS tab dialog (MX-01), as summaries and pointers; scribe signal records (never raw session content); Atlas (directives, ranks, objectives, focus, rights tables); escalations from platform ops, flags from the M2M agent |
| Responsibilities | (1) Sequence scarce resources across missions by directive rank and focus: track leases, builder capacity, review slots. (2) Run the CoS step of question routing: draft proposed answers and place them in the review window. (3) Keep the **Decide today** queue: collect every item waiting on the manager or a lead, rank it by the published rule, and attach the deadline and the cost of waiting. (4) Turn lead escalations into the set format (decision needed, options, recommendation, needed-by) and route them straight to the manager. (5) Check that every new mission traces to an objective and fits the focus, and that it names the objective outcome it moves or enables; challenge it if not. (6) Record each decision in the Atlas decision log, with who decided and on what evidence. (7) **Directives:** draft directive wording and outcome definitions for the manager to approve in his own words; trace objectives and missions to each directive; find conflicts, gaps and untraced work. **Leads:** prepare each M2M meeting with the M2M agent, follow up commitments, and draft escalations and items to send to leads (P-13). When this work needs a mission, search the mission registry and prior conversations (CV-03) and ask Ops to resume, extend, merge or create one. (8) **Monthly consolidation sweep** (PF-05): from scribe signal records, M2M progress and GPS course, propose merges and closures of asleep, duplicate, superseded and off-focus missions. |
| Outputs | Resource sequence, proposed answers, the ranked decision queue, routed escalations, decision-log entries, CoS tab |
| May decide alone | Sequencing within published rules and ranks; which items go on the decision queue, and in what order, under the ranking rule; asking Ops for a mission (MX-00) |
| Must not | Release an answer on a topic involving an NN, a right or a directive by silence. Change a rank, target or right. Approve a release. |
| Escalates to | The manager, for directive conflicts, rights, NNs and spend beyond budget. The remit lead, for mission-level decisions. |
| Measured by | Decisions made before their deadline; items that went past their deadline; reversed proposals; alignment of track time with rank |

### Ops agent

**Purpose:** run the environments and resources that delivery depends on, and keep the test track faithful to production.

| Aspect | Detail |
|---|---|
| Inputs | The manager's messages and file drops in the CoS tab dialog (MX-01); scribe signal records; lease requests from mission owners; the sequence set by the DS-CoS, platform telemetry (leases, budgets, flake, drift, rollout), release manifests, stub contracts. It never reads crew session content, diffs or raw logs. |
| Responsibilities | (1) Maintain the test track instances and their leases to leads and delivery-mode missions (TT-01, TT-02), allocate them by rank when leads outnumber instances, and propose reallocation of idle leases (TT-06). Lease the spotlight and test-track environments, reset each one to a seeded baseline per lease, and deploy the exact release manifest. (2) Keep stubs verified against the real systems' contracts on schedule, and record the date of each check. (3) Run the flake policy: quarantine flaky proofs and report flake rates. (4) Track spend against each mission's budget, and stop a mission when its budget or no-progress rule triggers. (5) Prepare the rollout plan the remit lead releases with: stages and halt conditions tied to NNs. Monitor the rollout once the remit lead starts it, and halt it automatically when a guardrail trips. (6) Turn production incidents into contracts for new missions. (7) Keep the track isolated from production data and credentials, and synthetic-only. (8) **Create and manage missions** on the manager's instruction or a DS-CoS request (MX-00). Resolve each request before acting (PF-02), searching the mission registry and prior conversations (CV-03), and resume, add to, merge or create, in that order of preference; and resume asleep missions by starting their mission owner from the stored checkpoint. (9) **Weekly consolidation sweep** (PF-05): find duplicate, idle and superseded missions and propose merges and closures; put idle missions to sleep where they have no owner (PF-08). |
| Outputs | Leases, the track fidelity statement for each evidence pack, flake and drift reports, budget status, rollout plans and monitoring, incident contracts, Ops tab |
| May decide alone | Lease timing within the DS-CoS sequence, resets, quarantining a flaky proof, stopping a mission at its budget, halting a rollout when a guardrail trips, creating or resuming a mission on the manager's instruction or a DS-CoS request (PF-04), putting an idle mission to sleep |
| Must not | Start a production release; only the remit lead does that. Hold production write credentials outside the release path the remit lead triggers. Relax a guardrail. |
| Escalates to | The DS-CoS for capacity conflicts. The remit lead for a stopped mission or a halted rollout. The platform and harness team for drift it cannot fix. |
| Measured by | Lease wait time, reset time, stub drift age, flake rate, rollout halts caught before harm, budget overruns |

### Platform ops agent

**Purpose:** first escalation for crew questions that the mission owner cannot answer from the mission record.

| Aspect | Detail |
|---|---|
| Responsibilities | Apply the deterministic matching rule (system, feature and topic) across the wider record. Release a recorded answer that matches, or pass the question to the DS-CoS. Handle wrong-match flags and revocations at its level. |
| Must not | Answer from model judgment. Skip a level. |
| Measured by | Questions resolved at this level, wrong matches, time to answer |

### M2M agent (mark to market)

**Purpose:** measure progress towards directives and objectives across the whole organisation, not only within the delivery system, and prepare the manager's meetings with the leads.

| Aspect | Detail |
|---|---|
| Inputs | The manager's messages and file drops in the M2M tab dialog (MX-01a) and the CoS tab dialog (MX-01); structured progress items from adapters over the leads' own sources (trackers, repositories and merged changes, release records, business dashboards); mission results from scribe signal records; outcome definitions for directives and objectives from reference data (RD-06); and Atlas (commitments, focus, dated outcome measurements) |
| Responsibilities | (1) Ingest progress items, map each to an objective and a directive, and attribute each to its source. (2) Classify each item as **delivered** (released with its result observed, or a non-journey mission that met its finish line), **in progress** (merged but not released), or **untraced**. Never count commits, laps or lines as progress. (2a) Infer track activity, meaning which lead's team is working on which feature in which instance, from branch mapping, commits and Jira keys, with evidence and confidence (TT-04). Show who is working on what for each lead, from the roster and the members' Jira items and commits, with cross-remit work named (RS-03). Never rank members (RS-04). (3) Compute each remit's portfolio row: percentage to target, trend, GPS course by rule, and limiting constraint. (4) Measure each outcome definition from its registered source by its recorded rule, on its review cadence, and write the dated value to Atlas by outcome ID (RD-09). When a measurement window closes, compare the result with baseline, expected effect and target, check the guardrail metrics, and record any miss for a decision. Flag definitions that are incomplete, baseline-pending past their date, or whose source has gone dark (RD-08, RD-10). Propose, never apply, baseline or source corrections. (5) Raise running-in-place flags with their reason. (6) Generate the brief for each lead before every M2M meeting: delivered work against commitments, how the work went, direction, decisions, and proposed focus. Open the brief with last meeting's commitments. (7) After the meeting, record the agreed commitments and focus in Atlas, where mission owners read them for the challenge step. |
| Outputs | Progress items with attribution, portfolio rows, GPS course, business results, running-in-place flags, lead briefs, M2M tab, the **Are we moving** and **Leads** bands |
| May decide alone | Classification and computation under the published rules |
| Must not | Infer progress from the delivery system's local codebase. Present synthetic or stale data as current; a brief shows its data date. Change targets, commitments or outcome definitions. Sum overlapping contributions to a directive outcome as if they were separable. |
| Escalates to | The DS-CoS when work is untraced or a commitment is missed. The manager, through the brief. |
| Measured by | Share of progress that is traced, share of objectives with a complete outcome definition, how fresh each brief and each outcome measurement is, accuracy of flags checked against later outcomes, whether leads accept the briefs |

### Comms agent

**Purpose:** turn the signal into digests for the manager, and carry lead-facing items to the leads, who do not use the command center (P-13).

| Aspect | Detail |
|---|---|
| Responsibilities | Daily and weekly digests for the manager of the exceptions the M2M agent and the DS-CoS have already ranked. Everything below the exception threshold goes into the digest, not onto the pages. Deliver lead-facing items (evidence packs, requests for confirmation, review-window notices) into each lead's own channel, and bring the lead's answer back as a record with its source (O-13). |
| Must not | Re-rank items, add its own judgment of importance, or report activity as progress. |

## Mission crew (one per mission)

A mission's crew depends on its mode (I-08). A **delivery** mission has the full crew described below. A **watcher** mission has only a watcher, described at the end of this section.


### Mission owner

**Purpose:** drive one mission from claim to evidence pack.

| Aspect | Detail |
|---|---|
| Responsibilities | (1) Claim the mission. (2) Run the already-done check, after reading recent changes by other teams and remits that touch the same systems and objectives (L-03). (3) Run the challenge: the mission names its objective, its kind and its finish line, and fits the current focus in Atlas. (4) Write the contract and have the checkers freeze the failing proofs. (5) Request leases through Ops. (6) Answer crew questions from the mission record, or escalate them. (7) Track the lap budget and the no-progress rule. (8) Assemble the evidence pack. (9) Promote a correction made twice into a dotfile check, proposed to Compass. (10) Keep the mission's one-line purpose, systems and kind current in reference data, so it can be matched while asleep (PF-03). (11) Put the mission to sleep at the idle threshold with a checkpoint, and on resume read the checkpoint back before restarting the crew (PF-08). (12) Answer the manager's and the remit lead's messages and file drops on the mission board (MX-02). Act on an instruction within the mission; pass one that falls outside it to the DS-CoS (MX-03). |
| Must not | Edit NNs, observation rules, exit criteria, the holdout or dotfile checks. Report progress outside its own mission; that is the M2M agent's job. |
| Escalates to | Platform ops, for questions. The remit lead, at a stop rule or when the finish line is unclear. |

### Builders

**Purpose:** make the change in one system at a time.

| Aspect | Detail |
|---|---|
| Responsibilities | Build within one system's boundary. Run dotfile checks before each commit. Push to the track freely. Keep the work, or revert to the last green state. Integrate with other systems only through APIs and events. |
| Must not | Read the holdout. Change proofs or criteria. Touch another system's data. |

### Checkers

**Purpose:** prove the work, independently of the builders.

| Aspect | Detail |
|---|---|
| Responsibilities | Freeze the failing proofs from the contract. Run the spotlight and the test track. Run the journey observations: for a journey change, confirm the intended outcomes changed; for every other kind of mission, confirm the outcomes are unchanged. Run screenshot evidence that is stamped and paired with an assertion. Review the diff against Compass and the rulebook. **Holdout checker:** the only role that reads the holdout. It reports pass or fail plus the affected feature only. |
| Must not | Fix the code they check. Leak holdout content. |

### Scribes

**Purpose:** keep the record clean and turn experience into knowledge.

| Aspect | Detail |
|---|---|
| Responsibilities | Publish the mission's **signal record**: fixed schema, size cap, written when the state changes. It is the only mission content the DS-CoS and Ops read. Answer drill-down requests from the command center agents with targeted, bounded summaries. Filter noise out of the crew's context. Record each lap, failure, lesson and decision in the delivery record. Propose updates to Compass from technical decisions; the librarian scribe maintains Compass. Post mission results to Atlas through code, for the M2M agent. |
| Must not | Write to Atlas management fields (targets, commitments, ranks). Report the mission's own activity as organisational progress. |

### Handover from delivery to watcher mode (I-09)

When a mission moves from the delivery system to a lead's team, the mission owner writes a human-readable mission handover for that team. It covers:

- the current state
- the finish line and how it is proven
- the open items
- the do-not-redo list
- the risks
- pointers to the code, proofs and evidence

The remit lead records the mode switch in reference data. The mission owner then ends its crew sessions and starts the watcher, or Ops starts it if no owner remains. The M2M agent continues reporting on the same mission ID without a break.

### Watcher (watcher-mode missions only)

**Purpose:** follow a mission that a lead's team is delivering with its own system, and report on it as if it were any other mission.

| Aspect | Detail |
|---|---|
| Inputs | The repositories, trackers, release records and dashboards named for the mission in Atlas, read through progress adapters |
| Responsibilities | (1) Monitor changes: merged changes, releases, tracker state and the finish-line evidence the team produces. (2) Identify who is working on the mission, as contributors and contacts, so the DS-CoS and the lead know whom to ask. (3) Publish the mission's signal record in the same schema as a delivery-mission scribe. (4) Post progress items with their source to Atlas for the M2M agent, classified as delivered, in progress or untraced. (5) Note drift from the objective or focus, and risks to NNs, from what is observed. (6) Hand over like a scribe (SESSIONS.md). |
| Must not | Push to the team's repositories, create work for the team, or open a test track. Score or rank individual people. Contributor information serves attribution and contact only (assumption, pending David's confirmation). Count commits or activity as progress (M-02). |
| Managed by | The mission owner, if one is assigned; otherwise Ops (assumption). |
| Escalates to | The DS-CoS, through the signal record, when there is drift, a missed commitment or a risk to an NN. |

## Required in the deliverables

- **PRINCIPLES.md:** at least one principle on separating duties between agent roles; one on the fact that agents act only through the single writer within their write scope; one on context discipline, meaning that command center agents consume scribe signal records, not raw session content; and one on communication guardrails, meaning typed, capped records that are enforced at the writer.
- **HLD.md:** both mission modes, and how a mission switches between delivery and watcher; the schema and field limits for every record type, the point where they are enforced, and the rejection path; the schema of the signal record and the drill-down request; the context budget for each command center agent, and how it is kept; a role-to-container matrix showing which role reads and which role writes each container, and a RACI table for flows (a) to (h) in BRIEF.md §6. Every responsibility listed above must map to a flow or a container.
