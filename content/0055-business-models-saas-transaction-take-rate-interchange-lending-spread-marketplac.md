---
title: business models (SaaS, transaction/take-rate, interchange, lending spread, marketplace, platform/API monetisation)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 55
---
# business models (SaaS, transaction/take-rate, interchange, lending spread, marketplace, platform/API monetisation)

## Definition

A business model describes how a product creates value, for whom, and how it captures a share of that value as revenue. The main families: SaaS subscription (recurring fee per seat, tier, or usage), transaction take-rate (a percentage of money moved, as in payment processing and marketplaces), interchange (the card-scheme fee flowing from merchant's acquirer to cardholder's issuer), lending spread (interest charged minus funding and credit-loss costs), marketplace commission, and platform/API monetisation (charging developers or partners for access, distribution, or infrastructure).

## Intuition — why this decides outcomes

The model shapes behaviour more than the mission statement. Take-rate businesses optimise volume and conversion; seat-based SaaS optimises adoption inside accounts but can discourage the very usage that creates value; lending books grow by loosening credit until losses teach restraint. A PM who cannot state who pays, for what unit, and what cost scales with revenue will misread every metric the business produces.

Business model determines who pays, for what unit, and how value capture scales with value creation. This lesson splits the bundled models apart — SaaS, transaction, interchange, lending spread, marketplace, and platform/API — because AI shifts each differently, especially as pricing moves from seats to usage to outcomes.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. SaaS subscription

Recurring revenue per seat or account; value capture scales with headcount served, which AI automation can shrink — the seat-model tension. Strengths: predictability, high gross margin. Watch: seat compression as agents do the work of users.

### 2. Transaction and take-rate models

Revenue is a percentage of value moved: payments take rate, marketplace commission. Scales with customer success, aligns incentives, but exposes revenue to volume cycles and take-rate compression from competition and regulation.

### 3. Interchange economics

In card payments, interchange flows from acquirer to issuer, set by schemes, varying by card type, merchant category, and region. PMs who do not know their interchange mix cannot price merchant products or evaluate issuer partnerships; a few basis points decide viability.

### 4. Lending spread

Revenue is interest and fees minus funding cost, credit losses, and operations. The model is a risk business wearing a product costume: underwriting quality and loss forecasting dominate feature quality in determining profit.

### 5. Marketplace models

Two-sided value creation with take rate on transactions; cold-start, liquidity, trust and safety, and disintermediation are the governing problems. AI improves matching and trust, but liquidity remains the moat.

### 6. Platform and API monetisation

Charge developers or partners per call, per seat, or revenue share for access to capability and distribution. Pricing must leave partners margin to build, or the ecosystem does not form; governance and versioning are part of the product.

## Formal model and formulas

Core arithmetic per family:

```
SaaS:        ARR = accounts x seats x price; net revenue retention
             = (starting ARR + expansion - contraction - churn)/starting ARR
Take-rate:   revenue = volume (GMV/TPV) x take rate (often 1-3% payments,
             10-30% marketplaces); net take subtracts processing costs
Interchange: issuer revenue per transaction, set by scheme tables,
             varying by card type, merchant category, region (e.g. ~1.5-2.5%
             credit in some markets, capped lower in others e.g. EU 0.3%)
Lending:     net interest margin = yield - funding cost - expected credit
             loss - operating cost, on average balances
API:         revenue = calls/usage x unit price, or platform fee + usage
```

Each model has a characteristic cost driver: SaaS gross margin is often high (illustrative range 70–85% for mature software; verify per company) because marginal serving cost is low; payments net margins are thin because interchange and scheme fees pass through; lending looks profitable until a credit cycle reprices expected losses. Hybrid models — SaaS plus payments, marketplace plus lending — use one leg for distribution and another for margin, which is why vertical software companies embed payments. Regulation follows the money: holding funds, issuing cards, or lending each trigger licensing, capital, and conduct obligations that shape what the product may do.

