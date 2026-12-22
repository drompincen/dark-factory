# Agent factory: open-source options

2026-12-22 · **Proposed options note (not yet adopted)**

This note maps active open-source projects to the proposed agent factory in [`agent-factory/DESIGN.md`](DESIGN.md) and the mockups in [`agent-factory.html`](../agent-factory.html). It does not change that design. [`command-center/DESIGN.md`](../command-center/DESIGN.md) is also unchanged. Simulated figures in the mockups remain illustrative. Nothing here shows that the factory, or any candidate, is done or proven.

Project metadata (licence, language, stars, last push where recorded) was checked against the GitHub API on 22 December 2026. Each listed URL returned HTTP 200 on that date. Stars are a snapshot, not a quality score.

## Purpose and status

The factory releases a persona, not a model. A persona (scope) is bound to tasks within journeys (work) and to policies and procedures (how). It earns autonomy one task at a time by passing evaluations against ground truth (proficiency), and it keeps that autonomy only while production measurements stay above a floor (leash). Three duties stay apart: the evaluation service produces evidence; the remit lead approves a promotion for an exact task and release bundle; the leash verifies the decision and is the only component that activates, narrows or revokes live execution authority.

This note asks, for three layers of that design, which open-source projects can supply a building block, and which controls must remain custom:

| Layer in this note | Piece in `DESIGN.md` | Question |
|---|---|---|
| Persona | Scope (Persona repo in Compass) | How is a signed, versioned persona declared, without granting live authority? |
| Evals / Gym | Proficiency (evaluation service) | How are ground truth, the three sets, policy-clause scorers and journey replay run, given that the design currently names a customised Braintrust deployment? |
| Control plane | Leash | How is the dispatch-time check, the L0–L4 ladder, demotion, the kill switch and credential isolation enforced? |

The command center is implemented in Java (decided 2026-12-08). The architecture stays language-neutral. A Java runtime is therefore a fit criterion for the persona and control-plane layers; evaluation tooling may remain Python if the certified unit, holdouts and certification records stay under factory control.

Status: proposed options for owner review. Adoption of any candidate would be a later decision, recorded separately.

## Summary recommendation

