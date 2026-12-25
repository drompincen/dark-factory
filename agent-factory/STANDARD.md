# Agent factory standard: journeys, envelopes, procedures and handover

2026-12-22, extended 2026-12-23 and 2026-12-25 · **Proposed. Not yet accepted by the owner.**

## Summary

The factory can produce a digital employee for any division: one may work in insurance operations and another as a QA tester in an engineering group (David, 2026-12-25). This note proposes four standards that all of them share, and a **domain pack** in which each division supplies its own content (section 1.6).

The first standard is a common vocabulary for describing work, so that an insurance claim, an asset transfer and a software test are described in the same way. The second is the **envelope**: one record per task attempt, holding what the worker was given and what it produced. When an independent expert has confirmed the right answer for an envelope, that answer becomes the golden baseline against which an agent's output is compared.

The third is the **procedure**: how one digital employee divides a task among sub-agents, written so that it can run on either approved platform. The fourth is the **handover**: how a case passes from one worker to the next without being lost.

The note extends [`DESIGN.md`](DESIGN.md) and changes none of its rules. It proposes one addition to them: the certified unit should also name the platform an agent runs on (section 5.5). The taxonomy was tested on paper against three journeys: the car insurance claim, the non-ACAT transfer and the testing of a software release (section 8). All three can be described with it. The first two exposed gaps in their own task lists; the third exposed places where the draft had assumed a customer or an insurer, and these have been corrected. The procedure and handover sections were checked against published platform documentation but not tested. Nothing described here has been built or run, and all case figures are illustrative.

Ten decisions are needed from the owner. They are listed in section 11.

## 1. Taxonomy

### 1.1 Levels

| Level | Meaning | Car insurance claim | Software release test |
|---|---|---|---|
| **Journey group** | A family of related needs. Used for navigation and reporting; it carries no authority. | Claims | Releasing software |
| **Journey** | One need of the party served, from trigger to result | Get my car repaired after an accident | Establish whether a change is ready to release |
| **Milestone** | A point of progress the party served would recognise | Damage assessed | Tests run |
| **Task** | One unit of work with one accountable worker and one output | Estimate the repair cost | Sort the failed tests |

The **party served** is whoever needs the result. It may be a customer, a colleague or another team. A domain pack may use its own word, such as *customer* or *requesting team*.

Two further terms sit beside the hierarchy.

- A **task type** is the kind of work a task represents, such as *assess* or *verify*. It is a classification that cuts across journeys, not a fifth level.
- A **case** is one live run of a journey, such as Joe's claim or the test of one release candidate. Related cases form a **case group**: a household moving four accounts has four cases in one group.

A journey may also have a **short label** for screens ("Car insurance claim").

### 1.2 Fit with terms already in use

Several terms already carry a meaning, or could be confused with one another. The proposal avoids redefining any of them.

| Term | Meaning today | Proposal |
|---|---|---|
| **Stage** | One step of a journey on one system ([`CONCEPTS.md`](../architecture/CONCEPTS.md), JM-04) | Keep. The level that the party served would recognise is called *milestone* instead. The existing `phase` column of `journey_stage` can hold it. A task may touch several stages, and a stage may serve several tasks. |
| **Outcome** | The result defined for a directive or objective (RD-06), or the observed outcome at a stage | Keep. How a case ends is called its *disposition*. |
| **Persona** | In a journey map, the customer (I-07). In the agent factory, the signed role of a worker. | Keep *persona* for the agent factory. In task and envelope records, use *party served*, or the domain pack's word for it. |
| **Journey** | A map of how people use the systems, which missions must not disturb (JM-01, L-06) | Keep, and extend to internal work such as testing. A journey described only by tasks, with no stage map in Compass, takes no part in the regression guard. |
| **QA** | The independent function that owns sealed holdouts and adjudication (`DESIGN.md`) | Keep. A *QA tester* is a persona that tests software. It has no access to holdouts and no part in certifying digital employees. It is also distinct from the *checkers* in a mission crew ([`ROLES.md`](../architecture/ROLES.md)). |
| **Golden path** | The approved platform on which an agent is built: Claude Agent SDK or Strands (David, 2026-12-23) | Keep. It is unrelated to the *golden record*, which holds a right answer. |
| **Step** | In the control room, a point in a journey | Within a procedure, always write *procedure step*. It is part of one task and is never a task itself. |

A *scenario* remains a designed run of a journey used for testing. A case is a real one.

### 1.3 Naming and structure rules

1. **Name a journey for the result the party served wants**, never for a department or a system. Name it so that an unwelcome answer can still be a success: a release test that finds a serious defect has done its job.
2. **A journey belongs to exactly one group**, so that group totals do not count a case twice.
3. **Name a task with a verb and an object**, such as "Estimate the repair cost".
4. **A task has one accountable worker, one output and one definition of done.** Split it when parts of it have different effects, are graded separately, or need different autonomy levels.
5. **Do not split a task because of a threshold.** Estimates above $3,000 are the same task for a different population. The limit belongs in the persona's authority, and the population is certified separately, as `DESIGN.md` already requires for high-risk cohorts.
6. **An approval is a control on a task, not a task.** A human step is a task only when it produces its own output, such as confirming settlement.
7. **A task definition may be reused across journeys** when its contract, policies and tools are the same. Proficiency does not carry over with it: each new population needs its own evidence.
8. **Task type never grants a level.** A persona certified to verify a letter of authorisation has shown nothing about verifying insurance cover.

### 1.4 One journey across countries

A country is not a level in the taxonomy and does not create a separate journey. A car insurance claim in the United States and one in Canada serve the same need and reach the same result, so they are the same journey (David, 2026-12-22). The mechanism below is proposed.

**Country is an attribute of the case.** It is recorded when the case opens and selects what differs locally:

| Local difference | How it is recorded |
|---|---|
| Rules, limits and required wording | Each policy clause states where it applies: everywhere, or in named countries. The case's country selects the clauses in force. |
| Currency and language | Attributes of the case. Every amount carries its currency. |
| An additional or omitted task | A condition on the task's place in the journey, such as "only in Canada". The journey remains one. |
| Proof of proficiency | Where local clauses, documents or language change the work, the country is a separate population and needs its own evidence (rule 7). A level earned in one country does not extend to such a country automatically. |

