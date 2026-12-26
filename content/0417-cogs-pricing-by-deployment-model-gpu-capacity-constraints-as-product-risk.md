---
title: COGS & pricing by deployment model; GPU capacity constraints as product risk
group: Latest — Dec 2026 update
order: 417
---
# COGS & pricing by deployment model; GPU capacity constraints as product risk

## Definition

COGS for an AI product is the direct cost of delivering each unit: model inference, GPU or provisioned capacity, retrieval and storage, networking, third-party tool calls, human review, and the support and operations labour attributable to a deployment model. Pricing by deployment model recognises that SaaS, customer-VPC and on-premises delivery have different cost structures — notably who pays for idle GPUs, upgrades and support. GPU capacity constraints add a supply risk: quotas, regional shortages and allocation decisions can cap growth regardless of demand, making capacity a product-management variable rather than a back-office detail.

## Intuition

In classic SaaS, COGS is small and predictable, so pricing can ignore it. In AI products, COGS is the business: a generous free tier or an unpriced dedicated deployment can lose money on every delighted customer. Idle capacity is the silent killer — provisioned GPUs reserved for a customer's peak sit unused most hours, and someone pays for those hours. GPU scarcity compounds this: when capacity is rationed, every token given to a low-value workload is a token denied to a paying one, so routing, caching and tiering become margin decisions.

## Diagram

```text
COGS/unit = inference + GPU capacity + retrieval/storage
          + tool calls + human review + support ops
  SaaS vs VPC vs on-prem: who pays for idle capacity decides price
```

## How it works / Formal theory

Build COGS per deployment model. SaaS: shared inference, cost follows usage, scale economies apply. Single-tenant/VPC: dedicated capacity and per-customer operations raise fixed cost per account. On-prem: customer may own hardware, but vendor bears packaging, upgrade and support cost. Allocate idle capacity honestly:

```
cost_per_task = (inference + retrieval + tool_calls + human_review
                 + allocated_idle_capacity + support_allocation) / successful_tasks
gross_margin  = (price_per_task - cost_per_task) / price_per_task
capacity_headroom = (quota_or_reserved_capacity - peak_demand) / peak_demand
```

Capacity-risk playbook: reserve capacity ahead of forecast with committed-use agreements, negotiate quota increases early, route tasks to smaller models where evals allow, cache repeated context, queue deferrable work into idle hours, tier latency so premium customers get scarce capacity first, and write price pass-through or capacity-adjustment clauses into enterprise contracts. Track gross margin by deployment model and customer cohort, capacity headroom by region/model, quota incidents and idle-capacity percentage. A margin target — for example 70%+ in SaaS, lower but explicit in dedicated models — should gate discount approvals.

## Worked example (hypothetical)

Hypothetical: a customer-VPC deployment reserves GPU capacity costing $22,000/month, but utilisation averages 35% because demand peaks for three hours daily. Inference at full utilisation would cost $0.08 per task; allocated idle capacity raises true cost to roughly $0.23 per task. At a $0.30 task price, margin is 23%, far below the 70% SaaS cohort. Fixes: share capacity across the customer's regions, shift batch work into idle hours, route simple tasks to a smaller model cutting inference 40%, and reprice the dedicated tier with a capacity minimum. Combined, cost per task falls toward $0.13 and margin recovers above 55% — still below SaaS, which is why dedicated pricing must start higher.

Forecasting discipline ties these pieces together: capacity reservations should follow a rolling demand forecast reviewed monthly with sales pipeline, not annual guesses. When forecast error is high, prefer shorter commitments and overflow pricing over long reservations, and revisit routing thresholds as model prices change. Margin reviews should separate price effects, utilisation effects and model-mix effects so leadership can see whether margin moved because of discounting, idle capacity or workload change, and assign the right corrective action.

## Comparisons & trade-offs

| Deployment model | Who pays for idle capacity | Margin profile | Pricing response |
| --- | --- | --- | --- |
| Multi-tenant SaaS | Vendor, pooled across customers | Highest, scale economies | Usage/outcome pricing |
| Single-tenant SaaS | Vendor, per instance | Medium | Platform fee + usage |
| Customer VPC | Shared by contract | Medium-low | Capacity minimums, pass-through clauses |
| On-prem / air-gapped | Customer hardware, vendor support | Service-heavy | Dedicated tier, minimum term |
| Edge | Customer device | Hardware-dependent | Licence + support |

## Failure modes & traps

- **Averaging away idle capacity:** reporting inference cost at full utilisation while paying for reserved GPUs around the clock.
- **Free-tier GPU burn:** unmetered trials consuming scarce capacity that paying customers then cannot get.
- **Quota as surprise:** growth plan assuming capacity that was never requested or contracted.
- **Discounting below COGS:** enterprise discounts approved on revenue without deployment-model margin checks.
- **No pass-through clause:** model or GPU price rises absorbed entirely by vendor margin for multi-year contracts.

## Interview follow-ups

**Q: GPU capacity is cut 30% — protect margin and SLAs how?** A: Prioritise by customer tier and task value, route to smaller models where evals allow, cache aggressively, queue deferrable work, invoke contract capacity clauses, and communicate proactively with affected accounts.

**Q: Why does margin differ by deployment model?** A: Idle-capacity ownership, per-customer operations and support allocation; dedicated models need platform fees and minimums.

**Q: How do you price scarce capacity?** A: Tier latency and throughput, charge for reservations, and let deferrable workloads buy idle hours cheaply.

**Q: What metrics go on the dashboard?** A: Gross margin by model/cohort, capacity headroom, idle percentage, quota incidents, cost per successful task.

## Cheat sheet

- cost_per_task includes allocated idle capacity and support, divided by successful tasks.
- Dedicated deployment = dedicated cost; price with platform fees and minimums.
- Capacity playbook: reservations, quota requests, model routing, caching, queueing, latency tiers.
- Contract for pass-through and capacity adjustment before scarcity hits.
- Margin by deployment model gates discounts; blended margin hides losers.
