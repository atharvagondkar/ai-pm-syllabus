---
title: AWS for AI PMs: Amazon Bedrock + Bedrock AgentCore (Runtime, Identity, Memory, Gateway)
group: Latest — Dec 2026 update
order: 407
---

# AWS for AI PMs: Amazon Bedrock + Bedrock AgentCore (Runtime, Identity, Memory, Gateway)

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
For AI PMs, AWS's AI stack splits into Amazon Bedrock — managed access to foundation models (first-party and third-party such as Anthropic Claude) with knowledge bases, guardrails, and evaluation features — and Bedrock AgentCore, the managed runtime for deploying agents: Runtime (serverless agent/tool hosting with session isolation), Identity (agent authentication integrated with corporate identity providers), Memory (managed short- and long-term agent memory), and Gateway (turning APIs and services into agent-accessible tools). Together they are AWS's answer to "run agents inside the customer's AWS account with enterprise controls".

## 2. Intuition
Bedrock is the model showroom and rental desk; AgentCore is the serviced office building where agents live: secure rooms per session, a front desk checking identity, filing cabinets for memory, and a switchboard connecting agents to company tools. Enterprises buy the building's security and address as much as the rooms.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Amazon Bedrock | Managed foundation-model access, knowledge bases, guardrails, evaluation; provisioned vs on-demand throughput. | See failure table in section 9 |
| AgentCore Runtime + Identity | Serverless agent hosting with per-session isolation; agent identity and outbound credential management. | See failure table in section 9 |
| AgentCore Memory + Gateway | Short/long-term agent memory; APIs/Lambda/existing MCP servers exposed as MCP tools. | See failure table in section 9 |

### 3.1 Amazon Bedrock
Managed foundation-model access, knowledge bases, guardrails, evaluation; provisioned vs on-demand throughput. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 AgentCore Runtime + Identity
Serverless agent hosting with per-session isolation; agent identity and outbound credential management. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 AgentCore Memory + Gateway
Short/long-term agent memory; APIs/Lambda/existing MCP servers exposed as MCP tools. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="AWS for AI PMs: Amazon Bedrock + Bedrock AgentCore (Runtime, Identity, Memory, Gateway) diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Amazon Bedrock</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">AgentCore Runtime +</tspan><tspan x="290" dy="15">Identity</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">AgentCore Memory +</tspan><tspan x="485" dy="15">Gateway</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Bedrock decisions: model selection from the catalogue by eval quality, price, latency, and regional availability; provisioned throughput versus on-demand pricing for predictable volume; guardrails and knowledge-base (managed RAG) features versus building your own. AgentCore decisions: Runtime hosts agent code/frameworks serverlessly with per-session isolation, support for long-running sessions, and MCP/A2A protocol support, priced on consumption — the PM metrics are cost per session/task, cold-start and session latency, and concurrency limits. Identity integrates corporate IdPs so agents act with scoped, auditable permissions rather than shared API keys; Gateway exposes existing APIs/Lambda functions as tools with authentication handled centrally; Memory provides managed conversation and long-term memory with the governance questions that follow (retention, deletion, per-tenant isolation). Networking is often decisive: VPC integration and private access to customer resources let agents reach internal systems without public exposure. Design pattern for customer-account deployment: agent in AgentCore Runtime, tools via Gateway to customer APIs, identity federated to the customer's IdP, data staying in the customer's account and region, traces exported to the customer's observability stack. Lock-in assessment: AgentCore-specific APIs and memory formats versus portable agent code and standard protocols; exit plan stated upfront. Verify current service details against AWS documentation when making commitments — capabilities and pricing evolve quickly.

## 6. Deep mechanism: what experts actually manage
Per AWS documentation, Bedrock AgentCore is a modular agentic platform usable with any framework and model; Runtime provides serverless hosting with session isolation and MCP/A2A support, Memory provides short-term conversational and long-term persistent memory, Gateway converts APIs/Lambda/services into MCP-compatible tools, and Identity provides agent identities and access management integrating corporate IdPs. Bedrock itself is the model layer. PM design pattern for customer-account deployment: agent in Runtime inside the customer account/VPC, tools via Gateway with scoped permissions, identity federated, memory retention/deletion governed, traces exported. Price the whole system — model tokens plus runtime/memory/gateway consumption — per task, and verify current capabilities/pricing in AWS docs; AgentCore has been expanding rapidly.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
C_{task}=C_{Bedrock\ tokens}+C_{Runtime\ session}+C_{Memory}+C_{Gateway\ calls}
$$

