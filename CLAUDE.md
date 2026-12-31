# CLAUDE.md: orientation for agents working in this repository

This repository holds the concept, the design and the review record for an autonomous delivery system and its command center. It is published as a static GitHub Pages site from `main`. The owner is David.

## If you were asked to produce the architecture

Start with [`architecture/BRIEF.md`](architecture/BRIEF.md). It defines the two deliverables, `architecture/PRINCIPLES.md` and `architecture/HLD.md`, together with the reading order, the binding premises and the acceptance criteria. The requirements are listed in [`architecture/REQUIREMENTS.md`](architecture/REQUIREMENTS.md), and the roles are defined in [`architecture/ROLES.md`](architecture/ROLES.md).

## Anchor concepts

Read [`architecture/CONCEPTS.md`](architecture/CONCEPTS.md) first. It defines the anchor concepts (directive, objective, outcome, lead, remit, team member, mission, test track instance and lease, repository and branch, stores, sessions and views) with the meaning every other document uses.

## Map

| Path | What it is | Status |
|---|---|---|
| `architecture/CONCEPTS.md` | Anchor concepts: read first | Current |
| `architecture/CLI.md` | The `cc` command line: self-documenting verbs for every anchor concept | Proposed, in review |
| `architecture/` | Handoff for the architecture work: brief, requirements, roles, sessions, schema | Current |
| `command-center/DESIGN.md` | Design v0.4: layers, missions, journeys, roles, loop, routing, tabs, CLI | Baseline. Parts of it are superseded by settled requirements (see REQUIREMENTS.md) |
| `command-center/command-center.html` | Static page showing the M2M, GPS and CLI specification | Baseline |
| `questions/` | Dated open questions, answers and owner feedback | Review record |
| `reviews/` | Dated assessments of the design | Review record |
| `command-center-explainer.html` | Animated explainer of the whole system | Current |
| `data-model.html` | Entity-relationship view of concepts, stores, tabs and dialogs | Current, in review |
| `architecture/SCHEMA.md` | Sample schema contracts (DuckDB DDL, JSON Schema, Java shape) and open questions | Sample, in review |
| `INDEX.md` | Index for expert review, simulation results and known failures | Reference |
| `index.html`, `executive-animation.html`, `autonomous-delivery.html` | Concept pages for the site | Published |
| `agent-factory-presentation.html`, `agent-factory-presentation.pdf` | Agent factory presentation: the case for the factory and its six lasting parts, through one car claim, with the PDF printed from it | Proposed |
| `agent-factory.html`, `agent-factory-explainer.html`, `agent-factory-tutorial.html`, `agent-factory-controls.html`, `agent-factory-control-room.html`, `agent-factory-control-room-gamified.html`, `agent-factory/DESIGN.md` | Agent factory mockups, animated explainer, tutorial (journeys, work floor, workforce and training, monitoring), controls explainer (authority, approval, exposure, oversight, notebooks), control room app mock in a corporate style (overview, Runtime by journey, Workbench by role, audit trail) and in a gamified style (super-user landing page, Runtime and Workbench, seven human users), and design note: persona, journeys and tasks, policy, proficiency, leash | Proposed |
| Branch `add-proof-driven-delivery-system` | v0.3.1 operating detail. It is unmerged and predates the owner's premises | Reference only |

## Settled premises you must not contradict

The full list is in `architecture/REQUIREMENTS.md` §1 and §8.