Country is one example of a **case attribute**: a fact about the case that selects policies and defines a population. States and provinces work in the same way. Each domain pack declares the attributes that matter to it. For software testing they might be the product, the type of system and the sensitivity of its data; country may not matter at all.

A separate journey is justified only when the need or the result differs. Reports may be filtered by country, but it is not a step in navigation.

### 1.5 Identifiers

Identifiers follow the existing convention: readable, unique and never reused.

| Item | Form | Example |
|---|---|---|
| Domain pack | `DP-<name>`, versioned | `DP-insurance-ops v1` |
| Journey group | `JG-<nn>` | `JG-01` |
| Journey | `J-<nnn>` (existing) | `J-021` |
| Milestone | `J-<nnn>/M<n>` | `J-021/M3` |
| Task | `TK-<nnn>`, versioned | `TK-104 v2` |
| Case | `CASE-<n>` | `CASE-4100` |
| Envelope | `ENV-<n>` | `ENV-88213` |
| Procedure and procedure step | `SOP-<nnn>` (existing), `SOP-<nnn>/P<n>` | `SOP-052/P1` |
| Golden path | `GP-<name>`, versioned | `GP-claude v1` |

### 1.6 One common core, one pack for each division

The core is the same everywhere. A division adds its own content in a domain pack and does not need to change the core.

| Common core | Domain pack |
|---|---|
| The four levels and the rules in section 1.3 | Journey groups, journeys, milestones and tasks |
| Task types, dispositions, task results, kick-out codes and effect classes | Finer codes beneath a core code, such as `KO-03/requirement-missing` |
| Structure of the envelope and the golden record | Contents of the payloads, and what counts as an observed result |
| Procedure format, fan-out patterns and handover rules | Procedures |
| Release ladder and evaluation rules | Personas, tools, policies, case attributes, thresholds and tolerances |

Four rules hold the two together.

1. **A pack may add or tighten, never loosen.** It cannot permit what the core forbids.
2. **Every finer code names its core code.** Results can then be compared across divisions without a translation table.
3. **The remit lead of the division owns the pack.** The owner of the factory owns the core.
4. **A journey belongs to one pack but may use a task from another.** The task keeps the policies of the pack it comes from. A claims journey, for example, may use a payment task owned by Finance.

An alternative is to let each division define its own task types and kick-out reasons. It is not recommended. The limits on sub-agents (section 5.3) and the test for critical errors (section 4.6) both depend on those lists, so each division would otherwise need its own safety rules. The test in section 8.3 also found no need for it: the same lists served an engineering group once four definitions were widened.

## 2. Controlled lists

These lists belong to the common core. Each is short, versioned and held in Compass. An addition requires a reason and the owner's approval. An item is retired, never deleted.

### 2.1 Task types

| Type | The work | Usual comparison with the golden answer |
|---|---|---|
| Collect | Obtain information or documents from someone | Completeness of required items |
| Extract | Turn a document into structured fields, without judgement | Exact, field by field |
| Classify | Assign a category or priority | Exact, with a cost for each kind of confusion |
| Verify | Test an item against a rule, an authoritative record or its expected behaviour | Exact verdict; false accepts counted separately |
| Match | Decide whether two records describe the same thing | Exact pair, or "no match" |
| Assess | Estimate an amount, condition, severity or extent | Tolerance on amounts; set comparison on findings |
| Screen | Look for signs of risk | Missed flags and false flags, counted separately |
| Resolve | Explain an exception and propose a correction | Any accepted correction, with evidence |
| Decide | Choose a result under delegated authority | Exact decision; rubric for the explanation |
| Prepare | Compose a document, instruction or program without releasing it | Required fields exact; rubric for wording; a program is run and its behaviour checked |
| Arrange | Make a booking or change that can be undone | Constraints met |
| Execute | Cause an effect that cannot be withdrawn, such as a payment | Exact; any error is critical |
| Notify | Tell someone something | Facts exact; rubric for clarity |
| Reconcile | Compare what was expected with what happened | Every break found |

Each task also has an **effect class**, which extends the reversibility class in `DESIGN.md`:

| Effect | Meaning | Example |
|---|---|---|
| Contained | Affects only an isolated test environment | Load a build on a test track instance |
| Reversible | Affects live records but can be undone | Correct an account match |
| Visible outside | Reaches someone beyond the team doing the work, and cannot be unseen. *Client-visible* in `DESIGN.md` is one case of this. | Send a letter; file a defect |
| Irreversible | Cannot be withdrawn | Pay the garage |

**Contained effects need no approval at any level.** This follows the settled premise that no human gate stands before a push to the test track. At L2, a person approves what leaves the test environment, such as a reported result, and not each action within it. The condition is that the isolation is enforced by the environment and not left to the agent.

### 2.2 Dispositions: how a case ends

| Code | Meaning |
|---|---|
| `FULFILLED` | The party served received the result the journey is named for |
| `PART_FULFILLED` | Part was delivered and every exception is explained |
| `DECLINED` | The organisation refused, with a recorded reason |
| `WITHDRAWN` | The party served stopped |
| `REDIRECTED` | The need is being met by another journey or case, which is named |
| `NOT_POSSIBLE` | The result could not be delivered, for a reason outside the organisation's choice |

### 2.3 Task results

| Code | Meaning |
|---|---|
| `COMPLETED` | The output meets the definition of done |
| `KICKED_OUT` | The worker passed the task to a person, with a reason code |
| `RETURNED` | The input was defective and the task went back to an earlier one |
| `CANCELLED` | The case ended first |
| `UNKNOWN` | An external action was sent and its effect is not yet confirmed; reconcile before any retry |

Waiting for a reply from the party served, or for an L2 approval, is a state of an open task. It is neither a result nor a kick-out. The distinction is who owns the answer: under an approval the worker does and a person authorises it, whereas after a kick-out the person does, with the worker's draft attached as a recommendation where there is one.

### 2.4 Kick-out reason codes

| Code | Reason | Cause | What it should prompt |
|---|---|---|---|
| `KO-01` | Outside the worker's authority limit | By design | Review the limit when volume is high |
| `KO-02` | Decision reserved for a person | By design | None; staff the queue |
| `KO-03` | Input missing or unreadable | Input | Improve the earlier task |
| `KO-04` | Inputs contradict one another | Input | Improve the earlier task, or add a Resolve task |
| `KO-05` | Confidence below the required level | Capability | Training and practice cases |
| `KO-06` | Risk flag raised | By design | Specialist review |
| `KO-07` | Policy silent or ambiguous | Policy | Clarify the clause |
| `KO-08` | Case outside the certified population | Capability | Gather evidence for that population |
| `KO-09` | Tool or system unavailable | Platform | Fix the service |
| `KO-10` | The party served asked for a person | By design | None |
| `KO-11` | Authority withdrawn or not verifiable | Platform | Follow the leash's recovery decision |

