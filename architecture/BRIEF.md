# Brief: architecture principles and high-level design

Date: 2026-12-08. Requested by David (owner). Audience: the Claude agent that takes this repository and produces the architecture.

## 1. The task

Produce two documents that together define how to build the command center and the delivery system described in this repository.

1. `architecture/PRINCIPLES.md`: the architecture principles.
2. `architecture/HLD.md`: the high-level design.

You may also add architecture decision records under `architecture/adr/`, one per significant choice.

Do not edit `command-center/DESIGN.md`, `INDEX.md`, or the files in `questions/` and `reviews/`. They are the inputs. If you find a contradiction in them, record it in the open questions of `HLD.md`.

## 2. What you are designing

There are two cooperating parts.

- **The delivery system.** Agents take missions, iterate on a test track until each mission's finish line is met, and produce an evidence pack. The remit lead releases on that evidence. Questions follow a deterministic routing path.
- **The command center.** It is the human view of everything. It shows the manager what needs a decision today, whether the remits are making progress towards directives and objectives, and what to cover with each lead. It shows each lead their own view. It reads progress from the leads' own structures as well as from the delivery system.

Supporting stores:

- **Compass:** shared knowledge on how to build.
- **Atlas:** the management record.
- **The delivery record:** git, used as queue, lock and record.
- **The holdout store:** kept separate from everything else.

## 3. Reading order

Read these in order before writing anything.

0. `architecture/CONCEPTS.md`. These are the anchor concepts and their exact meanings. Use these terms as defined, and make each concept evident in PRINCIPLES.md and HLD.md. The `cc` verbs for each concept are in `architecture/CLI.md`, and the HLD's CLI section should start from them.
1. `architecture/REQUIREMENTS.md`. This is the authoritative list, with IDs, sources and status. Its status rules tell you what is binding.
2. `architecture/SESSIONS.md`. This covers the session lifecycle and the handover protocol, and it is binding.
3. `architecture/ROLES.md`. This defines every human and agent role: its inputs, outputs, decision rights, limits, and the context-discipline rule. It is binding.
4. `command-center/DESIGN.md`. This is design v0.4, the baseline concept: layers, roles, the loop, routing, tabs and the CLI.
5. `questions/2026-12-08-manager-usability-feedback.md`. These are the owner's concerns (items 0 to 8) and the proposed mechanisms.
6. `reviews/2026-12-07-delivery-system-assessment.md`. These are the review findings, which the delivery agent has agreed.
7. `questions/2026-12-07-open-questions.md` and `questions/2026-12-07-answers.md`. These cover question matching and remit-lead decision rights.
8. `command-center-explainer.html`. This is the narrative of the whole system. Open it in a browser.
9. `INDEX.md`. This covers the simulation results and the known failures G-11, G-12, G-13 and K20.
10. For operational detail, read the unmerged v0.3.1 branch: `git fetch origin add-proof-driven-delivery-system`, then `git show origin/add-proof-driven-delivery-system:<path>`. The most useful files are:
   - `delivery-system/proof-driven-delivery-system.txt`: tiers, manifest, cadence, roles, metrics and rollout phases.
   - `delivery-system/manual/COORDINATE.txt`: git coordination at scale.
   - `delivery-system/script-instructions/dq-tool.md`: the specification of the coordination tool.
   - `delivery-system/manual/CONCEPTS.txt`.

   v0.3.1 predates David's premises. Where it conflicts with a Settled requirement, the requirement wins.

## 4. Binding premises (do not design around them)

These are summarised from REQUIREMENTS.md §1.

