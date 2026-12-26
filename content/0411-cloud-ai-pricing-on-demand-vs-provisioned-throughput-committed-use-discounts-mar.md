---
title: Cloud AI pricing: on-demand vs provisioned throughput, committed-use discounts, marketplaces & co-sell
group: Latest — Dec 2026 update
order: 411
---

# Cloud AI pricing: on-demand vs provisioned throughput, committed-use discounts, marketplaces & co-sell

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Cloud AI pricing has three interacting layers. On-demand pricing charges per token or request with no commitment, subject to quotas and variable latency. Provisioned throughput reserves dedicated capacity — measured in provisioned throughput units or equivalent — for a fixed hourly or monthly fee, guaranteeing throughput and more predictable latency. Committed-use discounts and enterprise agreements reduce unit prices in exchange for spend commitments over one to three years. Around these sit marketplaces and co-sell programmes, where buying through a cloud marketplace can count against a customer's existing cloud commitment and unlock the cloud vendor's sales force as a channel.

## 2. Intuition
On-demand is a taxi: flexible, pay per trip, but no guarantee a car exists at rush hour. Provisioned throughput is leasing a fleet: cheaper per trip at high utilisation, wasteful when vehicles sit idle. Committed-use discounts are a season ticket bought before you know how often you will travel. The PM error is comparing list prices instead of effective cost per successful task under your actual demand shape — peaky consumer traffic and steady enterprise batch workloads should buy opposite structures even at identical token prices.

Demand shape matters as much as volume: a workload running flat for sixteen hours a day amortises reserved capacity well, while a consumer feature spiking for ninety minutes after a marketing push wastes it. Always plot hourly utilisation for at least four weeks before committing, and separate deferrable batch traffic, which can fill idle provisioned capacity at near-zero marginal cost, from interactive traffic that needs latency headroom.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| On-demand vs provisioned | Pay-per-token flexibility versus reserved throughput at discount with utilisation risk. | See failure table in section 9 |
| Committed-use discounts | Spend commits across services; forecast accuracy decides whether discount is real. | See failure table in section 9 |
| Marketplaces & co-sell | Cloud marketplace procurement, committed-spend drawdown, co-sell motions affecting deal economics. | See failure table in section 9 |

### 3.1 On-demand vs provisioned
Pay-per-token flexibility versus reserved throughput at discount with utilisation risk. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Committed-use discounts
Spend commits across services; forecast accuracy decides whether discount is real. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Marketplaces & co-sell
Cloud marketplace procurement, committed-spend drawdown, co-sell motions affecting deal economics. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Cloud AI pricing: on-demand vs provisioned throughput, committed-use discounts, marketplaces &amp; co-sell diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">On-demand vs</tspan><tspan x="95" dy="15">provisioned</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Committed-use</tspan><tspan x="290" dy="15">discounts</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Marketplaces &amp;</tspan><tspan x="485" dy="15">co-sell</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
The governing maths is break-even utilisation. If provisioned capacity costs F per month and handles up to Q tokens, while on-demand costs p per token, provisioned wins when actual volume exceeds F/p, i.e. utilisation above F/(p x Q). Burst handling complicates this: provision for the predictable base load, spill peaks to on-demand or a smaller model, and queue deferrable work. Committed-use discounts change p itself, so recompute break-evens at the discounted rate and check whether commitment can be shared across services and regions.

```
break_even_volume   = provisioned_fee / on_demand_price_per_token
break_even_util     = break_even_volume / provisioned_capacity_tokens
effective_unit_cost = (provisioned_fee + overflow_on_demand + platform_costs)
                      / successful_tasks
margin_at_commit    = price_per_task - effective_unit_cost   # test at 50% forecast volume
```

Marketplace and co-sell mechanics affect revenue, not just cost: purchases through AWS/Azure/Google marketplaces often draw down the customer's committed cloud spend, shortening procurement; co-sell registration can bring cloud sellers into deals but requires pipeline sharing and marketplace listing hygiene. Track utilisation versus commitment weekly, cost per successful task, overflow percentage, and marketplace-sourced pipeline share.

## 6. Deep mechanism: what experts actually manage
Cloud AI pricing rewards predictable volume and punishes variance. On-demand token pricing suits spiky/uncertain demand; provisioned throughput suits steady baselines where utilisation stays high; committed-use discounts trade forecast risk for rate reduction across a portfolio. The PM/finance skill is demand-shape analysis: baseline versus peak decomposition, growth uncertainty, and the cost of over-commitment (paying for idle throughput) versus under-commitment (list price at peak). Marketplace listing and co-sell affect enterprise deals materially: customers draw down existing cloud commits, procurement cycles shorten, and cloud sales teams become channel partners — with margin/fees and listing requirements to model.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Provisioned wins iff utilisation} > \frac{P_{provisioned\ per\ unit}}{P_{on-demand\ per\ unit}}
$$

