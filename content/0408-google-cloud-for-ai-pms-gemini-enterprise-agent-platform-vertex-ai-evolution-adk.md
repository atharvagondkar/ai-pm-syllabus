---
title: Google Cloud for AI PMs: Gemini Enterprise Agent Platform (Vertex AI evolution), ADK, Agent Runtime
group: Latest — Dec 2026 update
order: 408
---

# Google Cloud for AI PMs: Gemini Enterprise Agent Platform (Vertex AI evolution), ADK, Agent Runtime

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Google Cloud's Gemini Enterprise Agent Platform is the managed stack, evolved from Vertex AI, for building, deploying, governing and optimising enterprise agents on Google Cloud. For a PM it bundles four decisions that are often bought separately: which models are available (Gemini family plus third-party and open models in Model Garden), how agents are authored (Agent Development Kit, ADK, in code; Agent Studio / low-code builders for faster assembly), where they run (managed Agent Runtime with sessions, memory and scaling), and how they are controlled (agent gateway, identity, VPC Service Controls, customer-managed encryption keys, data-residency and audit logging). The product question is not whether the parts exist, but whether using the managed path shortens time-to-production without surrendering model choice or portability.

## 2. Intuition
Think of Vertex AI as the workshop where models were trained, tuned and served, and the agent platform as the factory floor built on top of it: workstations for building agents, a runtime that keeps them running with state, and inspectors who check identity, data boundaries and quality. A GCP-committed customer already has data in BigQuery, identity in Google Workspace or Cloud Identity, and network controls in VPCs; the platform's value is that an agent can reach that data under those existing controls instead of forcing a new security review for every tool. The risk is symmetrical: every managed convenience — proprietary memory, gateway policies, eval formats — is a future switching cost.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Platform evolution | Gemini Enterprise Agent Platform as evolution of Vertex AI; Agent Builder/Agent Engine folded in, renamed surfaces. | See failure table in section 9 |
| ADK | Agent Development Kit: code-first framework for single/multi-agent systems, graph-based sub-agent organisation. | See failure table in section 9 |
| Runtime, Sessions, Memory Bank | Managed agent hosting, session state, persistent memory; governance via identity/registry/gateway. | See failure table in section 9 |

### 3.1 Platform evolution
Gemini Enterprise Agent Platform as evolution of Vertex AI; Agent Builder/Agent Engine folded in, renamed surfaces. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 ADK
Agent Development Kit: code-first framework for single/multi-agent systems, graph-based sub-agent organisation. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Runtime, Sessions, Memory Bank
Managed agent hosting, session state, persistent memory; governance via identity/registry/gateway. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Google Cloud for AI PMs: Gemini Enterprise Agent Platform (Vertex AI evolution), ADK, Agent Runtime diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Platform evolution</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">ADK</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Runtime, Sessions,</tspan><tspan x="485" dy="15">Memory Bank</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Organise evaluation around Build, Scale, Govern, Optimise. **Build:** ADK gives code-first agent definitions, tool declarations and multi-agent orchestration that engineers can version and test; studio builders trade control for speed and suit internal copilots. **Scale:** Agent Runtime removes server management, session persistence and autoscaling, but the PM must still specify concurrency, timeout, retry and cost ceilings per agent. **Govern:** VPC-SC perimeters limit data exfiltration paths, CMEK puts encryption keys under customer control, regional endpoints pin processing, and the gateway centralises tool access, policy checks and logging. **Optimise:** tracing, evaluation and prompt/model versioning close the loop from production failures to fixes.

Model strategy is the commercial core. Gemini models usually get earliest platform integration, long context and multimodal features; third-party models in Model Garden hedge capability and price; open models suit data-sensitive or fine-tuned niches. Price the whole task, not the token:

```
cost_per_successful_task =
  (input_tokens x price_in + output_tokens x price_out
   + tool_calls x tool_cost + runtime_minutes x runtime_rate
   + human_review_minutes x loaded_rate)
  / tasks_meeting_quality_gate
```

Track time-to-production in weeks, eval pass rate on a customer-owned golden set, p95 latency, cost per successful task, and percentage of agent tools reachable only through the governed gateway. A platform claim is credible only when those five numbers move together.

