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

Mockups of the agent factory platform: **[View them](https://drompincen.github.io/dark-factory/agent-factory.html)** (source: [`agent-factory.html`](agent-factory.html), self-contained). Seven screens cover the platform map, the manager dashboard, and the five pieces: scope (persona repo), work (journeys and tasks), how (policy and procedures), proficiency (a customised Braintrust evaluation service) and leash (oversight and quality control). The design note opens with what outlasts the next model (roles, procedures, tool access, proficiency, exceptions and oversight), worked through one car insurance claim with figures. The note, which also covers how agents are released on demonstrated proficiency against collected or fabricated ground truth and what the platform still lacks, is [`agent-factory/DESIGN.md`](agent-factory/DESIGN.md).

The agent factory presentation: **[View it](https://drompincen.github.io/dark-factory/agent-factory-presentation.html)** or **[download the PDF](https://drompincen.github.io/dark-factory/agent-factory-presentation.pdf)** (source: [`agent-factory-presentation.html`](agent-factory-presentation.html)). Sixteen slides explain why hard-coded agents do not last, the six parts that outlast the next model, and how one car insurance claim uses them. The last slides state what has not yet been measured. Navigate with Back and Next or the arrow keys; slides can be linked as `#slide-N`. The PDF is printed from the page, so regenerate it when the slides change. Proposed design; the people, amounts and limits are invented.

A whiteboard explainer of the same model, drawn live on one board: **[Watch it](https://drompincen.github.io/dark-factory/agent-factory-explainer.html)** (source: [`agent-factory-explainer.html`](agent-factory-explainer.html), one self-contained file with no external requests). A floating marker writes every line and letter stroke by stroke, and the camera travels across eleven regions: the persona, the journey and its tasks, policy clauses and their controls, ground truth and the three evaluation sets, the release ladder, the separation of evidence, approval and enforcement, the dispatch-time check, a journey replay with a late fraud flag, and what is still to build, ending on the whole board. Controls: play and pause, a scrubber, chapter buttons, the arrow keys, Space and Home; chapters can be linked as `#scene-N`. Built with the whiteboard-html-explainer skill (PR 16); handwriting uses the EMS Tech single-line font (SIL Open Font License 1.1).

The agent factory tutorial, a guided walk-through on a single page: **[Open it](https://drompincen.github.io/dark-factory/agent-factory-tutorial.html)** (source: [`agent-factory-tutorial.html`](agent-factory-tutorial.html)). It is written for a reader with no background and goes in six steps. (1) The group of journeys an insurer runs for car and home customers. (2) One journey, the car accident claim, from report to repaired, with who does each step. (3) A simulated work floor: the claim travels as an envelope that each digital worker opens, adds to and passes on. People are shown apart from digital workers, and the viewer decides for the person at each sign-off or kick-out. One claim shows the damage assessor handing a blurry-photo case to a human assessor, whose correction becomes training. (4) The workforce: every digital persona and person, with what each digital worker was taught, a test case set beside its golden answer, and the training under way. (5) Production monitoring in six plain questions, with the damage assessor's kick-out story: the leash shortens automatically, the worker is retrained and retested, and a person loosens the leash. (6) The loop that ties it together. The tools named are the proposals of the open-source options note (PR 17), not adopted choices; all figures are simulated.

How the agent factory keeps AI agents under control, an animated explainer: **[Open it](https://drompincen.github.io/dark-factory/agent-factory-controls.html)** (source: [`agent-factory-controls.html`](agent-factory-controls.html), one self-contained file). Twenty-one slides, about ten minutes, set numbered statements beside a figure that moves only after the statement can be read. They cover earned autonomy; the Authority Plane, which decides on every model and tool request from the role, the procedure and the assignment; when a person must approve; exposure, rate limits and budgets; oversight, interventions and recovery; and how notebooks carry long work into older systems that accept only one complete entry. A table of names and the sources are under the slides. Controls: Play, Back, Next, the arrow keys, Space and full screen; slides can be linked as `#slide-N`. Proposed concept: the names are under review, and the examples and amounts are illustrative except where a source is given.

The control room app, as a clickable mock in a corporate style: **[Open it](https://drompincen.github.io/dark-factory/agent-factory-control-room.html)** (source: [`agent-factory-control-room.html`](agent-factory-control-room.html)). The overview, for a super user, sets the runtime beside the workbench. **Runtime** lists every journey by group and drills down to one journey, one step and one case with its decision trail. **Workbench** holds each role's mandate, training, proficiency and release record. An **audit trail** records every action. The app can also be viewed as one of seven people, each with their own tasks and permissions. Proposed design; all people, cases and figures are invented.

The control room app, as a clickable mock in a gamified style: **[Open it](https://drompincen.github.io/dark-factory/agent-factory-control-room-gamified.html)** (source: [`agent-factory-control-room-gamified.html`](agent-factory-control-room-gamified.html)). The landing page assumes a super user, who sees two areas. The **Runtime** is the plant, where digital employees work on claims and people take the ones they hand over. The **Workbench** is where roles and training are defined, proficiency is seen, and each new version is prepared before it joins the plant. The app can also be viewed as one of seven people (line manager, human assessor, improvement analyst, policy and procedure editor, persona editor, test keeper, release manager), each with their own journeys and decisions. Proposed design; all people, claims and figures are invented.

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

## License

Released under the [MIT License](LICENSE). The typefaces embedded in some pages (Barlow, IBM Plex Sans, EMS Tech) remain under the SIL Open Font License 1.1.
