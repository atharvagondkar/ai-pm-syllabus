---
title: AI pricing models (seat, usage, outcome/resolution-based)
group: TRACK B — AI Product Management (core to frontier)
order: 204
---
# AI pricing models (seat, usage, outcome/resolution-based)

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
AI pricing models determine how customers pay for AI capability: per seat, per usage (tokens, requests, documents), per outcome (resolved ticket, completed task), or hybrids with platform fees and included allowances. Because inference creates real marginal cost, pricing is simultaneously a growth lever, a margin protector and a signal of what value the vendor claims to deliver.

## Intuition
Seat pricing worked when software cost was fixed; AI breaks it because two users on the same seat can differ a hundredfold in inference cost. Usage pricing aligns cost but makes bills unpredictable and discourages experimentation. Outcome pricing aligns value best but forces the vendor to prove attribution. The right model depends on how measurable the outcome is and how variable usage is across customers.

## Diagram

```text
Pricing: per seat | per usage (tokens/tasks) | per outcome/resolution
Match price unit to value unit; watch gross margin per cohort
```

## How it works / Formal theory
Evaluate models on: **value alignment** (pay rises with value received), **cost coverage** (revenue covers inference at heavy use), **predictability** (customers can budget), **friction** (does pricing discourage the usage that creates habit and data?), and **measurability** (can both sides agree the unit happened?). Patterns: seat + fair-use cap; seat + usage overage; credit packs; per-resolution with quality conditions (resolved and not reopened within 72 hours); platform fee + outcome fee. Guardrails: included allowances to encourage adoption, alerts and caps to prevent bill shock, per-user budgets for enterprise admins, and margin floors modelled at p95 usage, not average. Price discrimination by model tier (fast/standard/frontier) lets customers choose their cost-quality point. Watch for adverse selection: outcome pricing attracts customers with the hardest cases; usage pricing repels your best power users if uncapped.

```
viable price: willingness_to_pay ≥ price ≥ inference + support + margin at p95 usage
if no such price exists, redesign cost or scope — do not subsidise silently
```

## Worked example (hypothetical)
Hypothetical: AI support agent. Seat pricing at $50/agent/month fails: one customer automates 20,000 tickets monthly on 5 seats, inference $1,800 against $250 revenue. Usage at $0.10/conversation covers cost but finance teams resist unpredictable bills. Outcome pricing: $0.90 per resolved ticket (no reopen in 72h, CSAT not negative), platform fee $500/month. Customer handling 20,000 tickets with 55% resolution pays 11,000 × $0.90 + $500 = $10,400 versus human cost assumed $4/ticket = $44,000 for those resolutions. Vendor inference at $0.09/resolution leaves healthy margin. Both sides can verify the unit in the helpdesk.

## Comparisons & trade-offs
| Model | Value alignment | Margin safety | Adoption friction | Attribution burden |
|---|---|---|---|---|
| Per seat | Low | Poor under heavy use | Low | None |
| Per usage/token | Medium | High | Medium–high | Low |
| Per outcome/resolution | High | Medium | Low | High |
| Platform + allowance + overage | Medium–high | High | Low | Low |
| Credits | Medium | High | Medium | Low |

## Failure modes & traps
- **Unlimited AI on flat seats**: heavy users and automation loops erase margin; fair-use and caps are not optional.
- **Bill shock**: usage pricing without alerts, caps or forecasting destroys trust at first invoice.
- **Outcome gaming**: vendor optimises the measured outcome (closing tickets fast) over real value (solving problems); add quality conditions.
- **Metering anxiety**: per-token pricing makes users ration the experimentation that creates habit and feedback data.
- **Pricing below inference cost to win logos**, with no path to margin as usage grows.

## Interview follow-ups
**Q: Seat or usage pricing for an AI copilot?** A: Hybrid: seat with generous allowance plus overage, protecting margin while keeping budgeting simple; pure usage if usage variance is extreme.
**Q: When does outcome pricing work?** A: When the outcome is objectively verifiable in a system both sides trust, quality conditions prevent gaming, and case mix is understood.
**Q: How do you price model tiers?** A: Let customers choose speed/quality tiers with transparent multipliers; default to the tier that meets quality at lowest cost.
**Q: Competitor offers unlimited. Response?** A: Compete on outcome value and total cost, expose fair-use reality, and protect your margin; matching unsustainable pricing is a slow loss.

## Cheat sheet
- AI marginal cost is real; flat unlimited pricing needs caps.
- Hybrid seat + allowance + overage balances predictability and margin.
- Outcome pricing needs verifiable units plus quality conditions.
- Model margin at p95 usage, not the average user.
- Pricing that discourages use also discourages habit and feedback data.

## Metrics and rollout
Track revenue and inference cost per account, margin distribution (not just average), allowance utilisation, overage frequency, bill-shock complaints and expansion by pricing tier. Pilot new pricing with a cohort and grandfather existing customers transparently; surprise repricing is a churn event. Instrument usage visibility for customers — dashboards, alerts, forecasts — as part of the product, because predictable bills retain. Revisit pricing as model costs fall: pass through selectively to grow usage where elasticity is proven, and bank margin where value is already clear.

## Pricing experiments and migration
Treat pricing as a product surface to test: pilot outcome pricing with design partners, compare conversion, usage and margin against seat cohorts, and watch for case-mix selection effects. Grandfathering and migration paths matter as much as the new model itself; customers who feel repriced unfairly churn regardless of arithmetic. Sales compensation must align with the pricing model, or the field will discount back to familiar seat deals. Publish usage dashboards and forecasting tools before enforcing overages. As inference costs fall, decide explicitly where savings go — margin, price reduction, or quality investment — segment by segment, rather than letting competitors set the pace.
