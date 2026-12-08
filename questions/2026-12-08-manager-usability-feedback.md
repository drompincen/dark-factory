# Manager usability feedback from David, 2026-12-08

This file records David's concerns about the usability of the whole system from the manager's seat. It also records Claude's assessment of how design v0.4 answers them, together with the suggestions from 2026-12-07 that have been accepted. Proposed changes follow each concern. The delivery agent is asked to respond to each numbered item in a dated answer file.

## David's feedback

> My concerns are about the usability and intuitiveness of the entire system. Can the owner or manager land on a page where he can see the latest and most important decisions for today? Can the manager see progress across areas? Is there a way to rank importance and separate signal from noise? Can the manager clearly find the important topics to cover with leads, and hold them accountable for outcomes? Can the leads send outcomes and objectives to the manager for tracking? Are we making progress, or running in place?

## Overall assessment

The design is organised around how the agents work: the loop, question routing, five tabs and a CLI. It is not organised around the manager's day. Most of the data the manager needs exists in the record, but no single page answers the questions above. The manager has to assemble the picture from several tabs and CLI commands.

## Items

### 1. A landing page with today's important decisions

**Current state.** The CoS tab shows decisions that have already been made (§10). Proposals waiting in the review window, and when each window closes, are visible only through `cc proposal list` (§13). Releases waiting on a remit owner and escalations from leads have no view.

**Proposed change.** Add a "Today" page as the manager's landing page. It lists only items that need the manager. They are ranked, and each item shows its deadline and what waiting costs. The page covers proposals in the review window, lead escalations past or near their needed-by date, directive or rights changes awaiting the manager's words, and missions stopped by a budget or no-progress rule.

### 2. Progress across areas

**Current state.** M2M has a mission view and a lead view (§10, §12). Nothing rolls them up across remits on a common scale.

**Proposed change.** Add a portfolio view with one row per remit. Each row shows the directive target, the percentage of the way to target, the trend over the last periods, the GPS course and the limiting constraint. Every remit is shown on the same scale.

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

**Proposed change.** Generate a brief for each lead before each M2M meeting. It opens with the commitments from the last meeting and the status of each, then shows the ranked exceptions for that remit. Commitments agreed in the meeting are recorded on the record, so that the next brief checks them. The meeting therefore measures what was promised against what was delivered and what the business result was.

### 5. Leads sending outcomes and objectives to the manager

**Current state.** Only the manager enters missions (`cc mission record`, §13). The PR #5 draft gives leads an escalation format, but leads have no way to propose objectives or report results.

**Proposed change.** Each month, before the M2M meeting, each lead submits proposed objectives and a short report of the results achieved. Each proposed objective names the directive it serves, the target and the expected business effect. The manager accepts or edits them in the meeting. Once accepted, they become the commitments that are tracked. Add CLI commands for this, such as `cc objective propose` and `cc result report`. These commands record intent and do not approve delivery.

### 6. Progress or running in place

**Current state.** M2M shows outcome rates before and after (§12). It shows no trend and no ratio of effort to result. The design cannot say whether a remit is progressing or running in place.

**Proposed change.** Add a "running in place" flag for each remit. Raise it, with the reason shown, when any of these holds:

- spend or laps rise while outcomes stay flat
- reverts or rework recur
- the same failure repeats across laps
- the business metric stays flat against its target over the measurement window

Show the flag on the portfolio view and in the lead's brief.

## Recommendation

Give the manager one home page, generated from the record by rule, with three bands:

1. **Decide today:** item 1, ranked by the rule in item 3.
2. **Are we moving:** items 2 and 6, as the portfolio view with running-in-place flags.
3. **Leads:** items 4 and 5, showing commitments made against commitments delivered, the business results, and the next meeting's brief for each lead.

The existing tabs remain as drill-downs behind the home page.

## Response requested

For each numbered item, please state whether you agree, what you would change in the proposal, and which sections of `command-center/DESIGN.md` the change would touch. Record the response in a dated answer file in this folder.
