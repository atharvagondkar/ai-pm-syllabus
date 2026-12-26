---
title: Deployment models compared: SaaS, customer VPC, single-tenant, on-prem/air-gapped, hybrid, edge
group: Latest — Dec 2026 update
order: 412
---

# Deployment models compared: SaaS, customer VPC, single-tenant, on-prem/air-gapped, hybrid, edge

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
A deployment model defines where AI software runs, who operates it, where data resides and how updates arrive. The main options are multi-tenant SaaS (vendor cloud, shared infrastructure), single-tenant SaaS (dedicated instance in vendor cloud), customer VPC deployment (vendor software inside the customer's cloud account), on-premises or air-gapped installation (customer data centre, possibly no internet), hybrid splits (control plane with vendor, data plane with customer), and edge deployment (models running on devices or local gateways). Each step toward customer control buys residency and security assurance at the price of update velocity, support burden and unit cost.

## 2. Intuition
Think of it as housing. Multi-tenant SaaS is a hotel: cheapest, instant upgrades, but you live by house rules. Single-tenant is a serviced apartment: your own space, still managed. Customer VPC is building on the customer's land with their fence and guards. On-prem air-gapped is a bunker: maximum control, and every update arrives by hand. Enterprises ask for bunkers when their risk is real, but also when procurement defaults to maximum control without pricing it. The PM job is matching the model to the customer's actual regulation and threat model, then charging honestly for the operational weight each step adds.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| SaaS multi-tenant | Vendor cloud, shared infrastructure, logical isolation; fastest, cheapest, least customer control. | See failure table in section 9 |
| Customer VPC / single-tenant | Dedicated deployment in vendor or customer cloud; isolation and networking control at higher cost. | See failure table in section 9 |
| On-prem / air-gapped / hybrid / edge | Customer hardware or disconnected environments; maximum control, maximum operational burden, update challenges. | See failure table in section 9 |

### 3.1 SaaS multi-tenant
Vendor cloud, shared infrastructure, logical isolation; fastest, cheapest, least customer control. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Customer VPC / single-tenant
Dedicated deployment in vendor or customer cloud; isolation and networking control at higher cost. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 On-prem / air-gapped / hybrid / edge
Customer hardware or disconnected environments; maximum control, maximum operational burden, update challenges. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Deployment models compared: SaaS, customer VPC, single-tenant, on-prem/air-gapped, hybrid, edge diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">SaaS multi-tenant</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Customer VPC /</tspan><tspan x="290" dy="15">single-tenant</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">On-prem / air-gapped</tspan><tspan x="485" dy="15">/ hybrid / edge</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Decide per segment using five variables: data sensitivity and residency law, network connectivity, update cadence the product needs (models and prompts change weekly in AI products), operational maturity of the customer, and willingness to pay. The hybrid control-plane/data-plane split is the common enterprise compromise: the vendor pushes configuration, model versions and monitoring from its cloud while customer data and inference stay inside the customer boundary. It preserves much of SaaS velocity but requires careful design of what telemetry leaves, and offline behaviour when the control channel drops.

Cost structure shifts with the model:

```
deployment_cost_per_customer =
  infra + support_hours x loaded_rate + upgrade_effort_per_release x releases
  + security_review_and_compliance_cost / contract_years
```

Multi-tenant SaaS spreads these across all customers; each dedicated model multiplies them. Track deployment cost per customer, upgrade lag in days behind latest release, incident ownership clarity, and time from contract to production by model. Price dedicated models as a distinct tier with minimum contract terms, because a single air-gapped customer on SaaS pricing destroys margin.

## 6. Deep mechanism: what experts actually manage
Deployment model is a product-line decision: each model multiplies engineering, support and compliance surface. Multi-tenant SaaS optimises velocity and unit cost. Single-tenant/VPC deployments satisfy isolation, networking and data-residency demands at higher COGS and slower upgrades. On-prem/air-gapped serves defence, critical infrastructure and strict sovereignty, requiring offline update mechanisms, local model serving and field support. Hybrid splits data plane (customer side) from control plane (vendor side). Edge pushes inference to devices/sites. Price each model from its true COGS including support and upgrade lag; the common failure is selling VPC/on-prem at SaaS prices to win logos, then drowning in bespoke operations.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Price}_{model}\ge COGS_{infra}+COGS_{support}+COGS_{upgrade\ lag}+ \text{margin}
$$

