---
title: GPU capacity planning & AI COGS: utilisation, autoscaling, cold starts, peak pricing
group: Latest — Dec 2026 update
order: 396
---
# GPU capacity planning & AI COGS: utilisation, autoscaling, cold starts, peak pricing

> L11. Inference economics & vLLM for PMs (2026)

## Definition
GPU capacity planning matches inference fleet size to forecast demand at target utilisation, latency SLOs, and margin — deciding reserved versus on-demand/spot capacity, autoscaling behaviour, cold-start mitigation, and product-level demand shaping such as rate limits, queues, tiered latency, and peak pricing. AI COGS is dominated by this fleet, so capacity decisions are pricing and product decisions, not back-office plumbing.

## Intuition
A power grid must meet peak demand on the hottest day yet runs half-idle on mild nights; electricity economics punish both shortages and idle plant. GPU fleets are the same: provision for peak and margins bleed at trough; provision for average and users queue at peak.

## Diagram

```text
demand forecast --> GPU capacity (utilisation target)
        |  autoscaling, cold starts, peak pricing
        v
AI COGS per task at p50 / p95 load, not at average load
```

## How it works / Formal theory
Forecast demand in the unit that consumes capacity: tokens/sec by model and workload class, with diurnal/weekly seasonality, growth trend, launch spikes, and customer concentration. Convert to GPUs via measured throughput per GPU at the latency SLO (batch size your TPOT/TTFT targets allow), then apply target utilisation with headroom for queueing:

```
GPUs needed = peak tokens/sec ÷ (tokens/sec/GPU at SLO × target utilisation)
utilisation 50% vs 80% → unit cost ratio 1.6×   # idle capacity is COGS
queue delay grows ~ 1/(1 − utilisation)          # 90% util ≈ 10× delay factor vs 50%
```

Capacity instruments: reserved/committed capacity (cheapest per hour, inflexible), on-demand (flexible, premium), spot/preemptible (cheapest, can vanish — suited to batch/offline), and API overflow (infinite elasticity at per-token prices, ideal for spikes and as insurance). Autoscaling realities: GPU instance provisioning plus model loading takes minutes to tens of minutes (weights are tens to hundreds of GB), so reactive scaling lags sudden spikes; predictive scaling on known patterns, warm pools, and fast model-loading techniques mitigate cold starts, whose user-facing form is TTFT measured in minutes for the first requests. Demand shaping is the PM's lever set: per-user/tenant rate limits, token budgets, queueing with honest wait UX for batch tiers, latency tiers (premium gets protected capacity), peak pricing or credits, and graceful degradation to smaller models under load. Margin by cohort closes the loop: heavy users at flat prices can invert unit economics, so capacity planning and pricing design are one conversation.

## Worked example
Hypothetical: a feature peaks at 180,000 output tokens/sec for 3 hours/day, averaging 55,000. Each GPU sustains 3,000 tokens/sec at the latency SLO. At 70% target utilisation, peak needs 180,000/(3,000×0.7) ≈ 86 GPUs; average load needs ~26. Provisioning 86 reserved GPUs around the clock gives mean utilisation near 21% — COGS per token roughly 3.3× the 70%-utilisation figure. Design instead: 40 reserved GPUs for base load, autoscaling on-demand to 70 for predictable peaks, API overflow beyond that, batch jobs scheduled into troughs, and a premium tier with protected capacity. Blended utilisation rises to ~58%, cost per successful task falls ~40% versus all-reserved, and peak p95 latency holds because overflow absorbs forecast error.

## Comparisons & trade-offs
| Capacity source | Unit cost | Elasticity | Risk |
|---|---|---|---|
| Reserved/committed | Lowest | None | Idle cost if forecast overshoots |
| On-demand GPU | Medium–high | Minutes–tens of minutes | Quota/availability at peak |
| Spot/preemptible | Low | Fast but revocable | Interruption; batch only |
| Hosted API overflow | Per-token premium | Instant, elastic | Margin at sustained volume; data policy |
| Demand shaping (limits/queues/pricing) | Negative cost | Immediate | User experience; churn if clumsy |

## Failure modes & traps
- **Average-based provisioning:** fleet sized for mean load collapses at daily peak; plan in tokens/sec at peak with headroom.
- **Utilisation bravado:** targeting 90%+ guarantees queueing delays; delay grows as 1/(1−utilisation).
- **Cold-start surprise:** autoscaling exists on paper, model loading takes 12 minutes in practice; warm pools and predictive scaling.
- **Flat pricing, concentrated cost:** top users consume multiples of their subscription in COGS; cohort margin analysis and fair-use tiers.
- **No overflow plan:** a launch spike or viral moment queues users for hours instead of spilling to API capacity.

Forecasting should be scenario-based rather than point-based: base, launch-spike, and viral cases with pre-agreed responses for each — which levers pull in which order, who approves peak pricing or tier degradation, and what customers are told. GPU supply constraints add procurement lead time to the plan; capacity requested during a shortage arrives after the shortage. The mature posture treats capacity as a portfolio reviewed monthly against demand, margin by cohort, and provider pricing changes, not an annual provisioning event.

## Interview follow-ups
**Q: How do you plan GPU capacity for a launch?** A: Forecast tokens/sec by class with seasonality and spike scenarios, convert via throughput-at-SLO and target utilisation, layer reserved base + autoscale + API overflow, and pre-agree demand-shaping levers.
**Q: Utilisation is 30%. Fix?** A: Consolidate pools, schedule batch into troughs, shift mix toward reserved only for true base load, use spot/API for peaks, and check whether latency SLOs are forcing oversized headroom.
**Q: Cold starts hurt first-request latency. Options?** A: Warm pools, predictive scaling, faster weight loading, smaller models for cold path, and honest progress UX.
**Q: Peak pricing for AI features — when?** A: When peak capacity drives COGS and demand is shiftable (batch, generation jobs); protect interactive premium tiers instead of taxing them.
**Q: Which metric unifies capacity and pricing?** A: Cost per successful task by cohort at achieved utilisation, against price per task.

## Cheat sheet
- Plan in peak tokens/sec; GPUs = peak ÷ (throughput-at-SLO × target utilisation).
- Queue delay ~1/(1−utilisation): 90% utilisation is a latency incident waiting.
- Reserved base + on-demand peaks + spot batch + API overflow.
- Cold starts are minutes-scale; warm pools and predictive scaling.
- Rate limits, queues, tiers, and peak pricing are capacity tools.
