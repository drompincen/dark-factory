# Agent factory: release on demonstrated proficiency

2026-12-19, revised 2026-12-31 · Proposed

## Summary

The agent factory is where a company keeps the parts of its agents that outlast any one model or tool: roles, procedures, tool access, tests of proficiency, the handling of exceptions, and oversight. Models and agent software will be replaced. These six parts are kept, and each new model is put to work inside them.

The factory therefore releases a persona, not a model. A persona (scope, shown as a role in the figures) is bound to tasks within journeys (work) and to policies and procedures (how). It earns autonomy one task at a time by passing evaluations against ground truth (proficiency), and it keeps that autonomy only while production measurements stay above a floor (leash). The evaluation service, a customised Braintrust deployment, produces certification evidence. The remit lead approves a promotion for an exact task and release bundle; the leash verifies the decision and is the only component that activates, narrows or revokes live execution authority.

One car insurance claim is used as the example throughout. Insurance is only an example: the same six parts apply to a tester in an engineering group or a payments team in a bank.

## Why hard-coded agents do not last

A traditional agent is hard-coded. Skills, scripts and a harness are wired around the model, and they decide how it works.

![A traditional agent: skills, scripts and a harness wired around an old model](images/01-hard-coded-agent.png)

*Figure 1. A traditional agent. The wiring around the model decides how the work is done.*

This causes three problems.

- **The wiring limits the model.** Scripts written to make up for an older model's weaknesses still apply when a better model arrives, so the improvement does not reach the result. Moving the procedures out of the code helps, but any script that remains still limits the result.
- **Changes have side effects.** A script altered for one kind of claim can break another. It is like a blanket that is too small: cover the feet, and the head is left out.
- **Maintenance needs engineers.** The business rules are inside the code, so a change to a claims rule becomes an engineering task.