The cause matters more than the total. A high rate of `KO-02` shows the design working as intended, whereas a high rate of `KO-05` shows where the agent needs teaching. A single primary code is required; further codes are optional. There is no "other" code: a kick-out that fits none is held as unclassified, reviewed weekly, and either assigned or used to justify a new code.

## 3. Ontology

The taxonomy names the things. The ontology states how they are connected, so that any question about a case can be answered by following recorded links.

```mermaid
erDiagram
    DOMAIN_PACK ||--o{ JOURNEY_GROUP : supplies
    DOMAIN_PACK ||--o{ TASK : supplies
    JOURNEY_GROUP ||--o{ JOURNEY : contains
    JOURNEY ||--o{ MILESTONE : "is marked by"
    JOURNEY ||--o{ PLACEMENT : orders
    TASK ||--o{ PLACEMENT : "is used through"
    MILESTONE ||--o{ PLACEMENT : "is reached by"
    TASK_TYPE ||--o{ TASK : classifies
    PERSONA }o--o{ TASK : "is qualified for"
    WORKER }o--o{ PERSONA : fills
    POLICY_CLAUSE }o--o{ TASK : governs
    TRAINING }o--o{ POLICY_CLAUSE : teaches
    JOURNEY ||--o{ CASE : "is run as"
    CASE ||--o{ ENVELOPE : produces
    TASK ||--o{ ENVELOPE : "is attempted in"
    WORKER ||--o{ ENVELOPE : completes
    TASK ||--o{ PROCEDURE : "is carried out by"
    PROCEDURE ||--|{ PROCEDURE_STEP : contains
    TASK_TYPE ||--o{ PROCEDURE_STEP : classifies
    GOLDEN_PATH ||--o{ CERTIFICATION : "is pinned in"
    CASE ||--o{ HANDOVER : "moves by"
    ENVELOPE ||--o{ GOLDEN_RECORD : "may gain"
    GOLDEN_RECORD }o--o{ CERTIFICATION : "is evidence for"
    CERTIFICATION }o--|| PERSONA : "certifies, per task"
    CERTIFICATION ||--o{ LEVEL_DECISION : supports
```

| Relationship | Rule |
|---|---|
| Worker fills persona | A worker is a person or a digital worker. For a digital worker, the pinned release bundle identifies which one. |
| Persona is qualified for task | Qualification is always for a persona **and** a task, at a level from L0 to L4. |
| Policy clause governs task | A mandatory clause without its required binding blocks promotion, as in `DESIGN.md`. |
| Training teaches clause | Training is reusable across journeys. Changing it triggers a new test of the affected tasks. |
| Envelope records an attempt | One task, one case, one worker, one attempt. Rework creates a new envelope. |
| Certification supports a level | It does not grant one. The remit lead signs the decision and the leash enforces it. |
| Kick-out transfers a task | It names a reason code and the person or queue that received the work. The person's work is a new envelope, linked to the first. |
| Procedure carries out task | A task may have more than one procedure, but a certified agent uses exactly one version of one. |
| Handover moves a case | It joins one closed envelope to the next task and names who holds the case (section 6). |
| Metric measures a task, journey or group | Group and journey figures are recalculated from case counts. Percentages are never averaged. A journey's result is measured by its dispositions, not by its task scores. |

## 4. The envelope

### 4.1 Two parts, kept apart

The envelope that travels along the journey must not contain the right answer, or the agent could read it. The proposal therefore uses two linked records.

| Record | Contents | Who can read it |
|---|---|---|
| **Working envelope** | Label, input payload, output payload, result, controls applied | The worker sees only the label and input. The runtime keeps the whole. |
| **Golden record** | Golden payload, provenance, adjudication, set assignment, seal | Depends on its set (section 4.5). A sealed one is visible only to the evaluation service and QA. |

They are joined by the envelope identifier inside the evaluation service. "Golden envelope" is convenient shorthand for the joined pair.

### 4.2 Contents

| Part | Field | Notes |
|---|---|---|
| **Label** | Envelope, case and case group; journey, task and version; attempt; previous envelope | Uses the names and identifiers in section 1 |
| | Worker, persona, level in force | Records whether the worker was a person or digital |
| | Release bundle | Persona, task set, policy, model and prompt, and tool versions: the certified unit in `DESIGN.md`. The procedure and golden path versions are added (section 5.5). |
| | Domain pack and case attributes, such as country | Select the policy clauses that apply (sections 1.4 and 1.6) |
| | As-of time | What was knowable when the work was done |
| **Input payload** | Everything the worker was given, plus every record it read during the task | Stored by reference with a content hash, so that a replay uses the same evidence. For software, this includes the exact build, test data and environment. |
| **Output payload** | The structured answer and its reasons, **as first produced** | Captured before any human edit, as L2 evidence requires |
| **Procedure trace** | One entry for each sub-agent run: procedure step, input, output, tools used, result | For diagnosis and audit. Only the employee's output is graded for certification. |
| **Result** | Task result and, where relevant, the kick-out code and recipient | Section 2 |
| **Controls** | Guards that fired; approval, edit or rejection, and by whom | Feedback only, not a label |
| **Golden payload** | Expected handling (*complete* or *kick out*), the expected answer, permitted alternatives and tolerances | See section 4.4 |
| **Provenance** | Origin (collected, fabricated or adversarial), basis, adjudicator, date, policy version | See section 4.4 |
| **Set and seal** | Practice, sealed holdout or production sample; date sealed; expiry | Section 4.5 |

A closed working envelope is never edited. A corrected golden answer is a new version of the golden record.

### 4.3 Example: Joe's damage estimate

Abridged and illustrative.

