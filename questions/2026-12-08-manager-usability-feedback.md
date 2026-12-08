# Manager usability feedback from David, 2026-12-08

This file records David's concerns about the usability of the whole system from the manager's seat. It also records Claude's assessment of how design v0.4 answers them, together with the suggestions from 2026-12-07 that have been accepted. Proposed changes follow each concern. The delivery agent is asked to respond to each numbered item in a dated answer file.

## David's feedback

> My concerns are about the usability and intuitiveness of the entire system. Can the owner or manager land on a page where he can see the latest and most important decisions for today? Can the manager see progress across areas? Is there a way to rank importance and separate signal from noise? Can the manager clearly find the important topics to cover with leads, and hold them accountable for outcomes? Can the leads send outcomes and objectives to the manager for tracking? Are we making progress, or running in place?

> A common issue to avoid is the delivery system and mission owners reporting on the local codebase, instead of looking at changes from other team members and inferring the progress made. Progress will mostly come from the leads, and they have their own structure, not my delivery system. I need to see progress towards directives and objectives, and clear business outcomes.

## Overall assessment

The design is organised around how the agents work: the loop, question routing, five tabs and a CLI. It is not organised around the manager's day. Most of the data the manager needs exists in the record, but no single page answers the questions above. The manager has to assemble the picture from several tabs and CLI commands.

## Items

### 1. A landing page with today's important decisions

**Current state.** The CoS tab shows decisions that have already been made (§10). Proposals waiting in the review window, and when each window closes, are visible only through `cc proposal list` (§13). Releases waiting on a remit owner and escalations from leads have no view.

**Proposed change.** Add a "Today" page as the manager's landing page. It lists only items that need the manager. They are ranked, and each item shows its deadline and what waiting costs. The page covers proposals in the review window, lead escalations past or near their needed-by date, directive or rights changes awaiting the manager's words, and missions stopped by a budget or no-progress rule.

### 0. Where progress comes from (governs items 2, 4, 5 and 6)

**Concern.** The delivery system and mission owners must not report progress from the local codebase they work in. Most progress will come from the leads and their teams, who work in their own structures (their own repositories, trackers, release processes and dashboards), not through the delivery system. The manager needs to see progress towards directives and objectives, with clear business outcomes.

**Current state.** v0.4 derives progress from inside the delivery system. M2M is computed from missions, laps and the proof ladder (§9, §12). The scribe and comms agents report from the mission record (§8). The mission owner's "already done?" check and the coordination model look at the delivery system's own queue (§9, L1 in §2). Nothing reads changes made by other team members or by teams outside the delivery system, so v0.4 would systematically under-report progress made elsewhere and over-weight the delivery system's own activity.

**Proposed change.**

- **Directives and objectives are the frame. The delivery system is one contributor.** Progress is measured against each directive's target and each lead's agreed objectives, whatever produced it.
- **Read from the leads' own structures.** For each remit, Atlas lists the sources the lead already uses: trackers (for example Jira epics), repositories and their merged changes, release records, and business dashboards. Adapters read those sources and do not require leads to change how they work. Each item is mapped to an objective and a directive.
- **Infer progress from released changes and business results, not code activity.** A change counts toward an objective when it has been released and the related journey outcome or business metric is observed. A quality, refactor, documentation or planning item counts when it has met its own finish line (item 7). Merged but unreleased work counts as in progress. Commits, laps and lines of code are never reported as progress.
- **Look outward before reporting.** Before any report or "already done?" check, the mission owner and the scribe read the changes from other team members and other remits that touch the same journeys, systems and objectives. A report that cites only the delivery system's own work is flagged as incomplete.
- **Attribute, do not claim.** Each movement on the portfolio view shows its source: the delivery system, a lead's team, or an outside change. This lets the manager see where progress actually came from.

### 2. Progress across areas

**Current state.** M2M has a mission view and a lead view (§10, §12). Nothing rolls them up across remits on a common scale.

**Proposed change.** Add a portfolio view with one row per remit. Each row shows the directive target, the percentage of the way to target, the trend over the last periods, the GPS course and the limiting constraint. Every remit is shown on the same scale. The figures come from the leads' own sources and the business metrics, as described in item 0, and not only from delivery-system missions.

### 3. Ranking importance and separating signal from noise

**Current state.** The comms agent produces intraday, daily, weekly and monthly briefs (§8, §10). The intraday briefs are per lap, which adds volume. Nothing ranks items by importance.

**Proposed change.** Rank by a deterministic rule rather than by agent judgment, for example directive rank × gap to target × urgency. The manager's pages show exceptions only:

- a non-negotiable at risk
- a mission drifting
- a missed commitment
- a block older than a set number of days
- a decision due

Everything else goes to the digest. The ranking rule is visible on the page, so the manager can see why an item is at the top.

### 4. Topics to cover with leads, and accountability for outcomes

**Current state.** The accepted M2M meeting structure (delivered, how, direction, decisions, focus) gives the agenda. There is no generated brief for each lead, and commitments made in the meeting are not carried into the next one.

