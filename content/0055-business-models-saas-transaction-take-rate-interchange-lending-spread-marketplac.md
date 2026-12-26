---
title: business models (SaaS, transaction/take-rate, interchange, lending spread, marketplace, platform/API monetisation)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 55
---
# business models (SaaS, transaction/take-rate, interchange, lending spread, marketplace, platform/API monetisation)

> A5. Strategy, business and growth [P0/L2]

## Definition
A business model describes how a product creates value, for whom, and how it captures a share of that value as revenue. The main families: SaaS subscription (recurring fee per seat, tier, or usage), transaction take-rate (a percentage of money moved, as in payment processing and marketplaces), interchange (the card-scheme fee flowing from merchant's acquirer to cardholder's issuer), lending spread (interest charged minus funding and credit-loss costs), marketplace commission, and platform/API monetisation (charging developers or partners for access, distribution, or infrastructure).

## Intuition
The model shapes behaviour more than the mission statement. Take-rate businesses optimise volume and conversion; seat-based SaaS optimises adoption inside accounts but can discourage the very usage that creates value; lending books grow by loosening credit until losses teach restraint. A PM who cannot state who pays, for what unit, and what cost scales with revenue will misread every metric the business produces.

## How it works / Formal theory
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

## Diagram

```text
[Value created for payer]
  +-- [Model: SaaS / take-rate /]
  +-- [interchange / lending / API]
  +-- [Variable costs + pass-through]
  +-- [Net margin + regulation]
```

## Worked example
Hypothetical: vertical software for dental clinics charges $300 monthly per clinic (SaaS) and processes patient payments at a 2.6% take rate. A clinic processing $80,000 monthly generates $2,080 in gross payment revenue, of which roughly $1,700 passes through as interchange and scheme fees, leaving about $380 net — already exceeding the subscription. With 1,000 clinics, SaaS ARR is $3.6M while net payments revenue approaches $4.6M. The strategic consequence: roadmap priority shifts to payment attach rate and volume per clinic, and churn falls because payments embed the software in daily cash flow. Pricing the SaaS leg cheaply to win distribution is rational once both legs are seen together.

## Comparisons & trade-offs
| Model | Revenue unit | Margin character | Key risk |
|---|---|---|---|
| SaaS subscription | Seat/account/month | High gross margin | Churn, seat contraction |
| Transaction take-rate | % of volume | Thin net after pass-through | Volume cyclicality, pricing pressure |
| Interchange (issuer) | % per card transaction | Scheme-set, capped in places | Regulation, rewards cost |
| Lending spread | Interest on balances | Cyclical, loss-sensitive | Credit cycle, funding cost |
| Marketplace commission | % of sale | Scales with liquidity | Disintermediation, multi-homing |
| Platform/API | Call, usage, or access fee | High if infrastructure scales | Developer churn, commoditisation |

## Failure modes & traps
- Quoting gross take rate as margin while interchange and scheme fees consume most of it.
- Seat pricing that punishes adoption, so customers ration licences and value never spreads.
- Lending growth celebrated before vintages season; losses arrive quarters after revenue.
- Marketplace commission raised past the value of liquidity, teaching users to transact off-platform.
- API pricing per call that discourages the experimentation needed for developer adoption.
- Model copied from another market where interchange caps or licensing differ fundamentally.

## Interview follow-ups
**Q1. How does this company make money, really?** Name payer, unit, rate, pass-through costs, and which leg carries margin versus distribution; quantify with rough numbers.
**Q2. Why embed payments in vertical SaaS?** Take-rate revenue per account can exceed subscription, and payment embedding cuts churn; distribution is already owned.
**Q3. SaaS versus usage pricing trade-off?** Seats are predictable but ration adoption; usage aligns price with value but makes revenue volatile and bills surprising.
**Q4. What breaks a lending model?** Underpriced credit risk, funding cost rises, and adverse selection as growth targets loosen underwriting.
**Q5. How would you monetise an API?** Price the value unit developers resell or save, offer a free tier for adoption, and charge for reliability tiers enterprises need.

## PM practice notes
Build a one-page model map for your product: payer, unit, rate, variable costs, and the two or three levers that move revenue most. Review metric definitions with finance so gross and net figures are never confused in roadmap debates. When proposing features, state which leg of the model they serve — acquisition, attach, volume, retention, or margin — and what they cost the other legs. Watch regulatory change as a product input: interchange caps, lending conduct rules, and licensing shifts rewrite model economics faster than competitors do. Over time, fluency in the model is what separates PMs who prioritise features from those who steer businesses.

## Cheat sheet
- Name payer, unit, rate, and pass-through costs for every model.
- SaaS: ARR and net revenue retention; payments: volume x net take.
- Interchange is scheme-set and regionally capped; know your market.
- Lending profit = yield − funding − expected loss − operating cost.
- Hybrids: one leg for distribution, another for margin.
