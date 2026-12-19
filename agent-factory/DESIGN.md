# Agent factory: release on demonstrated proficiency

2026-12-19 · Proposed

## Summary

The agent factory releases a persona, not a model. A persona (scope) is bound to tasks within journeys (work) and to policies and procedures (how). It earns autonomy one task at a time by passing evaluations against ground truth (proficiency), and it keeps that autonomy only while production measurements stay above a floor (leash). The evaluation service, a customised Braintrust deployment, is the only component allowed to move a persona up the release ladder, and it may do so only with the accountable owner's signature. The mockups show each of the five pieces and the manager dashboard: [`agent-factory.html`](../agent-factory.html) ([live page](https://drompincen.github.io/dark-factory/agent-factory.html)).

## The five pieces and how they connect

| Piece | Repository or service | Authored by | What it produces |
|---|---|---|---|
| Scope | Persona repo | Remit lead (accountable owner) | Signed persona: purpose, responsibilities per task, authority (tools, scopes, limits, data classes), escalation targets, required proficiency per task |
| Work | Journey and task catalogue (Compass journey folders) | Remit lead with SMEs | Task contracts: inputs, outputs, preconditions, reversibility class, human baseline, ground truth source |
| How | Policy and procedure repo | SMEs, reviewed by Compliance, approved by owner | Clauses, SOP steps, worked examples and counter-examples, each bound to agent context, an eval scorer, a runtime guard, or a combination |
| Proficiency | Evaluation service (customised Braintrust) | Factory and QA | Certification records against sealed holdouts and production samples |
| Leash | Oversight and control plane | Ops, overseen by owner | Autonomy level per persona and task, guards, approval queues, drift monitors, demotion, kill switch, audit trail |

The link that makes the system controllable is the policy clause. Each clause the humans write is compiled into up to three artefacts: text in the agent's context, a scorer in the evaluation service, and a guard in the runtime. A clause with neither scorer nor guard is advisory and earns no proficiency credit. Policy coverage (clauses with a binding, divided by all clauses) is therefore a first-class metric on the dashboard.

## How the evaluation service controls release

**The certified unit.** Certification attaches to a pinned combination: persona version, task set version, policy bundle version, model and prompt pin, and tool or CLI versions. A change to any element invalidates the record for the affected tasks and queues a regression run. The agent keeps its current level on the old combination until the new one passes, and the switch is atomic.

**Ground truth.** Three provenances are tracked on every case.

- *Collected*: historical human work with known outcomes (QA-audited cases, settled transfers, exception logs). This is the strongest evidence because the outcome is real.
- *Fabricated*: generated cases for rare events, edge conditions and policy changes that history does not yet contain. They are useful but carry the risk of self-confirmation when the same model family generates the case, performs the task and judges it. Rules: an SME validates a sample of every fabricated batch; fabricated cases are capped at a share of the holdout (25% in the mockup); and fabricated evidence alone can never support a promotion above L2.
- *Adversarial*: forgeries, prompt injection in documents, contradictory records. These carry zero-tolerance scorers.

**Three sets.** A practice set is open to builders and the agent. A sealed holdout is visible only to the evaluation service and is rotated before it ages out (90 days in the mockup). A production sample is drawn from live work once the agent acts, and reviewers label it.

**Scorers derived from policy.** Code checks for exact contract outcomes, lookups for facts, rubric-based LLM judges for qualities such as clarity, trace checks for procedure order, and metrics for cost and latency. Every scorer carries the id of the clause it tests. LLM judges are themselves calibrated against SME labels, and the agreement score is a gate criterion.

**The release ladder.** Levels apply per persona and task, not per agent.

| Level | Behaviour | Exit criterion |
|---|---|---|
| L0 Draft | Practice set only | Practice score at target |
| L1 Shadow | Runs beside humans on live cases; output compared, never applied | Sealed holdout pass, signed by owner |
| L2 Supervised | Acts; a human approves every action | Approval-unchanged rate over a window with minimum n |
| L3 Sampled | Acts alone; a fixed share is reviewed after the fact; irreversible steps stay gated | Production sample at or above human baseline |
| L4 Autonomous | Spot checks and drift monitors only | Quarterly recertification on a fresh holdout |

Irreversible tasks carry a ceiling set in the persona (the transfer instruction is capped at L2 in the example), so a release gate and a close gate stay human regardless of score.

**Continuous control.** Online scoring on the production sample is compared with the certified score. A breach of the demotion floor moves the task down one level automatically, notifies the owner and adds the failing cases to the practice set. Every approval, edit and rejection in an approval queue is a label, so oversight work also produces ground truth.

**What Braintrust supplies and what must be built.** Braintrust provides datasets, experiments, scorers, logs with online scoring, human review queues and CI integration. The factory adds provenance tags and holdout sealing with access control outside the builders' reach; the certified unit pinned to each experiment; clause ids on scorers and a coverage report; the mapping from score breaches to leash actions; reviewer calibration; and the signed certification record written to Atlas. The Proficiency screen in the mockups lays this out as a table.

## Fit with the existing setup

Personas, journeys, task contracts and policies are static definitions and belong in Compass, next to the journey folders that already live there. Certification records, production scores, demotions and incidents are temporal and belong in Atlas, with the summary signal in the command center's DuckDB so the dashboard and M2M can roll agent outcomes up to directives. The software factory supplies the CLIs and services that personas are authorised to call, and a tool version change is one of the events that triggers recertification.

## What is missing

In order of how soon each will block a release:

1. **Tool and CLI registry (with what).** Personas reference tools by risk class and scope. Without a registry there is no basis for authority or for guards.
2. **Ground truth governance.** Who owns labels, how holdouts are sealed and rotated, how PII is handled in evaluation data, how fabricated cases are validated, and how inter-rater agreement is measured.
3. **Agent identity and credentials.** A service identity per persona version, tokens scoped by autonomy level, and single-action revocation. The leash cannot be enforced without it.
4. **Runtime and orchestration.** Where agents run, how a journey passes work between personas and humans, retries, timeouts, and what happens to a case in flight when a persona is demoted or paused.
5. **Journey-level evaluation.** Task scores can all pass while the end-to-end outcome fails. A replay of closed cases scored on the business outcome is needed alongside task certification.
6. **Incident and feedback loop.** A defined path from override, complaint or incident to labelled cases, a freeze of the affected level, and a review.
7. **Value ledger.** Cost and outcome per task against the human baseline, including review time, which tends to become the largest cost line at L2.
8. **Reviewer capacity.** L2 means a human approves every action. The approval queues need named reviewers, service levels and a staffing model, or promotion stalls at L2.
9. **Model risk and regulatory evidence.** In a regulated business the certification record, audit trail and change history are likely to be requested as model risk evidence. Their retention and format should be settled with Compliance before the first L3 promotion.
10. **Retirement.** How a persona or task is withdrawn, what happens to its credentials, and how its ground truth is archived.

## Decisions needed

Three choices shape the design and are the owner's to make.

- Whether the agent factory has its own control plane or runs as a new mission kind in the delivery system. The mockups assume its own control plane, overseen through the command center.
- Who signs promotions: the remit lead as accountable owner (assumed in the mockups), or a separate functional owner per journey.
- Who owns the sealed holdouts: QA (assumed), the remit lead, or a separate evaluation team. Builders must not be able to read them in any case.

## Assumptions in the mockups

The worked example is the non-ACAT transfer journey for RIA client moves, reused from the earlier transfer agents page. All figures are illustrative. Persona and policy names are invented for the mockup.