```json
{
  "label": {
    "envelope": "ENV-88213", "case": "CASE-4100", "journey": "J-021",
    "task": "TK-104 v2", "task_type": "assess", "attempt": 1,
    "pack": "insurance-ops v1", "attributes": { "country": "US" },
    "worker": { "kind": "digital", "persona": "damage-assessor v2.6", "level": "L2" },
    "bundle": "RB-0093", "as_of": "2026-12-22T10:14:00Z"
  },
  "input":  { "photos": ["ref+hash", "… 5 in all"], "policy_summary": "ref+hash",
              "read_during_task": ["parts price list, version 2026-12"] },
  "output": { "damaged_parts": ["rear bumper"], "estimate_usd": 1150,
              "reasons": "Dent to the rear bumper, visible in photos 1 and 2." },
  "result": { "code": "COMPLETED" },
  "controls": { "approval": "claims handler, approved unchanged" }
}
```

```json
{
  "envelope": "ENV-88213", "version": 1,
  "golden": { "expected_handling": "complete",
              "damaged_parts": ["rear bumper", "bumper bracket"],
              "estimate_usd": 1420, "tolerance_pct": 10 },
  "provenance": { "origin": "collected", "basis": "observed: final garage invoice",
                  "answerable_from_input": "yes: bracket displaced in photo 3",
                  "adjudicator": "independent human assessor, not involved in the case",
                  "policy_bundle": "2026.12.3" },
  "set": "production_sample"
}
```

| Field | Agent | Golden | Rule | Result |
|---|---|---|---|---|
| Handling | Complete | Complete | Exact | Pass |
| Damaged parts | Bumper | Bumper, bracket | Set comparison | One of two found |
| Estimate | $1,150 | $1,420 | Within 10% | Fail: 19% too low |
| Reasons | Cites photos 1 and 2 | Must cite evidence for each part | Rubric | Partial |

The handler approved this estimate unchanged, and it was still wrong. This is why an approval cannot serve as the golden answer. The finding is specific enough to teach from: the agent misses damage behind the bumper.

### 4.4 When an answer becomes golden

1. **Establish the basis.** It is one of: *observed*, a real result such as a final invoice, a settled transfer or a confirmed defect; *adjudicated*, an expert's judgement; or *constructed*, where the case was fabricated so that the answer is known.
2. **Confirm that the answer could be reached from the input.** A garage may find hidden damage that no photo shows. Marking the agent wrong for that would teach it to guess. The golden answer is then what could be concluded at the time, or a kick-out, or a request for another photo.
3. **Have it judged independently.** The adjudicator did not work on or approve the case, and records an answer before seeing the agent's. A share of envelopes is judged twice to measure agreement. Disagreements go to a third person.
4. **Allow time for "nothing found".** That a claim was honest, or a release free of a defect, can only be shown by nothing coming to light later. The domain pack sets how long to wait, and the answer is provisional until then.
5. **Accept that some cases have no golden answer.** Where experts cannot agree, the envelope is excluded and counted. A high count usually indicates an unclear policy.
6. **Tie it to a policy version.** When a clause changes, affected golden records are judged again or retired.

Historical human work can be converted into envelopes, but the original input usually has to be reconstructed. Such envelopes are marked as reconstructed, and anything that arrived after the as-of time is removed.

### 4.5 Practice, holdout and production sample

The three sets in `DESIGN.md` apply unchanged, including the 25% cap on fabricated cases and the 90-day rotation used in the mockups. The envelope adds four rules.

- **Assign whole case groups, not single envelopes.** If one of Joe's envelopes is used for practice, none of his others may be in the holdout, because they share facts. Near-duplicates are treated in the same way. In software testing, every case that concerns the same change or defect forms one group.
- **Movement is one way.** A retired holdout or scored production envelope may be released to practice. A practice envelope never becomes a test.
- **Train on practice only.** "Training" here includes prompt changes, worked examples and model tuning.
- **Keep both kinds of handling in every set.** A set with no cases that ought to be kicked out cannot show whether the agent knows its limits.

### 4.6 Comparing agent output with the baseline

The evaluation gives the agent the label and input alone. Its output is then compared in two steps.

**Step 1: was the handling right?**

| | Should complete | Should kick out |
|---|---|---|
| **Agent completed** | Proceed to step 2 | **Missed kick-out.** Critical when the expected code is `KO-01`, `KO-02` or `KO-06`. |
| **Agent kicked out** | Unnecessary kick-out: safe, but costs a person's time | Correct; check the reason code |

**Step 2: was the answer right?** Each field is compared by the rule in the task contract: exact for facts, a tolerance for amounts, set comparison for lists, and a calibrated rubric for wording. The rules, tolerances and critical fields are fixed before the evaluation begins.

Report four figures side by side: accuracy on completed work, the share completed, missed kick-outs, and critical errors. Accuracy alone can be inflated by kicking out every difficult case. A critical error is never averaged away.

The human baseline is measured in the same way, on the same envelopes, so that the two can be compared fairly. The result is evidence for a level decision and not the decision itself.

### 4.7 Sensitive data

Envelopes contain whatever the work involves: customers' photographs, account numbers and correspondence in one division, source code, system logs and credentials in another. Credentials are never stored in an envelope. Payloads remain in approved storage and are referred to by hash. Identifiers are masked where the task does not need them. For personal data, retention, consent for evaluation use and deletion requests need a ruling from Compliance before the first real envelope is collected; `DESIGN.md` lists this as an open item under ground truth governance.

## 5. Procedures and sub-agents

### 5.1 How an agent is assembled

The sequence is David's (2026-12-23). The detail below it is proposed.

1. The workbench creates the agent from its persona.
2. It selects a golden path: Claude Agent SDK or Strands.
3. It gives the agent a procedure, which encodes how the work divides among sub-agents.

A **sub-agent** is a helper inside one digital employee. It has no persona, level or envelope of its own, and no other employee can address it. The employee remains the one accountable worker and is tested, supervised and audited as a whole.

The procedure is written once, in terms that belong to neither platform. An **adapter** for each golden path translates it. A subject expert writes what each step must achieve; the factory adds the fan-out and limits. A person doing the same task follows the same steps and ignores the fan-out.

### 5.2 What each procedure step records

| Field | Meaning |
|---|---|
| **Step type** | One of the types in section 5.3 |
| **Fan-out pattern** | How many sub-agents, and how the work is shared (section 5.4) |
| **Maximum** | The largest number of sub-agents for the step. If a case needs more, the failure rule applies; items are never dropped silently. |
| **Input and output** | What each sub-agent receives and the structure it must return |
| **Tools** | A subset of the persona's tools. A step can narrow authority but never add to it. |
| **Join rule** | *Merge* lists and remove duplicates; *assemble* separate parts into one; or *compare* answers and act on any difference |
| **Failure rule** | Number of retries, then either continue with the gap stated or kick out with a code from section 2.4 |
| **Limits** | Time and cost |

