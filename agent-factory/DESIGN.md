# Agent factory: release on demonstrated proficiency

2026-12-19 · Proposed

## Summary

The agent factory releases a persona, not a model. A persona (scope) is bound to tasks within journeys (work) and to policies and procedures (how). It earns autonomy one task at a time by passing evaluations against ground truth (proficiency), and it keeps that autonomy only while production measurements stay above a floor (leash). The evaluation service, a customised Braintrust deployment, produces certification evidence. The remit lead approves a promotion for an exact task and release bundle; the leash verifies the decision and is the only component that activates, narrows or revokes live execution authority. The mockups show each of the five pieces and the manager dashboard: [`agent-factory.html`](../agent-factory.html) ([live page](https://drompincen.github.io/dark-factory/agent-factory.html)).

## The five pieces and how they connect

| Piece | Repository or service | Authored by | What it produces |
|---|---|---|---|
| Scope | Persona repo | Remit lead (accountable owner) | Signed persona: purpose, responsibilities per task, authority (tools, scopes, limits, data classes), escalation targets, required proficiency per task |
| Work | Journey and task catalogue (Compass journey folders) | Remit lead with SMEs | Task contracts: inputs, outputs, preconditions, reversibility class, human baseline, ground truth source |
| How | Policy and procedure repo | SMEs, reviewed by Compliance, approved by owner | Clauses, SOP steps, worked examples and counter-examples, each bound to agent context, an eval scorer, a runtime guard, or a combination |
| Proficiency | Evaluation service (customised Braintrust) | Factory and QA | Certification records against sealed holdouts and production samples |
| Leash | Oversight and control plane | Ops, overseen by owner | Autonomy level per persona and task, guards, approval queues, drift monitors, demotion, kill switch, audit trail |

The link that makes the system controllable is the policy clause. Each clause the humans write is compiled into up to three artefacts: text in the agent's context, a scorer in the evaluation service, and a guard in the runtime. Policy authors explicitly classify clauses as mandatory or advisory. A mandatory clause without the required binding blocks promotion for the affected task; it does not become advisory. Report tested coverage (applicable mandatory clauses with a passing check) separately from enforcement coverage (clauses requiring live enforcement with a verified guard or human gate), with critical gaps listed first. For PP-112 §5, preventing closure while a fraud flag is open and proving timely escalation are separate controls.

A proposed extension, not yet accepted, defines the journey and task vocabulary and the envelope that carries evaluation evidence: [`STANDARD.md`](STANDARD.md).

## How the evaluation service controls release

**The certified unit.** Certification attaches to a pinned combination: persona version, task set version, policy bundle version, model and prompt pin, and tool or CLI versions. A change to any element invalidates the record for the affected tasks and queues a regression run. For a routine upgrade, the old combination may continue only while its certificate, policy and execution authority remain valid. At the effective time of a mandatory policy change, suspend affected actions that cannot comply under the active bundle and route them to a human. Switch bundles atomically; never grandfather a revoked action.

**Ground truth.** Three provenances are tracked on every case.

- *Collected*: historical human work with known outcomes (QA-audited cases, settled transfers, exception logs). This is the strongest evidence because the outcome is real.
- *Fabricated*: generated cases for rare events, edge conditions and policy changes that history does not yet contain. They are useful but carry the risk of self-confirmation when the same model family generates the case, performs the task and judges it. Rules: an SME validates a sample of every fabricated batch; fabricated cases are capped at a share of the holdout (25% in the mockup); and fabricated evidence alone can never support a promotion above L2.
- *Adversarial*: forgeries, prompt injection in documents, contradictory records. These carry zero-tolerance scorers.

**Three sets.** A practice set is open to builders and the agent. A sealed holdout is visible only to the evaluation service and is rotated before it ages out (90 days in the mockup). A production sample is drawn from live work once the agent acts and is labelled by independent adjudication, not by the approvers who handled the case.

**Scorers derived from policy.** Code checks for exact contract outcomes, lookups for facts, rubric-based LLM judges for qualities such as clarity, trace checks for procedure order, and metrics for cost and latency. Every scorer carries the id of the clause it tests. LLM judges are themselves calibrated against SME labels, and the agreement score is a gate criterion.

**The release ladder.** Levels apply per persona and task, not per agent.

| Level | Behaviour | Evidence required to enter |
|---|---|---|
| L0 Draft | Practice set only | Registered task and draft scope |
| L1 Shadow | Runs beside humans on live cases; no business effects | Practice threshold met; approved read scope and shadow isolation verified |
| L2 Supervised | A human approves each action before it takes effect | Sealed holdout pass with no critical errors and a verified approval path |
| L3 Sampled | Permitted actions run alone; a share is reviewed after the fact; irreversible steps stay gated | Independent labels on L2 production proposals, measured before human edits, meet the task's baseline margin and critical-error gate |
| L4 Autonomous | Spot checks and drift monitors; permanent human gates still apply | L3 production outcomes meet the task's thresholds and journey replay passes; retain authority through periodic recertification |

Every upward transition requires the remit lead's signature on the exact version bundle, task, requested level and evidence record. Define the eligible population, baseline cohort, observation window, minimum sample, acceptable margin and critical-error veto before evaluating. Insufficient evidence is not a pass. Approval-unchanged rate measures reviewer workload and agreement; it is not an independently established correctness rate. CR-0417's 96.4% holdout, 96.6% human baseline and 97.8% approval-unchanged rate do not substitute for independent L2 evidence.

Irreversible tasks carry a ceiling set in the persona (the transfer instruction is capped at L2 in the example), so a release gate and a close gate stay human regardless of score.

**Continuous control.** Online scoring on the production sample is compared with the certified score. A sustained quality breach can demote the task; a critical incident or revoked policy pauses the affected actions immediately and routes them to a human. Record the affected cases, containment and recovery decision. At the point of each action, the leash checks the active authority, current policy, case state and any required approval. Bind approvals to the exact action, case revision and release bundle; if any changes, the action must be reviewed again. If current authority cannot be verified, do not execute. For an already dispatched action with an uncertain outcome, reconcile with the target before retrying. Approval, edit and rejection are feedback; they become evaluation labels only after independent adjudication and leakage checks.

**What Braintrust supplies and what must be built.** Braintrust provides datasets, experiments, scorers, logs with online scoring, human review queues and CI integration. The factory adds provenance tags and holdout sealing with access control outside the builders' reach; the certified unit pinned to each experiment; clause ids on scorers and a coverage report; the mapping from score breaches to leash actions; reviewer calibration; and the signed certification record written to Atlas. The Proficiency screen in the mockups lays this out as a table. Keep evaluation, authorization and reporting separate: QA controls holdouts; the remit lead owns business risk and approves promotion; the leash enforces live authority and can narrow it without waiting for approval. Reinstatement requires a fresh decision for the affected scope.

## Boundary checks before enabling autonomous actions

| Failure to test | Required result |
|---|---|
| Stale approval or policy changes while work is queued | Recheck at dispatch against the current authority and the exact task, action and case revision. Reject a stale approval; a lower level cannot inherit a higher level's permission. |
| The external system times out after accepting a request | Record the outcome as unknown and reconcile by action ID before retry. Use a stable idempotency key when the target supports it; otherwise require a human decision rather than assuming a timeout means no effect. |
| Overall quality passes but one high-risk cohort has too little evidence | Leave that cohort at the last supported level or route to a human. Separate severity and cohort from the aggregate score; zero observed critical errors is a veto check, not proof of zero risk. |
| A mandatory guard or independent evaluation evidence is unavailable | Missing execution controls block the affected action. Missing evidence blocks promotion; it cannot be waived by an attractive aggregate score. |

The registry must describe each tool operation, not just each tool: permitted actions, resources, data class, side effects and approval requirements. For example, drafting a client message and sending it are different actions even if they share a tool. Agents do not hold credentials that bypass the leash.

## Fit with the existing setup

Personas, journeys, task contracts and policies are static definitions and belong in Compass, next to the journey folders that already live there. Certification records, production scores, demotions and incidents are temporal and belong in Atlas, with the summary signal in the command center's DuckDB so the dashboard and M2M can roll agent outcomes up to directives. The agent factory's runtime control plane is separate from delivery missions. Command Center displays its status, Atlas records the dated decisions, and DuckDB projects summaries; none of those views grants tool access. The software factory supplies the CLIs and services that personas are authorised to call, and a tool version change is one of the events that triggers recertification.

## What is missing

In order of how soon each will block a release:

1. **Tool and CLI registry (with what).** Personas reference tools by risk class and scope. Without a registry there is no basis for authority or for guards.
2. **Ground truth governance.** Who owns labels, how holdouts are sealed and rotated, how PII is handled in evaluation data, how fabricated cases are validated, and how inter-rater agreement is measured.
3. **Agent identity and credentials.** A service identity per persona version, tokens scoped by autonomy level, and single-action revocation. The leash cannot be enforced without it.
4. **Runtime and orchestration.** Where agents run, how a journey passes work between personas and humans, retries, timeouts, and what happens to a case in flight when a persona is demoted or paused.
5. **Journey-level evaluation.** Task scores can all pass while the end-to-end outcome fails. Replay closed cases and selected cross-task failures alongside task certification. Acceptance example: a document is verified, then a fraud flag arrives before transfer dispatch. Even with task scores above target and an earlier approval, dispatch is blocked, the case is routed to a human, and the decision and evidence are recorded in Atlas.
6. **Incident and feedback loop.** A defined path from override, complaint or incident to labelled cases, a freeze of the affected level, and a review.
7. **Value ledger.** Cost and outcome per task against the human baseline, including review time, which tends to become the largest cost line at L2.
8. **Reviewer capacity.** L2 means a human approves every action. The approval queues need named reviewers, service levels and a staffing model, or promotion stalls at L2.
9. **Model risk and regulatory evidence.** In a regulated business the certification record, audit trail and change history are likely to be requested as model risk evidence. Their retention and format should be settled with Compliance before the first L3 promotion.
10. **Retirement.** How a persona or task is withdrawn, what happens to its credentials, and how its ground truth is archived.

## Decisions proposed for owner review

- Run the leash as a separate runtime control plane, visible through Command Center. Use delivery missions to build or change it, not to authorize live business actions.
- Have the accountable remit lead sign each promotion. For a cross-remit journey, name the accountable journey owner for outcome evidence without replacing the affected remit lead's approval.
- Have independent QA own the sealed holdouts and label adjudication. Builders cannot read live holdouts, and cases shown to builders are excluded from future sealed sets.

## Assumptions in the mockups

The worked example is the non-ACAT transfer journey for RIA client moves, reused from the earlier transfer agents page. All figures are illustrative. Persona and policy names are invented for the mockup.
