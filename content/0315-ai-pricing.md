---
title: AI pricing
group: Latest — Dec 2026 update
order: 315
---
# AI pricing

> L4. AI economics, strategy & governance (2026)

## Definition

AI pricing is choosing what unit the customer pays for — seat, usage (tokens, calls, minutes), outcome (resolved ticket, completed task, recovered revenue), or hybrid — while protecting gross margin under variable AI COGS. Unlike classic SaaS, every additional use costs real money, heavy users can be loss-making, and value correlates with outcomes rather than logins. Pricing design, packaging, fair-use limits and FinOps budgets are therefore core product decisions, not finance afterthoughts.

## Intuition

Seat pricing assumes near-zero marginal cost and value per human; AI breaks both. An agent working overnight for one seat creates value no headcount metric captures, while a power user burning frontier-model tokens on trivial tasks destroys margin. Outcome pricing aligns price with value and transfers performance risk to the vendor — attractive, but only if outcomes are measurable, attributable and hard to game. The right model depends on how measurable value is and how variable cost is.

## Diagram

```text
seat  ------ flat, predictable, weak link to value
usage ------ per token/call, aligns cost, bill shock risk
outcome ---- per resolution/task, aligns value, metering burden
```

## How it works / Formal theory

Unit economics first:

```
gross_margin_per_customer = price - (inference + tools + infra + support + review)
margin_at_p90_usage must stay positive, not just margin_at_mean
```

Model options. Seat: predictable, familiar procurement, misaligned when agents replace seats or usage varies wildly; needs fair-use caps. Usage: aligns with COGS, transparent for API-like products, but customers hate bill shock and may underuse value-creating features; needs budgets, alerts, committed tiers. Outcome/resolution: strongest value alignment (per resolved ticket, per booked meeting), requires agreed outcome definition, repeat-contact windows, attribution rules and audit rights. Hybrid: platform/seat base plus usage or outcome component, often the enterprise landing pattern. Value-based packaging tiers by capability, autonomy level, data access and support rather than raw tokens where possible.

FinOps as product surface: usage dashboards, per-team budgets, alerts at thresholds, model-tier controls for admins, and cost-per-outcome reporting customers can verify. Pricing experiments must watch quality perception: charging per resolution incentivises the vendor to resolve, but customers will audit definitions; charging per token incentivises verbosity nobody wants. Price declines in inference should be planned: share some with customers to expand usage, bank some as margin, and avoid contracts that freeze today's COGS assumptions for years.

Segmentation sharpens the design. Enterprises want predictability, procurement simplicity and budget caps; startups accept usage volatility for low entry cost; regulated buyers pay premiums for audit, residency and human oversight. Land-and-expand works when the entry tier proves outcome value cheaply and expansion units — more teams, channels, autonomy — are obvious. Grandfathering and price-change communication deserve planning before the first discount is signed, because AI COGS and model quality move fast enough that today's generous unlimited plan becomes tomorrow's margin emergency. Every pricing page promise is also an engineering requirement: metering accuracy, dispute handling and invoice explainability must be built, not improvised.

## Worked example

Hypothetical: a support-agent vendor charges $50/seat/month; a 20-seat customer pays $1,000 while the agent resolves 9,000 tickets monthly at $0.35 inference+tool cost each — COGS $3,150, deeply negative, and the customer plans to cut seats because the agent works. Repriced as $0.90 per verified resolution (no repeat contact in 7 days) with a $500 platform minimum: revenue $8,100 on 9,000 resolutions, COGS $3,150 plus support, healthy margin, and the customer's cost per resolution beats their $4.20 human baseline (all hypothetical). Contract defines resolution, exclusions, audit sampling and a monthly cap with alerts. Sales cycle lengthens over definitions, but renewals strengthen because value is on the invoice.

## Comparisons & trade-offs

| Model | Value alignment | Margin risk | Customer friction | Best for |
|---|---|---|---|---|
| Seat | Low when agents scale | Heavy-user losses | Low, familiar | Copilots augmenting staff |
| Usage (tokens/calls) | Medium | Low, COGS passed through | Bill shock, underuse | APIs, developer products |
| Outcome/resolution | High | Performance risk on vendor | Definition/audit disputes | Support, sales, ops agents |
| Hybrid base + variable | High | Balanced | Moderate complexity | Enterprise platforms |
| Unlimited flat | High perceived | Severe adverse selection | None until repricing | Rarely; only with tight scope |

## Failure modes & traps

- **Unlimited AI on seat pricing:** adverse selection by heaviest users; margin collapse.
- **Mean-margin planning:** profitable on average, loss-making at p90 usage.
- **Outcome definition games:** resolutions that re-contact, cherry-picked easy cases.
- **Bill shock churn:** usage pricing without budgets/alerts.
- **Token-price pass-through:** exposing COGS structure and inviting commoditisation.
- **Frozen contracts:** multi-year prices while model costs and usage patterns shift.

## Interview follow-ups

**Q1. Price an AI support agent.** A: Outcome per verified resolution with repeat window, platform minimum, caps/alerts; fallback usage tier for unmeasurable work.

**Q2. When is seat pricing still right?** A: Copilot value tied to individual productivity, usage variance modest, fair-use caps protecting p90 margin.

**Q3. Protect gross margin?** A: Model COGS at p90 usage, routing/caching discipline, budgets, tiered autonomy, contract repricing clauses.

**Q4. Customer fears bill shock.** A: Committed tiers, budget alerts, caps with graceful degradation, cost-per-outcome dashboards.

**Q5. Inference prices fall 40%. Response?** A: Split between margin, price/usage expansion and quality upgrades; pre-plan in contract terms.

## Cheat sheet

- Price the unit of value: seat, usage, outcome, or hybrid — deliberately.
- Margin must hold at p90 usage, not the mean.
- Outcome pricing needs definition, repeat window, attribution, audit.
- Budgets, alerts and caps are product features.
- Never unlimited frontier inference on a flat seat.
