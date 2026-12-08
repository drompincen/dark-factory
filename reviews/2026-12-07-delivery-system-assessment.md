# Delivery System v0.4: Assessment and Proposed Changes

Date: 2026-12-07. Prepared by Claude at David's request. The working copy is a Claude Doc: https://claude.ai/artifact/P5q5ME97aLwY5vRXeupQRj

Scope: `command-center/DESIGN.md` (v0.4) and `INDEX.md` on main, the open questions in PR #5, and the unmerged v0.3.1 material on branch `add-proof-driven-delivery-system`, which is used for comparison. Five reviews ran in parallel, each from one angle: governance and controls, technical architecture, operating model and roles, risk and failure modes, and economics and adoption. Their findings were then combined, with duplicates merged. The answers to the PR #5 questions are in [questions/2026-12-07-answers.md](../questions/2026-12-07-answers.md).

## Overall assessment

The concept is sound. Its central idea is that ground truth is an outcome observed through each system's own interface and bound to one feature. That makes the proofs machine-checkable, and a failed check points to one place. The proof ladder runs cheap spotlight proofs before scarce test-track time, so spend follows the bottleneck. Answers are released by deterministic code, not by model judgment. These three elements are the design's strongest points.

This assessment takes the operating premise as given. Agents work only on the test track and iterate there until the success criteria are met. Nothing reaches production unless the remit owner releases it. Under that premise, the release decision is only as good as four things:

- how faithfully the test track represents production
- how sound and tamper-resistant the success criteria are
- when iteration stops
- what evidence the remit owner receives

v0.4 does not specify any of the four sufficiently. It also drops detail on them that v0.3.1 already had:

- protected paths for frozen proofs and pipeline configuration
- per-item budgets
- a version manifest for each rung
- test-track reset and flake rules
- a phased rollout with gates

One point in the design is right and should not change. Agents push to the test track without waiting for a human. The track exists for experimentation, and a human gate before each push would add delay without reducing risk. The track is kept safe by how it is built: it is separated from production data, credentials and networks. None of the findings below adds a human step before a push to the track.

The priority findings follow the four questions above. The secondary findings cover routing, roles, adoption and assurance. A separate section covers how the manager works with remit leads to keep delivery aligned with directives.

None of the findings requires rethinking the concept. Most can be closed by restoring v0.3.1 material and resolving the open questions in PR #5.

## Priority findings

| # | Flaw | Proposed change | Rationale | Severity |
| --- | --- | --- | --- | --- |
| 1 | **Test-track fidelity is unspecified.** §7 defines two tracks: the spotlight, which is one system plus stubs, and the test track, which runs all systems together. It does not say how either is kept faithful to production. Nothing covers configuration and schema parity, seeded data and reset to a baseline, stub drift against the real systems, or flaky proofs. A journey spans six systems, and nothing ensures that the track proves the exact combination of versions that will be released. v0.3.1 had a version manifest, baseline reset and stub-drift tracking. | Run a versioned release manifest on the test track. It records the commit of every system the change touches, and it is what the remit owner releases. Require production-equivalent configuration and schema. Reset the track to a seeded synthetic baseline on every lease. Check stubs against the real systems' contracts on a schedule, and record the date of the last check. Quarantine flaky proofs, and never count a pass on re-run as green. | A pass is worth only as much as the track resembles production. Without parity, the remit owner releases on evidence gathered from a different system. | High |
| 2 | **Agents can shape the success criteria.** The mission owner writes contracts and promotes dotfile checks, and the scribe updates Atlas (§8). The design does not say who writes the holdout or the observation rules. Feeding holdout failures back as lessons gradually exposes the hidden scenarios (§9). An agent that iterates until the criteria pass is under direct pressure to weaken them. | Make NNs, observation rules, exit criteria, the holdout and dotfile checks read-only to the mission crew. This is a property of the track and its record, not a human step, and agents still push code to the track freely. Log any change to the criteria that an agent proposes, and list it in the evidence pack, so that at release the remit owner sees both what was measured and what was altered. Have a role outside the mission crew write the holdout. Keep the holdout in a separate repository with separate credentials, limit its feedback to pass or fail plus the feature, and rotate scenarios once they are disclosed. | If the criteria can move, iterating until they pass proves nothing. Correct delivery against the wrong criteria is the failure the evidence is least likely to show. | High |
| 3 | **Iteration has no stop rule.** The loop repeats "until the exit criteria are observed" (§9). It has no budget, no limit on laps or track hours, and no test of whether laps are still making progress. Cost is listed as unproven (§15e). | Give every mission a budget in compute, laps and track hours. Add a no-progress rule, for example a set number of laps with no new outcome passing. When either limit is reached, iteration stops and the case goes to the remit owner with a diagnosis. Stop as well if laps start passing because proofs were changed rather than code. | An open-ended loop is an open-ended spend, and the pressure to game the criteria grows with every lap. | High |
| 4 | **The evidence the remit owner receives is not defined.** §8 says only that the remit owner accepts or rejects the evidence pack. The design does not say what the pack contains, how its contents are protected from later change, or how it is bound to what is released. In one simulation check (K20), a direct record edit removed the O1 to O6 exit criterion without being filed. PNG shots carry no stamp of the build or data state they show, and their verdicts varied by checker (G-11). | Define the contents of the pack: (a) the release manifest; (b) each outcome as observed through its system's interface; (c) the holdout pass rate and how fresh the holdout is; (d) the track fidelity statement; (e) what the proofs do not cover (§15d); (f) each irreversible effect, such as a payment capture or a sent email, with how it is undone; (g) the lap history, including reverted attempts and any changed proofs; and (h) the cost. Stamp every shot with the manifest and the data seed. Make the record append-only, so that the pack cannot be altered after acceptance. | The remit owner's release is the single human control in the design. It is only as sound as the evidence behind it, and that evidence must be complete, fixed and traceable. | High |