Four meters, one unit cost. Enterprise pricing that models only tokens will miss platform COGS.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a vendor sells a claims-processing agent to an insurer standardised on AWS. Deployment: models via Bedrock (Claude-class model selected by eval), agent hosted in AgentCore Runtime inside the insurer's account, Gateway exposing the claims API as tools with scoped permissions, Identity federated to the insurer's IdP so every tool call is attributable, Memory retaining case context with 90-day retention and deletion tooling. Cost model: model tokens plus Runtime consumption per session; at 40,000 claims/month the platform portion is a hypothetical USD 0.11 per claim against USD 0.38 model cost. The insurer's security review passes on VPC-private access and in-account data residency — the deciding factors, ahead of a rival platform's marginally cheaper tokens.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical insurer on AWS: Bedrock model selected by eval, agent in AgentCore Runtime in insurer account, Gateway exposing claims API, Identity federated to insurer IdP, Memory 90-day retention. At 40,000 claims/month, model cost USD 0.38/claim, platform consumption USD 0.11/claim, total USD 0.49 versus USD 6.20 manual handling. Security review passes on in-account data residency and VPC-private access. Lock-in mitigation: portable agent code, MCP-standard tools, exportable traces/memory, exit clause. Numbers labelled hypothetical; verify current AWS pricing before quoting.

## 9. Comparisons, trade-offs and failure modes
| Layer | AWS service | PM decision | Watch out |
|---|---|---|---|
| Model access | Amazon Bedrock | Catalogue choice, throughput pricing, guardrails | Regional availability, version pinning |
| Agent hosting | AgentCore Runtime | Consumption cost/session, session isolation | Cold starts, concurrency limits |
| Agent identity | AgentCore Identity | IdP federation, scoped permissions | Permission design per tool |
| Agent memory | AgentCore Memory | Retention, isolation, deletion | Lock-in of memory format |
| Tool access | AgentCore Gateway | API-to-tool conversion, auth | Tool schema quality still yours |
| Self-managed alternative | ECS/EKS + own harness | Control vs operations burden | On-call, scaling, security patching |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Shared API keys instead of identity | **Shared API keys instead of identity:** unattributable agent actions fail enterprise security review; federate identity with scoped permissions. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Memory governance gap | **Memory governance gap:** managed memory without retention/deletion/isolation policy becomes a compliance liability. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Consumption-cost surprise | **Consumption-cost surprise:** per-session runtime plus model tokens unmodelled at volume; cost per task includes both. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Public-network shortcuts | **Public-network shortcuts:** agent reaching customer systems over public endpoints when VPC-private access was the requirement. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Lock-in by convenience | **Lock-in by convenience:** proprietary memory/gateway features adopted without export plan or portable agent code. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Shared API keys instead of identity:** unattributable agent actions fail enterprise security review; federate identity with scoped permissions.
- **Memory governance gap:** managed memory without retention/deletion/isolation policy becomes a compliance liability.
- **Consumption-cost surprise:** per-session runtime plus model tokens unmodelled at volume; cost per task includes both.
- **Public-network shortcuts:** agent reaching customer systems over public endpoints when VPC-private access was the requirement.
- **Lock-in by convenience:** proprietary memory/gateway features adopted without export plan or portable agent code.

Operating the stack well means treating AgentCore configuration as product surface: session timeouts, memory retention, gateway tool scopes, and identity policies are versioned, reviewed, and eval-gated like prompts. Cost dashboards split model, runtime, memory, and gateway charges per customer so enterprise contracts price the whole system. Support readiness matters too — when an agent fails inside a customer's account, trace access and responsibility boundaries between vendor and customer must be agreed before the first incident, not negotiated during it.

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
| cost per task by meter | Directly tied to amazon bedrock and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| session latency/cold starts | Directly tied to agentcore runtime + identity and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| tool-call success via Gateway | Directly tied to agentcore memory + gateway and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| memory retention/deletion compliance | Directly tied to amazon bedrock and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| regional availability vs needs | Directly tied to agentcore runtime + identity and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Design an agent deployment inside a customer's AWS account.** A: Bedrock for models, AgentCore Runtime for hosting with session isolation, Identity federated to their IdP, Gateway for scoped tool access, Memory with retention/deletion policy, VPC-private networking, traces exported to their stack.
**Q: Bedrock versus AgentCore — what is each for?** A: Bedrock is model access and related managed features; AgentCore is the agent runtime layer — hosting, identity, memory, tool gateway.
**Q: What metrics do you track?** A: Cost per session/task split model versus runtime, session latency and cold starts, tool-call success, and quality by model version.
**Q: When is AWS-native the wrong choice?** A: Customer estate elsewhere, portability requirements, or model/runtime needs the catalogue cannot meet; multi-cloud honesty beats forced fit.
**Q: How do you manage lock-in?** A: Standard protocols (MCP/A2A), portable agent code, exportable memory/traces, and an exit plan in the contract conversation.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for aws for ai pms and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Bedrock = models; AgentCore = agent runtime (Runtime, Identity, Memory, Gateway).
- Session isolation, IdP federation, VPC-private access are the enterprise selling points.
- Cost per task = model tokens + runtime consumption; model both.
- Memory needs retention, isolation, deletion policy from day one.
- Verify current capabilities/pricing in AWS docs before committing.
- Split the bundle: Amazon Bedrock; AgentCore Runtime + Identity; AgentCore Memory + Gateway — own and measure each separately.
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
