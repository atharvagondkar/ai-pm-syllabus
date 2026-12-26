---
title: wealth/robo-advice boundaries
group: TRACK D — Fintech Domain and Regional Depth
order: 249
---
# wealth/robo-advice boundaries

## Definition

Wealth and robo-advice products help customers invest: robo-advisers use questionnaires and algorithms to recommend and manage diversified portfolios, usually low-cost ETFs, with automated rebalancing. The advice boundary is the regulatory line between guidance/information (general education, tools, non-personalised content), simplified or restricted advice, and full regulated financial advice — a personal recommendation considering the individual's circumstances, carrying suitability obligations and liability. Where a product sits on that boundary determines licensing, disclosures, record-keeping, and who is responsible when investments disappoint.

## Intuition

Investing help scales beautifully until it becomes a promise. Showing a customer a model portfolio for "balanced investors" is information; telling this customer, given her income, debts, and goals, to invest this amount in that portfolio is advice. Algorithms blur the line because personalisation feels like advice even when disclaimers deny it. Product design must choose a side deliberately: either stay clearly in guidance with guardrails against personalised recommendations, or embrace advice regulation with suitability assessment, qualified oversight, and audit trails — the worst position is advice-like experience with guidance-level compliance.

## Diagram

```text
Robo-advice: goals + risk profile -> portfolio -> rebalancing
Boundary: guidance vs regulated advice; total cost = platform+fund+advice
```

## How it works / Formal theory

Robo-advice flow: goals and horizon capture → risk-profiling questionnaire (capacity for loss as well as attitude to risk) → suitability mapping to a model portfolio → disclosure of costs, risks, and projections with uncertainty → automated investment, rebalancing bands, tax-wrapper optimisation where applicable → periodic review as circumstances change. Regulation varies: advisers typically need licensing/authorisation, must assess suitability, disclose total costs (platform, fund, advice), manage conflicts, and keep records; execution-only platforms must avoid personal recommendations and often run appropriateness tests for complex products. AI assistants add boundary risk: a chatbot answering "what should I do with my bonus?" with specific allocations is functionally advising, whatever the terms of service say, so guardrails, refusal/redirect design, and human-adviser escalation are product requirements.

```
Total cost of investing = platform fee + fund charges (TER) + advice fee + dealing/FX
Suitability = objectives + horizon + capacity for loss + knowledge/experience
```

Behavioural design matters as much as portfolios: default contributions, loss-aversion-aware communication during drawdowns, and preventing panic-selling are where robo-advice earns its fee.

## Worked example

Hypothetical: a customer invests $20,000 via a robo-adviser charging 0.50% annually plus 0.20% fund charges — $140 a year. A traditional adviser at 1% plus platform and fund costs might total 1.7%, or $340. The robo value case is cost, automation, and discipline, not market-beating returns. During a 15% market fall, the product's job is communication: showing goal progress over horizon, rebalancing into cheaper assets automatically, and offering human conversation before the customer sells at the bottom. If the app instead pushes leveraged thematic products to this cautious customer for revenue, it has crossed both suitability and trust lines.

Trust architecture is the commercial foundation of robo-advice. Customers must understand who holds their assets (custodian arrangements and client-asset protection), what happens if the provider fails, total costs in pounds-and-pence terms on their balance, and the limits of algorithmic advice for complex situations such as tax planning, protection needs, or concentrated employer stock. Human escalation paths — even if rarely used — materially increase willingness to invest larger sums. Providers should also plan for advice-gap honesty: clearly signposting when a customer's situation exceeds the service's scope and where to get fuller advice builds the credibility that retention and referrals depend on.

## Comparisons & trade-offs

| Model | Personalisation | Regulatory burden | Revenue | Risk |
|---|---|---|---|---|
| Guidance/tools | Low, generic | Light | Subscriptions, referrals | Users misread as advice |
| Robo-advice | Algorithmic suitability | Advice licensing, records | % of assets | Mis-profiling, boundary drift |
| Hybrid (robo + humans) | Algorithm + adviser | Full advice | Higher % / flat fees | Cost of human capacity |
| Execution-only platform | None | Appropriateness for complex products | Dealing, FX, subscriptions | Customers self-harm with products |
| Traditional adviser | Deep, holistic | Full advice | % of assets | Cost excludes small investors |

## Failure modes & traps

- Risk questionnaires measuring bravado in bull markets, not capacity for loss in drawdowns.
- AI chat drifting into personalised recommendations without advice licensing or records.
- Performance marketing cherry-picking periods, understating total costs across layers.
- Portfolios unsuitable due to ignored debts, emergency funds, or short horizons outside the questionnaire.
- Gamified trading features undermining the long-term investing proposition and attracting conduct scrutiny.
- No review process as customers' circumstances change, leaving stale suitability.

## Interview follow-ups

**Q: Where is the advice boundary for an AI investing assistant?**
A: Personalised recommendation based on individual circumstances is advice in substance. Design either stays generic with clear guardrails and redirects, or operates under advice permissions with suitability and records.

**Q: How do robo-advisers make money sustainably?**
A: Percentage-of-assets fees at scale, subscriptions, and adjacent products — requiring large assets under management because per-customer revenue is small at starter balances.

**Q: What makes risk profiling valid?**
A: Separating attitude to risk from capacity for loss, anchoring to goals and horizon, testing comprehension, and re-profiling on life changes — not a five-question quiz in a bull market.

**Q: How do you help customers through a market crash?**
A: Pre-set expectations, goal-based progress framing, automatic rebalancing, friction before panic-selling, and human access — measured by behaviour gap versus portfolio return.

## Cheat sheet

- Guidance (generic) vs advice (personal recommendation): different licensing, liability, records.
- Robo flow: goals → risk profile (capacity + attitude) → suitable portfolio → costs disclosed → rebalance/review.
- Total cost = platform + fund TER + advice + dealing/FX; disclose the stack.
- AI assistants must not drift across the advice boundary unlicensed.
- Value is cost, automation, and behaviour discipline — not promised outperformance.