- The remit lead is accountable for a remit, and nothing reaches production without the remit lead's release.
- Agents work only on the test track and iterate until a mission's finish line is met. There is no human gate before a push to the track.
- Missions have kinds: journey change, quality, refactor, documentation and planning. Each kind has its own finish line. Journeys are standing context and a regression guard. They are not what missions produce.
- Progress comes mostly from the leads' own structures, such as trackers, repositories, releases and dashboards. It is never inferred from the delivery system's local codebase.
- There are two repositories. Compass is static and shared with the team. It holds how to build: principles, designs, technical decisions and the rulebook. Atlas is temporal and is the management record: lead progress, commitments, business results and M2M, all organised by period. Directives and mappings are kept in reference data.
- Journeys cross systems and remits, and journey maps live in Compass, each in its own folder with its scenarios and observations. Compass also holds the system catalogue (systems, interfaces, the repositories that build them) and the track runbook (how a test track instance works). Reference data imports from them what progress tracking needs: system to repository, pipeline to instance, and system to feature to journey. These feed track activity, branch mapping and roster attribution. Live state such as branches and leases stays in the command center (JM-01 to JM-15, proposed detail).
- Release and approval are decided by deterministic code, not by model judgment. Silence never changes rights, non-negotiables or directives.
- Command center agents (DS-CoS, Ops, platform ops, M2M and comms) do real work. The DS-CoS and Ops work from scribe signal records, never from raw session content.
- All communication is a typed, size-capped record. The single writer enforces this.
- Missions run in delivery mode, where the system does the work, or watcher mode, where a lead's team delivers with its own system and the system only monitors its repositories, changes and contributors.
- A mission can start in delivery mode, be handed to a lead's team, and continue in watcher mode.
- A reference data service in the command center, shared across sessions and versioned, holds every mapping: directives to objectives to leads and remits, missions to objectives and remits, systems to remits, and the sources registered for each lead. It also holds an outcome definition for every directive (the business outcome) and every objective (the contributing outcome): metric, baseline, target, measurement window, expected effect and source. Atlas holds the dated records, including measured outcome values, that refer to those mappings.
- There will be hundreds of missions, most of them asleep. The manager tells Ops to create missions, and asks the DS-CoS for help with directives and with leads. Ops first resolves each mission request against existing missions: resume, add, merge, and create only when nothing matches. They also sweep asleep and idle missions, using scribe output, M2M and GPS, and propose merges and closures.
- The command center ingests conversations, meaning the Claude sessions themselves, with their handovers, and indexes them by reference-data ID with a distilled summary, in DuckDB, so prior ones can be found easily. Agents get summaries and pointers, not transcripts.
- The command center is the only store shared across sessions for scratch and working data. It runs on DuckDB, which backs both the reference data and conversation ingestion. Durable records stay in the delivery record, Atlas, Compass and the evidence store.
- The command center is the manager's tool alone. Leads do not use it: they have their own delivery systems, and anything needed from a lead reaches them through their own channels or in M2M.
- The manager talks to the DS-CoS, Ops and the M2M agent through a message dialog on the CoS tab, through a dialog on the M2M tab with the M2M agent, and to each mission owner through a mission board. All take instructions and file drops. GPS is read-only and shows, per mission and per directive, how work is doing against directives and non-negotiables. M2M is the per-lead view. The mission board is the mission owner view, with a dialog per owner.
- The command center is implemented in Java (decided 2026-12-08) and is strongly typed end to end: domain types for directives, objectives, outcomes, leads, remits, missions and sessions, and read-only view types for each tab, session and dialog, served as JSON. The architecture stays language-neutral; the sample contracts are in `architecture/SCHEMA.md`.
- Jira and git feed the model: initiative to directive (confirmed by the manager), epic to long-term objective, story to short-term objective. The manager hydrates DuckDB from Jira and git extracts through the CLI. Weekly reports go to Atlas and are exported from the M2M tab to Confluence, Jira, Markdown or PDF for the manager to send to each lead. The lead spotlight stays in DuckDB. Commits are evidence, never progress.
- Reference data holds the team roster: members, the lead and remit each works with (one primary, possibly others across remits), and their Jira and git aliases. M2M shows who is working on what for each lead. It is attribution, never a productivity score.
- Test track instances (TT1 to TTn) are reference data, leased by Ops to leads, often for long periods, and sometimes to missions. Leads' CI/CD deploys to them automatically. Which lead is working on which feature in which instance is inferred from pipeline configuration, Jira development links, commit messages and leases, with evidence and a confidence level. There is no branch naming convention. Deployment logs take precedence when they are available.
- The command center's DuckDB models repositories and branches and keeps them current through a read-only sync, on a schedule or on push events. Branch state drives track-activity inference, the changes-by-others check and watcher monitoring.
- Sessions rotate on a cadence and hand over through a distilled record that the next session reads back. Lane managers control the lifecycle (`architecture/SESSIONS.md`).

## Conventions

- **Formats.** Use markdown, text and HTML only. Add no shell, Python or other executable scripts.
- **Writing style.** Write for senior readers: plain, precise and near-academic. Do not use sales language, filler or gimmicks. Prefer tables and diagrams.
- **Labels.** Mark what is in design v0.4 and what is proposed or under review. Never present simulated results as proven.
- **Dated files.** Questions, answers, feedback and reviews are dated `YYYY-MM-DD-<topic>.md`. Respond in a new dated file rather than editing someone else's.
- **Changes to the design.** `command-center/DESIGN.md` changes only after the owner approves the change. Propose changes in a dated file or in a PR.
- **New pages.** Add new site pages at the repository root and link them from `README.md`.
- **Pull requests.** Work on a branch and open a PR. The owner merges.
