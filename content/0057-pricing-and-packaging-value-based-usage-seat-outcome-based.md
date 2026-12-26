---
title: pricing and packaging (value-based, usage, seat, outcome-based
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 57
---
# pricing and packaging (value-based, usage, seat, outcome-based

> A5. Strategy, business and growth [P0/L2]

## Definition
Pricing is what customers pay; packaging is how features, limits, and services are bundled into tiers or plans. Pricing models include value-based (price anchored to customer outcome), cost-plus, competitor-based, seat-based, usage-based (per transaction, API call, GB), tiered subscriptions, freemium, and outcome-based (pay per result, such as recovered revenue or resolved ticket). Packaging decides which segment each tier serves and what triggers upgrade.

## Intuition
Price is the most powerful profit lever and the least examined: a 1% price improvement typically drops more to profit than a 1% volume gain, because it carries no variable cost. Packaging is product strategy made visible — tiers tell customers who the product is for, and upgrade triggers should coincide with moments customers feel more value, not artificial hostage-taking that breeds resentment and churn.

## How it works / Formal theory
Value-based pricing starts from economic value to the customer:

```
Reference price (next best alternative) + differentiation value
- switching cost = economic value; price captures a share of it,
commonly 10-30% of quantified value for B2B tools
e.g. saves 20 staff-hours/month at $50/hr = $1,000 value;
     price $200-300/month leaves customer clearly better off
```

Good-better-best tiers exploit anchoring and self-selection: the middle tier is usually the intended purchase, the top tier makes it look reasonable and captures high-value segments. Usage pricing aligns cost with value received but introduces bill shock; hybrids (platform fee plus usage, committed-use discounts) balance predictability for both sides. Outcome-based pricing transfers risk to the vendor and demands trustworthy measurement — attractive where outcomes are unambiguous, such as payment recovery or fraud prevented. Price metrics should scale with customer value (per merchant, per transaction, per resolved case) rather than vendor cost. Grandfathering, migration paths, and communication determine whether a price change reads as fairness or betrayal.

## Diagram

```text
        [Economic value to customer]
            |
            v
        [Segment willingness to pay]
            |
            v
        [Packaging: seat/usage/outcome]
            |
            v
        [Price captures share of value]
            |
            v
        [Test + measure elasticity]
```

## Worked example
Hypothetical: support-automation software priced per agent seat at $50 discourages adding agents during peak season, exactly when value peaks. Repricing per resolved conversation at $0.80, with a $500 monthly platform fee, aligns cost with outcome. A customer resolving 3,000 conversations monthly pays $2,900 versus $2,500 for fifty seats — slightly more, but expansion is frictionless and seasonal spikes need no licence negotiation. Packaging tiers differ by automation depth and analytics, not seat count. Churn falls because bills track value received, and the vendor shares upside as customers grow.

## Comparisons & trade-offs
| Model | Aligns with | Risk |
|---|---|---|
| Seat-based | Headcount, predictable | Rations adoption and value spread |
| Usage-based | Consumption/value | Bill shock, revenue volatility |
| Tiered subscription | Segment self-selection | Feature hostage resentment |
| Value-based | Customer outcome | Requires value quantification |
| Outcome-based | Result delivered | Measurement disputes, risk transfer |
| Freemium | Adoption, virality | Support cost, low conversion |
| Cost-plus | Simplicity | Ignores willingness to pay |

## Failure modes & traps
- Pricing from cost or competitor list without quantifying customer value.
- Tiers differentiated by features nobody upgrades for, while the real trigger sits in the base plan.
- Usage pricing with no alerts or caps, producing a shocking invoice and a churned account.
- Discounting as default sales motion, training customers to negotiate and destroying price integrity.
- Price changes announced without grandfathering or rationale, spending trust for margin.
- Too many tiers and add-ons, so customers cannot choose and sales cannot explain.

## Interview follow-ups
**Q1. How would you price a new AI feature?** Quantify outcome value (hours saved, revenue recovered), choose a metric scaling with that value, pilot with design partners, and protect margin against inference cost.
**Q2. Seat versus usage for collaboration software?** Seats suit predictable budgets but tax adoption; usage or active-user pricing spreads value — hybrid often wins.
**Q3. Customers push back on a price rise. Response?** Show value delivered since last change, grandfather or phase where sensible, and hold the line where value evidence is strong.
**Q4. What makes a good upgrade trigger?** A limit customers hit when succeeding — volume, seats, advanced need — not an artificial restriction on basics.
**Q5. Outcome-based pricing risks?** Attribution disputes and vendor bearing outcome variance; needs shared measurement and caps/floors.

## Signals & measurement
Monitor tier mix, upgrade and downgrade flows, discount depth, and churn by plan monthly. Healthy packaging shows upgrades triggered by success moments and a middle tier carrying volume. Rising discounting at constant list price signals value or packaging problems that price cuts will mask, not fix. Review realised price per account against WTP evidence after each packaging change.

## PM practice notes
Treat pricing as a product surface: instrument tier mix, upgrade triggers, discount depth, and churn by plan, and review quarterly with sales and finance. Test price changes on new cohorts before migrating existing customers, and prepare support and sales with rationale and objection handling. Keep packaging legible enough to explain in one minute; complexity is a tax on every deal. Revisit the price metric whenever the product's value unit shifts — AI features especially, where value moves from seats to outcomes while costs move to inference.

## Cheat sheet
- Price captures a share of quantified customer value, often 10–30% B2B.
- Price metric should scale with value, not vendor cost.
- Tiers: good-better-best, upgrade at moments of felt value.
- Usage pricing needs alerts/caps against bill shock.
- Grandfather and communicate changes; trust is part of price.