- **P-01.** The remit lead is accountable for a remit, and nothing reaches production without the remit lead's release.
- **P-02, P-03.** Agents work only on the test track, iterate until the finish line is met, and push to the track with no human gate. Isolation is a property of the track.
- **P-04, P-05.** The manager steers through the leads in M2M, covering delivered work, business outcomes and focus. Progress is read mainly from the leads' own structures, never inferred from the delivery system's local codebase.
- **P-06.** Missions have kinds: journey change, quality, refactor, documentation and planning. Each kind has its own finish line. Journeys are standing context and a regression guard, not mission output.
- **P-07.** There are two repositories. Compass is static: it holds how to build, including technical decisions, and is shared. Atlas is temporal: it holds the dated, period-based management record.
- **P-08, P-09.** Release decisions are deterministic code. Silence never changes rights, non-negotiables or directives.
- **P-11, G-05, G-06.** The command center agents (DS-CoS, Ops, platform ops, M2M and comms) do real work, as described in ROLES.md. The DS-CoS and Ops consume scribe signal records, never raw session content.
- **G-08.** Sessions rotate on a cadence and hand over through a distilled record with a read-back check. Lane managers control the lifecycle as set out in SESSIONS.md.
- **G-07.** Communication guardrails: every message between agents, and from agents to people, is a typed, size-capped record. Code enforces the cap at the single writer, and an oversized or raw message is rejected so that its sender distils it.
- **I-08.** Missions run in delivery mode, where the system does the work, or in watcher mode, where a lead's team delivers with its own system and the system only monitors repositories, changes and contributors to report progress.
- **I-09, RD-01.** A mission can start in delivery mode and be handed over to a lead's team in watcher mode. A reference data service in the command center holds every mapping: directives to objectives to leads and remits, missions to objectives and remits, systems to remits, and lead sources. It is versioned and shared across sessions.
- **RD-06.** Reference data also holds an outcome definition for every directive (the business outcome) and every objective (the contributing outcome): metric, baseline, target, horizon, measurement window, expected effect, source and attribution method. Definitions live in reference data; dated measured values live in Atlas.
- **PF-01, PF-02, PF-05.** There will be hundreds of missions, most of them asleep. The manager tells Ops to create missions, and asks the DS-CoS for help with directives and with leads (MX-00). Mission requests are resolved against existing missions first: resume, add, merge, and create only when nothing matches. They also sweep asleep and idle missions, using scribe output, M2M and GPS, and propose merges and closures. The design must keep the cost of an asleep mission to storage and the cost of resolution to the registry index and checkpoints.
- **P-12.** The command center is the only store shared across sessions for scratch and working data. It runs on DuckDB, which backs the reference data and conversation ingestion. Durable records stay in their own stores.
- **MX-08.** GPS is read-only, per mission and per directive, against directives and non-negotiables. M2M is the per-lead view, with a dialog with the M2M agent. The mission board is the mission owner view, with a dialog with each owner.
- **P-13.** The command center is the manager's tool alone. Leads do not use it; they run their own delivery systems, and anything needed from a lead reaches them through their own channels or in M2M.
- **MX-01, MX-02.** The manager talks to the DS-CoS, Ops and the M2M agent through a message dialog on the CoS tab. He talks to each mission owner through a mission board. Both dialogs take instructions and file drops.
- **CV-01.** The command center includes a conversation ingestion service. The conversations are the Claude sessions themselves; each session transcript, with its handover records, is indexed by reference-data ID and summarised, so that prior conversations can be found easily. It uses DuckDB. Agents get summaries and pointers, never transcripts.
- **P-10.** The systems are separate and integrate through APIs and events. Every check looks through each system's own interface.

## 5. Deliverable 1: `architecture/PRINCIPLES.md`

Write 15 to 25 principles. Use this structure for each one:

```
### AP-nn  <short imperative title>
Statement:     one sentence.
Rationale:     why it matters for this system (two to four sentences).
Implications:  what designers and builders must and must not do (bullets).
Traces to:     requirement IDs from REQUIREMENTS.md.
```

Group the principles under these headings. You may rename a heading if it reads better.

- **Intent and accountability.** For example: the remit lead releases; decisions are taken in the owner's own words; work is traced to directives.
- **Proof and evidence.** For example: proof is the bottleneck; ground truth is observed through interfaces; the evidence is fixed once accepted.
- **Autonomy on the track.** For example: no human gates on the track; isolation by construction; agents cannot move the criteria; iteration is bounded.
- **Determinism and explainability.** For example: rules release, models draft; every rank and flag shows its rule.
- **Progress from the organisation, not the codebase.** For example: read the leads' sources; count outcomes, not activity; show where progress came from.
- **Knowledge.** For example: Compass and Atlas are separate; the record is append-only; lessons become checks.
- **Integration and operability.** For example: integration only through APIs and events; a single writer; the system must work at the scale of many concurrent missions.

