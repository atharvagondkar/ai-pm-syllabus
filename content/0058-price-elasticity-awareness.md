---
title: price elasticity awareness
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 58
---
# price elasticity awareness

> A5. Strategy, business and growth [P0/L2]

## Definition
Price elasticity of demand measures how quantity demanded responds to price change: the percentage change in quantity divided by the percentage change in price. Elasticity near zero means demand is inelastic — customers barely react; around −1 is unit elastic; beyond −1 (say −2.5) demand is elastic and price rises lose more volume than they gain in revenue. Cross-price elasticity measures response to a competitor's price, and income elasticity to customer budget changes.

## Intuition
Elasticity is the difference between pricing power and pricing hope. Products embedded in critical workflows, with few substitutes and small budget share, tolerate rises; commoditised products with visible alternatives do not. The PM use is practical: before raising price 10%, estimate volume loss, revenue effect, and churn concentration — and know which segments will absorb it and which will leave.

## How it works / Formal theory
Point and arc elasticity, and the revenue test:

```
E = (% change in quantity) / (% change in price)
Price +10%, volume -4%  -> E = -0.4 (inelastic, revenue rises ~+5.6%)
Price +10%, volume -18% -> E = -1.8 (elastic, revenue falls ~-9.8%)
Revenue maximised where E = -1; profit maximised earlier when
marginal cost is significant: (P - MC)/P = -1/E  (Lerner condition)
```

Elasticity varies by segment, time horizon (short-run inelastic, long-run elastic as substitutes are found), price level, and framing. Measurement methods: price experiments (A/B by cohort or geography), historical price-change analysis controlling for seasonality, conjoint studies, and win/loss evidence on price sensitivity. For subscriptions, elasticity shows up as conversion change at acquisition and churn change at renewal — different numbers, measured separately. Van Westendorp and Gabor-Granger methods estimate acceptable ranges where experiments are impossible.

## Diagram

```text
        [Price change %]
            |
            v
        [Quantity change %]
            |
            v
        [Elasticity E = %Q / %P]
            |
            v
        < |E|<1 inelastic, >1 elastic >
            |
            v
        [Revenue + margin decision]
```

## Worked example
Hypothetical: a SaaS product tests $50 versus $60 monthly on new signups. Conversion falls from 4.0% to 3.4% of trials — a 15% quantity drop for a 20% price rise, elasticity about −0.75. Revenue per 1,000 trials: $2,000 at $50 versus $2,040 at $60, roughly flat, but support and serving costs fall with fewer customers, so profit improves. Segment cut shows small businesses at elasticity −1.6 while mid-market sits at −0.3, arguing for tiered pricing: hold the entry tier, raise the mid tier. The experiment runs four weeks to cover weekday cycles, with churn tracked for two renewal cycles before full rollout.

## Comparisons & trade-offs
| Method | Strength | Weakness |
|---|---|---|
| Price A/B experiment | Causal, segmentable | Needs traffic, fairness concerns |
| Historical analysis | Uses real changes | Confounded by seasonality, mix |
| Conjoint analysis | Feature-price trade-offs | Hypothetical bias |
| Van Westendorp | Acceptable range, cheap | Stated, not revealed, preference |
| Win/loss interviews | Context on sensitivity | Anecdotal, sales-filtered |
| Competitor price moves | Cross-elasticity signal | Uncontrolled timing |

## Failure modes & traps
- One elasticity for all segments, hiding the segment that will churn en masse.
- Short test windows that miss renewal churn, the delayed elasticity response.
- Confusing conversion elasticity with revenue elasticity when tiers and discounts shift mix.
- Raising price into a competitor's promotion and attributing all loss to your own change.
- Assuming elasticity is constant across price levels; it steepens past psychological thresholds.

## Interview follow-ups
**Q1. Should we raise price 15%?** Estimate elasticity by segment, model revenue and churn effects, test on new cohorts, and phase existing customers with communication.
**Q2. Demand looks inelastic. Raise aggressively?** Short-run inelasticity often becomes long-run elasticity as substitutes emerge; also consider trust and regulation.
**Q3. How do you measure elasticity without experiments?** Historical changes with controls, conjoint, Van Westendorp ranges, win/loss — triangulate and widen uncertainty.
**Q4. Elasticity −0.5, margin thin. Pricing implication?** Revenue rises with price; profit optimum may still favour raising until elasticity approaches the Lerner condition.
**Q5. AI feature pricing elasticity?** Tie to outcome value and inference cost; usage meters reveal elasticity quickly through consumption response.

## Signals & measurement
Maintain elasticity estimates as living parameters with dates and methods attached, because they decay as substitutes, incomes, and competitor prices move. Re-estimate after major market events and at least annually for core products. Watch leading indicators between studies: discount depth required to close, win/loss mentions of price, downgrade rates at renewal, and usage response to metered pricing. Segment-level dashboards matter most — aggregate elasticity can look stable while one segment's sensitivity spikes, exactly the pattern that precedes surprise churn at the next price change.

## PM practice notes
Keep a pricing-evidence log: every price test, segment result, and renewal effect, so elasticity knowledge compounds instead of resetting with each PM. Design experiments with guardrails — grandfathering, caps, clear communication — because pricing tests touch trust. Segment results before deciding; average elasticity is a fiction that misprices everyone. Revisit after major competitor or substitute moves, since cross-elasticity shifts your own curve. Pair elasticity with willingness-to-pay research: one measures response to change, the other the value ceiling itself.

## Scenario drill
A price rise tests well on new signups but renewal churn is unknown. Stage the rollout: new cohorts first, existing customers at renewal with advance notice and grandfathering options, churn tracked by segment for two cycles before declaring success.

## Cheat sheet
- E = %Δquantity / %Δprice; |E|<1 inelastic, |E|>1 elastic.
- Revenue peaks at E = −1; profit optimum via (P−MC)/P = −1/E.
- Measure by segment, and separately for conversion and churn.
- Short-run inelastic can become long-run elastic.
- Experiments beat stated preference; triangulate when impossible.