## 6. Deep mechanism: what experts actually manage
Per Google Cloud's Next '26 materials, Gemini Enterprise Agent Platform is the evolution of Vertex AI, consolidating model selection/building and agent building with integration, DevOps, orchestration and security features, organised to build, scale, govern and optimise agents. ADK is the code-first path (Agent Studio the low-code path, exportable to ADK); Agent Runtime hosts agents; Sessions and Memory Bank hold state; governance components cover agent identity, registry and gateway. Distinguish Gemini Enterprise (employee-facing app) from the Agent Platform (developer platform). PM evaluation: data gravity (BigQuery/Workspace), Gemini model fit on own evals, ADK team familiarity, governance maturity, and migration path for existing Vertex AI assets. Verify current component names/GA in Google docs.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Migration cost}= \text{renamed surfaces}+\text{API changes}+\text{re-validation of evals/security}
$$

Rebrands are cheap; re-validating security controls and evals on renamed services is the real migration budget.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a logistics firm on GCP wants an agent that answers shipment-exception questions from BigQuery, Drive documents and a tracking API. You prototype in ADK with Gemini for reasoning and a smaller model for classification, deploy on Agent Runtime inside a VPC-SC perimeter, and route the tracking API through the gateway with per-user identity. The golden set has 300 historical exceptions labelled by operations staff. Suppose the agent resolves 78% without escalation at USD 0.11 per successful task, versus USD 2.40 fully loaded for a human handling each case in 6 minutes. Even at half the resolution rate, unit economics hold; the binding constraint becomes the 22% escalations, so you invest in retrieval quality for the top failure cluster rather than a larger model. Rollout goes to one region first because data-residency terms differ by customer contract.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical retailer on Google Cloud: existing Vertex AI pipelines move under Agent Platform; new support agent built in ADK, hosted on Agent Runtime, Memory Bank for customer context, governance via agent identity/registry. Eval parity check before/after migration: task success within 0.6 points, latency improved. Decision drivers were BigQuery data gravity and Workspace identity, not model benchmarks. Risk logged: component naming churn confuses procurement/security questionnaires — maintain a name-mapping appendix in customer-facing docs, dated and sourced.

## 9. Comparisons, trade-offs and failure modes
| Choice | Wins when | Costs / risks |
| --- | --- | --- |
| Managed Agent Runtime | Speed, sessions/memory, autoscaling matter | Proprietary state formats, less runtime control |
| Self-hosted ADK on GKE/Cloud Run | Portability, custom networking, existing platform team | You own scaling, patching, observability |
| Gemini-first | Multimodal, long context, GCP integration | Single-vendor capability and price exposure |
| Multi-model via Model Garden | Hedging, task-level routing, negotiation leverage | More eval surfaces, inconsistent behaviour |
| Studio / low-code build | Internal tools, non-engineer builders | Weak versioning, hard to test at scale |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Assuming Vertex AI familiarity transfers | **Assuming Vertex AI familiarity transfers:** agent identity, tool permissions and session state are new failure surfaces; a model endpoint that passed review does not make an autonomous tool-using agent safe. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Gateway bypass | **Gateway bypass:** if developers can call tools directly, audit logs and policy checks are decorative. Make the governed path the easiest path. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Memory without retention rules | **Memory without retention rules:** managed sessions quietly accumulate personal data; set TTLs, deletion and export before launch. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Region drift | **Region drift:** a model available in one region may route or log elsewhere; verify processing, storage and support-access locations separately. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Eval-free migration | **Eval-free migration:** moving a prompt from a notebook to the runtime changes context assembly; re-run the golden set on the deployed agent, not the prototype. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Assuming Vertex AI familiarity transfers:** agent identity, tool permissions and session state are new failure surfaces; a model endpoint that passed review does not make an autonomous tool-using agent safe.
- **Gateway bypass:** if developers can call tools directly, audit logs and policy checks are decorative. Make the governed path the easiest path.
- **Memory without retention rules:** managed sessions quietly accumulate personal data; set TTLs, deletion and export before launch.
- **Region drift:** a model available in one region may route or log elsewhere; verify processing, storage and support-access locations separately.
- **Eval-free migration:** moving a prompt from a notebook to the runtime changes context assembly; re-run the golden set on the deployed agent, not the prototype.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Customer estate on one cloud | Default to that cloud unless eval/regulatory gap is decisive | Fighting identity/networking gravity |
| Vendor discount for long commit | Price exit cost and portability clauses into the deal | Discount bought with dependence |
| Regional/regulatory constraint | Verify processing residency and support-access paths | Residency claim failing legal review |
| Platform rebrand/GA change | Re-verify names, scope and pricing in primary docs; update artefacts | Questionnaires answered with stale facts |