| Layer | Recommended open-source building blocks | Custom build boundary |
|---|---|---|
| Persona (Scope) | Custom JSON-Schema-validated `persona.yaml` in Compass, signed with [sigstore cosign](https://github.com/sigstore/cosign) or an A2A-style JWS. [Agent Skills](https://github.com/agentskills/agentskills) (`SKILL.md`) for bound policy and SOP text, optionally loaded in Java via [Spring AI Agent Utils](https://github.com/spring-ai-community/spring-ai-agent-utils). Optional trial: compile the signed persona into [Google ADK Java](https://github.com/google/adk-java) config, with before-tool callbacks calling the leash. | Owner, signature, per-task RACI, required proficiency, escalation targets, data classes, explicit not-allowed actions, bound policy versions, rate/budget/confidence limits, and the rule that the persona declares authority without granting it. Certification pin: persona version + task set version + policy bundle + model/prompt pin + tool/CLI versions. |
| Evals / Gym (Proficiency) | [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) with [METR Hawk](https://github.com/METR/hawk) for isolated holdout grading. [Langfuse](https://github.com/langfuse/langfuse) as the open-source substitute for Braintrust (datasets, experiments, judges, production traces, human labelling). [tau2-bench](https://github.com/sierra-research/tau2-bench) and [AppWorld](https://github.com/StonyBrookNLP/appworld) as templates for policy-and-tool gyms and L4 journey replay. | Holdout sealing and 90-day rotation; provenance tags (collected, fabricated, adversarial); clause IDs on scorers and a coverage report; signed certification bundles written to Atlas; mapping from score breaches to leash actions. |
| Control plane (Leash) | [Microsoft Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit) as the leash core, with a durable approval store in place of `InMemoryApprovalStore`. [agentgateway](https://github.com/agentgateway/agentgateway) in front of tools and MCP servers. [SPIRE](https://github.com/spiffe/spire) for a service identity per persona version. [Temporal](https://github.com/temporalio/temporal) for durable approval queues and in-flight cases. [Open Policy Agent](https://github.com/open-policy-agent/opa) (or Cedar / Cerbos) for deterministic policy evaluation. | L0–L4 ladder per persona and task; remit-lead signed promotions; eval-score-driven demotion; per-task and per-case authority record next to Atlas; irreversible ceiling; fail-closed dispatch-time check bound to action, case revision and release bundle. |

Evaluation produces evidence. The remit lead approves promotions. The leash enforces live authority and can narrow it without waiting for approval. Reinstatement needs a fresh decision. No candidate in this note collapses those three duties into one product.

---

## 1. Persona layer (Scope)

### 1.1 Requirements from the design

From [`DESIGN.md`](DESIGN.md) and the Scope screen in [`agent-factory.html`](../agent-factory.html):

| Requirement | Design statement |
|---|---|
| Signed, versioned definition | The remit lead owns the persona in Compass (Persona repo). The mockup path is `personas/document-verifier/persona.yaml`. Contents: purpose, per-task RACI, required proficiency, escalation targets, and an autonomy ceiling for irreversible tasks. |
| Authority declared, not granted | The persona lists tool operations, scope, risk class, data classes, explicit not-allowed actions, bound policy and SOP versions, and rate, budget and confidence limits. Live authority is activated, narrowed or revoked only by the leash. Agents never hold credentials that bypass the leash. |
| Pinning | Certification attaches to persona version + task set version + policy bundle + model/prompt pin + tool/CLI versions. A change to any element invalidates the record for the affected tasks. |
| Language | Command center is Java; the architecture stays language-neutral. A persona loader that can run on the JVM is preferable; a Python-only runtime is a gap for this estate. |

The persona is a static definition. It belongs in Compass, next to the journey folders. It is not a runtime identity and not a live grant.

### 1.2 Comparison of verified candidates

| Project | Licence, language, stars, last push | What it supplies | Gap against the persona requirements |
|---|---|---|---|
| [Google ADK Java](https://github.com/google/adk-java) (config shared with [ADK Python](https://github.com/google/adk-python)) | Apache-2.0; Java (Python sibling); 1,829 stars (Python: 22,786); last push 22 Dec 2026 | YAML Agent Config (`LlmAgentConfig`); `includeContents` context boundary; before/after tool callbacks (a hook point for the leash); transfer limits | Experimental in Java. Runtime loader only: no owner, signing, per-task RACI, proficiency, escalation, data classes or authority scopes. |
| [Agent Skills spec](https://github.com/agentskills/agentskills) | Apache-2.0; spec/Python; 28,354 stars; last push 4 Nov 2026 | Portable `SKILL.md` folder format with YAML frontmatter and references for policy/SOP text | `allowed-tools` is an experimental hint, not enforcement. No versioning, signing or authority model. |
| [Spring AI Agent Utils](https://github.com/spring-ai-community/spring-ai-agent-utils) | Apache-2.0; Java; 715 stars | Loads Maven-versioned skills in Java; pairs with Agent Skills | Loader only. Does not define the persona schema or the leash. |
| [CrewAI](https://github.com/crewAIInc/crewAI) | MIT; Python; 62,136 stars; last push 22 Dec 2026 | YAML/JSON role, goal, backstory, tools, skills, wheel packaging | Python-only. Authority is a tool list. No signing or leash separation. |
| [Pydantic AI](https://github.com/pydantic/pydantic-ai) | MIT; Python; 21,868 stars; last push 22 Dec 2026 | YAML/JSON Agent Specs | Python-only. Runtime config only. No governance, signing or authority model. |
| [agentregistry](https://github.com/agentregistry-dev/agentregistry) | Apache-2.0; Go; 570 stars; last push 8 Dec 2026 | Registry to publish, version, curate and approve MCP servers, agents, skills and prompts | No persona schema, no owner signature per version, no certification link. |
| [A2A Agent Card](https://github.com/a2aproject/A2A) | Apache-2.0; spec; 27,048 stars; last push 16 Dec 2026 | Standard card with optional JWS `signatures` over canonical JSON | Describes external capabilities, not internal authority, tasks or proficiency. Useful as a signing pattern. |
| [sigstore cosign](https://github.com/sigstore/cosign) | Apache-2.0; Go; 6,559 stars | File signing, suitable for a remit-lead signature on `persona.yaml` | Signing only. Does not define persona content. |

### 1.3 Ruled out or weak

| Project | Reason recorded on 22 Dec 2026 |
|---|---|
| Letta Agent File `.af` ([letta-ai/agent-file](https://github.com/letta-ai/agent-file)) | Legacy and unsupported in Letta Code and Cloud. |
| [microsoft/autogen](https://github.com/microsoft/autogen) | Archived November 2026. |
| [microsoft/AgentSchema](https://github.com/microsoft/AgentSchema) | 28 stars; stale since July 2026. |
| [kagent](https://github.com/kagent-dev/kagent) | Kubernetes-bound. Better considered, if at all, with the control plane than as the persona definition. |
| OAP personas RFC ([openagentprotocol-OAP/oap-spec](https://github.com/openagentprotocol-OAP/oap-spec)) | 5 stars; empty file. |

### 1.4 Recommendation

Keep the persona as a custom, JSON-Schema-validated `persona.yaml` in Compass, owned and signed by the remit lead. Sign each version with cosign, or with an A2A-style JWS over canonical content. Bind policy and SOP text as Agent Skills (`SKILL.md`), pinned by version inside the persona; Spring AI Agent Utils can load Maven-versioned skills if the runtime is Java.

A signed persona may optionally be compiled into Google ADK Java config, with before-tool callbacks calling the leash. Treat that path as a trial only: ADK Java is experimental, and the YAML config does not carry owner, RACI, proficiency, data classes or authority scopes.

CrewAI, Pydantic AI and agentregistry can package or catalogue agents. None of them is the Scope record. The leash remains the only component that turns a declared authority into a live grant.

---

## 2. Evals / Gym layer (Proficiency)

### 2.1 Requirements from the design

From [`DESIGN.md`](DESIGN.md) and the Proficiency and Work screens:

| Requirement | Design statement |
|---|---|
| Ground truth | Three provenances on every case. **Collected**: past human work with known outcomes. **Fabricated**: generated cases, SME-sampled, capped at 25% of the holdout; fabricated evidence alone never supports a promotion above L2. **Adversarial**: forgeries, prompt injection, contradictory records; zero-tolerance scorers. |
| Three sets | Open practice set (builders and the agent). QA-owned sealed holdout, rotated every 90 days, unreadable by builders. Production sample, labelled by independent adjudication. |
| Policy-clause scorers | Code checks, fact lookups, SME-calibrated LLM judges, trace order checks, and cost/latency metrics. Every scorer carries the id of the clause it tests. Scorers are pinned to persona, task, policy, model and tool versions. |
| Journey replay | Required for L4. The Work mockup specifies a weekly replay of 200 closed cases, scoring the end-to-end outcome (settled correctly, on time, no client rework). Task scores can all pass while the journey fails. |
| Certified unit | Each certification run is pinned to persona version, task set version, policy bundle, model and prompt pin, and tool or CLI versions. The signed record is written to Atlas. |
| Separation | QA controls holdouts. The remit lead owns business risk and approves promotion. The leash enforces live authority. |

**Braintrust.** `DESIGN.md` names a customised Braintrust deployment as the evaluation service. Braintrust is commercial. Its self-hosting documentation now marks self-hosting as legacy for existing users and steers new users to bring-your-own-cloud (BYOC). An open-source substitute therefore has to cover datasets, experiments, scorers, logs with online scoring, human review queues and CI integration, while the factory still adds provenance tags, holdout sealing, the certified unit, clause ids, breach-to-leash mapping, reviewer calibration and the signed certification record.

### 2.2 Comparison of verified candidates

| Project | Licence, language, stars | What it supplies | Gap against the proficiency requirements |
|---|---|---|---|
| [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) (UK AI Security Institute) | MIT; Python; 3,607 stars | Datasets; code and model-graded rubric scorers; Docker sandboxes; third-party and CLI agent execution; full trajectory eval logs and a viewer | No holdout sealing or ACLs, provenance tags, clause IDs, certification record, or live production scoring. |
| [METR Hawk](https://github.com/METR/hawk) | MIT; Python; 161 stars (open-sourced 17 Dec 2026) | Runs Inspect tasks on Kubernetes in sandboxes behind a model-call proxy that holds provider keys and records calls independently (anti-gaming); S3/Postgres and a web viewer | AWS-only. New. Per-project ACLs still on the roadmap. |
| [Langfuse](https://github.com/langfuse/langfuse) | MIT outside `ee/` folders; TypeScript; 38,932 stars | Closest open-source match to Braintrust: datasets, experiments, LLM-judge and code evaluators, production trace evals, human labelling queues, cost/latency dashboards; self-hostable | Enterprise folders are not MIT. Same sealing, provenance and certification gaps as Braintrust. |
| [Harbor](https://github.com/harbor-framework/harbor) (Terminal-Bench team) | Apache-2.0; Python; 8,323 stars | Parallel containerized task sandboxes; separate verifier; open ATIF trajectory format | Coding and terminal focused. No ground-truth governance. |
| [tau2-bench](https://github.com/sierra-research/tau2-bench) | MIT; Python; 2,675 stars | LLM-simulated user persona + domain policy + tools + Gymnasium interface + post-run judges. Strongest template here for a policy-and-tool gym | Customer-service domains only. |
| [AppWorld](https://github.com/StonyBrookNLP/appworld) | Apache-2.0; Python; 575 stars | Controllable sandbox of simulated apps with APIs and an MCP server; graded on final DB state and unintended side effects. Closest pattern here to a digital twin for L4 journey replay | Research benchmark. Test data not fully hidden. |

### 2.3 Other checked projects

| Project | Licence, stars (where recorded) | Note |
|---|---|---|
| [DeepEval](https://github.com/confident-ai/deepeval) | Apache-2.0; 20,399 stars | Trajectory eval. Does not supply holdout governance or the certified unit. |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | MIT; 28,728 stars | Red-teaming. Useful for adversarial cases; not a certification service. |
| [NVIDIA NeMo Gym](https://github.com/NVIDIA-NeMo/Gym) | Apache-2.0; 1,442 stars | Gym environments. No factory ground-truth or sealing model. |
| [PrimeIntellect verifiers](https://github.com/PrimeIntellect-ai/verifiers) | MIT; 4,894 stars | Verifier library. No holdout ACLs or certification record. |
| [Braintrust AutoEvals](https://github.com/braintrustdata/autoevals) | MIT; 1,103 stars | Scorer library only. |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | Elastic License 2.0 | Not OSI open source. |
| [AgentBench](https://github.com/THUDM/AgentBench) | Last pushed February 2026 | Stale relative to the other gyms checked. |

### 2.4 Recommendation

Use Inspect AI, run under METR Hawk where isolated holdout grading is required, as the evaluation harness: datasets, code and model-graded scorers, sandboxes, and trajectory logs. Use Langfuse as the open-source substitute for the Braintrust surfaces the design currently assumes (datasets, experiments, judges, production traces, human labelling, cost and latency). Use tau2-bench as the template for a policy-and-tool gym, and AppWorld as the template for a simulated environment in which L4 journey replay can score end-to-end state and unintended side effects.

Build on top of those tools, under QA control:

- holdout sealing and 90-day rotation, with builders unable to read live holdouts;
- provenance tags on every case (collected, fabricated, adversarial), including the 25% fabricated cap;
- a scorer registry keyed by policy clause id, with a coverage report per persona;
- the certified unit pinned to each run, and a signed certification record written to Atlas.

Langfuse enterprise folders are outside the MIT licence; any self-hosted deployment should stay on the MIT tree unless the owner accepts the enterprise terms. Hawk is new, AWS-only, and does not yet ship per-project ACLs. Neither Inspect nor Langfuse replaces the custom sealing and certification work.

---

## 3. Control plane (the Leash)

### 3.1 Requirements from the design

From [`DESIGN.md`](DESIGN.md) and the Leash screen:

| Requirement | Design statement |
|---|---|
| Sole runtime authority | The leash activates, narrows or revokes live authority. Evaluation produces evidence. The remit lead approves promotions. The leash can narrow without waiting for approval. Reinstatement needs a fresh decision. |
| Dispatch-time check | On every action: active authority, current policy, case state, and any required approval, bound to the exact action, case revision and release bundle. Stale approvals are rejected. If authority cannot be verified, do not execute (fail closed). |
| Release ladder L0–L4 | Levels apply per persona and task. Irreversible tasks carry a ceiling set in the persona. Every upward transition requires the remit lead's signature on the exact version bundle, task, requested level and evidence record. |
| Continuous control | A sustained quality breach can demote the task. A critical incident or revoked policy pauses the affected actions and routes them to a human. Kill switch. Audit trail. |
| Tool-operation registry | Each operation, not merely each tool: permitted actions, resources, data class, side effects and approval requirements. Drafting a client message and sending it are different actions. |
| Credentials | Agents do not hold credentials that bypass the leash. A service identity per persona version, tokens scoped by autonomy level, and single-action revocation are listed as missing in the design. |

Release and approval are decided by deterministic code. Model judgment does not grant authority.

### 3.2 Comparison of verified candidates

| Project | Licence, language, stars | What it supplies | Gap against the leash requirements |
|---|---|---|---|
| [Microsoft Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit) | MIT; Python; 6,842 stars | Deterministic pre-tool checks; YAML/OPA/Cedar policies; `require_approval`; ADR 0030 action-bound, single-use, expiring, fail-closed approvals (`approval_protocol/`); kill switch; tamper-evident Merkle audit logs; SPIFFE/DID identity; MCP gateway | Shipped approval store is in-memory only (`InMemoryApprovalStore`). No L0–L4 ladder, signed promotions, or eval-score demotion. Its "maturity model" L0–L4 is unrelated to the factory ladder. |
| [agentgateway](https://github.com/agentgateway/agentgateway) | Apache-2.0; Rust; 6,992 stars | Linux Foundation proxy for MCP, LLM and A2A traffic; JWT auth; per-tool authz; guardrails; OpenTelemetry. External enforcement point so agents never hold bypass credentials | No approvals, autonomy levels, or case-state checks. |
| [Open Policy Agent](https://github.com/open-policy-agent/opa) | Apache-2.0; Go; 12,616 stars | Deterministic policy evaluation | No approvals, ladder, or audit store. |
| [Cedar](https://github.com/cedar-policy/cedar) | Apache-2.0; Rust; 1,976 stars | Alternative policy language and evaluator | Same boundary as OPA. |
| [Cerbos](https://github.com/cerbos/cerbos) | Apache-2.0; Go; 4,696 stars | Alternative policy decision point | Same boundary as OPA. |
| [Temporal](https://github.com/temporalio/temporal) | MIT; Go; 25,214 stars | Durable workflows with human-approval signals, retries and timeouts: approval queues, in-flight cases on demotion, unknown-outcome reconciliation | Leash logic is built on top. Temporal does not itself know L0–L4 or the certified unit. |
| [SPIRE](https://github.com/spiffe/spire) | Apache-2.0; Go; 2,680 stars | Short-lived workload identity per persona version | Autonomy-level scoping and single-action revocation remain custom. |
| [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector) | Apache-2.0; Go; 7,914 stars | Trace ingestion for the audit trail | Non-enforcing. Not immutable alone. |
| [Langfuse](https://github.com/langfuse/langfuse) | MIT outside `ee/`; TypeScript; 38,932 stars | Trace store and review queues that can feed the audit trail and production sample | Non-enforcing. Not a substitute for the leash. |

### 3.3 Other checked projects (not ranked)

The following were checked and are not ranked as leash building blocks: Obot, Bifrost, LiteLLM, agent-control, NeMo Guardrails, Guardrails AI, Argo Rollouts, flagd, OpenFGA, MCP gateway registry, and Arize Phoenix (Elastic License 2.0; not OSI open source). Guardrail libraries can sit behind a dispatch-time check. They do not hold the authority record, the ladder, or the remit lead's signed promotion.

### 3.4 Recommendation

Use the Microsoft Agent Governance Toolkit as the leash core: deterministic pre-tool checks, action-bound fail-closed approvals, kill switch, and tamper-evident audit logs. Replace `InMemoryApprovalStore` with a durable approval store before any L2 path is enabled; an in-memory store cannot survive process restart or support the seven-year audit retention shown in the mockup.

Place agentgateway in front of tools and MCP servers so that agents never hold credentials that bypass the leash. Issue a short-lived SPIRE identity per persona version. Use Temporal for durable approval queues, for cases in flight when a persona is demoted or paused, and for reconciliation when a dispatched action has an unknown outcome. Use OPA, Cedar or Cerbos for the deterministic policy evaluation the toolkit already accepts.

Build, next to Atlas:

- the L0–L4 ladder per persona and task, including the irreversible ceiling;
- remit-lead signed promotions on the exact version bundle, task, requested level and evidence record;
- eval-score-driven demotion, and critical-incident pause with human routing;
- the per-task and per-case authority record that the dispatch-time check reads.

The toolkit's maturity-model L0–L4 must not be reused as the factory release ladder. Command Center may display leash status. Atlas records the dated decisions. DuckDB projects summaries. None of those views grants tool access.

---

## 4. What stays custom

Open-source projects can run agents, grade trajectories, proxy tool traffic and evaluate policy. The factory's controlling records are specific to this design and stay custom, regardless of which candidates are later adopted.

| Custom control | Why a candidate does not supply it | Where it lives |
|---|---|---|
| Holdout sealing and 90-day rotation | Inspect, Hawk, Langfuse and the gyms grade cases they can read. None seals a QA-owned holdout that builders cannot read, or retires a holdout at 90 days. | Evaluation service, QA-owned; builders excluded |
| Ground-truth provenance tags | Collected, fabricated and adversarial must be tagged on every case, with the fabricated share capped and SME sampling recorded. Candidates treat a dataset as a dataset. | Evaluation datasets; reported on the certification record |
| Policy clause IDs on scorers | A scorer without a clause id cannot support the coverage report (tested coverage versus enforcement coverage). | Scorer registry; How / policy repo for the clause text |
| Signed certification bundles | Certification attaches to persona version + task set version + policy bundle + model/prompt pin + tool/CLI versions, and is signed. Experiments and eval logs are evidence, not the signed record. | Atlas |
| L0–L4 ladder per persona and task | Autonomy is earned per task. Irreversible tasks carry a persona ceiling. Toolkit maturity levels and product "agent modes" are different schemes. | Leash authority store; Atlas for dated transitions |
| Remit-lead signed promotions | Every upward transition requires the remit lead's signature on the exact bundle, task, requested level and evidence record. Approval queues in Temporal or the governance toolkit record a human decision; they do not encode this promotion rule. | Atlas; leash verifies before activating |
| Eval-score-driven demotion | Online scores on the production sample are compared with the certified score. A sustained breach demotes; a critical incident pauses. Evaluation products can raise a signal. The leash must apply the demotion without waiting for a new promotion. | Leash; Atlas for the dated decision |
| Durable authority store next to Atlas | The dispatch-time check needs current authority, policy, case state and approval, bound to action, case revision and release bundle, and must fail closed. `InMemoryApprovalStore` is not that store. Dashboards and DuckDB projections do not grant tool access. | Leash, with dated records in Atlas |

Until those controls exist, no open-source runtime, gym or gateway is a release path. The missing items already listed in `DESIGN.md` (tool and CLI registry, ground truth governance, agent identity and credentials, runtime and orchestration, journey-level evaluation) remain open.

## Sources

Design: [`agent-factory/DESIGN.md`](DESIGN.md), [`agent-factory.html`](../agent-factory.html). Project URLs and metadata: GitHub API and HTTP checks on 22 December 2026, as recorded in the comparison tables above. Braintrust self-hosting status is taken from Braintrust's current documentation as checked for this note (legacy self-hosting for existing users; BYOC for new users).