![A blanket made of scripts and skills covers the agent's feet but leaves its head out](images/02-small-blanket.png)

*Figure 2. The small blanket. A change that fixes one case uncovers another.*

The model makers give similar advice. OpenAI recommends asking of each standing instruction [whether it is still needed](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) when a new model is adopted. Anthropic recommends re-examining the harness with each new model and [removing the pieces that no longer help](https://anthropic.com/engineering/harness-design-long-running-apps). Neither says to discard every skill. The conclusion drawn here is that instructions written for one model are a poor place for long-term investment.

The software that runs agents is also available from others and will keep changing. The factory uses it and does not compete with it.

## What outlasts the next model

![The factory taken apart: the assembly line above, people handling exceptions and oversight in the middle, and roles, procedures, tool access and proficiency below](images/03-six-parts.png)

*Figure 3. The factory taken apart. Agents work on the assembly line, people handle exceptions and oversight, and the ground floor prepares each agent for work. The line is shown with five of the claim's seven steps.*

| Part | Question it answers | In the claim | Where it sits in this design |
|---|---|---|---|
| Roles and responsibilities | Who does what, and who is accountable? | The Damage Assessor estimates repairs and never approves payment | Scope: persona repo |
| Policies and procedures | What must be done, and within what limits? | Estimate from the photos, attach evidence, hand over above $3,000 | How: policy and procedure repo |
| Tool access | What may this role reach? | Photos, estimates and policy lookup; not payments | Scope, enforced by the leash |
| Proficiency | Is it good enough to start, and to continue? | A sealed test on past claims whose final repair bill is known | Proficiency: evaluation service (the academy in the figures) |
| Exceptions | Who takes the case that does not fit? | A $4,200 estimate goes to Tom, the senior assessor | Leash, with a named person for each reason |
| Oversight | Is the work right, and within limits? | Samples of agents' and people's work are checked by the same standard | Leash and production sample |

What is replaced over time is the model, the software that runs it, and any instruction written to make up for a weakness in either.

## The example: one car claim from report to payment

A customer reports damage to a rear door and wing. The claim passes through seven steps, each done by a different digital worker.

![The seven steps of the claim, with a digital worker at each and the four points where a person decides](images/04-claim-line.png)

*Figure 4. The claim on the assembly line. Dark workers hand their result to a person before the claim moves on.*

| Step | Digital worker and authority | What happens to this claim | Who decides |
|---|---|---|---|
| 1. Take the report | Claim Taker, works alone | Records the accident, collects the photos and opens the claim | Agent |
| 2. Check the policy | Cover Checker, works alone | Policy active on the accident date; $250 deductible | Agent |
| 3. Assess the damage | Damage Assessor, alone up to $3,000 | Drafts an estimate of $4,200, which is over its limit | Tom, senior assessor, confirms $4,200 |
| 4. Check for fraud | Fraud Checker, supervised | Finds no sign of fraud | Maria, claims handler, signs the result |
| 5. Decide the claim | Claims Decider, alone up to $1,500 | Recommends approval, which is over its limit | Maria approves $4,200 |
| 6. Book the repair | Repair Booker, works alone | Books an approved garage | Agent |
| 7. Pay and close | Payments Clerk, shadows a person | Works out $3,950, after the deductible, for comparison only | Ben, payments officer, prepares and releases $3,950 |

People decide at four of the seven steps, for three different reasons. Steps 3 and 5 exceed a limit, so a smaller claim would have passed without a person. Step 4 is signed because the Fraud Checker has not yet earned the right to work alone. Step 7 belongs to a person because a payment cannot be taken back, and no test score changes that. The factory records which reason applied, because each has a different remedy: review the limit, improve the agent, or leave the rule as it is.

## The six parts at one step

Step 3, the damage assessment, uses all six parts.

### Roles and responsibilities

![Role card for the damage assessor: assesses the damage, does not approve payment, answers to Nadia, claims lead](images/05-roles.png)

*Figure 5. The role states what the agent does, what it does not do and who answers for it.*

The Damage Assessor estimates the cost of a repair from photos. It does not approve payment, declare a car a write-off or guess when it is unsure. It answers to one accountable person. Nothing in the role names a model, so the role does not change when the model does. A person in the same post could be given the same role.

### Policies and procedures

![The procedure says check the photos, stay under $3,000 and attach evidence; the model works out the steps](images/06-procedures.png)

*Figure 6. The same procedures go to people and to agents.*

A procedure states what must be done and the limits that apply. The model works out the steps. This is the difference between a procedure and a script, and it is what lets a better model produce a better result.

| | Script inside the agent | Procedure in the factory |
|---|---|---|
| Says | Open the first photo, crop the panel, look up the part, multiply by the labour rate | Estimate the repair from the photos using the approved price list. Attach the evidence. Hand over if the estimate exceeds $3,000 or damage may be hidden |
| Written by | Engineers | Claims experts, reviewed by Compliance |
| Used by | One agent | People and agents in that role |
| When the model improves | Holds it to the old method | Leaves it free to use a better method |

Two things remain fixed. Where a law or policy requires a particular order, the procedure prescribes it and a test checks it. Limits such as the $3,000 ceiling are enforced by code outside the model, so they do not depend on the agent choosing to comply.

### Tool access

![Tools open to the damage assessor: photos, estimates, policy lookup. Closed: payments, customer bank data, contract edits](images/07-tool-access.png)

*Figure 7. Tools are matched to the role, and everything else stays closed.*

The Damage Assessor can open photos, write estimates and look up the policy. It cannot reach payments, customer bank data or contract edits. If a photo or a document contains text telling the agent to release a payment, the request fails because the role has no such tool. A more capable model receives the same access as the one it replaces.

### Proficiency

![Academy test for the damage assessor: reads the damage correctly, follows the procedure, stays within its limits, stops and asks when unsure](images/08-proficiency.png)

*Figure 8. The test covers judgement and conduct as well as accuracy.*

Before it works on live claims, the Damage Assessor is tested on past claims it has not seen, where the garage's final bill is known. It must read the damage correctly, follow the procedure, stay within its limits, and stop and ask when unsure. The last matters as much as the first: an agent that estimates well but never hands over a doubtful claim does not pass.

### Exceptions

![The $4,200 estimate is over the limit and is sent to Tom, senior assessor, who decides; the reason is kept](images/09-exceptions.png)

*Figure 9. The claim leaves the line and goes to the right person.*

An exception is a case the agent should not finish alone. Each reason has a named recipient, and the claim travels with its evidence so the person does not start again.

| Reason | Example at this step | Goes to | What the factory learns |
|---|---|---|---|
| Over a limit | The estimate is $4,200 and the limit is $3,000 | Tom, senior assessor | Whether the limit is set correctly |
| Not sure | A photo is blurred, or damage may be hidden behind the panel | Tom | Which cases the agent needs to improve on |
| Not covered by the procedure | The part is not on the price list | Tom decides the claim; the procedure's author decides whether to amend it | Where the procedure has a gap |
| Outside the role | The agent asks for a tool it does not have | Refused and recorded; repeated refusals go to the role's owner | Whether the role is wrong or the agent is misbehaving |

Tom's decision and his reason are kept. They become test cases only after independent review, as described under continuous control below.

### Oversight

![Oversight board listing two people and two agents, each checked for quality and limits](images/10-oversight.png)

*Figure 10. People and digital workers appear on the same board.*

A sample of finished work is checked by someone who did not handle the claim. Daniel and Maria appear on the same board as the damage and fraud agents, with the same two questions: was the work right, and was it within limits? Using one standard gives a fair baseline. An agent's error rate means little unless the rate for people doing the same task is known.

The response differs. An agent whose quality falls loses autonomy automatically, and only a person can restore it. A person's result goes to their manager.

## When the next model arrives

![The next model connected to the same role, procedures, tools and test](images/11-next-model.png)

*Figure 11. The model is replaced. The role, procedures, tools and test are kept.*

Suppose a better model becomes available for the Damage Assessor.

1. It takes the same role, procedures and tool access. Nothing is rewired.
2. It sits the same test, to the same standard, using sealed cases that neither model has seen.
3. The current version keeps working until the new one passes and the remit lead signs the change.
4. It starts with the same $3,000 limit. A better score is grounds for asking for a higher limit; it does not raise the limit by itself.

Work on the role, the procedures, the test and the exception routes carries over from one model to the next. Any prompt text tuned to the old model is reviewed and, where the test shows it is no longer needed, removed.

**What has not been shown.** No measurement yet supports the claim that a factory agent gains more from a new model than a hard-coded one. A fair trial would run both agents on the same past claims, before and after a model change, and compare three results: estimates within tolerance of the final bill, claims handed to a person correctly, and engineering hours spent on the change.

## The five pieces and how they connect

The six parts are built and run as five pieces. Tool access belongs to scope and is enforced by the leash, and the leash also carries exceptions and oversight. The mockups show each piece and the manager dashboard: [`agent-factory.html`](../agent-factory.html) ([live page](https://drompincen.github.io/dark-factory/agent-factory.html)).

| Piece | Repository or service | Authored by | What it produces |
|---|---|---|---|
| Scope | Persona repo | Remit lead (accountable owner) | Signed persona: purpose, responsibilities per task, authority (tools, scopes, limits, data classes), escalation targets, required proficiency per task |
| Work | Journey and task catalogue (Compass journey folders) | Remit lead with SMEs | Task contracts: inputs, outputs, preconditions, reversibility class, human baseline, ground truth source |
| How | Policy and procedure repo | SMEs, reviewed by Compliance, approved by owner | Clauses, procedures (with a fixed order of steps only where one is required), worked examples and counter-examples, each bound to agent context, an eval scorer, a runtime guard, or a combination |
| Proficiency | Evaluation service (customised Braintrust) | Factory and QA | Certification records against sealed holdouts and production samples |
| Leash | Oversight and control plane | Ops, overseen by owner | Autonomy level per persona and task, guards, approval and exception queues, drift monitors, demotion, kill switch, audit trail |

The link that makes the system controllable is the policy clause. Each clause the humans write is compiled into up to three artefacts: text in the agent's context, a scorer in the evaluation service, and a guard in the runtime. Policy authors explicitly classify clauses as mandatory or advisory. A mandatory clause without the required binding blocks promotion for the affected task; it does not become advisory. Report tested coverage (applicable mandatory clauses with a passing check) separately from enforcement coverage (clauses requiring live enforcement with a verified guard or human gate), with critical gaps listed first. For example, preventing payment while a fraud flag is open and proving that the flag was escalated in time are separate controls.

A proposed extension, not yet accepted, defines the journey and task vocabulary and the envelope that carries evaluation evidence: [`STANDARD.md`](STANDARD.md).

## How the evaluation service controls release

**The certified unit.** Certification attaches to a pinned combination: persona version, task set version, policy bundle version, model and prompt pin, and tool or CLI versions. A change to any element invalidates the record for the affected tasks and queues a regression run. For a routine upgrade, the old combination may continue only while its certificate, policy and execution authority remain valid. At the effective time of a mandatory policy change, suspend affected actions that cannot comply under the active bundle and route them to a human. Switch bundles atomically; never grandfather a revoked action.

**Ground truth.** Three provenances are tracked on every case.

- *Collected*: historical human work with known outcomes (QA-audited cases, settled claims with the garage's final bill, exception logs). This is the strongest evidence because the outcome is real.
- *Fabricated*: generated cases for rare events, edge conditions and policy changes that history does not yet contain. They are useful but carry the risk of self-confirmation when the same model family generates the case, performs the task and judges it. Rules: an SME validates a sample of every fabricated batch; fabricated cases are capped at a share of the holdout (25% in the mockup); and fabricated evidence alone can never support a promotion above L2.
- *Adversarial*: edited photos, forgeries, prompt injection in documents, contradictory records. These carry zero-tolerance scorers.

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

Every upward transition requires the remit lead's signature on the exact version bundle, task, requested level and evidence record. Define the eligible population, baseline cohort, observation window, minimum sample, acceptable margin and critical-error veto before evaluating. Insufficient evidence is not a pass. Approval-unchanged rate measures reviewer workload and agreement; it is not an independently established correctness rate. If handlers accept 99 of the last 100 recommendations from the Claims Decider, that does not show that the 99 were right.

Irreversible tasks carry a ceiling set in the persona (payment release is capped at L2 in the example), so a person releases every payment regardless of score. A task can also carry a limit on amount: the Damage Assessor works at L3 up to $3,000, and a person decides above it.

**Continuous control.** Online scoring on the production sample is compared with the certified score. A sustained quality breach can demote the task; a critical incident or revoked policy pauses the affected actions immediately and routes them to a human. Record the affected cases, containment and recovery decision. At the point of each action, the leash checks the active authority, current policy, case state and any required approval. Bind approvals to the exact action, case revision and release bundle; if any changes, the action must be reviewed again. If current authority cannot be verified, do not execute. For an already dispatched action with an uncertain outcome, reconcile with the target before retrying. Approval, edit and rejection are feedback; they become evaluation labels only after independent adjudication and leakage checks.

**What Braintrust supplies and what must be built.** Braintrust provides datasets, experiments, scorers, logs with online scoring, human review queues and CI integration. The factory adds provenance tags and holdout sealing with access control outside the builders' reach; the certified unit pinned to each experiment; clause ids on scorers and a coverage report; the mapping from score breaches to leash actions; reviewer calibration; and the signed certification record written to Atlas. The Proficiency screen in the mockups lays this out as a table. Keep evaluation, authorization and reporting separate: QA controls holdouts; the remit lead owns business risk and approves promotion; the leash enforces live authority and can narrow it without waiting for approval. Reinstatement requires a fresh decision for the affected scope.

## Boundary checks before enabling autonomous actions

| Failure to test | Required result |
|---|---|
| Stale approval or policy changes while work is queued | Recheck at dispatch against the current authority and the exact task, action and case revision. Reject a stale approval; a lower level cannot inherit a higher level's permission. |
| The external system times out after accepting a request | Record the outcome as unknown and reconcile by action ID before retry. Use a stable idempotency key when the target supports it; otherwise require a human decision rather than assuming a timeout means no effect. |
| Overall quality passes but one high-risk cohort has too little evidence | Leave that cohort at the last supported level or route to a human. Separate severity and cohort from the aggregate score; zero observed critical errors is a veto check, not proof of zero risk. |
| A mandatory guard or independent evaluation evidence is unavailable | Missing execution controls block the affected action. Missing evidence blocks promotion; it cannot be waived by an attractive aggregate score. |

The registry must describe each tool operation, not just each tool: permitted actions, resources, data class, side effects and approval requirements. For example, drafting a message to the customer and sending it are different actions even if they share a tool. Agents do not hold credentials that bypass the leash.

## Fit with the existing setup

Personas, journeys, task contracts and policies are static definitions and belong in Compass, next to the journey folders that already live there. Certification records, production scores, demotions and incidents are temporal and belong in Atlas, with the summary signal in the command center's DuckDB so the dashboard and M2M can roll agent outcomes up to directives. The agent factory's runtime control plane is separate from delivery missions. Command Center displays its status, Atlas records the dated decisions, and DuckDB projects summaries; none of those views grants tool access. The software factory supplies the CLIs and services that personas are authorised to call, and a tool version change is one of the events that triggers recertification.

## What is missing

In order of how soon each will block a release:

1. **Tool and CLI registry (with what).** Personas reference tools by risk class and scope. Without a registry there is no basis for authority or for guards.
2. **Ground truth governance.** Who owns labels, how holdouts are sealed and rotated, how PII is handled in evaluation data, how fabricated cases are validated, and how inter-rater agreement is measured.
3. **Agent identity and credentials.** A service identity per persona version, tokens scoped by autonomy level, and single-action revocation. The leash cannot be enforced without it.
4. **Runtime and orchestration.** Where agents run, how a journey passes work between personas and humans, retries, timeouts, and what happens to a case in flight when a persona is demoted or paused.
5. **Journey-level evaluation.** Task scores can all pass while the end-to-end outcome fails. Replay closed cases and selected cross-task failures alongside task certification. Acceptance example: Maria approves the claim, then a fraud flag arrives before Ben releases the payment. Even with task scores above target and an earlier approval, the payment is blocked, the claim is routed to a human, and the decision and evidence are recorded in Atlas.
6. **Incident and feedback loop.** A defined path from override, complaint or incident to labelled cases, a freeze of the affected level, and a review.
7. **Value ledger.** Cost and outcome per task against the human baseline, including review time, which tends to become the largest cost line at L2.
8. **Reviewer capacity.** L2 means a human approves every action. The approval and exception queues need named reviewers, a substitute when someone is absent, response times and a staffing model, or promotion stalls at L2 and claims wait.
9. **Model risk and regulatory evidence.** In a regulated business the certification record, audit trail and change history are likely to be requested as model risk evidence. Their retention and format should be settled with Compliance before the first L3 promotion.
10. **Retirement.** How a persona or task is withdrawn, what happens to its credentials, and how its ground truth is archived.

## Decisions proposed for owner review

- Run the leash as a separate runtime control plane, visible through Command Center. Use delivery missions to build or change it, not to authorize live business actions.
- Have the accountable remit lead sign each promotion. For a cross-remit journey, name the accountable journey owner for outcome evidence without replacing the affected remit lead's approval.
- Have independent QA own the sealed holdouts and label adjudication. Builders cannot read live holdouts, and cases shown to builders are excluded from future sealed sets.

## Assumptions in the example and the mockups

The claim, the people, the amounts and the limits are invented. The figures are stills from the agent factory animation, except Figure 4, which was drawn for this document in the same style. The [control room mock](https://drompincen.github.io/dark-factory/agent-factory-control-room.html) uses the same claim journey, with some job titles that differ from those used here. The platform mockups in `agent-factory.html` still use an earlier example, the non-ACAT transfer journey for RIA client moves; their figures, personas and policy names are also illustrative.