## Secondary findings

| # | Flaw | Proposed change | Rationale | Severity |
| --- | --- | --- | --- | --- |
| 5 | **Silence counts as approval, and released answers become permanent precedent.** These answers shape what agents build on the track. The review window has no set length (§11.6), and NN and decision-rights topics are not excluded. In G-12, a wrong answer spread through the record and could not be reopened. | Set the length of the review window, and require proof that each proposal was delivered. Flag any answer released by silence on an NN, exit-criteria, spend or decision-rights topic, and list it in the evidence pack. Iteration continues, and the remit owner reviews those answers at release. Add a revoke action that reopens every question and check derived from a bad answer. Adopt the system, feature and topic matching rule in the PR #5 draft. | A wrong answer that cannot be withdrawn steers iteration toward the wrong target. | High |
| 6 | **David's role and the remit owner's capacity are undefined.** David blocks CoS proposals and records missions (§11, §13), but he is not in the §8 role table, and PC9 contradicts §11. The remit owner's review load has no bound. The simulation used a scripted stand-in for the remit owner, and no delegate covers an absence. | Define David's role and its decision classes in §8, and correct PC9. Name a delegate for each remit owner. Cap the number of missions per remit owner, and add "waiting on the remit owner" to M2M as a measured constraint. | All release authority rests with one person per remit. That works only if that person has the time and the cover to review the evidence properly. | Medium-High |
| 7 | **There is no adoption path, and M2M is not investment-grade.** The design names no pilot and sets no entry, exit or kill criteria. M2M reports outcomes but not lead time, throughput, unit cost or a baseline (§12, §15g). | Name one low-risk pilot journey that excludes payments. Set its gates in proven items, and state explicit kill criteria. Add flow, quality and unit-cost metrics to M2M, and run a blind comparison against a conventional team. | Outcome movement without a cost and speed baseline cannot justify the investment. | Medium-High |
| 8 | **The test track has no security or data-handling model.** Agents on the track read untrusted text and commit to shared stores. | Isolate the track from production networks and credentials. Run secret and dependency scanning as dotfile checks. Treat issue text and data as untrusted input. Use synthetic data only, redact shots, and log every access to the holdout. | Agents with commit rights are an attack surface. One leaked holdout silently voids the main proof. | Medium |
| 9 | **The evidence base cannot show the principal risk.** Rule-based workers do not game proofs, and the simulation scripted the remit owner. PC9 to PC11 hold partly by construction. The current routing path has not been simulated (§15). | Before a pilot, red-team with real LLM agents that are rewarded for passing proofs. Have the controls tested by a party that did not design them. Label all PC results "simulated". | Current confidence comes from a test bed that cannot produce criteria gaming or holdout leakage. | Medium |
| 10 | **Git is asserted as the queue, lock and message bus without safeguards.** v0.4 drops the v0.3.1 coordination rules. The review window needs a timer, which git cannot provide. | Restore the v0.3.1 rules: no force-push, one file per question, and a generated board. Make the CLI the single signed writer, and add a timer service. Load-test with concurrent missions. | Concurrent missions are the business case, and that is where contention will appear first. | Medium |
| 11 | **No one owns the test track.** The design names no owner for the tracks, the stubs, the holdout infrastructure or the agent role definitions. It does not say what today's engineering and QA staff will do. | Establish a human platform and harness team, as v0.3.1 had, accountable for track fidelity (finding 1). Publish a transition plan for existing roles. | Proof infrastructure without an owner drifts from production, and track fidelity is what every release rests on. | Medium |
| 12 | **Residual risk is understated.** The design accepts that defects the proofs miss will reach production (§15d). It reports 23 simulated customers harmed, yet it records PC3 ("no customer is hurt in prod") as passed. | Restate PC3 as a measured limit. Have the evidence pack propose guardrails for the remit owner's rollout, such as staged exposure and halt conditions tied to each NN. | The remit owner should release knowing the residual risk, not believing it to be zero. | Low-Medium |

