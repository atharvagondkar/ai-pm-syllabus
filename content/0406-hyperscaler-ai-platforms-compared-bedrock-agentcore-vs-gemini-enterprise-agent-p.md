---
title: Hyperscaler AI platforms compared: Bedrock/AgentCore vs Gemini Enterprise Agent Platform vs Microsoft Foundry
group: Latest — Dec 2026 update
order: 406
---

# Hyperscaler AI platforms compared: Bedrock/AgentCore vs Gemini Enterprise Agent Platform vs Microsoft Foundry

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
The three hyperscaler AI platforms — AWS Amazon Bedrock with Bedrock AgentCore, Google Cloud's Gemini Enterprise Agent Platform (the evolution of Vertex AI), and Microsoft Foundry (formerly Azure AI Foundry) with Azure OpenAI — are the shortlist enterprise customers force on AI vendors and internal platform teams. Comparison dimensions: model catalogue, agent runtime, identity and governance, data gravity, pricing shape, and lock-in. Names and packaging change frequently; the durable PM skill is evaluating the dimensions, not memorising this quarter's labels.

## 2. Intuition
Choosing a hyperscaler AI platform is choosing a landlord for your agents: rent structure, house rules, neighbourhood (where your data already lives), and how hard moving out would be. The apartment tour features matter less than the lease.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| AWS: Bedrock + AgentCore | Model catalogue plus modular agent runtime services (Runtime, Identity, Memory, Gateway and more). | See failure table in section 9 |
| Google: Gemini Enterprise Agent Platform | Vertex AI evolution: build/scale/govern/optimise pillars, ADK, Agent Runtime, Memory Bank. | See failure table in section 9 |
| Microsoft: Foundry | Formerly Azure AI Foundry: unified Foundry resource, Foundry Models incl. Azure OpenAI, Agent Service. | See failure table in section 9 |

### 3.1 AWS: Bedrock + AgentCore
Model catalogue plus modular agent runtime services (Runtime, Identity, Memory, Gateway and more). In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Google: Gemini Enterprise Agent Platform
Vertex AI evolution: build/scale/govern/optimise pillars, ADK, Agent Runtime, Memory Bank. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Microsoft: Foundry
Formerly Azure AI Foundry: unified Foundry resource, Foundry Models incl. Azure OpenAI, Agent Service. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Hyperscaler AI platforms compared: Bedrock/AgentCore vs Gemini Enterprise Agent Platform vs Microsoft Foundry diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">AWS: Bedrock +</tspan><tspan x="95" dy="15">AgentCore</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Google: Gemini</tspan><tspan x="290" dy="15">Enterprise Agent</tspan><tspan x="290" dy="15">Platform</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Microsoft: Foundry</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Evaluate in a fixed order. Data gravity first: where enterprise data already resides (S3, BigQuery, Microsoft 365/SharePoint) usually decides the shortlist before model quality is discussed, because moving data has cost, latency, and compliance consequences. Model catalogue: first-party models (Amazon Nova/Titan class, Google Gemini, Microsoft/OpenAI models on Azure), third-party models (Anthropic Claude on Bedrock and Foundry, open-weight models), regional availability, and version-pinning policies. Agent runtime: managed hosting for agents with session isolation, memory, tool gateway, identity integration with corporate IdPs, and protocol support (MCP/A2A) — AgentCore on AWS, the agent platform services on Google Cloud, Foundry agent services on Azure. Governance: IAM integration, VPC/private networking, audit logging, content controls, data-residency and no-training commitments, compliance certifications. Pricing shape: per-token model pricing, runtime consumption (per session/vCPU-hour), provisioned throughput options, and the egress and ancillary-service costs that surprise. Lock-in: proprietary agent APIs, memory formats, and evaluation tooling versus portable layers (OpenTelemetry traces, standard protocols, own orchestration). Scoring method: weighted matrix from customer requirements, proof-of-concept on the customer's actual workload with eval gates, and total cost per successful task including platform fees — not token price alone. Enterprise reality: many customers mandate their incumbent cloud, so vendor PMs often need multi-cloud deployment stories rather than a single winner.

## 6. Deep mechanism: what experts actually manage
Fact-checked framing (Dec 2026): AWS splits model access (Amazon Bedrock) from agent operations (Bedrock AgentCore modular services). Google consolidated Vertex AI into Gemini Enterprise Agent Platform, organised as Build/Scale/Govern/Optimise with ADK for code-first agents and Agent Runtime for hosting; Gemini Enterprise (end-user app) is a distinct product from the Agent Platform. Microsoft renamed Azure AI Foundry to Microsoft Foundry, unifying agents/models/tools under a single Foundry resource with projects, Foundry Models (including Azure OpenAI models) and Foundry Agent Service. Comparison axes that survive rebranding: where customer data/compute already lives, identity integration, model catalogue and regional availability, agent runtime maturity, pricing meters, and exit/portability. Verify names and GA status against primary docs before commitments; this market renames annually.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Platform fit}=\sum_i w_i s_i,\ i\in\{\text{estate, identity, models, runtime, price, exit}\}
$$

