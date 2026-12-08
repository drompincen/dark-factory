# Consolidated requirements: command center and delivery system

Date: 2026-12-08. This file gathers in one place every requirement that the architecture principles and the high-level design must satisfy. Each requirement has an ID, a statement, a source and a status. Use the IDs for traceability.

## Status values

| Status | Meaning | How to treat it |
|---|---|---|
| **Settled** | Stated by David, the owner, as a premise of the system | Binding. Do not challenge, weaken or design around it. |
| **Baseline** | In design v0.4 (`command-center/DESIGN.md`) and not contradicted by a settled premise | Binding unless a settled requirement overrides it. |
| **Agreed** | Proposed in the 2026-12-07 review and accepted by the delivery agent | Design for it. |
| **Owner concern** | A concern David raised on 2026-12-08. The proposed fix is under review. | The concern is binding. The specific mechanism is a recommendation you may improve. |
| **Open** | A decision only David can make | Do not decide it. Design so that the value is configurable, and list it under open questions. |

## Sources

| Key | Source |
|---|---|
| D | `command-center/DESIGN.md`, design v0.4 (section numbers given as D§n) |
| IDX | `INDEX.md` (simulation results, draft proposals) |
| Q5 | `questions/2026-12-07-open-questions.md` |
| ANS | `questions/2026-12-07-answers.md` |
| REV | `reviews/2026-12-07-delivery-system-assessment.md` (finding numbers given as REV#n) |
| FB | `questions/2026-12-08-manager-usability-feedback.md` (item numbers given as FB#n) |
| V031 | Branch `add-proof-driven-delivery-system`, v0.3.1 detail. Read with `git show origin/add-proof-driven-delivery-system:<path>` |

---

## 1. Settled premises

| ID | Requirement | Source |
|---|---|---|
| P-01 | The remit lead (remit owner) is the accountable human for a remit. Nothing reaches production unless the remit lead releases it. | David, 2026-12-08 thread; REV overall |
| P-02 | Agents work only on the test track and iterate there until the mission's finish line is met. | David |
| P-03 | Agents push to the test track without waiting for a human. The track exists for experimentation, and a human gate before a push adds delay without reducing risk. Isolation is a property of the track, not a human approval. | David |
| P-04 | The manager steers through the remit leads. The M2M (mark to market) meeting with each lead covers three things: what was delivered, whether it produced good business outcomes, and what to focus on this month and this quarter. | David |
| P-05 | Progress comes mostly from the leads and their teams, who work in their own structures: trackers, repositories, release processes and dashboards. The system must not infer progress from the delivery system's local codebase or activity. | David; FB#0 |
| P-06 | Missions need not change a journey. A mission can change a journey, improve quality or tests, refactor, write documentation, or plan. Journeys are standing context, not mission output. | David; FB#7 |
| P-07 | Knowledge is held in two repositories. **Compass** is shared with the team, holds how to build, and is static: principles, designs, technical decisions and the rulebook, which change slowly and are versioned. **Atlas** is the management record and is temporal: M2M, lead progress, commitments and the mapping of objectives to directives, all dated and organised by period. Technical decisions are kept in Compass. | David; FB#8 |
| P-08 | Release of answers and approvals is decided by deterministic code applying recorded rules, not by model judgment. A model may draft wording only. | David, 2026-12-03; D§11 |
| P-09 | Silence never changes a lead's rights, a non-negotiable or a directive. Those change only in David's own words. | ANS Q5 |
| P-11 | Command center agents, the DS-CoS and Ops above all, consume scribe output rather than raw session content, so that they stay out of the weeds and do not use up context windows across sessions. | David, 2026-12-08 |
| P-10 | The real systems are separate. They integrate only through APIs and events, and every check looks through each system's own interface. There is no monolith and no single UI. | D§2, NN-2 |
| P-12 | **The command center is the only shared scratch space.** Working and scratch data that one session leaves for another goes through the command center and nowhere else: not local files, side branches, ad hoc documents or messages. The command center's store is DuckDB, the same technology that backs the reference data (RD-01) and conversation ingestion (CV-01). Durable records stay in their own stores (the delivery record, Atlas, Compass and the evidence store), and the holdout stays in the holdout service. | David, 2026-12-08 |
| P-13 | **The command center is the manager's tool.** It has one user, the manager. Remit leads do not use it: they run their own delivery systems, and the command center reads their sources (M-01, I-08). Where a requirement needs something from a lead, such as an objective, a release, a confirmation or an objection, it reaches the lead outside the command center, through the lead's own channels or through the manager in M2M. The lead's answer is recorded through the single writer as the lead's own words, with its source. | David, 2026-12-08 |

## 2. Intent and Atlas

| ID | Requirement | Source | Status |
|---|---|---|---|
| I-01 | A directive has a metric, a target, a horizon, a rank and an owning lead. The manager resets them quarterly. Each directive carries a **business outcome definition** in reference data (RD-06), written by the manager. | REV#15, David 2026-12-08 | Agreed |
| I-02 | Leads propose objectives for each period, in whatever form suits their own structure. Each objective names the directive it serves, its target and its expected business effect. The manager accepts or edits them in M2M, and the accepted objectives become tracked commitments. An objective is accepted only with a **contributing outcome definition** in reference data (RD-06, RD-08). | FB#5, David 2026-12-08 | Owner concern |
| I-03 | A mission serves one objective, has one accountable remit lead, has a kind (journey change, quality, refactor, documentation or planning) and has a finish line appropriate to its kind. | FB#7, D§3 | Owner concern |
| I-04 | Non-negotiables apply to every mission and are checked at every rung. | D§3 | Baseline |
| I-05 | Atlas holds the temporal management record: dated progress, M2M briefs and outcomes, commitments by period, business results, flags and the decision log. Atlas refers to directives, objectives, leads, remits and missions by their reference-data IDs. (Earlier wording: Atlas holds directives, objectives and their mapping, commitments, progress and business results, running-in-place flags, and the decision log for directives, rights and non-negotiables.) Compass holds principles, designs, technical decisions, the rulebook and dotfile checks, and flow maps. | FB#8, David 2026-12-08 | Owner concern |
| I-06 | The manager writes Atlas. Leads' objectives, results and commitments reach Atlas from their own structures through adapters, or are recorded from the M2M meeting (P-13). Agents write to Atlas only through code, by posting progress and results against objectives, and they read the agreed focus from it. | FB#8, David 2026-12-08 | Owner concern |
| I-08 | **Mission mode.** A mission runs in one of two modes. In **delivery** mode, the delivery system does the work, using a mission owner, builders, checkers and scribes on the test track. In **watcher** mode, a lead's team delivers with its own system, and the delivery system only observes. It monitors the repositories, trackers and release records named for the mission, together with the changes and the people working in them. From these it produces signal records and progress items against the mission's objective and finish line. A watcher mission uses no builders, no checkers and no test track. Release follows the lead's own process. The mode is recorded in reference data and can be switched by the remit lead. | David, 2026-12-08 | Settled |
| I-09 | **Mode transition.** A mission can start in delivery mode with many builders and then be handed to a lead's team, after which it continues in watcher mode. The transition is a recorded event. Its steps: the crew hands over to the lead's team with a human-readable handover covering the state, the finish line, the open items, do-not-redo, the risks and pointers to the code and proofs. The crew sessions end. A watcher session starts against the team's sources. M2M progress continues on the same mission and objective without a break. A watcher mission can also be moved back to delivery mode. | David, 2026-12-08 | Settled |
| I-07 | Journeys follow David's definition: persona, scenario, objective, and stages. Each stage names the system and interface, the feature and the observable outcome. | D§4 | Baseline |

## 2a. Reference data

| ID | Requirement | Source | Status |
|---|---|---|---|
| RD-01 | The command center contains a **reference data service**. It is shared across all sessions and is the single source of identifiers and mappings for the following: directives; objectives and the directive each serves; leads and their remits; missions, with the objective and remit each rolls up to, plus its kind, mode and finish line; systems and their owning remit; each lead's registered progress sources (repositories, trackers, release records, dashboards); and rights tables. It is backed by DuckDB, as is conversation ingestion (P-12). | David, 2026-12-08 (stated earlier as the objectives mapping) | Settled |
| RD-02 | Every entry is versioned with effective dates. Atlas history and old briefs therefore still resolve to the mapping that was valid at the time. Entries are never deleted, only retired. | RD-01, Q-01 | Agreed |
| RD-03 | Write authority by entity. The manager writes directives, their targets and ranks, rights tables and non-negotiables. Leads' proposed objectives and their sources arrive from outside the command center (P-13); the manager accepts objectives in M2M, and their sources are registered then. Mission mode switches, finish-line confirmations and confirmation of new missions are the remit lead's decisions, recorded with their source (P-13). Ops creates missions and writes their roll-up on the manager's instruction or on a DS-CoS request (MX-00). Ops writes system ownership changes after the leads have recorded a contract. All writes go through the single writer. | RD-01, P-09 | Agreed |
| RD-04 | Every agent session reads reference data at start and on change notification. No agent keeps a private copy of a mapping. Roll-ups (mission to objective to directive, and mission to remit to lead) are computed from reference data, never from free text. | RD-01, G-06 | Agreed |
| RD-05 | Progress items, signal records and evidence packs carry reference-data IDs. A record that cites an unknown or retired ID is rejected by the writer. | RD-01, G-07 | Agreed |
| RD-06 | **Outcome definitions.** Reference data holds an outcome definition for every directive and every objective. A directive's outcome is the **business outcome** the organisation is buying. An objective's outcome is a **contributing outcome**: the measurable change through which the objective moves its directive's outcome. Fields: ID; parent (directive or objective ID); statement in plain words; metric and its exact definition; unit and direction of good; baseline (value, as-of date and source); target and horizon; interim milestones where the horizon exceeds a quarter; measurement window (how long after a release the effect is read, and at what frequency); expected effect (for an objective, its share of or contribution to the directive outcome, with the assumption stated); source of truth (a registered dashboard or system, by source ID) and the measurement rule or query; attribution method (holdback, staged exposure, before-and-after with stated confounders, or lead judgement recorded as such); guardrail metrics that must not worsen, each with a tolerance; owner; review cadence. That every directive and objective has an outcome definition in reference data is settled; the field list is a recommendation the architecture may refine. | David, 2026-12-08 | Settled |
| RD-07 | **Write authority for outcomes.** The manager writes directive outcome definitions in his own words; a model may draft wording only (P-08). Leads propose objective outcome definitions with their objectives; the manager accepts or edits them in M2M. The M2M agent may propose a baseline correction or a source change, which takes effect only when the owner of the definition confirms it. Changes are new versions with effective dates (RD-02); a target is never edited silently in place. | RD-03, P-09 | Owner concern |
| RD-08 | **Completeness rules, enforced by the writer.** An objective cannot be accepted without an outcome definition that has a baseline, a target, a measurement window and a registered source. An objective outcome must name the directive outcome it contributes to. A journey-change mission names the objective outcome it is expected to move and its expected effect (M-05). A mission of another kind names the objective outcome it enables, and its own finish line remains its definition of done (I-03). A definition whose baseline is not yet measurable is accepted as **baseline pending** with a date by which the baseline is taken; until then it cannot report progress against target. | RD-06, I-02, I-03 | Owner concern |
| RD-09 | **Measured values live in Atlas, not in reference data.** Reference data holds the definition; Atlas holds dated measurements by outcome ID (value, as-of date, source, measurement-rule version). Roll-up from objective outcomes to the directive outcome follows the expected-effect assumptions recorded in RD-06 and is computed by code; where contributions overlap or cannot be separated, the page says so rather than summing them. | RD-01, I-05, RD-04 | Owner concern |
| RD-10 | **Review of definitions.** At each quarterly reset (I-01) the manager reviews directive outcomes, and in M2M each lead's objective outcomes, for continued validity: is the metric still the right proxy, has the source changed, and is the baseline still sound. A definition whose source has been unavailable for more than one measurement window is flagged on the landing page. | I-01, M-07 | Owner concern |

## 2b. Mission portfolio at scale

The system will hold hundreds of missions, and most of them will be asleep at any time. These requirements keep requests from creating duplicates and keep the portfolio from filling with stale work.

| ID | Requirement | Source | Status |
|---|---|---|---|
| PF-01 | **Mission states.** Every mission has a state in reference data: **active** (crew or watcher sessions running), **asleep** (no live sessions; its latest checkpoint is stored), **merged** (absorbed into a named surviving mission) or **closed** (finish line met, or retired with a reason). Mode (I-08) is separate from state: an asleep mission keeps its mode. An asleep mission costs storage only. The normal case is that most missions are asleep. | David, 2026-12-08 | Settled |
| PF-02 | **Resolve before acting.** When the manager asks Ops to do something, or the DS-CoS needs mission work done, the request is first resolved the request against the mission registry and then does one of four things: **resume** an asleep mission that already covers it; **add** it to an active mission; **merge** where it spans missions that should be one; or **create** a new mission only when none matches. It never starts work outside a mission and never creates a duplicate. The resolution is a typed record listing the candidates considered, the match evidence and the action taken, and the requester sees it in one line. | David, 2026-12-08 | Settled |
| PF-03 | **Matching inputs.** Resolution reads the registry index and the candidates' checkpoints and scribe signal records, never raw session content (P-11). It matches on objective, remit, systems touched, kind and stated purpose, which reference data holds for every mission. It does not wake a mission to find out what it is about. | PF-02, P-11, RD-04 | Owner concern |
| PF-04 | **Authority for resume, create and merge.** A request from the manager is itself the confirmation to resume or create a mission; the remit lead is informed, not asked (ANS Q9, P-13). Ops resumes a mission by starting its mission owner from the stored checkpoint, and the owner restarts its crew (SESSIONS.md §5a). Ops creates every mission, whether it serves an objective, comes from an incident or is platform work (MX-00, RD-03). The DS-CoS asks Ops for a mission when its work on directives or leads needs one. A merge that changes which objective or remit a mission rolls up to needs the remit lead's confirmation, and both leads' where it crosses remits. | David, 2026-12-08; RD-03 | Owner concern |
| PF-05 | **Consolidation sweep.** Ops weekly and the DS-CoS monthly sweep asleep and idle missions using scribe signal records, M2M progress and GPS course. They look for: duplicates (same objective, overlapping systems); missions subsumed by another; work already delivered elsewhere, such as by a lead's team, according to M2M; missions whose objective is retired or off focus according to GPS; and missions with no activity beyond the idle threshold. For each, they propose merge, close, resume or hand to watcher mode, with evidence pointers. | David, 2026-12-08 | Settled |
| PF-06 | **Sweep decisions.** Merging or closing asleep missions inside one remit, with no change to roll-up, takes effect after the review window unless the remit lead objects. Any change to roll-up follows PF-04. The sweep never closes the last open mission under an active objective without the remit lead's confirmation. Silence never changes rights, NNs or directives (P-09); a merge or close changes none of them. | PF-05, P-09, R-01 | Owner concern |
| PF-07 | **Merge semantics.** The surviving mission keeps its ID. Each absorbed mission is marked "merged into" the survivor in reference data and is never deleted (RD-02). The survivor's checkpoint takes in the absorbed missions' open items, finish-line criteria, do-not-redo entries and risks, distilled under G-07. Their evidence packs, laps and Atlas history stay attached to their own IDs and resolve through the merge mapping, so M2M progress continues without a break. A merge can be reversed by a recorded split. | PF-05, RD-02, I-09 | Owner concern |
| PF-08 | **Sleep rule.** A mission with no lap, signal record or progress item for the idle threshold is put to sleep by its mission owner, or by Ops if it has no owner: the crew writes a checkpoint and its sessions end. Wake triggers are a resolved request (PF-02), a dependency from an active mission, a change in a registered source (for watcher missions), a scheduled re-check, or a sweep decision. Asleep missions appear on no page; they appear in the digest and in the sweep. | PF-01, G-08 | Owner concern |
| PF-09 | **Portfolio measures.** Ops and the DS-CoS report missions by state, the resume-to-create ratio, duplicates found after creation, median time asleep, merges reversed, and resolution time from request to the first action. | PF-02, PF-05 | Owner concern |

## 2c. Conversation ingestion

| ID | Requirement | Source | Status |
|---|---|---|---|
| CV-01 | The command center includes a **conversation ingestion service**. The conversations it ingests are the Claude sessions themselves: every agent session's transcript, including the sessions in which the manager or a lead asks a command center agent for something. Each session is ingested when it ends, hands over or is checkpointed, together with its handover, checkpoint and resolution records, so that prior sessions can be found easily. Each session is indexed by date, participants, role, and the reference-data IDs it concerns (directive, objective, remit, mission, system). It also gets a short distilled summary. The ingested conversations and their index are stored in **DuckDB**, the same store that backs reference data (P-12; a technical decision, recorded in Compass). | David, 2026-12-08 | Settled |
| CV-02 | **Search.** People and agents can search by text, by meaning and by reference-data ID. They can also follow links from a mission, an objective or a decision to the conversations behind it. A result returns the distilled summary and a pointer. The full transcript is opened only on request. | CV-01 | Owner concern |
| CV-03 | **Used in resolution.** When resolving a request (PF-02), the DS-CoS and Ops search prior conversations together with the mission registry. This is how they find the earlier discussion, the decision and the asleep mission that a new request refers to. The match evidence cites the conversations found. | CV-01, PF-03 | Owner concern |
| CV-04 | **Context discipline holds.** Command center agents receive summaries and pointers, not transcripts (P-11). A drill-down into a transcript is a bounded request, answered like a scribe drill-down. Summaries are typed and size-capped records under G-07. | P-11, G-07 | Owner concern |
| CV-05 | **Boundaries.** Holdout checker sessions are never ingested into the shared index; they go only to the holdout service (SESSIONS.md §3). Ingestion redacts credentials and secrets. Only the manager has access; leads have none (P-13). Conversations are never deleted, only retired, so old records still resolve. | T-05, P-10 | Owner concern |

## 2d. Talking to the agents: CoS tab and mission board

| ID | Requirement | Source | Status |
|---|---|---|---|
| MX-00 | **Who the manager asks for what.** The manager tells **Ops** to create missions; Ops also resumes, merges and closes them. The manager asks the **DS-CoS** for help with directives (drafting, ranking, tracing objectives and missions to them, finding conflicts and gaps) and with leads (preparing for M2M, following up commitments, drafting escalations and items to send to leads). The manager asks the **M2M agent** about progress and outcomes. When the DS-CoS's work needs a mission, it asks Ops for one through a record. | David, 2026-12-08 | Settled |
| MX-01 | **CoS tab dialog.** The CoS tab has a message dialog in which the manager talks to the DS-CoS, Ops and the M2M agent. The manager chooses the recipient for each message, and the agent replies in the same dialog. The dialog is used for instructions and for file drops. | David, 2026-12-08 | Settled |
| MX-01a | **M2M tab dialog.** The M2M tab has its own message dialog with the M2M agent, scoped to the leads: how each lead is doing, briefs, commitments, results, and requests to prepare or follow up a meeting. It takes instructions and file drops like the CoS tab dialog. | David, 2026-12-08 | Settled |
| MX-02 | **Mission board.** The command center has a mission board that lists every mission, whether active or asleep. Each row shows its state, mode, kind, objective, remit, GPS course and last activity. From the board, the manager opens a dialog with each mission's owner, for instructions and file drops. For a watcher-mode mission, the dialog goes to its watcher. | David, 2026-12-08 | Settled |
| MX-03 | **Instructions are resolved, not just received.** An instruction to Ops that calls for mission work, or a DS-CoS request to Ops, is resolved against existing missions and prior sessions first (PF-02, CV-03). The reply states in one line what was done, for example "resumed mission M-142" or "created mission M-388 under objective O-17", with a pointer. An instruction to a mission owner applies within that mission. If it falls outside the mission, the owner says so and passes it to the DS-CoS, and the manager is not asked to resend it. | PF-02, David 2026-12-08 | Owner concern |
| MX-04 | **Messaging an asleep mission wakes it.** A message to an asleep mission's owner is a wake trigger (PF-08). Ops resumes the owner from its checkpoint, and the dialog shows that the mission is resuming. The owner replies after its read-back has passed. | PF-08, SESSIONS.md §5a | Owner concern |
| MX-05 | **File drops.** A dropped file is stored in the command center (P-12) with the sender, the time, the dialog it came through, and the reference-data IDs it concerns. It is checked for credentials and secrets, then summarised and indexed like a session (CV-01). Agents receive the summary and a pointer, and open the file by a bounded request (P-11, CV-04). A file that becomes a durable record, such as a specification, a decision or a target, is promoted by its owner to Compass, Atlas or reference data, with a link back to the drop. | David, 2026-12-08; P-12 | Owner concern |
| MX-06 | **The manager's words carry authority.** The manager's messages are recorded verbatim through the single writer as the manager's own words. They can therefore carry decisions that only the manager may make: directives, NNs, rights and outcome definitions (P-09, RD-07). An agent may draft a change from a message, but the change takes effect only when it quotes the manager's message by ID. Agent replies follow the communication guardrails (G-07): they are typed and size-capped, and lead with the outcome or the ask. The manager's own messages are not capped. | P-09, G-07 | Owner concern |
| MX-08 | **What each view answers.** **GPS** is read-only. It shows, per mission and per directive, how the work is doing against directives and non-negotiables: each mission's course towards its directive (on course, drifting or blocked, M-10); each directive's business outcome against target; and the state of every NN (holding, at risk or breached). This is the v0.4 GPS tab with directive outcomes and NN state made explicit. **M2M** is the per-lead view: commitments against delivered work, business results, flow, the running-in-place flag and the next brief (M-04). It has a dialog with the M2M agent (MX-01a). The **mission board** is the mission owner view: every mission with its owner and state, and a dialog with each owner (MX-02). | David, 2026-12-08; D§10 | Settled |
| MX-09 | **Typed views.** The command center is strongly typed end to end. Each tab, session view and dialog has a view type that is computed read-only from the stores. It carries its data date and reference-data version, and lists the actions it allows with the CLI command for each. The UI and CLI receive the same JSON, validated against a schema generated from the type (SCHEMA.md §8). | David, 2026-12-08 | Settled |
| MX-07 | **Record and reach.** Every dialog, every message and every file drop is ingested (CV-01) and linked to its mission or objective. A message that carries a decision appears in the Atlas decision log. The CLI offers the same actions, for example `cc msg cos\|ops\|m2m "<text>" [--file <path>]` (the M2M tab dialog uses `m2m`) and `cc msg mission <id> "<text>" [--file <path>]`. The dialogs are the manager's only; leads have none (P-13). | C-03, C-04 | Owner concern |

## 2e. External sources: Jira and git

| ID | Requirement | Source | Status |
|---|---|---|---|
| EX-01 | **Jira hierarchy maps to the intent model.** A Jira initiative maps to a directive. An epic maps to a long-term objective. A story maps to a short-term objective. A task maps to a short-term objective or to a progress item, by a rule set per lead. Objectives therefore have a **horizon** (long-term or short-term), and a short-term objective may name the long-term objective it serves. | David, 2026-12-08 | Settled |
| EX-02 | **Hydration through the CLI.** The manager extracts Jira issues and git commits and loads them into DuckDB through the CLI. Raw extracts land in staging tables. A mapping step then links each item to reference data through an **external link** (Jira key or commit hash to a reference-data ID). The link is versioned like any other reference-data entry (RD-02). | David, 2026-12-08 | Settled |
| EX-03 | **Mapping authority.** An imported initiative becomes a directive only when the manager confirms it in his own words (P-09, MX-06). Until then it is a candidate. Epics and stories from a lead's Jira become objectives through the normal acceptance in M2M (I-02). The mapping rules are kept per lead in reference data, because leads use Jira differently, and they are applied by code. | P-09, I-02, P-13 | Owner concern |
| EX-04 | **Commits are evidence, not progress.** A git commit is linked to systems through its repository (system ownership, M-11), and to objectives and missions through the Jira keys in its message or branch. Commits feed attribution (M-03), the changes-by-others check (L-03) and watcher-mode monitoring (I-08). They never count as progress (M-02). Unlinked commits are reported as untraced work. | M-02, M-03, L-03 | Owner concern |
| EX-05 | **Weekly reports go to Atlas.** A weekly report per lead, and one for the portfolio, is generated from DuckDB and written to Atlas as a dated record. The report names the extract dates and the mapping-rule version it was built from. | David, 2026-12-08; I-05 | Settled |
| EX-06 | **The lead spotlight stays in DuckDB.** The manager's lead-focused spotlight is a set of DuckDB views per lead: their Jira hierarchy mapped to directives and objectives, recent commits by system, untraced work and outcome status. It is working data, not a record, and it feeds the M2M tab. It is called the **lead spotlight** to keep it distinct from the spotlight rung of the proof ladder (T-01). | David, 2026-12-08; P-12 | Settled |
| EX-07 | **Weekly report export from the M2M tab.** The M2M tab exports a lead's weekly report so the manager can place it as a milestone in Confluence or Jira and send it to the lead. The report tells the lead how they are doing against each directive they serve. For each directive it shows: the business outcome against baseline and target; the lead's objectives and contributing outcomes; what was delivered that week; commitments and their status; inferred track activity; untraced work; and risks. It carries its data date and the mapping-rule version. Export formats: a Confluence page body, Jira text (for a comment on the initiative or epic, or for an attachment), Markdown and PDF. Each export is recorded in Atlas with a content hash, so what was sent matches what is on record (EX-05). Publishing straight to Confluence or Jira is a manager-only action, to a target registered for that lead, using write credentials scoped to that target. Otherwise the manager downloads the export and sends it himself. Members are never ranked (RS-04). | David, 2026-12-08; P-13 | Settled |

## 2f. Team roster

| ID | Requirement | Source | Status |
|---|---|---|---|
| RS-01 | **Roster in reference data.** Reference data holds the team roster: each team member, and the lead and remit each works with. A member usually works in one remit with one lead (the **primary** membership), and may also work across other remits. Memberships are versioned with effective dates (RD-02). | David, 2026-12-08 | Settled |
| RS-02 | **Identity across sources.** Each member has aliases: Jira assignee, git author names and emails. These link extracted Jira items and commits to the member (EX-02). An unknown alias is listed for the manager to map. It is never guessed. | EX-02 | Owner concern |
| RS-03 | **Who is working on what.** The M2M tab shows, for each lead, the members working with them and what each is working on: Jira items and commits mapped to objectives and missions, and cross-remit work shown with the other remit named. The lead spotlight (EX-06) includes the same view. | David, 2026-12-08 | Settled |
| RS-04 | **Not a productivity score.** The roster view shows assignment and attribution only. It does not rank members, and it never counts commits or items as individual output (M-02). Leads remain accountable for their remits (P-01). | M-02, P-01 | Owner concern |
| RS-05 | **Roster changes.** The manager maintains the roster, from the team's own roster source if one is registered. A member who appears in a lead's sources without a membership is flagged as unmapped. | RD-03 | Owner concern |

## 2g. Test track instances and leases

| ID | Requirement | Source | Status |
|---|---|---|---|
| TT-01 | **Instances are reference data.** Each test track instance (TT1 to TTn) is a reference-data entry: its name, the systems it runs, its configuration baseline and its state (available, leased, resetting, out of service). The number of instances and the number of leads differ, for example 10 instances for 7 or for 14 leads. | David, 2026-12-08 | Settled |
| TT-02 | **Leases.** An instance is leased to a lead, whose team pushes, tests and delivers features on it. A lease can also go to a delivery-mode mission. Leases are temporal but often long-lived, and are versioned with start and end dates (RD-02). Ops writes leases. When leads outnumber instances, Ops allocates by directive rank and the published rule, and the manager decides conflicts. The track is reset to its seeded baseline when a lease starts, not on every deployment (T-03). | David, 2026-12-08; T-03 | Settled |
| TT-03 | **Deployments are automatic.** The leads' CI/CD pipelines deploy to their leased instances automatically. The command center does not deploy on their behalf and is not on that path. It learns what is on each instance from the evidence in TT-04. | David, 2026-12-08 | Settled |
| TT-04 | **Inferred track activity.** The M2M agent infers that a lead's team is working on feature X in TT4 There is **no branch naming convention** (David, 2026-12-08), so branch names are never relied on to name an instance or a Jira item. The inputs, in order of strength, are as follows. First, the lead's CI/CD deployment record or pipeline configuration, which says which branch deploys to which instance. Second, the links that Jira keeps between issues and branches, commits or pull requests. Third, Jira keys found in commit messages or pull request titles. Fourth, the lease: a commit by a member of a lead who holds an instance, in a repository whose system runs on that instance. The result is a track-activity record, built by a deterministic rule, with its evidence and a confidence of high, medium or low. Pages show it as inferred. | David, 2026-12-08; EX-02, EX-04 | Settled |
| TT-05 | **Deployment records take precedence.** If a lead's CI/CD deployment log is registered as a source, it is used as fact, and inference fills only the gaps. Feature work on a track counts as in progress, never as delivered (M-02). | M-02, M-01 | Owner concern |
| TT-06 | **Utilisation.** For each instance, Ops and M2M show the lessee, the features inferred on it, the last deployment seen and the number of idle days. A long-lived lease with no activity beyond the idle threshold is flagged, and Ops proposes reallocating it. | David, 2026-12-08; PF-05 | Owner concern |

## 2h. Repositories and branches

| ID | Requirement | Source | Status |
|---|---|---|---|
| RB-01 | **Modelled repositories and branches.** The command center's DuckDB models every registered repository and its branches. A repository has its owning system and remit, the lead whose source it is, and its default branch. A branch has its head commit, last commit time, last author, the Jira keys linked to it (from Jira's development links or its commits, never parsed from its name alone), its merge state, and the test track instance it deploys to where the pipeline configuration or deployment record says so (TT-04). | David, 2026-12-08 | Settled |
| RB-02 | **They keep themselves current.** A sync process refreshes repositories, branches and new commits on a schedule and, where the host supports it, on push events. Every refresh writes through the single writer and records when it ran. Manual extracts (EX-02) remain possible for sources that the sync cannot reach. | David, 2026-12-08; C-02 | Settled |
| RB-03 | **Staleness is visible.** Each repository shows when it was last synchronised. A repository that has not synchronised within its expected interval is flagged, and views built on it show the older data date (MX-09). | MX-09 | Owner concern |
| RB-04 | **Branches drive inference.** Branch state is the main input to track activity (TT-04), to the changes-by-others check (L-03) and to watcher-mode monitoring (I-08). A branch merged without a release counts as in progress (M-02). Deleted branches are retired, not removed (RD-02). | TT-04, L-03, M-02 | Owner concern |
| RB-05 | **Read-only access.** The sync uses read-only credentials to the leads' repositories. It never pushes, comments or changes their settings. | P-13, T-06 | Owner concern |

## 3. Delivery loop

| ID | Requirement | Source | Status |
|---|---|---|---|
| L-01 | A lap runs claim, then the already-done check, then challenge, then a contract with frozen failing proofs, then build, spotlight, test track, hidden holdout and the evidence pack. A failure reverts to the last green state and records a lesson. A correction made twice becomes a dotfile check. | D§9 | Baseline |
| L-02 | The challenge step passes a mission only if it names its objective and a finish line suited to its kind, and it fits the current agreed focus in Atlas. It does not require a journey outcome. | FB#7, REV#14 | Owner concern |
| L-03 | Before the already-done check or any report, the mission owner and scribe read changes by other team members and other remits that touch the same systems and objectives. | FB#0 | Owner concern |
| L-04 | Each mission has a budget in compute, laps and track hours, and a no-progress rule. When either is reached, iteration stops and the mission is escalated to the remit lead with a diagnosis. | REV#3 | Agreed |
| L-05 | NNs, observation rules, exit criteria, the holdout and dotfile checks are read-only to the mission crew. A criteria change that an agent proposes is logged and listed in the evidence pack. | REV#2 | Agreed |
| L-06 | For every kind except journey change, every journey outcome must remain unchanged, which makes the journeys a regression guard. | FB#7 | Owner concern |

## 4. Test track and proof

| ID | Requirement | Source | Status |
|---|---|---|---|
| T-01 | The proof ladder has two tracks. The spotlight runs one system plus stubs, and the test track runs every system the change touches. | D§7 | Baseline |
| T-02 | The unit that is proven, released and reverted is a versioned release manifest, which records the commit of every system the change touches. | REV#1, V031 | Agreed |
| T-03 | Configuration and schema are production-equivalent. The track resets to a seeded synthetic baseline on every lease. Stubs are verified against the real systems' contracts on a schedule, and the last verification date is recorded. | REV#1 | Agreed |
| T-04 | Flaky proofs are quarantined, and a pass on re-run never counts as green. | REV#1 | Agreed |
| T-05 | The holdout is stored separately with its own credentials. Its feedback is limited to pass or fail plus the feature. Scenarios are rotated once disclosed, and every access is logged. A role outside the mission crew writes it. | REV#2, REV#8 | Agreed |
| T-06 | The track is isolated from production networks, data and credentials, and uses synthetic data only. Secret and dependency scanning run as dotfile checks. Text from issues and data is treated as untrusted input. | REV#8 | Agreed |
| T-07 | Visual evidence (PNG shots) is stamped with the manifest, the data seed and a timestamp, and is paired with an assertion read from the system's own interface. | REV#4, ANS Q3 | Agreed |

## 5. Evidence and release

| ID | Requirement | Source | Status |
|---|---|---|---|
| E-01 | The evidence pack contains the release manifest; the finish line as met (observed journey outcomes for a journey change; the kind's own finish line plus unchanged journeys otherwise); the holdout pass rate and freshness; the track fidelity statement; what the proofs do not cover; each irreversible effect and how it is undone; the lap history, including changed proofs; and the cost. | REV#4 | Agreed |
| E-02 | The record is append-only. The pack cannot be altered after acceptance. Only the manifest that the remit lead accepted can be released. | REV#4 | Agreed |
| E-03 | The pack proposes rollout guardrails for the remit lead's release (staged exposure, and halt conditions tied to NNs) and states the residual risk. | REV#12 | Agreed |

## 6. Question routing

| ID | Requirement | Source | Status |
|---|---|---|---|
| R-01 | Questions follow a fixed path: queue, then the mission owner (in scope), then platform ops, then the CoS proposal queue, then the review window. No level is skipped. Released answers are written back. | D§11 | Baseline |
| R-02 | A recorded answer closes a question only when system, feature and topic all match. Topic lists are generated by code from the mission record (journeys and features, or kind, systems and finish line), and the remit lead confirms them. | Q5 A1, ANS Q1 | Agreed |
| R-03 | An agent can flag a wrong match, which moves the question up one level. A revoke action withdraws a bad answer and reopens every question and check derived from it. A flag never stops track work. | ANS Q2, REV#5 | Agreed |
| R-04 | Answers released by silence on an NN, exit-criteria, spend or decision-rights topic are flagged and listed in the evidence pack. | REV#5 | Agreed |
| R-05 | Lead escalations go directly to the manager, are never released by silence, and use a set format: decision needed, options, recommendation, needed-by date. | REV#17, Q5 B | Agreed |
| R-06 | **The answer queue is on the CoS tab.** The CoS tab shows the CoS proposal queue: each proposed answer with its question, mission, topic, the recorded answers it relies on, and the time left in its review window. Each item has a **disagree** action (edit or reject). When the window expires without disagreement, deterministic code releases the answer, and the tab records the release. Proposals on a right, an NN or a directive are never released by expiry (P-09). They are marked as needing the manager and also appear on Home under Decide today. A mission's own open questions and their position in the routing are shown on that mission's page on the mission board. | David, 2026-12-08; D§11 | Settled |

## 7. Progress, M2M and the manager's view

| ID | Requirement | Source | Status |
|---|---|---|---|
| M-01 | Adapters read progress from each lead's own sources (trackers, repositories and merged changes, release records, business dashboards), as listed in Atlas, and map it to objectives and directives. Leads do not have to change how they work. | FB#0 | Owner concern |
| M-02 | Work counts as delivered only when it has been released with its result observed, or, for a non-journey mission, when it has met its own finish line. Merged but unreleased work is in progress. Commits, laps and lines of code are never progress. | FB#0, REV#13 | Owner concern |
| M-03 | Each movement in progress shows its source: the delivery system, a lead's team, or an outside change. | FB#0 | Owner concern |
| M-04 | M2M shows, per lead: commitments against delivered work; flow (lead time, items released); first-pass rate; spend against budget; the limiting constraint; and business results for earlier releases against expected effect and target. Business results are shown per outcome definition (RD-06): baseline, latest measured value, target and trend, for the lead's objective outcomes and the directive outcomes they serve. | REV#13, REV#19, David 2026-12-08 | Agreed |
| M-05 | Journey-change missions and lead objectives state an expected effect on the directive's metric and a measurement window, by reference to the objective's outcome definition (RD-06, RD-08) rather than in free text. When the measurement window closes, the M2M agent reads the registered source, compares the result with baseline, expected effect and target, and checks the guardrail metrics. A miss triggers a recorded decision: iterate, revise the directive's hypothesis, or retire the line of work. | REV#19 | Agreed |
| M-06 | A brief is generated per lead before each M2M meeting. It covers: (1) delivered work; (2) how the work was done; (3) direction; (4) decisions needed; and (5) focus. It opens with the last meeting's commitments and their status. Commitments agreed in the meeting are recorded in Atlas. | REV, FB#4 | Owner concern |
| M-07 | The manager has one landing page with three bands. **Decide today** lists only the items that need the manager, ranked, each with a deadline and the cost of waiting. **Are we moving** shows a portfolio row per remit (target, percentage to target, trend, course, constraint, running-in-place flag). **Leads** shows commitments made against commitments delivered, business results and the next brief. The existing tabs become drill-downs. | FB#1, FB#2, FB#4 | Owner concern |
| M-08 | Ranking is by a deterministic rule that is visible on the page, for example directive rank × gap to target × urgency. Pages show exceptions only: an NN at risk, drift, a missed commitment, a block older than N days, or a decision due. Everything else goes to the digest. | FB#3 | Owner concern |
| M-09 | A running-in-place flag is raised per remit, with its reason. Triggers: spend or laps rise while outcomes stay flat; reverts recur; the same failure repeats; or the business metric stays flat against target. The flag uses all sources. | FB#6 | Owner concern |
| M-10 | The GPS course (on course, drifting or blocked) is computed by rule. The rule traces every piece of work to an objective and every objective to a directive, and flags untraced or off-focus work above a threshold. A directive is on course only when its business outcome is on trajectory to target, not merely when work is flowing. | REV#16, David 2026-12-08 | Agreed |
| M-11 | Each system is assigned to one owning remit. A change that crosses remits needs a recorded contract between the leads, and conflicts go to the manager. | REV#18 | Agreed |

## 8. Roles and decision rights

| ID | Requirement | Source | Status |
|---|---|---|---|
| G-01 | Roles: the manager (David); remit leads (human); and agents for DS-CoS, ops, platform ops, comms, mission owner, builders, checkers and scribes. The manager's role and decision classes are defined explicitly. PC9 is corrected to match. | D§8, REV#6 | Agreed |
| G-02 | Each lead has a rights table that sorts decisions into three classes: lead-alone, inform, and sign-off. The lead writes the first table, and David signs it off at the first M2M. After that, only David's words change it. Inform-only decisions take effect at once and are reviewed at the next M2M. | ANS Q6, Q9 | Agreed |
| G-03 | Each remit lead has a named delegate, a cap on the number of missions, and a measured "waiting on the remit lead" constraint. | REV#6 | Agreed |
| G-04 | A human platform and harness team owns the tracks, stubs, holdout infrastructure and agent role definitions, and is accountable for track fidelity. | REV#11, V031 | Agreed |
| G-05 | The DS-CoS, Ops, platform ops, M2M and comms agents do real work, with defined inputs, outputs, decision rights, limits and measures. Each mission has an owner, builders, checkers and scribes with defined duties. See `architecture/ROLES.md`. | David, 2026-12-08 | Settled |
| G-07 | Communication guardrails. Every message is a typed record with field limits, validated by the single writer. Oversized or raw content is rejected so the sender distils it. Records carry pointers, not payloads. Any record that needs action leads with the ask. Records are written only when state changes. Content is distilled at each level going up. A deterministic plain-language check applies. Size, rejection rate and drill-down rate are measured. See ROLES.md. | David, 2026-12-08 | Settled |
| G-08 | Session lifecycle and handover. Sessions rotate on a cadence: DS-CoS monthly, Ops weekly, M2M weekly, builders daily. They also rotate at a context threshold. Lane managers create, pause, resume and end sessions: the mission owner for its own builders, checkers and scribes; Ops for M2M, mission owners and the DS-CoS; the DS-CoS for Ops. Handover uses a distilled two-tier record, a read-back check, a bounded overlap and a recovery path. See `architecture/SESSIONS.md`. | David, 2026-12-08 | Settled |
| G-06 | Context discipline. The DS-CoS and Ops work from scribe signal records, which have a fixed schema and a size cap, together with Atlas and platform state. They never read crew session content, diffs or raw logs. Drill-down is by request to the mission's scribe. Each command center agent has a stated context budget. | David, 2026-12-08 | Settled |

## 9. Coordination and the command center platform

| ID | Requirement | Source | Status |
|---|---|---|---|
| C-01 | Git is the queue, lock and record for delivery work, with keep-or-revert to the last green state. Coordination rules apply: no force-push, one file per question, a generated board, and no pipelines triggered by coordination pushes. | D§2, V031 COORDINATE, REV#10 | Agreed |
| C-02 | A single signed writer, the CLI service, performs state changes. A timer service runs review windows. | REV#10 | Agreed |
| C-03 | Every CLI command stays on the approval path. No command skips a level, overrides a disagreement or releases an unapproved answer. | D§11, D§13 | Baseline |
| C-04 | Command center views are generated by code from the record. Management views come from Atlas, and delivery views (Sessions, Ops, proof status) come from the delivery record. | FB#8, Q5 A | Agreed |

## 10. Quality attributes

| ID | Requirement | Source | Status |
|---|---|---|---|
| Q-01 | **Auditability:** every claim, proof, answer, decision and release is recorded append-only, with who or what made it and when. | REV#4, REV#5 | Agreed |
| Q-02 | **Scale:** many concurrent missions across remits, with hundreds of agent sessions. v0.3.1 planned for 300 to 600. Load-test before a pilot. | V031, REV#10 | Agreed |
| Q-03 | **Cost:** a budget per mission, and cost reported per proven item and per objective. | REV#3, REV#7 | Agreed |
| Q-04 | **Usability:** the manager answers the questions "what needs me today", "are we moving" and "what do I cover with each lead" from one page, without the CLI. | FB overall | Owner concern |
| Q-05 | **Explainability:** every ranking, flag and course state shows the rule and the data behind it. | FB#3 | Owner concern |
| Q-06 | **Security:** no production credentials for agents; untrusted input handling; least privilege per role; holdout separation. | REV#8 | Agreed |
| Q-08 | **Context economy:** the context use of command center agents stays bounded as the number of missions grows. It scales with the number of signal records, not with the size of sessions. | G-06 | Settled |
| Q-07 | **Adoption:** a pilot on one low-risk objective, excluding payments, with gates counted in proven items, kill criteria and a conventional baseline. | REV#7 | Agreed |

## 11. Open decisions (David only)

| ID | Decision |
|---|---|
| O-01 | Length of the review window (D§11). |
| O-02 | Spend limit per lead and per mission, and the rights categories (Q5 B7). |
| O-03 | Resolved on 2026-12-08: technical decisions are kept in Compass (P-07). |
| O-04 | Ranking weights and exception thresholds (M-08, M-09, M-10). |
| O-05 | Default rollout stages and harm budget for releases (E-03). |
| O-06 | First pilot objective and remit (Q-07). |
| O-08 | Rotation cadences for roles David has not specified, and context thresholds (SESSIONS.md §2). |
| O-07 | Default size limits for each record type and field, the sentence-length limit, and the list of filler phrases (G-07). |
| O-09 | Outcome definitions (RD-06 to RD-10): the minimum acceptable attribution method, and whether a lead's recorded judgement is acceptable where no holdback or staged exposure is possible; the default measurement window per mission kind; and how a directive outcome is handled when its objectives sit in more than one remit. |
| O-12 | Dialogs (MX-01 to MX-07): the size limit for file drops. |
| O-13 | Reaching leads (P-13): the channel through which lead-facing items (evidence packs, confirmations, objections, objective requests) reach each lead's own system, and how the lead's answer comes back. |
| O-14 | Jira and git (EX-01 to EX-06): which Jira instances and projects, and which repositories, are extracted; how often; and the default rule for tasks (objective or progress item). |
| O-15 | Test tracks (TT-01 to TT-06): the number of instances; the allocation rule when leads outnumber instances; whether CI/CD deployment logs can be registered as sources; and the idle threshold before reallocation. |
| O-16 | Repository sync (RB-01 to RB-05): which hosts are synchronised, the schedule, and whether push events are available. |
| O-17 | Weekly report export (EX-07): the Confluence space or page and the Jira issue for each lead; whether direct publishing is wanted or download only; and the day and time each week. |
| O-11 | Conversation ingestion (CV-01 to CV-05): the retention period for full session transcripts. |
| O-10 | Mission portfolio (PF-01 to PF-09): the idle threshold before sleep; the match confidence below which the DS-CoS or Ops asks the requester instead of choosing; and the age after which an asleep mission is proposed for closure. |