## 11. Code / artefact

```python
# Score platforms on estate-first criteria; weights agreed before demos
CRITERIA = ["estate_fit", "identity_governance", "model_eval_on_own_tasks",
            "agent_runtime", "data_residency", "unit_cost", "exit_portability"]

def score_platforms(candidates, weights):
    assert abs(sum(weights.values()) - 1.0) < 1e-9
    ranking = []
    for name, scores in candidates.items():
        total = sum(weights[c] * scores[c] for c in CRITERIA)
        ranking.append((name, round(total, 3), scores))
    return sorted(ranking, key=lambda x: -x[1])

# Re-run at renewal or after major platform changes; archive dated evidence.
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| migration eval parity | Directly tied to platform evolution and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| ADK development velocity | Directly tied to adk and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| runtime cost per session | Directly tied to runtime, sessions, memory bank and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| governance control coverage | Directly tied to platform evolution and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| name-mapping currency in docs | Directly tied to adk and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: A GCP-committed customer asks why not build on another cloud's agent stack?** A: Start from data gravity, identity and existing security approvals; quantify migration and re-review cost, then concede where the rival is stronger, such as a specific model, and propose routing only that workload out if policy allows.

**Q: How do you price this deployment?** A: Cost per successful task with token, tool, runtime and human-review components, a quality gate in the denominator, and sensitivity at half adoption and double token volume.

**Q: What governance do you specify on day one?** A: VPC-SC perimeter, CMEK where required, regional pinning, gateway-only tool access, per-agent identity, audit-log export and memory retention limits.

**Q: When is ADK wrong?** A: When the team needs a framework-agnostic codebase across clouds, or the agent is a simple deterministic workflow that plain code handles more cheaply and predictably.

**Q: How do you compare hyperscaler AI platforms?** A: Estate/identity fit, model evals on own tasks, agent runtime maturity, residency, fully loaded unit cost and exit — weighted before demos, evidenced from primary docs.

**Q: What is your lock-in mitigation?** A: Portable agent code, standard protocols, owned prompts/evals, export-tested data/memory/traces, contractual egress/portability terms, rehearsed exit.

**Q: When is multi-cloud worth its tax?** A: When customer estate, regulation or capacity risk demands it and revenue covers duplicated operations; otherwise deliberate single-cloud with exit plan.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Provisioned throughput at 60% of on-demand price; expected utilisation 45%. Buy?

**Solution.** No: break-even utilisation is 60%. At 45% provisioned costs more per unit than on-demand.

**Problem 2.** Discount 20% for 3-year commit; exit cost estimated USD 150,000; annual spend USD 400,000. Evaluate.

**Solution.** Headline saving USD 240,000 over term versus exit exposure and lost flexibility. Negotiate portability/termination terms; risk-adjust before signing.

**Problem 3.** Security review asks where inference processing occurs. Answer standard?

**Solution.** Named regions for processing and rest, deployment type, subprocessor list, support-access controls and retention — evidenced, dated, from primary docs.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for google cloud for ai pms and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Four pillars: Build (ADK/Studio), Scale (Agent Runtime), Govern (gateway, VPC-SC, CMEK), Optimise (tracing, evals).
- Vertex AI heritage: Model Garden, tuning, endpoints; new layer: agents, sessions, memory, gateway.
- Core metrics: time-to-production, eval pass rate, p95 latency, cost per successful task, gateway coverage.
- Price tasks, not tokens; include human escalation in unit economics.
- Verify residency for processing, storage, logs and support access as four separate facts.
- Split the bundle: Platform evolution; ADK; Runtime, Sessions, Memory Bank — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- AWS, Amazon Bedrock AgentCore overview — https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html (primary; verify current services, GA status and pricing).
- Google Cloud, Google Cloud Next 2026 wrap-up — https://cloud.google.com/blog/topics/google-cloud-next/google-cloud-next-2026-wrap-up (primary; Gemini Enterprise Agent Platform as evolution of Vertex AI, ADK).
- Microsoft Learn, What is Microsoft Foundry? — https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry (primary; Foundry resource model, Azure OpenAI upgrade path, model catalogue).
- Regulatory/certification primary sources at use time: SOC 2 / ISO 27001 scope statements, HIPAA, GDPR and India DPDP texts, and each cloud's trust centre.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