Each deployment model carries distinct support and version-skew costs; price them or subsidise them knowingly.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a defence-adjacent manufacturer demands air-gapped deployment for a document agent. You scope what that truly means: model weights and software delivered on physical media, no telemetry, updates quarterly after their security review, support via their staff running your diagnostics. Suppose each release costs 60 engineer-hours to package and validate for their environment versus near-zero marginal cost in SaaS, and support runs 15 hours/month. At a USD 150 loaded rate that is roughly USD 27,000/year of extra cost before infrastructure. You quote a dedicated-deployment tier at 2.5x SaaS price with a two-year minimum and quarterly update cadence written into the contract, and offer customer-VPC as the cheaper alternative if their regulator accepts cloud residency.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical vendor: SaaS COGS USD 0.021/task, VPC single-tenant USD 0.058/task plus USD 4,000/month account operations, on-prem USD 0.11/task equivalent plus quarterly field updates. Pricing: SaaS per task, VPC platform fee plus per-task, on-prem annual licence with update/support bundle. Two early VPC deals sold at SaaS pricing are renegotiated at renewal with cost transparency. Version skew: on-prem customers average 2.3 versions behind; feature design accounts for capability detection rather than assuming latest.

## 9. Comparisons, trade-offs and failure modes
| Model | Control / residency | Update velocity | Vendor cost per customer |
| --- | --- | --- | --- |
| Multi-tenant SaaS | Lowest; vendor regions | Continuous | Lowest, shared |
| Single-tenant SaaS | Isolation, region choice | Fast, per-instance | Medium |
| Customer VPC | Data in customer account | Managed pushes, customer approvals | Medium-high |
| Hybrid control/data plane | Data local, vendor orchestration | Fast config, slower data-plane | Medium-high |
| On-prem / air-gapped | Maximum, offline | Quarterly, manual | Highest |
| Edge | Data on device | Model updates constrained by bandwidth | Hardware-dependent |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Air-gapped by default | **Air-gapped by default:** accepting bunker requirements without testing whether regulation actually demands it; often VPC with residency satisfies the rule. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Version sprawl | **Version sprawl:** dedicated customers pinned to old model/prompt versions, multiplying eval and support matrices; contract maximum upgrade lag. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Telemetry ambiguity | **Telemetry ambiguity:** hybrid designs where logs quietly contain prompts; specify exactly what leaves the boundary. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Support without access | **Support without access:** on-prem incidents where vendor engineers cannot see the system; agree diagnostic bundles and escalation paths upfront. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| SaaS pricing for dedicated cost | **SaaS pricing for dedicated cost:** margin collapse discovered at renewal; tier pricing by deployment model from the first quote. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Air-gapped by default:** accepting bunker requirements without testing whether regulation actually demands it; often VPC with residency satisfies the rule.
- **Version sprawl:** dedicated customers pinned to old model/prompt versions, multiplying eval and support matrices; contract maximum upgrade lag.
- **Telemetry ambiguity:** hybrid designs where logs quietly contain prompts; specify exactly what leaves the boundary.
- **Support without access:** on-prem incidents where vendor engineers cannot see the system; agree diagnostic bundles and escalation paths upfront.
- **SaaS pricing for dedicated cost:** margin collapse discovered at renewal; tier pricing by deployment model from the first quote.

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
| COGS per task by deployment model | Directly tied to saas multi-tenant and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| version skew distribution | Directly tied to customer vpc / single-tenant and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| support hours per account by model | Directly tied to on-prem / air-gapped / hybrid / edge and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| upgrade lead time | Directly tied to saas multi-tenant and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| gross margin by model | Directly tied to customer vpc / single-tenant and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: A regulated customer demands air-gapped — what do you ship and charge?** A: Verify the regulatory basis, scope packaging/update/support costs, quote a dedicated tier with minimum term and update cadence, and offer VPC/hybrid if the rule permits.

**Q: Why is hybrid the enterprise compromise?** A: Data and inference stay in the customer boundary while the vendor retains configuration, versioning and monitoring velocity; the contract must define telemetry precisely.

**Q: What breaks with many single-tenant customers?** A: Upgrade lag and per-instance operations; automate provisioning and enforce version floors.

**Q: How do you decide deployment model by segment?** A: Score residency law, connectivity, update needs, customer ops maturity and willingness to pay; default SaaS, escalate only on evidence.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for deployment models compared and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Spectrum: multi-tenant SaaS → single-tenant → customer VPC → hybrid → on-prem/air-gapped → edge.
- More customer control = slower updates, higher support cost, higher price floor.
- Hybrid split: vendor control plane, customer data plane; define telemetry exactly.
- Track deployment cost/customer, upgrade lag, time-to-production by model.
- Never sell dedicated deployment at SaaS prices; minimum terms protect margin.
- Split the bundle: SaaS multi-tenant; Customer VPC / single-tenant; On-prem / air-gapped / hybrid / edge — own and measure each separately.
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