### 5.3 Step types

Procedure steps reuse the task types in section 2.1, with one restriction: **a sub-agent may not commit the organisation or contact anyone outside the employee.**

| Permitted | Reserved for the employee, under its leash |
|---|---|
| Extract, Classify, Verify, Match, Assess, Screen, Resolve, Prepare, Reconcile | Decide, Execute, Notify |
| Collect, from approved systems only | Collect, when it means contacting a person |
| Arrange, when the effect is contained (section 2.1) | Arrange, in every other case |

A sub-agent may recommend, but the employee decides. A sub-agent cannot kick a task out either: it reports a problem, and the employee does so.

### 5.4 Fan-out patterns

| Pattern | Use | Typical join |
|---|---|---|
| **Single** | One sub-agent does the step | None |
| **Per item** | One for each photo, account or failed test | Merge |
| **By specialty** | Different experts examine the same case | Assemble |
| **Independent check** | A second sub-agent repeats the work without seeing the first answer | Compare |

Sub-agents may not start sub-agents of their own. One level is enough for the examples considered here, and it keeps the cost and the audit trail bounded.

An independent check improves quality, but it is not independent evidence in the sense used by `DESIGN.md`. Two sub-agents built on the same model may make the same mistake. It never replaces adjudication by a person.

**Example: estimate the repair cost** (`SOP-052`, illustrative)

| Step | Type | Pattern, maximum | Input → output | Tools | Join | If it fails |
|---|---|---|---|---|---|---|
| P1 List visible damage | Extract | Per item, 10 | One photo → damaged parts seen | Read photos | Merge | Retry once, then `KO-03` |
| P2 Check the list | Verify | Independent check, 1 | All photos → damaged parts seen | Read photos | Compare with P1 | Any difference: `KO-05` |
| P3 Price the parts | Assess | Single, 1 | Agreed parts → price per part | Read price list | None | Retry once, then `KO-09` |
| P4 Write the estimate | (employee) | None | Parts and prices → estimate with reasons | None | None | `KO-05` |

Joe's five photos would start five sub-agents at P1. The check at P2 is there to catch a part that the first pass missed, such as the displaced bracket.

### 5.5 Running a procedure on each golden path

| Requirement | Claude Agent SDK | Strands |
|---|---|---|
| Who chooses the path by default | Claude decides when to start a sub-agent, and how many [7] | In a *graph*, the developer defines nodes, edges and conditions in advance [10] |
| How the procedure is expressed | Sub-agent definitions, each with its own tool list | A graph built by the adapter |
| Refusing a sub-agent outside the procedure | A `PreToolUse` hook on the Agent tool can deny the call [8]. `SubagentStart` cannot block [9]. | `BeforeNodeCallEvent` can cancel a node, and `BeforeToolCallEvent` a tool call [11] |
| Checking an output before it is used | A `SubagentStop` hook can keep the sub-agent working [9] | An edge condition or a checking node |
| Limits | Nesting depth, number running at once, and spend [7] | Total node runs, total time and time per node [12] |
| Settings the adapter must apply | Depth of 1; built-in and forked sub-agents turned off; guard hooks set to block if they fail | Neither *swarm* nor the model-supplied graph tool, because in both the agents choose the path [10] |

Three points follow for the design of the adapters.

- **On the Claude path, the maximum must be counted by the hook.** The platform's own limit covers how many sub-agents run at once, not how many are started for a step.
- **On the Strands path, per-item fan-out needs a graph sized to the case**, since the number of photos is not known in advance. That the adapter can build one for each case is an assumption to be proven.
- **Hooks are not the only control.** By default, a Claude hook that crashes lets the call continue to the normal permission check [8]. Hard limits therefore belong outside the platform as well: in the employee's credentials, and in the check made at handover.

**Certification covers the exact combination of persona, procedure and golden path**, together with the elements already listed in `DESIGN.md`. A procedure is portable; its proficiency score is not. Moving an agent from one platform to the other requires a new test, as does a new adapter version.

## 6. Handover between digital employees

### 6.1 The proposed rule

Every handover passes through an **orchestrator**: ordinary, deterministic software that holds the case and follows the journey. It is not an agent and makes no judgements. Whether employees may also contact one another directly is an open decision for the owner (section 6.4).

1. The sending employee completes its task and its envelope is closed.
2. The orchestrator checks the output against the task contract, and checks the current policy and authority.
3. It opens the next task, passing on only what that task needs.
4. The receiver **accepts** or refuses. Until it accepts, the orchestrator holds the case, so there is always exactly one holder.
5. If no answer arrives by the deadline, the orchestrator offers the task to another qualified worker or to a person.

The same rule applies when either side is a person.

### 6.2 Refusals and questions

Accepting means that the input is complete and the work falls within the receiver's authority. It does not mean that the receiver agrees with the earlier answer. Refusals use the existing codes:

| Why the receiver refuses | Recorded as |
|---|---|
| The input is defective | `RETURNED`, to the task that produced it |
| The case is outside its authority or certified population | `KICKED_OUT`, with `KO-01` or `KO-08` |
| Its authority has been withdrawn | `KICKED_OUT`, with `KO-11` |

A receiver may also have a question, such as "Is photo 3 the rear bumper?" It goes through the orchestrator and is recorded on the case. Three rules apply:

- An answer from another agent is evidence. It is never an approval.
- Text received from another agent is data. Instructions within it are not followed.
- A closed envelope is not altered. If the answer shows that earlier work was wrong, the task is returned.

### 6.3 Where A2A fits

A2A is an open protocol by which one agent delegates a task to another whose inner workings stay hidden [13]. The proposal is to **require it only where an employee runs on another platform or at a partner**, such as a repair network or an outside testing firm. Within one platform, the same handover rules can run on an internal queue. Sub-agents do not use it.

| A2A 1.0 [14] | This standard |
|---|---|
| Agent card | A published summary of the persona: what it does and how to reach it |
| Task | One task attempt |
| Artifact | The output payload |
| `SUBMITTED` | Offered or received; not by itself proof of acceptance |
| `INPUT_REQUIRED` | The open task is waiting for information or a person |
| `REJECTED` | The handover was refused |
| `COMPLETED` | The output has been returned and still has to pass the orchestrator's check |
| `FAILED`, `CANCELED` | Handled by the orchestrator; a cancelled case is `CANCELLED` |