**Proposed change.** Generate a brief for each lead before each M2M meeting. It opens with the commitments from the last meeting and the status of each, then shows the ranked exceptions for that remit. Commitments agreed in the meeting are recorded in Atlas, so that the next brief checks them. The meeting therefore measures what was promised against what was delivered and what the business result was.

### 5. Leads sending outcomes and objectives to the manager

**Current state.** Only the manager enters missions (`cc mission record`, §13). The PR #5 draft gives leads an escalation format, but leads have no way to propose objectives or report results.

**Proposed change.** Each month, before the M2M meeting, each lead submits proposed objectives and a short report of the results achieved. Each proposed objective names the directive it serves, the target and the expected business effect. The manager accepts or edits them in the meeting. Once accepted, they become the commitments that are tracked. Leads submit in whatever form fits their own structure. Atlas links each objective to the lead's own tracker items, so that results are read from those items (item 0) rather than re-entered. CLI commands such as `cc objective propose` and `cc result report` are an option, not a requirement. They record intent and do not approve delivery.

### 6. Progress or running in place

**Current state.** M2M shows outcome rates before and after (§12). It shows no trend and no ratio of effort to result. The design cannot say whether a remit is progressing or running in place.

**Proposed change.** Add a "running in place" flag for each remit. Raise it, with the reason shown, when any of these holds:

- spend or laps rise while outcomes stay flat
- reverts or rework recur
- the same failure repeats across laps
- the business metric stays flat against its target over the measurement window

These measures use all sources described in item 0, not only delivery-system missions. Show the flag on the portfolio view and in the lead's brief.

### 7. Missions that do not change a journey

**Concern (David).** Not every mission produces a change to a journey. A mission may improve tests, refactor without changing journeys, write documentation, or plan.

**Current state.** §3 requires every story to name the journey outcome it moves, and challenges any story that cannot. §9 drops any ask that has no observed journey outcome. Exit criteria are written as observed journey outcomes (§3). As written, v0.4 would challenge or drop legitimate quality, refactoring, documentation and planning work.

**Proposed change.** Give each mission a kind, and give each kind its own finish line:

- **Journey change:** the journey's outcomes change as intended.
- **Quality:** targets for tests and proofs are met, such as coverage by flow, flake rate and suite speed.
- **Refactor:** a structural target is met, such as a boundary, a dependency or latency.
- **Documentation:** named readers can complete named tasks, and the documents match the running systems.
- **Planning:** the remit lead accepts a decision-ready plan, decomposition or estimate.

For every kind except journey change, the existing journeys act as a regression guard: their outcomes must remain unchanged. Change the challenge rule in §9 from "names a journey outcome" to "names its directive or objective and a finish line appropriate to its kind". M2M counts a non-journey mission as delivered when its finish line is met, and labels it by kind. The manager can then see how effort splits between changing journeys and improving the systems underneath them.

### 8. Two repositories: Compass and Atlas

**Concern (David).** In practice there are two repositories. **Compass** is shared with the team and holds how to build. **Atlas** holds the administrative record: M2M, lead progress, and the mapping of objectives to directives.

**Current state.** v0.4 places Atlas inside L4 Compass, as "the Brain: principles, designs, past decisions" (§2). It lists the scribe as the agent that updates Atlas from decisions (§8). The design has no home for directives' targets, lead objectives, commitments or M2M history, which are the data items 0 to 6 depend on.

**Proposed change.**

- **Compass (shared with the team and all agents):** principles, designs, technical decisions, the rulebook and dotfile checks, flow maps, and remit pages on how to build. Agents read it before building. Changes to principles go through the owners already named for them.
- **Character:** Compass is static, versioned and slow-changing. Atlas is temporal, with every entry dated and organised by period. Technical decisions are kept in Compass, as David confirmed on 2026-12-08.
- **Atlas (management record):** directives with targets and ranks, each lead's objectives and how they map to directives, commitments agreed in M2M, progress and business results read from the leads' own sources (item 0), the running-in-place flags, and the decision log for directives, rights and non-negotiables.
- **Access:** the manager and the remit leads write Atlas. Agents write to it only through code, by posting progress and results against objectives. Agents read the agreed focus from Atlas for the challenge step.
- **The command center** draws its management views (Today, portfolio, lead briefs, M2M, GPS) from Atlas, and its delivery views (Sessions, Ops, proof status) from the delivery record.
- **Correct §2 and §8** so that "Atlas" refers to the management repository, and the build knowledge sits under Compass.

## Recommendation

Give the manager one home page, generated by rule from Atlas and the delivery record, with three bands:

1. **Decide today:** item 1, ranked by the rule in item 3.
2. **Are we moving:** items 0, 2 and 6, as the portfolio view with running-in-place flags. It shows progress towards each directive and objective from every source, with business outcomes and attribution.
3. **Leads:** items 4 and 5, showing commitments made against commitments delivered, the business results, and the next meeting's brief for each lead.

The existing tabs remain as drill-downs behind the home page.

## Response requested

For each numbered item, starting with item 0,, please state whether you agree, what you would change in the proposal, and which sections of `command-center/DESIGN.md` the change would touch. Record the response in a dated answer file in this folder.
