---
title: COGS & pricing by deployment model; GPU capacity constraints as product risk
group: Latest — Dec 2026 update
order: 417
---

# COGS & pricing by deployment model; GPU capacity constraints as product risk

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
COGS for an AI product is the direct cost of delivering each unit: model inference, GPU or provisioned capacity, retrieval and storage, networking, third-party tool calls, human review, and the support and operations labour attributable to a deployment model. Pricing by deployment model recognises that SaaS, customer-VPC and on-premises delivery have different cost structures — notably who pays for idle GPUs, upgrades and support. GPU capacity constraints add a supply risk: quotas, regional shortages and allocation decisions can cap growth regardless of demand, making capacity a product-management variable rather than a back-office detail.

## 2. Intuition
In classic SaaS, COGS is small and predictable, so pricing can ignore it. In AI products, COGS is the business: a generous free tier or an unpriced dedicated deployment can lose money on every delighted customer. Idle capacity is the silent killer — provisioned GPUs reserved for a customer's peak sit unused most hours, and someone pays for those hours. GPU scarcity compounds this: when capacity is rationed, every token given to a low-value workload is a token denied to a paying one, so routing, caching and tiering become margin decisions.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| COGS by deployment model | SaaS vs VPC vs on-prem unit costs including support, upgrades and idle capacity. | See failure table in section 9 |
| GPU capacity as product risk | Scarcity, regional availability and price volatility transmitted into roadmap and pricing. | See failure table in section 9 |
| Pricing architecture | Usage, platform and outcome components mapped to cost drivers per model. | See failure table in section 9 |

### 3.1 COGS by deployment model
SaaS vs VPC vs on-prem unit costs including support, upgrades and idle capacity. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 GPU capacity as product risk
Scarcity, regional availability and price volatility transmitted into roadmap and pricing. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Pricing architecture
Usage, platform and outcome components mapped to cost drivers per model. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="COGS &amp; pricing by deployment model; GPU capacity constraints as product risk diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">COGS by deployment</tspan><tspan x="95" dy="15">model</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">GPU capacity as</tspan><tspan x="290" dy="15">product risk</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Pricing architecture</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Build COGS per deployment model. SaaS: shared inference, cost follows usage, scale economies apply. Single-tenant/VPC: dedicated capacity and per-customer operations raise fixed cost per account. On-prem: customer may own hardware, but vendor bears packaging, upgrade and support cost. Allocate idle capacity honestly:

```
cost_per_task = (inference + retrieval + tool_calls + human_review
                 + allocated_idle_capacity + support_allocation) / successful_tasks
gross_margin  = (price_per_task - cost_per_task) / price_per_task
capacity_headroom = (quota_or_reserved_capacity - peak_demand) / peak_demand
```

Capacity-risk playbook: reserve capacity ahead of forecast with committed-use agreements, negotiate quota increases early, route tasks to smaller models where evals allow, cache repeated context, queue deferrable work into idle hours, tier latency so premium customers get scarce capacity first, and write price pass-through or capacity-adjustment clauses into enterprise contracts. Track gross margin by deployment model and customer cohort, capacity headroom by region/model, quota incidents and idle-capacity percentage. A margin target — for example 70%+ in SaaS, lower but explicit in dedicated models — should gate discount approvals.

## 6. Deep mechanism: what experts actually manage
COGS discipline connects deployment promises to pricing architecture. Each deployment model has distinct cost structure: shared SaaS amortises capacity; single-tenant carries idle dedicated resources; on-prem shifts hardware cost to customer but adds field operations. GPU capacity constraints — scarcity, regional imbalance, price spikes — are product risks requiring hedges: multi-region/model flexibility, quantisation headroom, queueing UX, contractual price-adjustment clauses, and capacity reservations matched to committed revenue. Pricing should map components to cost drivers (platform fee for dedicated footprint, usage for inference, outcome where value is verifiable) so growth in usage does not silently invert margin.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Gross margin}=1-\frac{COGS_{infra}+COGS_{support}+COGS_{capacity\ risk}}{\text{revenue}}
$$

Capacity-risk cost belongs in COGS planning: spot premiums, idle reservations and expedite fees are real.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a customer-VPC deployment reserves GPU capacity costing USD 22,000/month, but utilisation averages 35% because demand peaks for three hours daily. Inference at full utilisation would cost USD 0.08 per task; allocated idle capacity raises true cost to roughly USD 0.23 per task. At a USD 0.30 task price, margin is 23%, far below the 70% SaaS cohort. Fixes: share capacity across the customer's regions, shift batch work into idle hours, route simple tasks to a smaller model cutting inference 40%, and reprice the dedicated tier with a capacity minimum. Combined, cost per task falls toward USD 0.13 and margin recovers above 55% — still below SaaS, which is why dedicated pricing must start higher.