The governing relationship, in KaTeX form, is:

$$
\text{Revenue} = \begin{cases} \text{seats} \times P_{\text{seat}} & \text{SaaS} \\ \text{volume} \times \text{take rate} & \text{transaction} \\ \text{interest} - \text{funding} - \text{losses} & \text{lending} \end{cases}
$$

Each model has a different scaling variable and a different risk owner. Choosing a model is choosing which variable your growth depends on and which risk can kill you — volume cycles, credit losses, or seat compression.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="Business models split by payer, unit, and risk" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Who pays</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">For what unit</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">How it scales</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">What risk kills</tspan><tspan x="555" dy="15">it</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">Business models split by payer, unit, and risk</text></svg>

*Figure: Business models split by payer, unit, and risk. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: vertical software for dental clinics charges \(300 monthly per clinic (SaaS) and processes patient payments at a 2.6% take rate. A clinic processing \\)80,000 monthly generates \(2,080 in gross payment revenue, of which roughly \\)1,700 passes through as interchange and scheme fees, leaving about \(380 net — already exceeding the subscription. With 1,000 clinics, SaaS ARR is \\)3.6M while net payments revenue approaches USD 4.6M. The strategic consequence: roadmap priority shifts to payment attach rate and volume per clinic, and churn falls because payments embed the software in daily cash flow. Pricing the SaaS leg cheaply to win distribution is rational once both legs are seen together.

## Worked example 2 — the numbers, end to end

An AI invoicing product considers three models. Seat SaaS at USD 15/user/month for 5 users: USD 75/month per firm, predictable but capped. Transaction: 0.5% of invoiced volume; a firm invoicing USD 200k monthly pays USD 1,000 — far more capture, but revenue swings with their sales and invites take-rate negotiation. Outcome: USD 2 per invoice auto-reconciled, 400 monthly: USD 800, aligned with automation value. The outcome model captures AI value best but requires metering trust and accuracy guarantees. Model choice is worth 10x revenue on identical product capability.

## Comparisons and trade-offs

| Model | Revenue unit | Margin character | Key risk |
|---|---|---|---|
| SaaS subscription | Seat/account/month | High gross margin | Churn, seat contraction |
| Transaction take-rate | % of volume | Thin net after pass-through | Volume cyclicality, pricing pressure |
| Interchange (issuer) | % per card transaction | Scheme-set, capped in places | Regulation, rewards cost |
| Lending spread | Interest on balances | Cyclical, loss-sensitive | Credit cycle, funding cost |
| Marketplace commission | % of sale | Scales with liquidity | Disintermediation, multi-homing |
| Platform/API | Call, usage, or access fee | High if infrastructure scales | Developer churn, commoditisation |

Predictability versus capture: subscriptions smooth revenue but cap upside and misalign with AI value; usage/outcome models capture value but complicate forecasting and billing trust. Hybrid models — platform fee plus usage — balance both and dominate mature AI pricing.

## Failure modes and traps

- Quoting gross take rate as margin while interchange and scheme fees consume most of it.

- Seat pricing that punishes adoption, so customers ration licences and value never spreads.

- Lending growth celebrated before vintages season; losses arrive quarters after revenue.

- Marketplace commission raised past the value of liquidity, teaching users to transact off-platform.

- API pricing per call that discourages the experimentation needed for developer adoption.

- Model copied from another market where interchange caps or licensing differ fundamentally.

Traps: seat pricing for a product whose value is removing seats; take rates set without interchange and scheme-fee arithmetic; lending growth celebrated before losses season; marketplace take rates that invite disintermediation; API pricing that leaves partners no margin.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Revenue per account by model | Capture per customer under current model | Tests whether model matches value creation |
| Gross margin after variable costs | Margin net of inference, interchange, losses | Reveals true model economics |
| Revenue concentration and cyclicality | Sensitivity to volume/seat changes | Risk profile of the chosen model |
| Net revenue retention | Expansion within existing accounts | Whether the model scales with customer success |



