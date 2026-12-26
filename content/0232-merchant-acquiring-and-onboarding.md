---
title: merchant acquiring and onboarding
group: TRACK D — Fintech Domain and Regional Depth
order: 232
---
# merchant acquiring and onboarding

## Definition

Merchant acquiring is the business of enabling merchants to accept card (and increasingly other) payments: underwriting the merchant, providing the merchant account and payment processing, settling funds, and carrying the risk that the merchant fails to deliver goods, generates chargebacks, or disappears. Onboarding is the front door of that business — identity and business verification (KYB), beneficial-owner checks, category and website review, pricing, contract, technical integration, and activation — balancing conversion speed against fraud and credit risk.

## Intuition

An acquirer is quietly lending to every merchant it signs: it settles funds for sales today while chargeback liability stretches months into the future. If the merchant vanishes, the acquirer refunds cardholders. That single fact explains onboarding friction, rolling reserves, settlement delays for risky categories, and sudden account terminations that merchants experience as arbitrary. Good acquiring product design makes risk visible and graduated — instant approval for low-risk sellers with limits that grow with history, deeper review where ticket size, delivery delay, or category demands it — instead of one slow gate for everyone.

## Diagram

```text
Merchant applies -> underwriting/KYC -> pricing + reserves -> live
Monitor chargebacks/fraud; expected loss if merchant fails pre-delivery
```

## How it works / Formal theory

Onboarding checks typically include: business registration and beneficial ownership, sanctions/PEP and adverse-media screening, MCC assignment (which drives interchange and risk appetite), website/app review for prohibited goods and clear refund policies, financial assessment for larger merchants, and bank-account verification for settlement. Risk tiering then sets commercial terms: pricing model, settlement lag, reserve percentage, transaction limits, and monitoring intensity. Ongoing monitoring watches chargeback ratio (chargebacks divided by transactions — scheme programmes penalise ratios approaching roughly 0.9-1% for many categories), refund rates, average ticket shifts, and fulfilment complaints. Expected loss framing:

```
Acquirer expected loss = P(merchant failure) x (unfulfilled sales + chargebacks)
                         - reserves held - recoveries
Chargeback ratio       = chargebacks in month / transactions in month
```

PayFac (payment facilitator) models let platforms onboard sub-merchants under a master account, taking on first-line underwriting and monitoring in exchange for speed and revenue share — the model behind many marketplace and SaaS payments offerings.

## Worked example

Hypothetical: two applicants. A neighbourhood bakery, $8 average ticket, card-present, settles next day with no reserve after automated KYB in minutes. An online seller of event tickets, $220 average ticket, events six months out, is approved with T+7 settlement and a 10% rolling reserve released after 180 days, because unfulfilled-sales exposure is large: at $200,000 monthly volume, a failure could leave over $1 million of future-event chargebacks. Same acquirer, radically different terms — driven by delivery delay and ticket size, not by distrust of the individuals. As the ticket seller builds a clean year of history, terms can be renegotiated downward, which the product should surface proactively.

Onboarding design also has a lifecycle dimension: approval is the start of monitoring, not the end of judgement. Periodic reviews re-verify ownership, refresh screening, and compare actual processing behaviour against the profile declared at application — volume, ticket size, geography, refund patterns. A merchant approved for domestic retail sales that suddenly processes high-value cross-border transactions is either growing legitimately or laundering, and the acquirer's systems must distinguish the two quickly. Graduated trust works in both directions: clean history earns faster settlement and higher limits, while deteriorating signals tighten terms before losses crystallise. Communicating these mechanics transparently at sign-up — what triggers review, reserve, or delay — prevents the sense of arbitrary punishment that drives merchants to competitors.

## Comparisons & trade-offs

| Model | Onboarding speed | Who underwrites | Merchant experience | Fits |
|---|---|---|---|---|
| Direct acquirer | Days-weeks | Acquirer | Full contract, negotiated pricing | Larger merchants |
| PSP aggregator | Minutes-hours | PSP | Blended pricing, platform rules | SMB, e-commerce |
| PayFac/platform | Minutes (embedded) | Platform + acquirer | Native in product, revenue share | Marketplaces, SaaS |
| ISO/agent-led | Varies | Acquirer | Sales-led, variable quality | Traditional retail |

## Failure modes & traps

- Optimising onboarding conversion by skipping KYB depth, then absorbing fraud-ring and bust-out merchant losses.
- Wrong MCC assignment causing interchange overcharges or scheme fines for miscategorised businesses.
- Reserves and settlement delays imposed without explanation, destroying merchant trust and triggering churn.
- Monitoring only chargebacks, which lag; refund spikes and complaint signals warn earlier.
- PayFac platforms underestimating their liability for sub-merchant losses and compliance obligations.
- Terminating merchants abruptly without wind-down handling for in-flight refunds and payouts.

## Interview follow-ups

**Q: Why do acquirers hold reserves?**
A: Because settlement precedes the end of chargeback liability. Reserves collateralise the exposure if the merchant fails or disputes spike, sized by delivery delay, ticket, category, and history.

**Q: How would you speed up onboarding without raising losses?**
A: Risk-tiered flows: automated KYB and instant low-limit activation for low-risk profiles, progressive limits as volume and history prove out, and manual review reserved for signals that actually predict loss.

**Q: A merchant's chargeback ratio hits 1.2%. What happens?**
A: Scheme monitoring programmes, possible fines, acquirer remediation plan, reserves or settlement delay, and termination if not cured — plus root-cause work on descriptors, fulfilment, and refund accessibility.

**Q: What does a PayFac gain and risk?**
A: Gains embedded payments revenue and control of onboarding UX; risks underwriting liability, compliance duties, and operational burden for sub-merchant monitoring.

## Cheat sheet

- Acquirer settles today, carries chargeback liability for months — hence underwriting and reserves.
- Onboarding = KYB + ownership + MCC + business review + settlement-account verification.
- Terms (lag, reserve, limits) price delivery delay, ticket size, category, history.
- Chargeback ratio near ~1% triggers scheme programmes; monitor refunds as early warning.
- PayFac: platform onboards sub-merchants, shares revenue and liability.
