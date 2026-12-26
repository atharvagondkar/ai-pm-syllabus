---
title: Use-case portfolio selection & ROI/business-case building with customers
group: Latest — Dec 2026 update
order: 422
---
# Use-case portfolio selection & ROI/business-case building with customers

## Definition

Use-case portfolio selection is choosing which AI applications to pursue for a customer from a longer wish list, scoring each on business value, feasibility, data readiness, risk and generalisability to other customers. ROI or business-case building turns the chosen cases into numbers a finance owner can sign: baseline cost, expected improvement, implementation and running costs, payback period and sensitivity to adoption. For a forward deployed PM this is where credibility is earned — killing weak use cases early and sequencing strong ones so early wins fund later ambition.

## Intuition

Customers arrive with twelve ideas, usually sorted by executive enthusiasm rather than value. Enthusiasm is a poor allocator: the glamorous customer-facing chatbot may save little, while unglamorous document intake quietly burns forty staff-hours a day. Portfolio thinking treats deployment capacity as investment capital — each use case is a bet with expected value, risk and time to payoff. The business case is not sales decoration; it is the contract against which production results will be judged, so assumptions must be explicit enough to be proven wrong.

## Diagram

```text
candidate use cases --> ROI / feasibility / data readiness
        |  business case built with the customer, not for them
        v
portfolio: quick win + strategic bet + explicit no-list
```

## How it works / Formal theory

Score candidates transparently. Value: volume x unit saving or revenue effect, adjusted for strategic importance. Feasibility: data readiness, integration effort, model capability on the actual task, regulatory constraints. Generalisability: will this capability serve other customers or teams? Risk: error cost, adoption resistance, dependency on customer-side changes. Sequence a portfolio: one fast, visible win to build trust; one high-value core case; defer or kill the rest with reasons recorded.

Build the ROI case with the customer's finance owner, not for them:

```
annual_benefit = volume x (baseline_unit_cost - new_unit_cost) x adoption_rate
                 + quality_gain_value + revenue_uplift
annual_cost    = platform_fees + inference_and_ops + human_review + amortised_build
payback_months = upfront_investment / (annual_benefit - annual_cost) x 12
expected_value = P(success) x annual_benefit - annual_cost   # compare across portfolio
```

Sensitivity-test adoption at half forecast and unit saving at 70% of estimate; a case that only works at full optimism is not a case. Track portfolio expected value, realised versus promised ROI, and kill rate — a zero kill rate signals selection is not happening.

## Worked example (hypothetical)

Hypothetical: a logistics customer proposes twelve use cases. Scoring shows invoice-matching automation first: 60,000 invoices monthly, 9 minutes manual handling at $28/hour loaded, so baseline cost is about $252,000/month. An agent resolving 75% with 2 minutes review on the rest cuts handling cost by roughly 65%, saving near $164,000/month before platform fees of $25,000. Payback on a $180,000 deployment is under two months even at half adoption. A customer chatbot ranks lower: high visibility but deflection estimates are speculative and error cost is reputational. You sequence invoice matching, then shipment-exception triage reusing the same document pipeline, and kill four cases explicitly with the sponsor's agreement.

Portfolio reviews should recur quarterly, because value and feasibility shift as data improves, models change and early deployments reveal true adoption. A use case killed in January may become viable after the document pipeline built for another case exists. Recording kill reasons makes revival principled rather than political, and gives the sponsor a visible trail showing capacity followed evidence instead of whoever argued loudest in a given month.

## Comparisons & trade-offs

| Criterion | Question it answers | Evidence source |
| --- | --- | --- |
| Value | Volume x unit saving or revenue effect? | Baseline measurement, finance owner |
| Feasibility | Data ready, integrable, model capable? | Data inspection, prototype |
| Error cost | What happens when it is wrong? | Process risk review |
| Adoption | Will users and owners actually change? | Champion strength, incentives |
| Generalisability | Reusable for other teams/customers? | Pattern match across accounts |
| Time to value | Weeks to measurable outcome? | Delivery estimate with dependencies |

## Failure modes & traps

- **Enthusiasm ranking:** executive favourite first regardless of value or feasibility.
- **Baseline-free ROI:** savings claimed without measuring current unit cost and volume.
- **Adoption assumed at 100%:** benefits modelled as if every user switches on day one.
- **Hidden customer costs:** integration, data cleaning and change management excluded from the case.
- **No kills:** portfolio only grows; weak cases consume the capacity strong ones need.

## Interview follow-ups

**Q: Customer wants twelve use cases — sequence and justify three.** A: Score value, feasibility, data readiness, error cost and generalisability with the sponsor; pick a fast win, a high-value core case and a reusable platform case; kill or defer the rest with recorded reasons.

**Q: How do you build an ROI case finance trusts?** A: Co-own baseline and assumptions with their finance owner, show payback and sensitivity at half adoption, include customer-side costs.

**Q: When do you kill a use case?** A: When expected value is negative under realistic adoption, data cannot be made ready, or error cost exceeds benefit at achievable quality.

**Q: What if the sponsor insists on the glamorous case first?** A: Price the opportunity cost, propose a bounded pilot with kill criteria, and protect capacity for the high-value case.

## Cheat sheet

- Score value, feasibility, data readiness, error cost, adoption, generalisability.
- annual_benefit uses adoption-adjusted savings; payback and expected value compare cases.
- Sensitivity at half adoption is mandatory, not pessimism.
- Co-build baselines with customer finance; include customer-side costs.
- A healthy portfolio has a visible kill rate.