## PM practice notes — operating cadence

Build a one-page model map for your product: payer, unit, rate, variable costs, and the two or three levers that move revenue most. Review metric definitions with finance so gross and net figures are never confused in roadmap debates. When proposing features, state which leg of the model they serve — acquisition, attach, volume, retention, or margin — and what they cost the other legs. Watch regulatory change as a product input: interchange caps, lending conduct rules, and licensing shifts rewrite model economics faster than competitors do. Over time, fluency in the model is what separates PMs who prioritise features from those who steer businesses.

Quarterly model-economics review: capture per account, margin after variable costs, cohort behaviour. Annually or on AI capability shifts: re-test model fit, especially seat exposure.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. How does this company make money, really?** Name payer, unit, rate, pass-through costs, and which leg carries margin versus distribution; quantify with rough numbers.

**Q2. Why embed payments in vertical SaaS?** Take-rate revenue per account can exceed subscription, and payment embedding cuts churn; distribution is already owned.

**Q3. SaaS versus usage pricing trade-off?** Seats are predictable but ration adoption; usage aligns price with value but makes revenue volatile and bills surprising.

**Q4. What breaks a lending model?** Underpriced credit risk, funding cost rises, and adverse selection as growth targets loosen underwriting.

**Q5. How would you monetise an API?** Price the value unit developers resell or save, offer a free tier for adoption, and charge for reliability tiers enterprises need.

**Hard follow-up. Our AI agent replaces three support seats per customer. We charge per seat. What breaks?**

*Model answer.* Revenue falls as value rises — the model punishes success. I would migrate pricing to per-resolution or platform-plus-usage, grandfather existing contracts through renewal, and sell the change as paying for outcomes delivered rather than headcount retained. The migration timing matters: move before customers do the arithmetic themselves and demand discounts.

## Practice problems with solutions

**Problem 1. Compute merchant economics: USD 100 sale, interchange 1.8%, scheme fees 0.3%, acquirer markup 0.4%.**

*Solution.* Total merchant cost 2.5% = USD 2.50; issuer receives USD 1.80 interchange before its costs. Basis points decide acquirer viability.

**Problem 2. When does lending spread turn negative despite growth?**

*Solution.* When credit losses plus funding exceed interest and fees — typically after rapid growth into weaker segments, with losses lagging originations by quarters.

**Problem 3. Price an API so partners can build a business.**

*Solution.* Leave partners gross margin after your fees at their likely price point; tier by volume; guarantee versioning stability so their investment is safe.



## Mastery checklist — can you do each of these without notes?

- Explain **SaaS subscription** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Transaction and take-rate models** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Interchange economics** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Lending spread** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Marketplace models** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Platform and API monetisation** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — saas subscription, transaction and take-rate models, interchange economics, lending spread, marketplace models, platform and api monetisation — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- Name payer, unit, rate, and pass-through costs for every model.

- SaaS: ARR and net revenue retention; payments: volume x net take.

- Interchange is scheme-set and regionally capped; know your market.

- Lending profit = yield − funding − expected loss − operating cost.

- Hybrids: one leg for distribution, another for margin.
- Formula to remember: $\text{Revenue} = \begin{cases} \text{seats} \times P_{\text{seat}} & \text{SaaS} \\ \text{volume} \times \text{take rate} & \text{transaction} \\ \text{interest} - \text{funding} - \text{losses} & \text{lending} \end{cases}$
- Decision rule: Choose who pays for what unit consciously; AI value rarely fits the seat.

## Sources

- [Business model — Wikipedia](https://en.wikipedia.org/wiki/Business_model)
- [Interchange fee — Wikipedia](https://en.wikipedia.org/wiki/Interchange_fee)
- [Stripe — pricing and business models](https://stripe.com/resources/more)