## Working with remit leads

Remit leads are accountable for progress, and the manager works with them through mark to market (M2M). The M2M meeting has three jobs:

- review what each lead's remit has delivered
- verify that the delivered work is producing good business outcomes
- agree what the lead should focus on this month and this quarter

This section assesses M2M against all three.

**Where M2M is defined.** v0.4 places M2M in three places:

- §10 defines it as the progress tab, with intraday briefs, daily digests, and weekly and monthly views at mission and lead level.
- §12 defines its content: journey outcome rates before and after, the business lead indicator, NN violations and the limiting constraint.
- `command-center.html` shows it next to the GPS direction view.

The PR #5 lead draft makes the M2M lead view the page that the manager and the lead read together. The unmerged v0.3.1 branch adds operating detail that v0.4 lost. There, the weekly M2M compared objectives with items confirmed and set the next period's objectives, within a cadence of daily unblocking, weekly M2M, a monthly constraint review and a quarterly North Star refresh. The agents' challenge step also checked every ask against the current M2M objectives (`proof-driven-delivery-system.txt` §3, §9, §11).

**What it already does well.** M2M measures delivery in observed journey outcomes and a business indicator, not in activity. It also names the constraint that limits flow. GPS answers the direction question beside it. Together on a lead view, the two give the meeting the right page to work from.

**What it needs to work as the alignment mechanism.** In v0.4, M2M is a backward-looking report. It records what moved, but it does not record what was committed, and it does not carry forward what was agreed. The findings below set out what each side of the meeting needs.

**Proposed structure of the monthly M2M meeting with each lead, generated from the record:**

1. **Delivered:** the period's commitments against outcomes released and observed in production. This item also covers the business results of work released in earlier periods, measured against the expected effect and the directive's target.
2. **How:** flow (lead time and items released), first-pass rate, spend against budget, and the limiting constraint.
3. **Direction:** the GPS course for each mission, and any drift or untraced work.
4. **Decisions:** open escalations past their needed-by date, and proposed rights changes.
5. **Focus:** the ranked objectives for the next month, checked against the quarter's directives and recorded as the lead's commitment.

Every quarter, the manager resets directives, targets and ranks for all leads.