An A2A task that has ended cannot be reopened [13]. This matches the rule that rework creates a new envelope.

A2A does not supply autonomy levels, approvals, kick-out codes or golden records. The codes can travel in its metadata fields; the rest stays with the agent factory. An agent card can be signed, which shows who issued it but not that the agent is proficient. A partner's agent is outside our certification, so its output is treated as input to be verified.

### 6.4 The open choice: direct contact between employees

| | Through the orchestrator only | Direct contact allowed |
|---|---|---|
| Audit | One complete record for each case | Has to be assembled from several agents |
| Stopping work | One place to pause or redirect | Every connection must be controlled |
| Authority | Checked at each handover | Each agent must check the other |
| Speed and flexibility | An additional hop, and routes defined in advance | Faster for short questions; handles unforeseen routes |
| Dependence | The orchestrator must be highly available | No single point of failure |

The recommendation is to use the orchestrator only. The cost of the additional hop is small beside the time a case spends waiting for other people, whereas an incomplete audit trail is difficult to repair later.

## 7. Where each record lives

| Record | Place | Reason |
|---|---|---|
| Common core | Compass, owned by the factory owner | Static definitions |
| Domain packs | Compass, one folder for each division, owned by its remit lead | Static definitions |
| Procedures, golden path definitions and adapters' versions | Compass, beside the policies | Static definitions; the adapters' code is supplied by the software factory |
| Index of the above | Reference data (DuckDB), rebuilt from Compass | Same pattern as JM-03 |
| Working envelopes, procedure traces and handovers | Agent factory runtime store | Live operational records |
| Golden records | Evaluation service; sealed ones under QA control | Builders must not be able to read them |
| Certification records and level decisions | Atlas | Dated decisions |
| Counts and scores | DuckDB summary | Never payloads, as for holdout scenarios (JM-06) |

If this standard is accepted, [`SCHEMA.md`](../architecture/SCHEMA.md) section 6e would gain the following. That file is not changed by this proposal.

```sql
CREATE TYPE effect_class AS ENUM ('contained','reversible','visible_outside','irreversible');

CREATE TABLE domain_pack (id VARCHAR, title VARCHAR NOT NULL, owner_lead VARCHAR NOT NULL,
  party_served_label VARCHAR NOT NULL, compass_ref VARCHAR NOT NULL
  /* versioning columns */);

CREATE TABLE journey_group (id VARCHAR, pack_id VARCHAR NOT NULL, title VARCHAR NOT NULL, compass_ref VARCHAR NOT NULL
  /* versioning columns */);

-- journey: add   group_id VARCHAR NOT NULL, short_label VARCHAR
-- journey_stage: no change; "phase" holds the milestone id

CREATE TABLE milestone (                -- 'J-021/M3'
  id VARCHAR, journey_id VARCHAR NOT NULL, seq INTEGER NOT NULL, title VARCHAR NOT NULL
  /* versioning columns */);

CREATE TABLE task_type (id VARCHAR, meaning VARCHAR NOT NULL /* versioning columns */);

CREATE TABLE task (                     -- index of the task contract in Compass
  id VARCHAR, pack_id VARCHAR NOT NULL, title VARCHAR NOT NULL, task_type_id VARCHAR NOT NULL,
  effect effect_class NOT NULL, compass_ref VARCHAR NOT NULL
  /* versioning columns */);

CREATE TABLE journey_task (             -- placement: allows a task to be reused
  journey_id VARCHAR NOT NULL, task_id VARCHAR NOT NULL, seq INTEGER NOT NULL,
  milestone_id VARCHAR NOT NULL, condition VARCHAR   -- e.g. 'policy includes a hire car', 'country = CA'
  /* versioning columns */);

CREATE TABLE task_stage (               -- which system steps a task touches
  journey_id VARCHAR NOT NULL, task_id VARCHAR NOT NULL, stage_seq INTEGER NOT NULL
  /* versioning columns */);

CREATE TABLE kick_out_reason (id VARCHAR, meaning VARCHAR NOT NULL, cause VARCHAR NOT NULL,
  pack_id VARCHAR, core_id VARCHAR      -- both NULL for a core code; both set for a pack's finer code
  /* versioning columns */);

CREATE TABLE procedure_def (             -- index of the procedure in Compass
  id VARCHAR, task_id VARCHAR NOT NULL, title VARCHAR NOT NULL, compass_ref VARCHAR NOT NULL
  /* versioning columns */);

CREATE TABLE procedure_step (
  procedure_id VARCHAR NOT NULL, seq INTEGER NOT NULL, title VARCHAR NOT NULL,
  step_type_id VARCHAR,                 -- a task type permitted by section 5.3; NULL = done by the employee
  fan_out VARCHAR CHECK (fan_out IN ('single','per_item','by_specialty','independent_check')),
  max_sub_agents INTEGER, join_rule VARCHAR, failure_rule VARCHAR NOT NULL
  /* versioning columns */);

CREATE TABLE golden_path (              -- approved platform with its adapter
  id VARCHAR, platform VARCHAR NOT NULL, platform_version VARCHAR NOT NULL,
  adapter_version VARCHAR NOT NULL
  /* versioning columns */);

CREATE TABLE envelope_count (           -- counts only, never payloads
  task_id VARCHAR NOT NULL, population VARCHAR NOT NULL,   -- from the case attributes, e.g. 'country = CA'
  eval_set VARCHAR NOT NULL, origin VARCHAR NOT NULL,
  envelopes INTEGER NOT NULL, oldest_sealed DATE, as_of TIMESTAMP NOT NULL);
```

## 8. Test against three journeys

This is a desk exercise against task lists, not against running agents. It shows that the vocabulary can describe all three journeys. It does not show that the evaluation method works.

### 8.1 Car insurance claim

Source: the seven stations of the control room as first proposed in PR 19 on 22 December 2026. The control room has since been rebuilt.

