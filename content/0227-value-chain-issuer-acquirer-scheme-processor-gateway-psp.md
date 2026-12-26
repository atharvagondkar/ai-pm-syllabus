---
title: Value chain (issuer, acquirer, scheme, processor, gateway, PSP)
group: TRACK D — Fintech Domain and Regional Depth
order: 227
---
# Value chain (issuer, acquirer, scheme, processor, gateway, PSP)

## Definition

The card payments value chain is the set of parties that together move money and information from a cardholder to a merchant: the issuer (the cardholder's bank, which extends credit or holds the deposit account), the acquirer (the merchant's bank or licensed acquirer, which contracts with the merchant and settles funds to it), the scheme (Visa, Mastercard, and domestic schemes, which set rules, brands, and network infrastructure), processors (which perform technical functions such as authorisation switching, clearing file handling, and fraud screening for issuers or acquirers), the payment gateway (the merchant-facing software that captures payment details and routes them securely), and the PSP — payment service provider — which bundles gateway, acquiring, risk, and reporting into one contract for the merchant.

## Intuition

Think of a card payment as two journeys: a fast information journey ("is this card good for this amount, right now?") and a slower money journey (funds moving days later). Each party exists because someone must hold risk or perform a specialised job: the issuer trusts the cardholder, the acquirer trusts the merchant, the scheme makes strangers trust each other's messages, and processors and gateways industrialise the plumbing. When a payment fails or a fee appears, locating which party owns that step tells you who can fix it and who gets paid for it.

## Diagram

```text
Cardholder -> issuer -> scheme network -> acquirer -> merchant
Money/fees flow back: interchange to issuer, scheme fees, markup
```

## How it works / Formal theory

A typical e-commerce transaction flows: checkout → gateway tokenises card details and sends an authorisation request → acquirer (or its processor) forwards via the scheme network → issuer checks balance/credit, fraud signals, and card status, then approves or declines → response returns along the same path in seconds. Later, transactions are cleared (presented for payment) and settled (funds move, net of fees) through scheme settlement accounts, usually T+1 to T+3 for the merchant depending on contract and risk. Revenue splits at settlement: interchange flows from acquirer to issuer, scheme fees flow to the scheme, and the acquirer/PSP keeps a markup. Risk follows the same map: issuers carry cardholder credit and much fraud loss; acquirers carry merchant risk (if a merchant vanishes owing refunds and chargebacks, the acquirer pays); schemes carry systemic and rule-setting responsibility; gateways carry security obligations such as PCI DSS compliance for card data handling.

```
Merchant net = gross sales - interchange - scheme fees - acquirer/PSP markup
             - chargebacks - refunds - reserves held back
```

## Worked example

Hypothetical: a merchant sells $100 of goods online. Interchange at an assumed 1.80% sends $1.80 to the issuer; scheme fees at an assumed 0.15% plus a fixed per-transaction fee take about $0.20; the PSP markup of 0.60% takes $0.60. The merchant is settled roughly $97.40, typically two days later, while the cardholder sees a $100 charge and pays the issuer weeks later under credit terms. If the cardholder disputes and wins a chargeback, the $100 is pulled back from the merchant (via the acquirer) plus a chargeback fee — which is why acquirers underwrite merchants and may hold rolling reserves on risky categories.

## Comparisons & trade-offs

| Party | Owns relationship with | Earns from | Bears risk of |
|---|---|---|---|
| Issuer | Cardholder | Interchange, interest, card fees | Credit loss, much fraud |
| Acquirer | Merchant | Markup on transactions | Merchant default, chargebacks |
| Scheme | Issuers + acquirers | Scheme/assessment fees | Network integrity, rules |
| Processor | Issuers/acquirers (B2B) | Per-transaction processing fees | Operational reliability |
| Gateway | Merchant (software) | SaaS/per-transaction fees | PCI DSS, uptime |
| PSP | Merchant (bundled) | Blended rate margin | Combined acquiring + gateway risk |

## Failure modes & traps

- Confusing gateway with acquirer: a gateway alone cannot settle funds; without acquiring, there is no merchant account to pay into.
- Assuming the scheme holds the money — schemes set rules and net settlement positions; funds move between banks.
- Blended PSP pricing hiding interchange variation, so merchants cannot see why premium or cross-border cards cost more (interchange-plus pricing exposes this).
- Underestimating acquirer risk: high chargeback ratios can trigger reserves, delayed settlement, or account termination regardless of gateway quality.
- Treating authorisation approval as guaranteed payment; clearing, settlement, refunds, and chargebacks can still reverse value.
- Forgetting processors in incident analysis — an issuer-side processor outage looks like mass declines at every merchant simultaneously.

## Interview follow-ups

**Q: A merchant's approval rate drops 5 points overnight. Where do you look?**
A: Segment declines by issuer, scheme, geography, and decline code; check gateway/processor incidents, 3-D Secure changes, and whether one issuer or processor is driving it before touching merchant integration.

**Q: Why do issuers earn interchange?**
A: It compensates them for credit provision, fraud losses, rewards, and the interest-free period, and incentivises issuing cards consumers want to hold — balancing the two-sided market.

**Q: PSP versus direct acquiring — how should a merchant choose?**
A: PSP for speed, bundled risk and tooling, simpler onboarding; direct acquirer plus gateway for volume pricing transparency and control, at the cost of more integration and underwriting effort.

**Q: Who loses money on a fraudulent transaction?**
A: Usually the issuer if the cardholder disputes, shifting to the merchant/acquirer in card-not-present cases without liability-shifting authentication, or to the merchant for first-party misuse that is not upheld.

## Cheat sheet

- Issuer = cardholder's bank; acquirer = merchant's bank; scheme = rules + network; gateway = capture software; PSP = bundle.
- Authorisation is information; clearing/settlement is money, typically days later.
- Merchant net = gross − interchange − scheme fees − markup − chargebacks/refunds.
- Acquirers underwrite merchant risk; issuers carry credit/fraud risk.
- Approval ≠ final payment: chargebacks can reverse settled funds.