| # | Flaw | Proposed change | Rationale | Severity |
| --- | --- | --- | --- | --- |
| 13 | **Delivered: M2M shows movement but not delivery against commitment.** §12 reports outcome rates before and after, but not what the lead committed to for the period. It shows no lead time, items released, first-pass rate or spend. In runs 4 and 5 the brief was stale (G-13), and the baselines are synthetic (§15g). v0.3.1 compared objectives with items confirmed. | Show the period's commitments against outcomes that the remit owner released and that were observed in production. Count track-passed work as in progress, not as delivered. Add flow, quality and spend for each lead. Generate the view by code from the record, as the PR #5 draft proposes. | The manager can hold a lead to account only against what the lead committed to, measured on what actually shipped. | High |
| 14 | **Focus: the meeting's output is neither recorded nor used.** v0.4 has no field for the next period's objectives. The challenge step in §9 checks only that an observed journey outcome exists, not whether it fits the current focus. v0.3.1 set next week's objectives in M2M, and its challenge step checked every ask against them. | Record the agreed month and quarter focus for each lead as ranked objectives on the record. Restore the v0.3.1 challenge check, so that every ask is tested against the current focus. Have the DS-CoS sequence track time and builders by that rank. | If agents do not read what the meeting decided, the meeting does not steer delivery. | High |
| 15 | **Directives are statements of intent, not targets.** DIR-7 reads "grow repeat purchases from new pet parents" (§3), with no metric, target, horizon or relative priority. | Give each directive a metric, a target, a horizon, a rank and an owning lead, and reset them quarterly. Report M2M against those targets. | Focus cannot be ranked, and delivery cannot be judged, against an objective that has no measure. | High |
| 16 | **Drift is visible only at acceptance.** The DS-CoS agent keeps missions aligned (§8), and the lead sees alignment mainly when accepting the evidence pack. The GPS states have no defined rule (§12). | Trace every commit to a story, every story to an outcome and every outcome to a directive. Compute the GPS course from that trace by a set rule, and flag a mission when untraced or off-focus work passes a threshold. Bring drift into the Direction item of the meeting. | Drift found at acceptance has already spent the budget. Drift found in the meeting can still be corrected cheaply. | Medium-High |
| 17 | **The lead's escalation path runs through the agent queue.** In v0.4, a question reaches the manager only as a CoS proposal, and that proposal is released if he stays silent (§11). The PR #5 draft adds an escalation format, but its open question 5 leaves open whether silence can change rights or an NN. | Send lead escalations directly to the manager, and never release them by silence. Bring escalations past their needed-by date into the Decisions item of the next meeting. Change directives, NNs and rights only in the manager's own words. | Progress stalls or drifts when the accountable lead cannot get a decision on time and on the record. | Medium-High |
| 18 | **Cross-remit work has no owner.** A journey crosses systems (§4) that may sit in different remits, and no rule says which lead decides. | Assign each system to one owning remit. Require a recorded contract between leads for any cross-remit change. Raise conflicts in the meeting or by escalation. | Leads cannot be accountable for their remit if another remit's missions can change its systems unilaterally. | Medium |
| 19 | **Business results: delivery is not linked to a measured business result.** A mission exits when its journey outcomes are observed, the NNs pass, the remit owner accepts and production is observed (§3). That exit records completion, not business value. §12 tracks only a lead indicator: for J1, members rewarded, not repeat purchase. The design sets no expected effect, no measurement window after release, no baseline or control that would attribute a change to the work, and no consequence when the business result does not move. | Have each mission state its expected effect on the directive's metric and the window for measuring it. Measure the effect after release against a baseline. Where possible, use a holdback group or the staged exposure the remit owner already controls, so that the change can be attributed. Have M2M report the results of earlier releases as they mature, against what was expected. Make a miss trigger a recorded decision: iterate, revise the directive's hypothesis, or retire the line of work. | Correct work that ships but does not move the business is the costliest kind of success. The meeting must be able to tell the difference and hold the lead to the result, not only to the delivery. | High |

**Does the PR #5 decision-rights proposal settle this?** Partly. It settles what a lead decides alone, what needs sign-off and what is inform-only. It also sets an escalation format and a review loop computed from the record, and it makes the M2M lead view the shared page. It does not define what that page must show for delivered work (13) or for focus (14). It does not cover directive targets (15), measuring drift while work is under way (16), or ownership across remits (18). Its open question 5, on whether silence can change rights or an NN, should be settled as no. The proposal should be approved together with findings 13 to 19.

## Recommended sequence

1. **Specify the track.** Set the fidelity rules, the manifest, and the reset and flake policy, and name the track owner (findings 1 and 11). Most of this can be restored from v0.3.1.
2. **Protect the criteria and bound the loop.** Make the criteria read-only to agents, separate the holdout, and set budgets and no-progress stop rules (findings 2 and 3).
3. **Define the release decision and the M2M meeting.** Findings 4 to 6 and 13 to 19 cover this step.
   - Specify the evidence pack and its append-only record.
   - Define David's role and name a delegate for each remit owner.
   - Answer the questions in PR #5.
   - Define the M2M meeting: delivered work against commitment, and a focus that is recorded and used by agents.
   - Give each directive a target and a rank, define the GPS drift rule, and set the escalation path.
4. **Test independently.** Red-team with real agents, secure the track, and have the controls reviewed outside the design team (findings 8 and 9).
5. **Pilot.** Run one low-risk journey under a budget and kill criteria, and measure it against a conventional baseline (finding 7).

## Notes on method

Each finding cites the part of DESIGN.md, INDEX.md, PR #5 or the v0.3.1 branch that it rests on. Comparisons with v0.3.1 were checked against `delivery-system/proof-driven-delivery-system.txt` on that branch, including the version manifest, the protected paths, the budgets and the four rollout phases. This review proposes changes but does not make them: no design file is modified.