Forecasting discipline ties these pieces together: capacity reservations should follow a rolling demand forecast reviewed monthly with sales pipeline, not annual guesses. When forecast error is high, prefer shorter commitments and overflow pricing over long reservations, and revisit routing thresholds as model prices change. Margin reviews should separate price effects, utilisation effects and model-mix effects so leadership can see whether margin moved because of discounting, idle capacity or workload change, and assign the right corrective action.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: GPU price spike raises inference COGS 28% in one region. Mitigations pre-built: traffic shifts to two alternate regions, INT4 tier absorbs classification workload, deferrable batch jobs queue to off-peak. Blended COGS impact contained to 9%. Pricing response: enterprise contracts include annual indexation clause; self-serve tier introduces fair-use context bands. Margin by deployment model reviewed monthly; on-prem support cost found 2.1x model assumption, repriced at renewal with transparent cost breakdown.

## 9. Comparisons, trade-offs and failure modes
| Deployment model | Who pays for idle capacity | Margin profile | Pricing response |
| --- | --- | --- | --- |
| Multi-tenant SaaS | Vendor, pooled across customers | Highest, scale economies | Usage/outcome pricing |
| Single-tenant SaaS | Vendor, per instance | Medium | Platform fee + usage |
| Customer VPC | Shared by contract | Medium-low | Capacity minimums, pass-through clauses |
| On-prem / air-gapped | Customer hardware, vendor support | Service-heavy | Dedicated tier, minimum term |
| Edge | Customer device | Hardware-dependent | Licence + support |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Averaging away idle capacity | **Averaging away idle capacity:** reporting inference cost at full utilisation while paying for reserved GPUs around the clock. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Free-tier GPU burn | **Free-tier GPU burn:** unmetered trials consuming scarce capacity that paying customers then cannot get. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Quota as surprise | **Quota as surprise:** growth plan assuming capacity that was never requested or contracted. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Discounting below COGS | **Discounting below COGS:** enterprise discounts approved on revenue without deployment-model margin checks. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| No pass-through clause | **No pass-through clause:** model or GPU price rises absorbed entirely by vendor margin for multi-year contracts. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Averaging away idle capacity:** reporting inference cost at full utilisation while paying for reserved GPUs around the clock.
- **Free-tier GPU burn:** unmetered trials consuming scarce capacity that paying customers then cannot get.
- **Quota as surprise:** growth plan assuming capacity that was never requested or contracted.
- **Discounting below COGS:** enterprise discounts approved on revenue without deployment-model margin checks.
- **No pass-through clause:** model or GPU price rises absorbed entirely by vendor margin for multi-year contracts.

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
| gross margin by deployment model | Directly tied to cogs by deployment model and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| GPU cost variance by region | Directly tied to gpu capacity as product risk and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| capacity reservation coverage | Directly tied to pricing architecture and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| idle dedicated capacity | Directly tied to cogs by deployment model and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| price-adjustment clause coverage | Directly tied to gpu capacity as product risk and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: GPU capacity is cut 30% — protect margin and SLAs how?** A: Prioritise by customer tier and task value, route to smaller models where evals allow, cache aggressively, queue deferrable work, invoke contract capacity clauses, and communicate proactively with affected accounts.

**Q: Why does margin differ by deployment model?** A: Idle-capacity ownership, per-customer operations and support allocation; dedicated models need platform fees and minimums.

**Q: How do you price scarce capacity?** A: Tier latency and throughput, charge for reservations, and let deferrable workloads buy idle hours cheaply.

**Q: What metrics go on the dashboard?** A: Gross margin by model/cohort, capacity headroom, idle percentage, quota incidents, cost per successful task.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for cogs & pricing by deployment model; gpu capacity constraints as product risk and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- cost_per_task includes allocated idle capacity and support, divided by successful tasks.
- Dedicated deployment = dedicated cost; price with platform fees and minimums.
- Capacity playbook: reservations, quota requests, model routing, caching, queueing, latency tiers.
- Contract for pass-through and capacity adjustment before scarcity hits.
- Margin by deployment model gates discounts; blended margin hides losers.
- Split the bundle: COGS by deployment model; GPU capacity as product risk; Pricing architecture — own and measure each separately.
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