Break-even utilisation is the ratio of provisioned to on-demand unit price; forecast utilisation honestly by hour, not monthly average.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: your agent uses 900M tokens/month at peak forecast. On-demand at a blended USD 4 per million tokens costs USD 3,600. Provisioned capacity for 1.2B tokens/month costs USD 2,900 flat. Break-even volume is 725M tokens, about 60% utilisation. Actual demand is 700M in month one, so on-demand would have been cheaper; by month four demand reaches 1B tokens and provisioned saves roughly USD 1,100/month with better p95 latency. You therefore start on-demand, set a trigger — two consecutive months above 750M tokens — then provision for base load and keep on-demand overflow for campaign spikes, rechecking the maths after any committed-use discount.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: provisioned throughput priced at 55% of on-demand equivalent. Baseline traffic keeps provisioned capacity 78% utilised — clear win. Peak burst handled on-demand. Blended saving 31% versus all on-demand. A second workload with 34% utilisation would lose money provisioned despite the 'discount'. Commit sizing: commit to 70% of forecast baseline, not 100% of forecast total; the last tranche of commit discount is bought with forecast risk. Marketplace: listing lets two enterprise customers apply existing cloud commits, shortening procurement by an estimated quarter.

## 9. Comparisons, trade-offs and failure modes
| Model | Wins when | Risks |
| --- | --- | --- |
| On-demand | Uncertain, spiky or low volume | Quota ceilings, latency variance, higher unit price |
| Provisioned throughput | Steady high volume, latency SLAs | Idle-capacity waste, capacity locked to model/region |
| Committed-use discount | Predictable multi-year spend | Over-commitment, roadmap change, SKU restrictions |
| Marketplace purchase | Customer has cloud commit to burn down | Marketplace fees, listing/ops overhead |
| Co-sell motion | Cloud seller access to enterprise accounts | Pipeline transparency, channel conflict |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Provisioning for peak | **Provisioning for peak:** buying capacity for the busiest hour and idling it for the other 23; provision base, spill or queue peaks. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Commitment before product-market fit | **Commitment before product-market fit:** discounts that force spend on a model or region the roadmap abandons. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Ignoring overflow pricing | **Ignoring overflow pricing:** provisioned plans still bill spillover, storage, networking and observability; model the full bill. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Marketplace fee surprise | **Marketplace fee surprise:** transaction fees and private-offer mechanics change net revenue; confirm before quoting. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Margin under commitment | **Margin under commitment:** pricing the product on discounted COGS, then losing the discount at renewal while customer prices stay fixed. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Provisioning for peak:** buying capacity for the busiest hour and idling it for the other 23; provision base, spill or queue peaks.
- **Commitment before product-market fit:** discounts that force spend on a model or region the roadmap abandons.
- **Ignoring overflow pricing:** provisioned plans still bill spillover, storage, networking and observability; model the full bill.
- **Marketplace fee surprise:** transaction fees and private-offer mechanics change net revenue; confirm before quoting.
- **Margin under commitment:** pricing the product on discounted COGS, then losing the discount at renewal while customer prices stay fixed.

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
| utilisation by pricing tier | Directly tied to on-demand vs provisioned and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| forecast vs actual demand | Directly tied to committed-use discounts and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| blended cost per million tokens | Directly tied to marketplaces & co-sell and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| commit coverage ratio | Directly tied to on-demand vs provisioned and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| marketplace-sourced pipeline share | Directly tied to committed-use discounts and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Price a product whose COGS is provisioned cloud capacity.** A: Compute break-even utilisation, price per successful task with overflow and human review included, and stress margin at half forecast volume before signing the commitment.

**Q: When do you move from on-demand to provisioned?** A: When sustained volume clears break-even with headroom and latency guarantees matter commercially; use a pre-agreed trigger, not a hunch.

**Q: How does marketplace/co-sell change GTM?** A: It lets customers spend existing cloud commitments and brings cloud sellers into accounts, at the cost of fees, listing operations and shared pipeline visibility.

**Q: Capacity is constrained by quota, not price — response?** A: Request quota early, route to smaller models, cache, queue deferrable tasks and prioritise paying workloads by tier.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for cloud ai pricing and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- break_even_volume = provisioned_fee / on_demand_unit_price; convert to utilisation.
- Provision base load, spill peaks, queue deferrable work.
- Recompute break-evens after committed-use discounts; check commit flexibility.
- Marketplace drawdown shortens procurement; co-sell trades pipeline visibility for seller access.
- Track utilisation vs commitment and cost per successful task weekly.
- Split the bundle: On-demand vs provisioned; Committed-use discounts; Marketplaces & co-sell — own and measure each separately.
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
