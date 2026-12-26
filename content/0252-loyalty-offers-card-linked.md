---
title: loyalty/offers (card-linked)
group: TRACK D — Fintech Domain and Regional Depth
order: 252
---
# loyalty/offers (card-linked)

## Definition

Card-linked loyalty and offers attach rewards directly to a payment card: customers enrol a card, shop at participating merchants, and automatically earn cashback, points, or discounts without coupons or separate loyalty cards. Offers are targeted using transaction data (with consent), funded by merchants seeking incremental sales, and measured by comparing spending of targeted customers against control groups. Banks, card networks, fintechs, and third-party offer platforms operate these programmes, splitting merchant funding as revenue.

## Intuition

Merchants will pay for customers, not for advertising impressions. Card-linked offers promise pay-for-performance marketing: the merchant funds a reward only when a tracked purchase happens, and the bank or platform brings distribution inside the banking app customers already open. The customer's experience is effortless — tap to activate, pay as usual, cashback appears — which is both the appeal and the measurement challenge: rewarding purchases that would have happened anyway wastes merchant money, so incrementality testing is the credibility core of the business.

## Diagram

```text
Card-linked offer -> targeted spend vs control group -> incremental
  sales; merchant ROI = incremental margin - rewards - platform fees
```

## How it works / Formal theory

Mechanics: merchant agrees offer terms (percentage cashback, minimum spend, category, validity) → platform targets eligible cardholders by spending profile and consent → customer activates (or is auto-enrolled) → transaction at merchant is matched via card network/issuer data → reward credited and merchant invoiced for reward plus platform fee. Targeting uses past category spend, competitor-merchant spend, geography, and churn signals, within privacy and consent rules for transaction-data use. Measurement uses holdout/control groups: targeted customers' spend lift versus matched untargeted customers estimates incremental sales, the number merchants renew on.

```
Incremental sales = spend_targeted - spend_control (scaled per customer)
Merchant ROI = incremental gross margin - (rewards + platform fees)
Reward cost rate = rewards paid / attributed sales
```

Economics split merchant funding among customer reward, platform/issuer revenue share, and measurement/operations cost. Category exclusivity and offer stacking rules prevent competing merchants cannibalising each other inside one programme.

## Worked example

Hypothetical: a grocery chain funds 5% cashback targeted at 100,000 cardholders who shop at competitors. Over a month, targeted customers spend an average of $46 at the chain versus $31 for a matched control group — $15 incremental per customer, $1.5 million total. Rewards are paid on all attributed spend ($4.6 million x 5% = $230,000) plus platform fees, so merchant cost is roughly $260,000 against incremental gross margin at an assumed 25% of $375,000. Positive, but only because incrementality was measured; without the control group, attributed sales alone would flatter the programme and mislead renewal pricing.

Offer design details drive programme performance. Activation mechanics trade off engagement against reach: requiring tap-to-activate creates intent data and reduces wasted rewards, while auto-enrolment maximises coverage but pays for more non-incremental spend. Reward framing matters — percentage cashback suits variable baskets, fixed-amount rewards suit threshold behaviour, and category-based offers suit frequency building. Expiry and minimum-spend terms must be clear at activation, not discovered at redemption. Merchants should test offer depth against incrementality, since doubling cashback rarely doubles lift. Platforms that share measurement honestly, including offers that underperformed, retain merchant budgets through renewal cycles.

## Comparisons & trade-offs

| Model | Customer effort | Merchant measurement | Data basis | Risk |
|---|---|---|---|---|
| Card-linked offers | Activate + pay normally | Incrementality via holdouts | Transaction data (consented) | Privacy, reward cannibalisation |
| Coupons/promo codes | Find, remember, enter | Redemption only | Code usage | Leakage, poor attribution |
| Merchant loyalty programme | Enrol, identify each visit | Own-customer data | First-party | Limited reach, app fatigue |
| Cashback portals/affiliate | Click through portal | Last-click attribution | Click + transaction | Attribution disputes |
| Bank points/miles | Spend anywhere | Engagement, not merchant sales | Issuer-funded | Cost to issuer |

## Failure modes & traps

- Paying rewards on non-incremental spend until merchants conclude the programme is a tax.
- Targeting so broad that offer relevance and activation collapse; so narrow that scale disappoints.
- Consent and privacy failures in using transaction data for marketing.
- Reward crediting delays or missing matches destroying customer trust in "automatic" promises.
- Competing merchants' offers stacked confusingly, with unclear terms and expiry.
- Measuring attributed sales instead of incremental lift in renewal conversations.

## Interview follow-ups

**Q: How do you prove card-linked offers work for merchants?**
A: Randomised holdouts or matched control groups measuring incremental spend and new-customer acquisition, net of rewards and fees — reported with confidence intervals.

**Q: Who funds the reward and why?**
A: Merchants fund rewards plus platform fees as performance marketing; issuers/platforms share revenue for distribution and data-driven targeting.

**Q: What privacy guardrails apply?**
A: Explicit consent for transaction-data marketing use, data minimisation, opt-outs, and aggregate reporting to merchants rather than individual customer exposure.

**Q: Why do customers fail to engage with offers?**
A: Irrelevant targeting, activation friction, unclear value, and delayed rewards. Relevance ranking and instant reward visibility drive repeat use.

## Cheat sheet

- Card-linked = enrol card, pay normally, reward auto-credited; merchant-funded.
- Incrementality (holdout-measured lift) is the credibility metric, not attributed sales.
- Merchant ROI = incremental margin − rewards − fees.
- Consent-based transaction-data targeting; merchants see aggregates, not individuals.
- Reward matching reliability and speed make or break customer trust.
- Programme health: activation rate, repeat-offer engagement, merchant renewal on measured incrementality.
- Test offer depth; doubling cashback rarely doubles incremental lift.
- Merchant budgets renew on honest incrementality reporting, including underperforming offers.