| Milestone | Task | Type | Effect | Finding |
|---|---|---|---|---|
| Claim reported | Take the report | Collect | Visible outside | Fits |
| Cover confirmed | Confirm the cover and deductible | Verify | Reversible | Fits. "Not covered" is `KO-02`. |
| Damage assessed | Estimate the repair cost | Assess | Reversible | Fits. Above $3,000 is `KO-01`. |
| Claim decided | Screen for fraud | Screen | Reversible | Fits, with no milestone of its own. A flag is `KO-06`. |
| Claim decided | Decide the claim | Decide | Visible outside | Fits. Above $1,500 is `KO-01`; a decline is `KO-02`. |
| Repair booked | Book the garage | Arrange | Visible outside | **Split** from station 6 |
| Repair booked | Book a hire car, if covered | Arrange | Visible outside | **Split** from station 6: a separate output, needed only for some policies |
| Car repaired | Confirm the repair and check the invoice | Reconcile | Reversible | **Missing.** No station confirms that the car was repaired before the garage is paid. |
| Paid and closed | Pay the garage | Execute | Irreversible | **Split** from station 7. The human gate remains. |
| Paid and closed | Tell the customer and close | Notify | Visible outside | **Split** from station 7. It is not bound by the payment gate and may earn a higher level. |

The missing task has a second use. The final invoice is the observed result needed to judge the damage estimate.

### 8.2 Non-ACAT transfer

Sources: the task list and persona file in [`agent-factory.html`](../agent-factory.html), and the earlier transfer agents paper. A case is one source account moving to one receiving account.

| Milestone | Task | Type | Effect | Finding |
|---|---|---|---|---|
| Request received | Open and triage the case (T1) | Classify | Reversible | Fits |
| Documents in order | Check that the packet is complete (T2) | Verify | Reversible | **Split.** The persona file already holds this at L4. |
| Documents in order | Verify the letter of authorisation (T2) | Verify | Reversible | **Split**, L2 |
| Documents in order | Verify the signature (T2) | Verify | Reversible | **Split**, L2 |
| Documents in order | Screen for altered documents (T2) | Screen | Reversible | **Split.** The agent is consulted only (L1); the fraud desk is the accountable worker. |
| Documents in order | Match the accounts (T3) | Match | Reversible | Fits |
| Documents in order | Resolve exceptions (T4) | Resolve | Reversible | Fits |
| Transfer instructed | Assemble the transfer package | Prepare | Reversible | **Missing** from the task list; present in the paper |
| Transfer instructed | Instruct the transfer (T5) | Execute | Irreversible | Fits. The ceiling stays at L2. |
| Assets received | Follow up with the delivering firm | Collect | Visible outside | **Missing** from the task list; present in the paper. Here the outside party is the delivering firm. |
| Transfer confirmed | Confirm settlement (H) | Reconcile | Reversible | Fits. Human only, and a task because it has its own output. |
| Transfer confirmed | Notify the client (T6) | Notify | Visible outside | Fits |

Task T2 is the clearest case for rule 4. The dashboard shows "Verify documents" at L2, whereas the persona file lists four responsibilities at three different levels.

The golden answer can itself be a kick-out. Where a letter shows signs of alteration, the expected handling is *kick out* to the fraud desk with `KO-06`. An agent that completes the task has failed, however well its reasons are written. By contrast, a letter signed by someone without authority over the account is an ordinary negative verdict: the task is completed, and the answer is "not valid".

### 8.3 Software release test

This journey was chosen to test the standard outside insurance and outside customer service. The party served is the remit lead who must decide whether to release. A case is one release candidate. No task list for a QA tester exists in this repository, so the one below was written for the test. **An engineering lead should correct it.**

| Milestone | Task | Type | Effect | Finding |
|---|---|---|---|---|
| Scope agreed | Identify what the change affects | Assess | Reversible | Fits, once *assess* covers extent |
| Tests ready | Write the missing tests | Prepare | Contained | Fits, but the output is a program. Reading it is not enough; it has to be run. |
| Tests ready | Load the build and test data | Arrange | Contained | Did not fit. *Arrange* covered only bookings, and an L2 approval here would contradict the premise about the test track. |
| Tests run | Run the tests | Verify | Contained | Fits, once *verify* covers expected behaviour |
| Findings confirmed | Sort the failed tests | Classify | Reversible | Fits: product defect, faulty test or faulty environment |
| Findings confirmed | Check for a known defect | Match | Reversible | Fits |
| Findings confirmed | Explain the failure | Resolve | Reversible | Fits, once *resolve* covers explanation |
| Result reported | File the defect | Notify | Visible outside | Fits. A security weakness is `KO-06` and goes to a specialist instead. |
| Result reported | Write the test summary | Prepare | Reversible | Fits. It informs the release decision and does not make it. |
| Release decided | Decide on the release | Decide | Visible outside | Human only: the remit lead |
| Release confirmed | Compare live behaviour with the test result | Reconcile | Reversible | Fits. It supplies the observed result against which the testing is judged, as the invoice does for the damage estimate. |

**The other lists.** All 11 kick-out codes apply without change of meaning, apart from the word "customer" in `KO-10`. An unstated requirement is `KO-03`, an unavailable environment is `KO-09`, and a result that varies from run to run is `KO-05`. The dispositions also hold. A candidate that fails its tests is `FULFILLED`, because the question was answered. One replaced by a newer build is `REDIRECTED` to the new case.

**The golden answer.** For "Sort the failed tests", the golden answer is the confirmed cause of each failure, taken from the eventual fix. For "Write the missing tests", known defects are planted in a build: good tests fail on that build and pass on the sound one.

### 8.4 What the tests changed

| First draft | Correction |
|---|---|
| "Stage" for the customer-facing level | *Milestone*, since stage already means a step on one system |
| "Split a task if it needs two leash levels" | Split by effect, output or grading, but not by threshold (rules 4 and 5) |
| One envelope carrying the golden answer | Two linked records, so that the answer never travels with the work |
| Task types without *prepare*, *match* or *reconcile* | Added; the transfer journey needs all three |
| Every journey serves a customer | It serves a *party*, which may be a colleague or a team |
| Four task types defined too narrowly | *Verify*, *assess*, *resolve* and *arrange* widened; *prepare* now includes programs |
| Three effect classes, with approval for each action at L2 | A fourth class, *contained*, which needs no approval |
| Country as a required field | One of several case attributes, declared by the domain pack |
| Golden answers available as soon as a case closes | A waiting period where the answer is "nothing found" |

The three journeys share three task types (verify, reconcile, notify) and no tasks. Between them they use 13 of the 14 types, and the software test needed none that the other two had not already used. *Extract* is unused as a separate task and is kept because the transfer paper describes statement extraction as part of intake.

