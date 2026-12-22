# Dark Factory

An interactive presentation on AI-driven software engineering maturity, based on Dan Shapiro's five-level framework — from "spicy autocomplete" to a fully autonomous **dark factory** where no human writes or reviews code.

**[View Presentation](https://drompincen.github.io/dark-factory/)**

## Executive Animation

A one-minute, plain-English animation of autonomous delivery for C-level audiences: **[Watch it](https://drompincen.github.io/dark-factory/executive-animation.html)** (source: [`executive-animation.html`](executive-animation.html), self-contained, click anywhere to replay).

1. **The idea.** "What if software could build itself, safely?"
2. **Four ingredients.** The Brain (our principles and decisions), The Rulebook (dot files: hard rules it cannot break), The Finish Line (what good looks like), The Test Track (where we prove it works).
3. **The loop.** Claude builds, tests, checks against the finish line, and repeats until it gets there. No human needed in the middle.
4. **The human gate.** A Functional Owner reviews the evidence and says go or no-go.
5. **Two factories.** The Software Factory builds the tools. The Agent Factory builds the workers who use them. Same ingredients, different proof: tests for software, grades for agents.
6. **The payoff.** "Faster delivery. Proven quality. Humans decide."

## Autonomous Delivery Walkthrough

A step-by-step written walkthrough of the same model, in the form of a short concept paper: **[Read it](https://drompincen.github.io/dark-factory/autonomous-delivery.html)** (source: [`autonomous-delivery.html`](autonomous-delivery.html), self-contained). It covers the premise, the four components (knowledge base, enforcement layer, exit criteria, verification environment), the iteration loop, the human gate and evidence pack, roles and runbooks, CLI-first tool access, agent evaluation with holdout sets, the two factories, and principal risks. Navigate with Next and Back, the arrow keys, or by swiping on a phone. Individual steps can be linked as `#step-N`.

## Command center

An animated, step-by-step explainer of the command center and how the delivery system works: **[View it](https://drompincen.github.io/dark-factory/command-center-explainer.html)** (source: [`command-center-explainer.html`](command-center-explainer.html), self-contained). It covers the layers, intent and journeys, the test-track loop, the proof ladder and the remit lead's release, question routing, the command center tabs, and how the manager works with remit leads. Items marked "In review" are proposals on the delivery-system review branch, not yet approved. Navigate with Next and Back, the arrow keys, or by swiping; steps can be linked as `#step-N`.

An entity-relationship view of the command center's concepts, the store that owns each, and the tabs and dialogs that show them: **[View it](https://drompincen.github.io/dark-factory/data-model.html)** (source: [`data-model.html`](data-model.html)). Select a tab or an entity to see its relationships. A proposal for hardening the model with a schema and a CLI is in [`reviews/2026-12-08-model-hardening-proposal.md`](reviews/2026-12-08-model-hardening-proposal.md). Sample schema contracts, with a standard ER diagram, are in [`architecture/SCHEMA.md`](architecture/SCHEMA.md).

Design v0.4 of the delivery system with a command center: [`command-center/DESIGN.md`](command-center/DESIGN.md). Static page for the M2M progress tab, the GPS direction tab, and the CLI specification: [`command-center/command-center.html`](command-center/command-center.html).

## Agent factory

Mockups of the agent factory platform: **[View them](https://drompincen.github.io/dark-factory/agent-factory.html)** (source: [`agent-factory.html`](agent-factory.html), self-contained). Seven screens cover the platform map, the manager dashboard, and the five pieces: scope (persona repo), work (journeys and tasks), how (policy and procedures), proficiency (a customised Braintrust evaluation service) and leash (oversight and quality control). The design note, covering how agents are released on demonstrated proficiency against collected or fabricated ground truth and what the platform still lacks, is [`agent-factory/DESIGN.md`](agent-factory/DESIGN.md).

A whiteboard explainer of the same model, drawn live on one board: **[Watch it](https://drompincen.github.io/dark-factory/agent-factory-explainer.html)** (source: [`agent-factory-explainer.html`](agent-factory-explainer.html), one self-contained file with no external requests). A floating marker writes every line and letter stroke by stroke, and the camera travels across eleven regions: the persona, the journey and its tasks, policy clauses and their controls, ground truth and the three evaluation sets, the release ladder, the separation of evidence, approval and enforcement, the dispatch-time check, a journey replay with a late fraud flag, and what is still to build, ending on the whole board. Controls: play and pause, a scrubber, chapter buttons, the arrow keys, Space and Home; chapters can be linked as `#scene-N`. Built with the whiteboard-html-explainer skill (PR 16); handwriting uses the EMS Tech single-line font (SIL Open Font License 1.1).

A control room for the agent factory, simulated: **[Open it](https://drompincen.github.io/dark-factory/agent-factory-control-room.html)** (source: [`agent-factory-control-room.html`](agent-factory-control-room.html)). It follows a car insurance claim after a minor accident, from report to repaired, along seven stations: take the report, check the policy, assess the damage, check for fraud, decide the claim, book the repair, pay and close. Claims move as cards between stations, and one customer's claim can be followed step by step. Each station shows its digital employee and the person who signs off, and what the agent is doing now in plain words. Tapping a station opens the employee's file (role, training, proficiency, leash). A desk lists only the claims waiting for a person, with approve, reject and send back actions, and the manager can stop the whole line. The tools named under each panel are the proposals of the open-source options note (PR 17), not adopted choices; all figures are illustrative.

The employee book for the same journey: **[Open it](https://drompincen.github.io/dark-factory/agent-factory-employees.html)** (source: [`agent-factory-employees.html`](agent-factory-employees.html)). It holds one profile for each of the seven digital employees (signed persona, what it may and may not do, the rules it is bound by, its score against certified score and floor, its level history and its leash) and for each person on the journey (what only they may decide and which digital employees they oversee). A table sets out, station by station, what the agent does, what a person does and what only a person may do. Profiles are illustrative.

## Architecture handoff

Start with the anchor concepts: [`architecture/CONCEPTS.md`](architecture/CONCEPTS.md). The material another agent needs to produce the architecture principles and high-level design for the command center and the delivery system: [`architecture/BRIEF.md`](architecture/BRIEF.md) (the task), [`architecture/REQUIREMENTS.md`](architecture/REQUIREMENTS.md) (consolidated requirements with sources and status), and [`architecture/ROLES.md`](architecture/ROLES.md) (human and agent roles, context discipline and communication guardrails). Agents should start from [`CLAUDE.md`](CLAUDE.md).

## The Five Levels

| Level | Name | Who does the work |
|-------|------|-------------------|
| 0 | Spicy autocomplete | Human, with inline AI suggestions |
| 1 | Coding intern | Human delegates scoped tasks to AI |
| 2 | Junior developer | AI handles multi-file changes; human reads all code |
| 3 | Developer as manager | AI authors PRs; human reviews at feature level |
| 4 | Developer as product manager | Human writes specs, evaluates outcomes; code is a black box |
| 5 | **Dark factory** | Spec → software, fully autonomous; no human reads diffs |

## Key Concepts

- **Autonomy vs. control**: Higher autonomy levels require stronger evaluation infrastructure, not just better prompts.
- **Holdout scenario suites**: Behavioral specs stored *outside* the repo so agents can't overfit to the tests they can see.
- **Digital twins**: Simulated external services enabling full integration testing without touching real APIs or data.
- **Enterprise tiering**: Not every system should target Level 5 — a portfolio approach by risk class is recommended.

## Deployment

The presentation is deployed automatically to GitHub Pages on every push to `main` via GitHub Actions (`.github/workflows/pages.yml`).