Every Settled requirement and every Agreed requirement must trace to at least one principle. End the document with a traceability table that maps requirement IDs to principle IDs.

## 6. Deliverable 2: `architecture/HLD.md`

Use these sections in this order:

1. **Purpose and scope.** Say what is in scope and what is out of scope. The real L0 systems are out of scope. Adapters to them are in scope.
2. **Stakeholders and their questions.** Cover the manager, remit leads, delegates, the platform and harness team, and the agent roles. For each, state the questions the system must answer for them, taken from FB and M-07.
3. **System context.** A C4 level 1 diagram showing people, the command center and delivery system, the leads' own tools (trackers, repositories, release records, dashboards), the L0 systems, Compass and Atlas.
4. **Containers.** A C4 level 2 diagram. At least these:
   - command center web UI and CLI, including the CoS tab dialog, the M2M tab dialog and the mission board (MX-01, MX-01a, MX-02), with GPS read-only per mission and per directive, M2M per lead, and the mission board per mission owner (MX-08)
   - messaging and file drop service, storing in the command center (MX-05, P-12)
   - command center API, the single signed writer
   - Atlas
   - Compass
   - delivery record (git)
   - mission orchestrator (the loop engine)
   - test-track platform (leases, reset, manifest deploy, stubs)
   - holdout service
   - question router
   - timer service
   - progress adapters, including Jira and git extract ingestion through the CLI (EX-02) and the repository and branch sync (RB-02)
   - reference data service, on DuckDB
   - conversation ingestion and search, on DuckDB (CV-01)
   - ranking and flag engine
   - evidence store
   - notification and digest service

   For each container, give its responsibility, its data and its interfaces, and say who may write to it.
5. **Data model.** Start from the sample contracts in [`SCHEMA.md`](SCHEMA.md) and the view in [`data-model.html`](../data-model.html); resolve or carry forward its open questions. Define the core entities and their relationships: team member and membership (RS-01), directive, objective, **outcome definition** (one per directive and one per objective, RD-06), **outcome measurement** (dated, in Atlas, RD-09), commitment, mission (with kind, mode, state and finish line, PF-01), mission checkpoint, resolution record, merge record, conversation (with summary and reference-data IDs, CV-01), journey, outcome, non-negotiable, release manifest, lap, proof, evidence pack, question, answer, decision, rights table, progress item (with source attribution), business result, flag. State which store owns each entity: reference data, Atlas, Compass, the delivery record or the evidence store. Reference data owns the identities and mappings (RD-01). Atlas owns the dated records that refer to them.
6. **Key flows.** Draw a sequence diagram for each, with a short narrative:
   - (a) a directive becomes objectives, which become missions;
   - (b) one mission lap on the track, including revert, lesson and stop rules;
   - (c) question routing, including a wrong-match flag and a revoke;
   - (d) the evidence pack, then the remit lead's release, then the rollout guardrails;
   - (e) progress ingest from a lead's tracker and repository, with attribution;
   - (f) the M2M cycle: brief generation, the meeting, commitments recorded, and focus read by agents;
   - (g) building the "Decide today" page and its ranking;
   - (h) a running-in-place flag;
   - (i) a scribe publishes a signal record, and the DS-CoS or Ops drills down by request;
   - (j) a weekly Ops rotation, handed over to the next Ops session with a read-back check;
   - (k) a builder's daily rotation within a mission;
   - (m) a mission that starts in delivery mode with many builders, is handed over to a lead's team, and continues in watcher mode with unbroken M2M progress (I-09);
   - (n) a change to reference data, for example a new objective accepted in M2M with its outcome definition, propagating to every session and to roll-ups (RD-03, RD-04, RD-08);
   - (o) an outcome measurement cycle: the M2M agent reads a registered source for an objective outcome, writes the dated value to Atlas, rolls it up to the directive outcome, and, when a measurement window closes on a miss, places a decision (iterate, revise the hypothesis, retire) on the **Decide today** queue (RD-06 to RD-10, M-05);
   - (p) request resolution at scale: the manager tells Ops to create a mission; Ops searches a registry of several hundred mostly asleep missions, also finds the prior conversation in which the work was discussed (CV-03), identifies the matching asleep mission, and resumes it from its checkpoint instead of creating a new one; and the alternative path where nothing matches and a mission is created (PF-02 to PF-04);
   - (q) the consolidation sweep: Ops or the DS-CoS reads scribe signal records, M2M progress and GPS course, proposes merging two asleep duplicates, the review window passes, and the survivor's checkpoint absorbs the other's open items with M2M progress unbroken (PF-05 to PF-07);
   - (r) the manager sends an instruction with a file drop to the DS-CoS in the CoS tab dialog: the file is stored, scanned, summarised and indexed; the DS-CoS resolves the instruction (PF-02) and replies in one line with the action taken (MX-01, MX-03, MX-05);
   - (s) the manager messages an asleep mission from the mission board: Ops resumes its owner from the checkpoint, the dialog shows that the mission is resuming, and the owner replies after its read-back (MX-02, MX-04);
   - (l) a watcher-mode mission: its sources are registered in Atlas, the watcher monitors changes, publishes a signal record and posts progress items, and the M2M agent includes them.
