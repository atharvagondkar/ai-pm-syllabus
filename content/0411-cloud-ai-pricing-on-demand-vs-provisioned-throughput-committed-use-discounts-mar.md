---
title: Cloud AI pricing: on-demand vs provisioned throughput, committed-use discounts, marketplaces & co-sell
group: Latest — Dec 2026 update
order: 411
---
# Cloud AI pricing: on-demand vs provisioned throughput, committed-use discounts, marketplaces & co-sell

## Definition

Cloud AI pricing has three interacting layers. On-demand pricing charges per token or request with no commitment, subject to quotas and variable latency. Provisioned throughput reserves dedicated capacity — measured in provisioned throughput units or equivalent — for a fixed hourly or monthly fee, guaranteeing throughput and more predictable latency. Committed-use discounts and enterprise agreements reduce unit prices in exchange for spend commitments over one to three years. Around these sit marketplaces and co-sell programmes, where buying through a cloud marketplace can count against a customer's existing cloud commitment and unlock the cloud vendor's sales force as a channel.

## Intuition

On-demand is a taxi: flexible, pay per trip, but no guarantee a car exists at rush hour. Provisioned throughput is leasing a fleet: cheaper per trip at high utilisation, wasteful when vehicles sit idle. Committed-use discounts are a season ticket bought before you know how often you will travel. The PM error is comparing list prices instead of effective cost per successful task under your actual demand shape — peaky consumer traffic and steady enterprise batch workloads should buy opposite structures even at identical token prices.

Demand shape matters as much as volume: a workload running flat for sixteen hours a day amortises reserved capacity well, while a consumer feature spiking for ninety minutes after a marketing push wastes it. Always plot hourly utilisation for at least four weeks before committing, and separate deferrable batch traffic, which can fill idle provisioned capacity at near-zero marginal cost, from interactive traffic that needs latency headroom.

## Diagram

```text
on-demand: per token, no commitment, quota/latency varies
provisioned throughput: reserved capacity, fixed fee, predictable
committed-use discounts: lower unit price for term commitment
```

Primary source: Amazon Bedrock Provisioned Throughput, https://docs.aws.amazon.com/bedrock/latest/userguide/prov-thru-purchase.html

## How it works / Formal theory

The governing maths is break-even utilisation. If provisioned capacity costs F per month and handles up to Q tokens, while on-demand costs p per token, provisioned wins when actual volume exceeds F/p, i.e. utilisation above F/(p x Q). Burst handling complicates this: provision for the predictable base load, spill peaks to on-demand or a smaller model, and queue deferrable work. Committed-use discounts change p itself, so recompute break-evens at the discounted rate and check whether commitment can be shared across services and regions.

```
break_even_volume   = provisioned_fee / on_demand_price_per_token
break_even_util     = break_even_volume / provisioned_capacity_tokens
effective_unit_cost = (provisioned_fee + overflow_on_demand + platform_costs)
                      / successful_tasks
margin_at_commit    = price_per_task - effective_unit_cost   # test at 50% forecast volume
```

Marketplace and co-sell mechanics affect revenue, not just cost: purchases through AWS/Azure/Google marketplaces often draw down the customer's committed cloud spend, shortening procurement; co-sell registration can bring cloud sellers into deals but requires pipeline sharing and marketplace listing hygiene. Track utilisation versus commitment weekly, cost per successful task, overflow percentage, and marketplace-sourced pipeline share.

## Worked example (hypothetical)

Hypothetical: your agent uses 900M tokens/month at peak forecast. On-demand at a blended $4 per million tokens costs $3,600. Provisioned capacity for 1.2B tokens/month costs $2,900 flat. Break-even volume is 725M tokens, about 60% utilisation. Actual demand is 700M in month one, so on-demand would have been cheaper; by month four demand reaches 1B tokens and provisioned saves roughly $1,100/month with better p95 latency. You therefore start on-demand, set a trigger — two consecutive months above 750M tokens — then provision for base load and keep on-demand overflow for campaign spikes, rechecking the maths after any committed-use discount.

## Comparisons & trade-offs

| Model | Wins when | Risks |
| --- | --- | --- |
| On-demand | Uncertain, spiky or low volume | Quota ceilings, latency variance, higher unit price |
| Provisioned throughput | Steady high volume, latency SLAs | Idle-capacity waste, capacity locked to model/region |
| Committed-use discount | Predictable multi-year spend | Over-commitment, roadmap change, SKU restrictions |
| Marketplace purchase | Customer has cloud commit to burn down | Marketplace fees, listing/ops overhead |
| Co-sell motion | Cloud seller access to enterprise accounts | Pipeline transparency, channel conflict |

## Failure modes & traps

- **Provisioning for peak:** buying capacity for the busiest hour and idling it for the other 23; provision base, spill or queue peaks.
- **Commitment before product-market fit:** discounts that force spend on a model or region the roadmap abandons.
- **Ignoring overflow pricing:** provisioned plans still bill spillover, storage, networking and observability; model the full bill.
- **Marketplace fee surprise:** transaction fees and private-offer mechanics change net revenue; confirm before quoting.
- **Margin under commitment:** pricing the product on discounted COGS, then losing the discount at renewal while customer prices stay fixed.

## Interview follow-ups

**Q: Price a product whose COGS is provisioned cloud capacity.** A: Compute break-even utilisation, price per successful task with overflow and human review included, and stress margin at half forecast volume before signing the commitment.

**Q: When do you move from on-demand to provisioned?** A: When sustained volume clears break-even with headroom and latency guarantees matter commercially; use a pre-agreed trigger, not a hunch.

**Q: How does marketplace/co-sell change GTM?** A: It lets customers spend existing cloud commitments and brings cloud sellers into accounts, at the cost of fees, listing operations and shared pipeline visibility.

**Q: Capacity is constrained by quota, not price — response?** A: Request quota early, route to smaller models, cache, queue deferrable tasks and prioritise paying workloads by tier.

## Cheat sheet

- break_even_volume = provisioned_fee / on_demand_unit_price; convert to utilisation.
- Provision base load, spill peaks, queue deferrable work.
- Recompute break-evens after committed-use discounts; check commit flexibility.
- Marketplace drawdown shortens procurement; co-sell trades pipeline visibility for seller access.
- Track utilisation vs commitment and cost per successful task weekly.