Weight by customer estate first: the best platform in abstract loses to the one inside the customer's security boundary.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a bank standardised on AWS with data in S3 and strict VPC requirements evaluates agent platforms for a document-processing agent. Bedrock/AgentCore wins on data gravity, IAM integration, and private networking, despite a rival's model scoring 2 points higher on the eval set — the quality gap is closable by model choice within Bedrock's catalogue, while data movement is not closable at acceptable risk. A second customer, a Microsoft 365-heavy insurer, reaches the mirror-image conclusion for Foundry because document access and identity live there. The platform decision followed data and identity in both cases; model quality was a tiebreaker, not the driver.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical bake-off for a bank standardised on Azure/Entra: Foundry wins on identity, networking and procurement despite a rival's better agent-runtime features; a retailer on AWS with Bedrock models already approved chooses AgentCore; a data-heavy firm on BigQuery chooses Google platform for data gravity. In all three, model quality differences were within eval noise (under 2 points) while estate/identity differences decided. Scoring rubric published to stakeholders before demos prevented feature-tour capture. Re-run the comparison annually or at contract renewal; platform gaps close fast.

## 9. Comparisons, trade-offs and failure modes
| Dimension | AWS Bedrock + AgentCore | Google Gemini Enterprise Agent Platform | Microsoft Foundry |
|---|---|---|---|
| Model catalogue | First-party + Anthropic + open models | Gemini family + third-party/open | Azure OpenAI + Anthropic + open models |
| Agent runtime | AgentCore Runtime/Identity/Memory/Gateway | Managed agent platform services | Foundry agent services |
| Data gravity | S3, AWS data estate | BigQuery, Google Workspace/data estate | Microsoft 365, Azure data estate |
| Identity/governance | IAM, VPC, AWS compliance | Google IAM, VPC-SC class controls | Entra ID, Azure policy/compliance |
| Lock-in watch | AgentCore APIs/memory formats | Platform agent APIs | Foundry APIs, OpenAI model dependence |
| Typical forcing factor | Incumbent AWS estate | Data/AI-first Google estate | Microsoft enterprise estate |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Model-quality-only selection | **Model-quality-only selection:** ignoring data gravity, identity, and residency that actually decide enterprise deals. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Token-price comparison | **Token-price comparison:** platform runtime, egress, and ancillary fees omitted from cost per successful task. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Name-chasing | **Name-chasing:** platform rebrands (Vertex AI, Azure AI Foundry) treated as capability changes; evaluate dimensions. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Lock-in blindness | **Lock-in blindness:** proprietary memory/agent APIs adopted without export or portability plan. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Single-cloud assumption | **Single-cloud assumption:** enterprise customers mandate incumbents; multi-cloud story may be the product requirement. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Model-quality-only selection:** ignoring data gravity, identity, and residency that actually decide enterprise deals.
- **Token-price comparison:** platform runtime, egress, and ancillary fees omitted from cost per successful task.
- **Name-chasing:** platform rebrands (Vertex AI, Azure AI Foundry) treated as capability changes; evaluate dimensions.
- **Lock-in blindness:** proprietary memory/agent APIs adopted without export or portability plan.
- **Single-cloud assumption:** enterprise customers mandate incumbents; multi-cloud story may be the product requirement.

Proof-of-concept discipline separates platform evaluation from slideware: run the same golden eval set, the same agent workload, and the same failure injections on each candidate, inside realistic network and identity constraints, and measure quality, latency percentiles, and cost per successful task. Include the unglamorous tests — audit log completeness, deletion requests, region failover, support escalation paths — because enterprise deals die on those, not on benchmark deltas. Document the decision with the weights used, so when packaging or pricing changes, the team can re-score rather than re-argue from memory.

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
| estate/identity fit score | Directly tied to aws: bedrock + agentcore and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| model eval delta on own tasks | Directly tied to google: gemini enterprise agent platform and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| runtime feature gaps vs needs | Directly tied to microsoft: foundry and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| fully loaded cost per task | Directly tied to aws: bedrock + agentcore and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| exit/portability assessment | Directly tied to google: gemini enterprise agent platform and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: How do you compare the three platforms?** A: Weighted matrix: data gravity, model catalogue, agent runtime, identity/governance, residency/compliance, total cost per successful task, lock-in — validated by proof-of-concept on the real workload.
**Q: What usually decides?** A: Incumbent cloud, data location, and identity estate; model quality is often a tiebreaker within catalogue choices.
**Q: How do you limit lock-in?** A: Standard protocols (MCP/A2A), OpenTelemetry traces, portable orchestration, exportable memory/eval assets, and contractual exit terms.
**Q: Pricing traps?** A: Runtime consumption, provisioned throughput minimums, egress, and ancillary services; model total cost per successful task at forecast volume.
**Q: Vendor PM: customer mandates a cloud you do not run on. Response?** A: Deployment options in customer cloud, portable architecture, and a clear statement of which features degrade — honesty beats a forced migration pitch.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for hyperscaler ai platforms compared and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Dimensions: data gravity, models, agent runtime, identity/governance, pricing, lock-in.
- Incumbent estate usually decides; model quality breaks ties.
- Cost per successful task including runtime/egress, not token price alone.
- Portability: standard protocols, open telemetry, exportable assets.
- Platform names change; evaluation dimensions endure.
- Split the bundle: AWS: Bedrock + AgentCore; Google: Gemini Enterprise Agent Platform; Microsoft: Foundry — own and measure each separately.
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
