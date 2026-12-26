---
title: interchange, scheme fees, processing costs
group: TRACK D — Fintech Domain and Regional Depth
order: 229
---
# interchange, scheme fees, processing costs

## Definition

Interchange is the fee paid by the merchant's acquirer to the cardholder's issuer on each card transaction, set by the scheme according to card type, merchant category, transaction channel, and region. Scheme fees (assessment and network fees) are paid to the scheme itself for using its brand, rules, and rails. Processing costs cover the technical work of authorisation, clearing, fraud screening, and gateway services, charged by processors, gateways, and acquirers. Together with the acquirer/PSP markup, these form the merchant discount rate — the total percentage a merchant surrenders from each sale.

## Intuition

Every card payment quietly pays three tolls: to the issuer for lending and risk, to the scheme for the network and trust rules, and to the plumbing providers for moving messages. The merchant sees one blended deduction, but the composition matters because each toll behaves differently: interchange varies by card (premium rewards cards cost more), scheme fees vary by transaction type and cross-border status, and processing is often a small fixed fee per transaction that punishes tiny ticket sizes. A PM who cannot decompose the rate cannot price, negotiate, or explain margins.

## Diagram

```text
Merchant discount = interchange + scheme fees + processing + markup
Effective rate = total fees / gross volume (watch fixed-fee drag)
```

## How it works / Formal theory

Interchange tables are published by schemes and contain hundreds of categories: consumer credit vs debit, standard vs premium, card-present vs card-not-present, domestic vs cross-border, and special rates for sectors like charities, utilities, and transit. Regulated markets cap parts of it — the EU caps consumer debit interchange at 0.2% and credit at 0.3% for domestic consumer cards; other regions rely on scheme-set rates often between roughly 1% and 2.5% for credit. Scheme fees combine an ad-valorem assessment (basis points of volume) with per-transaction and per-authorisation fees, plus cross-border and currency-conversion assessments where relevant. Pricing models pass these through differently: interchange-plus-plus (IC++) itemises interchange, scheme fees, and markup; blended pricing charges one rate and lets the PSP absorb variance.

```
Merchant discount = interchange + scheme fees + processing + acquirer markup
Effective rate    = total fees / gross processed volume
Fixed-fee drag    = fixed fee per txn / average ticket size
```

One basis point (bp) is 0.01%; payments economics is argued in bps because volume turns bps into serious money.

## Worked example

Hypothetical: a merchant processes $1,000,000 monthly at a $50 average ticket (20,000 transactions). Interchange averages 1.70% ($17,000), scheme fees 0.20% plus $0.02 per transaction ($2,400), processing $0.05 per transaction ($1,000), and acquirer markup 0.40% ($4,000). Total fees $24,400, an effective rate of 2.44%. If the same volume came in $10 tickets (100,000 transactions), fixed fees rise from $1,400 to $7,000 and the effective rate climbs to about 3.0% — which is why micropayment and transit pricing needs special interchange categories or aggregation.

Two refinements matter in practice. First, interchange is not negotiated by merchants; it is set by schemes (or capped by regulators) and passed through, so merchant leverage applies only to acquirer markup and routing choices — a fact that shapes every pricing conversation. Second, the effective rate depends on transaction mix in ways monthly averages hide: a weekend of premium-card and cross-border sales can cost materially more per dollar than weekday domestic debit volume. Sophisticated merchants therefore forecast fees by segment, encourage lower-cost payment methods where rules permit, and review interchange qualification reports monthly to catch downgrade patterns — missing address-verification data, late clearing, or incorrect merchant category codes — before they compound into a permanently higher cost of acceptance.

## Comparisons & trade-offs

| Component | Set by | Paid to | Varies with |
|---|---|---|---|
| Interchange | Scheme (or regulator cap) | Issuer | Card type, MCC, channel, region |
| Scheme fees | Scheme | Scheme | Volume, txn count, cross-border, currency |
| Processing | Processor/gateway contract | Processor/gateway | Per-transaction, features used |
| Acquirer markup | Negotiation | Acquirer/PSP | Volume, risk, contract model |
| Blended rate | PSP | PSP (absorbs variance) | Ticket mix hidden from merchant |

## Failure modes & traps

- Quoting a headline blended rate while premium, corporate, and cross-border cards settle far above it.
- Forgetting fixed per-transaction fees when modelling low-ticket businesses; the effective rate explodes.
- Downgrades: late clearing, missing data fields, or non-qualified transactions pushing interchange into higher categories.
- Comparing PSP quotes without normalising card mix, refund/chargeback fees, and settlement timing.
- Assuming interchange caps in one region apply globally; cross-border and commercial cards are often uncapped.
- Surcharging or steering customers to cheaper payment methods where scheme rules or local law prohibit it.

## Interview follow-ups

**Q: Why is interchange higher for premium rewards cards?**
A: Issuers fund rewards, benefits, and the interest-free period from interchange; schemes set higher rates on premium tiers, and merchants accept them because those cardholders spend more — a two-sided-market balance regulators sometimes contest.

**Q: A merchant's effective rate rose but the contract rate did not change. Why?**
A: Mix shift — more premium/cross-border/corporate cards, smaller tickets raising fixed-fee drag, or downgrades from late clearing. Decompose by interchange category before renegotiating.

**Q: IC++ versus blended pricing for a growing merchant?**
A: Blended for simplicity and predictability at low volume; IC++ for transparency and savings at scale, since the merchant benefits directly from cheaper card mix and negotiated markup.

**Q: How would you reduce a merchant's cost of acceptance?**
A: Route to local acquiring, enable cheaper local payment methods, fix downgrade causes, use network tokens to lift approvals, negotiate markup with volume data, and revisit pricing model — in that diagnostic order.

## Cheat sheet

- Merchant discount = interchange (to issuer) + scheme fees (to scheme) + processing + markup.
- EU consumer caps: 0.2% debit / 0.3% credit domestic; elsewhere credit interchange often ~1-2.5%.
- Fixed per-transaction fees dominate small tickets; compute effective rate, not headline rate.
- 1 bp = 0.01%; small bps x large volume = the business.
- Downgrades and mix shift explain most "my rate went up" mysteries.