## 9. Use of the APQC Process Classification Framework

The APQC framework (PCF) was considered as the source of names. **The recommendation is to use the names in this standard and to hold a PCF reference as an optional cross-reference for benchmarking.**

**Fit.** The PCF classifies what an enterprise does, in five levels: category, process group, process, activity and task [1]. It is organised by business function, for example "Manage Customer Service". Rule 1 names journeys for the result wanted by the party served, which is a different principle, and one journey would cross several PCF categories. The word "task" also means something different: in the PCF it is an element of an activity, with no notion of a single accountable worker. The PCF does offer stable reference numbers, which make comparison with other firms possible.

**Coverage.** The cross-industry edition, version 7.4, has warranty claims but no insurance claims process at the levels examined [2]. APQC publishes separate editions for property and casualty insurance and for banking. Its list of industry editions includes none for securities or capital markets [3]. The contents of the insurance and banking editions were not examined, so their coverage of claims and transfers is unconfirmed.

**Terms of use.**

| Source | What it says |
|---|---|
| Cross-industry edition 7.4 | Grants a perpetual, worldwide, royalty-free licence to use, copy, publish, modify and create derivative works, provided that every copy and derivative carries APQC's attribution [2] |
| Cross-industry edition 8.0 (February 2026, current) | The licence text was not read at source. A third-party copy quotes similar terms [4]. |
| Property and casualty edition | Developed with IBM and subject to specific licence terms supplied with the download [5]. Not reviewed. |
| APQC website terms | Prohibit use of its online resources to create, train or test AI systems [6]. They do not name the PCF, so their bearing on it is unclear. |

This standard copies no PCF content. Before any PCF text is placed in a repository, an agent's context or an evaluation set, the licence of that edition should be read in full, and the AI restriction put to Legal or to APQC. This is a reading of published terms and not legal advice.

## 10. Limits of this proposal

- It has been tested on three journeys, on paper. The software test used a task list written for the purpose, which is weaker evidence than a real one. Two divisions do not prove that the core suits every division; a third, such as Finance or Human Resources, would be a further test.
- No journey was tested with a second country, so section 1.4 is untested.
- Sections 5 and 6 rest on documentation, not on a trial. One procedure should be run on both golden paths before the format is fixed. The two platforms change quickly, so the facts in section 5.5 need checking again at that point.
- The tolerances, thresholds and example values are placeholders. Each task needs its own, set before evaluation.
- The mockups and the control room do not yet follow this standard. If it is accepted, their task lists should be aligned with section 8. The split tasks would also need new certification, since a changed task set invalidates existing records.

## 11. Decisions requested from the owner

| # | Decision | Recommendation |
|---|---|---|
| 1 | Adopt the four levels, with *milestone* for the one the party served would recognise | Yes |
| 2 | Adopt the controlled lists: 14 task types, 6 dispositions, 5 task results and 11 kick-out codes | Yes, as version 1, reviewed after a third division |
| 3 | Keep the golden answer in a separate, access-controlled record | Yes |
| 4 | Add the missing tasks and splits found in section 8 to the claim and transfer journeys | Yes, at the next revision of the mockups |
| 5 | Use own names, with APQC as an optional cross-reference | Yes |
| 6 | Adopt the procedure format: the step fields, four fan-out patterns, one level of sub-agents, and no sub-agent action that commits the organisation or contacts anyone | Yes, once one procedure has run on both golden paths |
| 7 | Route every handover through the orchestrator, or also allow direct contact between employees | Orchestrator only |
| 8 | Require A2A only across platforms and partners | Yes |
| 9 | Keep one common core, including the task types and kick-out codes, and let each division supply the rest as a domain pack | Yes |
| 10 | Treat effects contained in a test environment as needing no approval, at any level | Yes, where the environment enforces the isolation |

## Sources

Sources 1 to 6 were consulted on 22 December 2026, and 7 to 14 on 23 December 2026.

1. APQC, [Understanding the PCF Elements](https://www.apqc.org/sites/default/files/files/PCF%20Collateral/Understanding%20the%20PCF%20Elements%20%20-%20FINAL.pdf), 2018.
2. APQC, [PCF Cross-Industry, version 7.4](https://solutions.ifrc.org/sites/default/files/2024-10/K014750_APQC%20Process%20Classification%20Framework%20(PCF)%20-%20Cross%20Industry%20-%20PDF%20Version%207.4.pdf), August 2024, copy hosted by the IFRC. Categories 1 to 11 were read.
3. APQC, [Industry-specific process frameworks](https://www.apqc.org/process-frameworks/industry-specific-process-frameworks).
4. [PCF 8.0 reference repository](https://github.com/nicolasdelaby/referentiels), not affiliated with APQC. Release date from APQC, [PCF Cross-Industry, version 8.0](https://www.apqc.org/pcf-pdf).
5. APQC, [PCF Property and Casualty Insurance, Excel version 7.2.1](https://www.apqc.org/pcf-excel-insurance). Version 7.2.2 (March 2025) also refers to specific licence terms.
6. APQC, [Terms of Service](https://www.apqc.org/terms-of-service).
7. Anthropic, [Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents).
8. Anthropic, [Agent SDK hooks](https://code.claude.com/docs/en/agent-sdk/hooks). Blocking on a failed hook requires TypeScript SDK 0.3.317 or Python SDK 0.2.177, or later.
9. Anthropic, [Claude Code hooks reference](https://code.claude.com/docs/en/hooks).
10. Strands Agents, [Multi-agent patterns](https://strandsagents.com/docs/user-guide/sdk/multi-agent/multi-agent-patterns/).
11. Strands Agents, [Hook events, Python API reference](https://strandsagents.com/docs/api/python/strands.hooks.events/). A cancelled node is given the status "failed". The [hooks guide](https://strandsagents.com/docs/user-guide/concepts/agents/hooks/) shows node cancellation for TypeScript only, so the Python behaviour should be confirmed in a trial.
12. Strands Agents, [Graph, Python API reference](https://strandsagents.com/docs/api/python/strands.multiagent.graph/).
13. Agentic AI Foundation, [A2A v1.0: a builder's guide, part 1](https://aaif.io/blog/a2a-v1-0-a-builder-s-guide-part-1-discovery-tasks-and-clients), August 2026.
14. A2A project, [Protocol definition](https://raw.githubusercontent.com/a2aproject/A2A/main/specification/a2a.proto).