7. **Manager experience.** The command center has one user, the manager (P-13). Describe the landing page with its three bands and the drill-downs, and how lead-facing items reach leads outside the command center. Define the typed view for each tab, session and dialog (MX-09, SCHEMA.md §8). Also describe the CoS tab dialog with the DS-CoS, Ops and the M2M agent, and the mission board with a dialog per mission owner, both with file drops (MX-01 to MX-07). List what each page shows and the rule behind each item. Do not use visual polish to stand in for content.
8. **Security and isolation.** Cover the boundaries between the track, production and the holdout; credentials; untrusted input; least privilege for each role; and the audit trail.
9. **Quality attributes.** Explain how the design meets Q-01 to Q-07, including the scaling approach for concurrent missions.
10. **Deployment view.** Show the logical environments: track, spotlight, holdout, command center and stores. Do not choose a cloud vendor unless the inputs require one.
11. **Adoption path.** Give pilot scope, gates, kill criteria and the baseline comparison (Q-07). Explain how autonomy widens as evidence accumulates.
12. **Risks and mitigations.** Include the ones the inputs already name: criteria gaming, holdout leakage, track drift, stale briefs (G-13), wrong matches (G-12), and record edits (K20).
13. **Traceability matrix.** Map each requirement ID to the containers and flows that satisfy it. Every requirement must appear.
14. **Open questions.** Include every open question (O-01 to O-10) from REQUIREMENTS.md and any contradictions you found. Do not resolve owner decisions yourself.

Draw diagrams in Mermaid inside the markdown. Keep each diagram readable on one screen.

## 7. Rules for the work

- **Formats.** Use markdown, text and HTML only. Add no shell, Python or other executable scripts, as the design itself requires (D header, V031 v0.3.1).
- **Writing style.** Write for senior readers: plain, precise prose; no sales language; no filler. Prefer tables and diagrams to long prose. Define each term once and use it the same way afterwards. The glossary terms are in D§3, D§4, D§8 and REQUIREMENTS.md.
- **Status honesty.** Label anything that rests on an Owner concern or Agreed item, rather than on a Settled or Baseline one, so the reader can see what is still under review. Do not present simulated results as proven.
- **Do not reintroduce removed assumptions.** Specifically:
  - Missions are not required to change a journey.
  - There is no human gate before a push to the test track.
  - Progress is not computed from delivery-system activity alone.
  - Atlas is not part of Compass.
- **Branching.** Work on a new branch from the current feature branch (`add-2026-12-07-answers-and-assessment`, PR 6) or from main once PR 6 is merged. Open a PR, and put a summary in its description of how each Settled requirement is honoured.

## 8. Acceptance criteria

The deliverables are accepted when all of the following hold:

1. Every requirement in REQUIREMENTS.md traces to at least one principle and to at least one container or flow.
2. No Settled premise is contradicted anywhere.
3. Every container has one stated owner for each kind of write.
4. The fourteen key flows (§6, item 6) are each diagrammed and narrated, and every responsibility in ROLES.md maps to a flow or a container.
5. The manager's landing page can answer the three questions in Q-04 using only data the design says it holds.
6. Open questions are listed, not decided.
7. Both documents can be read without the conversation history that produced them.
