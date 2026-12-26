---
title: acquisition channels
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 61
---
# acquisition channels

> A5. Strategy, business and growth [P0/L2]

## Definition
Acquisition channels are the routes by which new customers arrive: paid search and social, organic search and content, referrals and word of mouth, partnerships and integrations, marketplaces and app stores, outbound sales, events, community, and product-led viral surfaces. Channel strategy matches channel economics — CAC, payback, customer quality — to the product's price point and buying motion, and sequences channels as early ones saturate.

## Intuition
Channels are not interchangeable pipes; each delivers customers with different intent, retention, and cost, and each saturates at a different scale. A $20/month product cannot fund outbound sales; an enterprise platform cannot rely on viral invites. The classic error is scaling the first channel that worked until CAC quietly triples, while customer quality from that channel was never checked.

## How it works / Formal theory
Channel evaluation unit:

```
Channel CAC = fully loaded channel cost / customers acquired
Quality-adjusted CAC = CAC / (retention or LTV relative to average)
Scalability: volume ceiling before CAC rises steeply (auction depth,
             audience size, partner reach)
Payback by channel = CAC / monthly gross margin of that cohort
```

Brian Balfour's channel-model fit: the product's price and margin determine viable CAC, which determines viable channels. Andrew Chen's law of shitty clickthroughs: channels decay as audiences habituate and competitors bid. Sequencing logic: start where intent is highest and feedback fastest (search, communities, design partners), build compounding assets (content, integrations, referrals) in parallel, and add paid scale only when LTV and payback support it. Attribution needs care — last-click understates content and brand; cohort LTV by first-touch channel is the honest comparison, accepting measurement fuzziness.

## Diagram

```text
        [Channel spend + effort]
            |
            v
        [Customers acquired (quality)]
            |
            v
        [Channel CAC + payback]
            |
            v
        [Retention of cohort]
            |
            v
        [Scale / fix / kill channel]
```

## Worked example
Hypothetical: a B2B SaaS at $120 monthly per account, 78% gross margin, so about $94 monthly contribution. Paid search CAC is $520 (payback 5.5 months) but those cohorts churn 3.2% monthly. Partner-integration channel CAC is $180 with 1.6% churn — LTV roughly double at a third of the cost, but volume caps near 150 accounts monthly. Content produces 90 accounts monthly at $140 blended CAC after a year of investment. Strategy: maximise partner channel, fund content as the compounding asset, use paid search surgically for high-intent keywords, and reject outbound sales until enterprise tier pricing supports a $4,000 CAC.

## Comparisons & trade-offs
| Channel | Intent/quality | Scalability | Cost pattern |
|---|---|---|---|
| Paid search | High intent | Auction-limited | CAC rises with scale |
| Content/SEO | Medium, compounding | Slow build, durable | Upfront, then cheap |
| Referral | High trust, good retention | Bounded by user base | Incentive cost |
| Partnerships/integrations | Contextual, sticky | Partner-dependent | Revenue share, BD effort |
| Outbound sales | Targeted, enterprise | Headcount-limited | High fixed CAC |
| Marketplaces/app stores | Discovery, comparison | Platform-controlled | Commission, ranking risk |
| Community/events | Trust, feedback rich | Slow, hard to scale | Time-intensive |

## Failure modes & traps
- Scaling spend on blended CAC while marginal CAC in the channel has already doubled.
- Judging channels on signup volume without cohort retention and LTV.
- Single-channel dependence: an algorithm change or auction shift halves growth overnight.
- Copying a competitor's channels without their brand, budget, or product fit.
- Attribution theatre: precise-looking dashboards driving wrong budget decisions.

## Interview follow-ups
**Q1. First channels for a new B2B tool?** Where intent concentrates: search on problem keywords, communities, design partners, integrations — fast feedback before paid scale.
**Q2. CAC rising 40% quarter on quarter. Diagnosis?** Saturation, auction competition, creative fatigue, or landing conversion decay; check marginal CAC and cohort quality by channel.
**Q3. When does outbound sales make sense?** When ACV and retention support fully loaded CAC with acceptable payback — typically five-figure contracts.
**Q4. How do you evaluate a partnership channel?** Incremental customers, their retention, revenue share cost, and dependence risk on the partner's roadmap.
**Q5. Paid versus organic investment balance?** Paid for speed and learning, organic assets for compounding; ratio shifts as LTV evidence firms up.

## Signals & measurement
Review channels on marginal economics: cost of the next hundred customers in each channel, their ninety-day retention, and payback against the hurdle your cash position allows. Early saturation signals include rising auction prices, falling click-through on refreshed creative, partner referral quality decline, and content rankings plateauing. Attribute with humility — cohort LTV by first touch, supplemented by post-signup surveys asking how customers heard of you — and resist reallocating budget on last-click precision the data cannot support. The scorecard's purpose is sequencing decisions, not decimal-place theatre.

## PM practice notes
Maintain a channel scorecard — volume, CAC, payback, cohort retention, saturation signal — reviewed monthly with marketing and sales. Run channel experiments with pre-set kill criteria and enough budget to read results, rather than sprinkling spend. Build at least one compounding channel early even while paid drives numbers; content, integrations, and referral surfaces take quarters to mature and cannot be bought later at any reasonable price. Negotiate partner channels with product value, not just revenue share: integrations that make both products stickier outlast promotional placements.

## Cheat sheet
- Channel-model fit: price and margin set viable CAC and channels.
- Judge channels on cohort LTV and payback, not signups.
- Marginal CAC reveals saturation before blended CAC does.
- Sequence: high intent first, compounding assets in parallel.
- Diversify before a single channel owns your growth.
