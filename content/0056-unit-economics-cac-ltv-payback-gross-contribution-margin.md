---
title: unit economics (CAC, LTV, payback, gross/contribution margin)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 56
---
# unit economics (CAC, LTV, payback, gross/contribution margin)

> A5. Strategy, business and growth [P0/L2]

## Definition
Unit economics measures profit or loss per customer, transaction, or order. CAC (customer acquisition cost) is fully loaded sales and marketing spend divided by new customers acquired. LTV (lifetime value) is the gross-margin contribution expected over a customer's life. Payback period is months until cumulative contribution repays CAC. Gross margin is revenue minus direct serving costs; contribution margin subtracts all variable costs attributable to the unit, including support, processing, and incentives.

## Intuition
Growth can hide a broken unit: revenue rises while each new customer loses money, and the loss scales with success. Unit economics answers whether the business deserves to grow — whether a customer, honestly costed, pays back acquisition and leaves profit to cover fixed costs. Investors and good operators ask it before asking about growth rate, because growth on negative units is a faster route to the same wall.

## How it works / Formal theory
Standard formulations, with churn-based LTV for subscriptions:

```
CAC = (sales + marketing + onboarding cost) / new customers in period
LTV = monthly gross margin per customer / monthly churn rate
      (e.g. $40 margin, 2% churn -> $2,000 LTV)
LTV/CAC ratio: >3 commonly considered healthy; <1 destroys value
Payback months = CAC / monthly gross margin per customer
Contribution per order = price - COGS - delivery - payment fees
                         - support allocation - incentives
```

Refinements matter: discount LTV for time value in long-payback models; use cohort CAC because blended CAC hides channel deterioration; separate organic from paid acquisition; and include onboarding and success costs in CAC for enterprise motions. Retention curves that flatten (a loyal core) imply higher LTV than constant-churn maths suggests, so cohort-based LTV beats formula LTV when data exists. Gross margin quality differs by model — SaaS 70–85%, payments net take thin, marketplaces between — so LTV/CAC comparisons only make sense within similar models. Payback under 12 months is typical for healthy SMB SaaS; enterprise can justify 18–24 with strong retention.

## Diagram

```text
        [CAC: acquire one customer]
            |
            v
        [Gross margin per period]
            |
            v
        [LTV = margin / churn]
            |
            v
        [Payback = CAC / margin]
            |
            v
        [LTV:CAC + cohort check]
```

## Worked example
Hypothetical: a B2B tool spends $240,000 in a quarter on marketing, sales salaries, and onboarding, acquiring 600 customers: CAC $400. Average revenue is $90 monthly at 75% gross margin, so contribution is $67.50 monthly. Monthly churn is 2.5%, giving LTV of $67.50 / 0.025 = $2,700. LTV/CAC is 6.75 and payback is about six months — strong. But cohort analysis shows paid-search customers churn at 4% monthly (LTV $1,688, CAC $650, ratio 2.6) while referral customers churn at 1.2% (LTV $5,625, CAC $120). The blended number concealed where to invest: referral programme expansion beats more search spend.

## Comparisons & trade-offs
| Metric | Question answered | Misuse |
|---|---|---|
| CAC | Cost to win a customer | Excluding sales salaries/onboarding |
| LTV | Value of a customer over life | Using revenue, not margin |
| LTV/CAC | Efficiency of growth engine | Comparing across unlike models |
| Payback | Cash recovery speed | Ignoring churn before payback |
| Gross margin | Serving-cost structure | Hiding support in fixed costs |
| Contribution/order | Per-transaction viability | Omitting incentives and refunds |

## Failure modes & traps
- LTV computed on revenue rather than margin, inflating value by the inverse of margin.
- Blended CAC masking a deteriorating paid channel subsidised by organic.
- Churn measured on logos while revenue churn concentrates in large accounts, or vice versa.
- Payback quoted without noting customers who churn before paying back.
- Incentives and discounts excluded from contribution, flattering marketplace orders.
- Optimising LTV/CAC by starving growth when payback and capital allow faster expansion.

## Interview follow-ups
**Q1. LTV/CAC is 2. Is that bad?** Depends on payback, margin quality, and capital cost; 2 with four-month payback can be fine, 2 with thirty-month payback is dangerous.
**Q2. How do you improve unit economics?** Raise retention (highest leverage via LTV denominator), expand revenue per account, cut CAC via better channels, lift gross margin.
**Q3. Why cohort CAC?** Channels and periods differ; blended averages hide where marginal spend stops working.
**Q4. Marketplace unit economics?** Contribution per order after incentives, plus take rate, repeat rate, and CAC per side of the market.
**Q5. When is negative contribution acceptable?** Briefly, for liquidity or learning, with a dated path to positive and a cap on total subsidy.

## Signals & measurement
Refresh unit economics monthly by cohort and channel, with churn and CAC definitions fixed so trends are real. Sensitivity-test churn first; it moves LTV more than any other input and is the assumption most often wished rather than measured.

## PM practice notes
Maintain a unit-economics view by segment and channel, refreshed monthly, and bring it to roadmap reviews: features that raise retention or expansion often beat acquisition features on LTV maths. State the unit clearly in every proposal — per merchant, per transaction, per order — since mixing units produces nonsense comparisons. Sensitivity-test churn assumptions, because small churn changes swing LTV violently. When growth targets conflict with unit quality, surface the trade with numbers rather than absorbing it silently; executives respect the PM who shows which growth is worth buying.

## Cheat sheet
- CAC fully loaded; LTV on margin, not revenue.
- LTV = monthly margin / monthly churn; payback = CAC / monthly margin.
- LTV/CAC above 3 healthy; payback under 12 months typical SMB SaaS.
- Cohort and channel cuts reveal what blended averages hide.
- Contribution includes incentives, refunds, support, processing.
