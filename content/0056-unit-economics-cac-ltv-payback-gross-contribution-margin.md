---
title: unit economics (CAC, LTV, payback, gross/contribution margin)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 56
---
# unit economics (CAC, LTV, payback, gross/contribution margin)

## Definition

Unit economics measures profit or loss per customer, transaction, or order. CAC (customer acquisition cost) is fully loaded sales and marketing spend divided by new customers acquired. LTV (lifetime value) is the gross-margin contribution expected over a customer's life. Payback period is months until cumulative contribution repays CAC. Gross margin is revenue minus direct serving costs; contribution margin subtracts all variable costs attributable to the unit, including support, processing, and incentives.

## Intuition — why this decides outcomes

Growth can hide a broken unit: revenue rises while each new customer loses money, and the loss scales with success. Unit economics answers whether the business deserves to grow — whether a customer, honestly costed, pays back acquisition and leaves profit to cover fixed costs. Investors and good operators ask it before asking about growth rate, because growth on negative units is a faster route to the same wall.

Unit economics is where strategy meets arithmetic: does each customer, transaction, or resolution make money after the costs that scale with it? AI products add inference cost per unit, which can quietly invert economics as usage grows — growth that loses more per unit is not growth.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. CAC, fully loaded

Customer acquisition cost including sales salaries, marketing, onboarding, and incentives, divided by new customers in the cohort. Blended CAC hides channel differences; segment CAC by channel and customer size or the average will lie.

### 2. LTV, honestly computed

Lifetime value is gross-margin contribution over expected lifetime, discounted, using observed retention curves — not revenue times an assumed lifetime. LTV built on revenue and hope is the most common spreadsheet fiction in product reviews.

### 3. Payback period

Months until cumulative gross margin repays CAC. Payback governs cash survival: a great LTV/CAC ratio with 36-month payback can still kill a company that cannot fund the gap.

### 4. Gross and contribution margin

Gross margin nets direct delivery costs; contribution margin nets all variable costs including support, inference, payment fees, and incentives. AI features must be evaluated at contribution level, per unit of usage, by customer segment.

### 5. Cohort economics

Averages conceal vintage effects: newer cohorts may be worse (channel saturation) or better (product improvement). Cohort curves for retention and margin are the unit-economics truth serum.

## Formal model and formulas

Standard formulations, with churn-based LTV for subscriptions:

```
CAC = (sales + marketing + onboarding cost) / new customers in period
LTV = monthly gross margin per customer / monthly churn rate
      (e.g. USD 40 margin, 2% churn -> USD 2,000 LTV)
LTV/CAC ratio: >3 commonly considered healthy; 
- LTV computed on revenue rather than margin, inflating value by the inverse of margin.

- Blended CAC masking a deteriorating paid channel subsidised by organic.

- Churn measured on logos while revenue churn concentrates in large accounts, or vice versa.

- Payback quoted without noting customers who churn before paying back.

- Incentives and discounts excluded from contribution, flattering marketplace orders.

- Optimising LTV/CAC by starving growth when payback and capital allow faster expansion.

The governing relationship, in KaTeX form, is:

$$
\text{LTV} = \sum_{t=1}^{T} \frac{\text{margin}_t \times S(t)}{(1+r)^t}, \qquad \text{Payback} = \min_t \sum_{i\le t} \text{margin}_i \ge \text{CAC}
$$

Survival S(t) from observed retention, margin after variable costs including inference. If LTV/CAC is below roughly 3 or payback beyond 12-18 months in SaaS-like models, growth consumes cash faster than it creates value.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="Unit economics from acquisition to lifetime margin" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Measure CAC</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Margin per unit</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Retention curve</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">LTV and payback</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">Unit economics from acquisition to lifetime margin</text></svg>

*Figure: Unit economics from acquisition to lifetime margin. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

A subscription AI tool charges USD 30 per user monthly. Variable cost per user — inference, support, payment fees — is USD 11, so contribution margin is USD 19 monthly. Fully loaded CAC is USD 228. Payback is therefore 228 / 19 = 12 months. With monthly churn of 3%, expected lifetime is about 33 months and undiscounted LTV is roughly USD 627, giving LTV/CAC of about 2.75. The PM conclusion: economics are workable but not strong enough for aggressive paid acquisition; improving retention to 2.5% churn lifts LTV to about USD 760 and the ratio above 3.3, which changes the growth budget decision.

## Worked example 2 — the numbers, end to end

AI support product: CAC USD 900 per account fully loaded. Price USD 120/month; inference and support variable cost USD 45/month, so contribution margin USD 75/month. Monthly churn 2.5% implies expected lifetime 40 months; undiscounted LTV about USD 3,000; LTV/CAC about 3.3. Payback is 900/75 = 12 months. Sensitivity: if heavy users double inference cost to USD 90, margin falls to USD 30, payback stretches to 30 months and LTV/CAC drops near 1.3 — hence usage tiers or fair-use caps for the heavy tail, designed from this arithmetic.

## Comparisons and trade-offs



Growth rate versus efficiency: spending more on CAC buys growth at worsening marginal economics. The PM question is where marginal CAC still earns its payback within cash constraints — a frontier, not a single ratio target.

## Failure modes and traps



Traps: LTV on revenue not margin; CAC excluding sales salaries; lifetime assumed not observed; inference cost averaged while heavy-tail users lose money; and blended economics hiding a segment that subsidises the rest.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| LTV/CAC by cohort/channel | Margin-based LTV over fully loaded CAC | Where growth spending earns its keep |
| Payback months | Time for cumulative margin to cover CAC | Cash survival constraint |
| Contribution margin per unit | Margin after inference, support, fees, per usage unit | AI cost discipline |
| Heavy-tail cost share | Cost from top 5% users versus their revenue | Detects inverted economics in the tail |

Refresh unit economics monthly by cohort and channel, with churn and CAC definitions fixed so trends are real. Sensitivity-test churn first; it moves LTV more than any other input and is the assumption most often wished rather than measured.

## PM practice notes — operating cadence

Maintain a unit-economics view by segment and channel, refreshed monthly, and bring it to roadmap reviews: features that raise retention or expansion often beat acquisition features on LTV maths. State the unit clearly in every proposal — per merchant, per transaction, per order — since mixing units produces nonsense comparisons. Sensitivity-test churn assumptions, because small churn changes swing LTV violently. When growth targets conflict with unit quality, surface the trade with numbers rather than absorbing it silently; executives respect the PM who shows which growth is worth buying.

Monthly cohort economics review; per pricing change, recompute payback by segment; per model/vendor change, recompute inference cost per unit before celebrating quality gains.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. LTV/CAC is 2. Is that bad?** Depends on payback, margin quality, and capital cost; 2 with four-month payback can be fine, 2 with thirty-month payback is dangerous.

**Q2. How do you improve unit economics?** Raise retention (highest leverage via LTV denominator), expand revenue per account, cut CAC via better channels, lift gross margin.

**Q3. Why cohort CAC?** Channels and periods differ; blended averages hide where marginal spend stops working.

**Q4. Marketplace unit economics?** Contribution per order after incentives, plus take rate, repeat rate, and CAC per side of the market.

**Q5. When is negative contribution acceptable?** Briefly, for liquidity or learning, with a dated path to positive and a cap on total subsidy.

**Hard follow-up. LTV/CAC is 5 but the company is running out of cash. Explain.**

*Model answer.* Payback and growth rate: if payback is 24 months and you double acquisition, cash outflow doubles now while margin returns over two years. Ratio health does not equal cash health. Fixes: shorten payback (annual prepay, onboarding fees, faster time-to-value), slow growth to fundable rate, or raise capital against the proven ratio.

## Practice problems with solutions

**Problem 1. CAC USD 600, margin USD 50/month, churn 4% monthly. LTV and payback?**

*Solution.* Expected lifetime 25 months, LTV about USD 1,250, ratio about 2.1, payback 12 months. Marginal; improve retention or margin before scaling spend.

**Problem 2. Inference cost per query falls 40% with a smaller model but quality drops 2 points. Decide.**

*Solution.* Compute margin gain per unit against retention/complaint impact; route by difficulty — small model for easy queries, large for hard — usually dominates either pure choice.

**Problem 3. Why segment CAC by channel?**

*Solution.* Blended CAC can look healthy while paid channels lose money subsidised by organic. Marginal decisions need marginal channel economics.



## Mastery checklist — can you do each of these without notes?

- Explain **CAC, fully loaded** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **LTV, honestly computed** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Payback period** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Gross and contribution margin** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Cohort economics** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — cac, fully loaded, ltv, honestly computed, payback period, gross and contribution margin, cohort economics — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- CAC fully loaded; LTV on margin, not revenue.

- LTV = monthly margin / monthly churn; payback = CAC / monthly margin.

- LTV/CAC above 3 healthy; payback under 12 months typical SMB SaaS.

- Cohort and channel cuts reveal what blended averages hide.

- Contribution includes incentives, refunds, support, processing.
- Formula to remember: $\text{LTV} = \sum_{t=1}^{T} \frac{\text{margin}_t \times S(t)}{(1+r)^t}, \qquad \text{Payback} = \min_t \sum_{i\le t} \text{margin}_i \ge \text{CAC}$
- Decision rule: Margin-based LTV, fully loaded CAC, payback within cash reality — by cohort.

## Sources

- [Customer lifetime value — Wikipedia](https://en.wikipedia.org/wiki/Customer_lifetime_value)
- [a16z — unit economics](https://a16z.com/)
- [Sequoia Capital — business plan](https://www.sequoiacap.com/article/writing-a-business-plan/)
