---
title: willingness-to-pay research)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 59
---
# willingness-to-pay research)

> A5. Strategy, business and growth [P0/L2]

## Definition
Willingness-to-pay (WTP) research estimates the maximum price customers will accept for a product or feature, and how that ceiling varies by segment. Methods divide into stated-preference techniques — Van Westendorp price sensitivity meter, Gabor-Granger, conjoint analysis, direct surveys — and revealed-preference evidence from actual behaviour: price experiments, win/loss data, discount patterns, and purchase history. WTP is a distribution across customers, not a single number.

## Intuition
Customers cannot reliably tell you what they will pay; they can tell you what feels expensive, cheap, or suspiciously cheap, and they reveal truth when money moves. Research triangulates: stated methods map the acceptable range and segment differences cheaply, experiments validate at real prices. Pricing far below WTP leaves margin that funds competitors; pricing above it converts a good product into a churn statistic.

## How it works / Formal theory
Van Westendorp asks four questions — at what price is it too cheap (quality doubt), a bargain, expensive but consider, too expensive — and plots cumulative curves; intersections estimate an acceptable range and an optimal price point. Gabor-Granger shows a price and asks purchase likelihood, stepping price up or down to trace a demand curve. Conjoint presents feature-price bundles and infers part-worth utilities:

```
Utility(bundle) = sum of attribute part-worths - price coefficient x price
WTP for a feature = its part-worth / price coefficient
e.g. part-worth 0.8, price coefficient 0.04 per $ -> WTP = $20/month
```

Revealed methods dominate for final decisions: randomised price tests on new cohorts, geographic pricing pilots, and analysis of discount depth needed to close deals by segment. Segment WTP by company size, use case, current alternative spend, and value received; the spread between segments is usually where packaging earns its keep. Anchor effects matter — reference prices from incumbents, budgets, and procurement categories shape stated WTP as much as value does.

## Diagram

```text
        [Van Westendorp / Gabor-Granger]
            |
            v
        [Conjoint: attribute trade-offs]
            |
            v
        [Part-worths estimated]
            |
            v
        [WTP = part-worth / price coef]
            |
            v
        [Price test in market]
```

## Worked example
Hypothetical: a compliance-reporting add-on is researched with 240 finance managers. Van Westendorp suggests an acceptable range of $120–$260 monthly, optimal near $180. Conjoint shows automated audit trails carry $70 of WTP while custom dashboards carry $15, redirecting roadmap priority. A price test on new accounts at $149 versus $199 finds conversion 11% lower at $199 but revenue per account 22% higher, with no churn difference after two cycles. The team prices at $199 for mid-market, $129 for small businesses whose WTP distribution sits lower, and bundles audit trails into the higher tier.

## Comparisons & trade-offs
| Method | Output | Weakness |
|---|---|---|
| Van Westendorp | Acceptable range, optimal point | Stated preference, no value context |
| Gabor-Granger | Demand curve by price | Hypothetical purchase intent |
| Conjoint | Feature-level WTP | Design complexity, respondent burden |
| Price experiment | Real conversion/churn | Traffic needs, fairness optics |
| Win/loss analysis | Sensitivity in real deals | Sales-filtered, lagging |
| Discount analysis | Revealed price flexibility | Confounded by negotiation skill |

## Failure modes & traps
- Asking "what would you pay?" directly and believing the answer; hypothetical bias understates or overstates wildly.
- Researching users when buyers hold the budget, especially in B2B where they differ.
- One WTP number for all segments, missing packaging opportunity and overpricing the sensitive segment.
- Testing price without measuring churn at renewal, where resistance actually appears.
- Ignoring the reference alternative: WTP is relative to current spend, including free manual process.

## Interview follow-ups
**Q1. How do you price a feature with no comparable?** Quantify outcome value, run Van Westendorp or conjoint for range and feature value, validate with a cohort price test.
**Q2. Stated WTP says $200, experiments say $140 converts. Trust?** Experiments for the decision; stated data for segment and feature insight.
**Q3. Who do you research in B2B?** Economic buyers for ceiling, users for value drivers; both, separately.
**Q4. WTP varies 5x across customers. Implication?** Packaging and price metrics that self-select segments, rather than one compromised price.
**Q5. How does free tier affect WTP research?** Anchors reference price at zero; research the upgrade trigger value, not the whole product.

## Signals & measurement
Keep WTP evidence versioned with sample, segment, method, and date, and compare predictions against realised conversion and churn after pricing changes; the gap calibrates how much to discount stated methods next time. Track discount depth by segment as revealed WTP in the field. When win rates at list price rise while churn holds, ceilings may have moved up with delivered value — a signal to re-research rather than assume. Pricing confidence should be an evidence inventory, not a personality trait.

## PM practice notes
Combine methods in sequence: qualitative value interviews, a stated-preference study for range and feature priorities, then a live price test for the decision. Refresh WTP evidence after major value additions or competitor moves; ceilings move. Share findings with sales as segment guidance — where discounting is unnecessary, where it is decisive — so research changes deal behaviour, not just list price. Record assumptions beside the chosen price so future PMs know what evidence would justify revisiting it. Pricing confidence, visibly grounded, also protects against reflexive discounting under quarter-end pressure.

## Cheat sheet
- WTP is a segment distribution, not a single number.
- Van Westendorp: acceptable range; conjoint: feature-level WTP.
- Revealed behaviour beats stated preference for final price.
- Research buyers for ceiling, users for value drivers.
- Wide WTP spread argues for packaging, not one price.
