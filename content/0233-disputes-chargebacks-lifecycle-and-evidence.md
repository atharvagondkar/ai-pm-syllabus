---
title: disputes/chargebacks lifecycle and evidence
group: TRACK D — Fintech Domain and Regional Depth
order: 233
---
# disputes/chargebacks lifecycle and evidence

## Definition

A payment dispute begins when a cardholder questions a transaction with their issuer; a chargeback is the formal reversal of funds from merchant to issuer through the scheme when the dispute is pursued under scheme rules. The lifecycle runs: cardholder complaint → issuer investigation and possible temporary credit → chargeback filed with a reason code → acquirer debits the merchant → merchant may accept or represent (submit evidence to fight the chargeback) → issuer decides → possible pre-arbitration and arbitration by the scheme. Reason codes group into fraud (unauthorised), authorisation errors, processing errors (duplicate, wrong amount), and consumer disputes (goods not received, not as described, cancelled recurring).

## Intuition

Chargebacks are consumer protection with teeth: they let cardholders reverse payments without suing merchants, and they discipline merchants who ship late, describe poorly, or make refunds hard to find. The same teeth bite honest merchants through first-party misuse — customers who received goods yet claim otherwise — so the product craft is two-sided: make legitimate refunds easier than disputes, make evidence capture automatic, and make representment selective, fighting only cases where evidence is strong and value justifies the operational cost.

## Diagram

```text
Cardholder disputes -> issuer chargeback -> acquirer -> merchant
Merchant evidence (representment) -> win/lose -> funds move accordingly
```

## How it works / Formal theory

Timelines are scheme-defined: cardholders generally have up to 120 days from transaction or expected delivery to dispute; merchants typically have around 30-45 days to respond to a chargeback with evidence; arbitration is expensive and rare. Evidence standards vary by reason code: for goods-not-received, proof of delivery to the cardholder's address; for digital goods, download/access logs tied to the account; for cancelled recurring, proof of cancellation policy acceptance and service usage after the disputed charge; for fraud claims, 3-D Secure authentication results and AVS/CVV matches. Alert and pre-dispute services (for example issuer alerts via networks such as Ethoca/Verifi) let merchants refund before a chargeback is filed, protecting ratios. Economics:

```
Net representment value = P(win) x amount - evidence/ops cost - fees at risk
Chargeback ratio        = chargebacks / transactions (monthly, scheme-monitored)
True dispute cost       = amount + chargeback fee + ops time + ratio/programme risk
```

## Worked example

Hypothetical: a subscription merchant processes 100,000 transactions monthly with 800 chargebacks — a 0.8% ratio, near programme thresholds. Analysis shows 45% are "cancelled recurring" from customers who could not find the cancel button. Adding one-click cancellation, renewal reminders, and pre-dispute alerts with instant refunds cuts that category by two-thirds, bringing the ratio to roughly 0.56% and saving an assumed $15 fee plus amount on ~240 chargebacks monthly. Representment is reserved for high-value cases with delivery proof, where an assumed 60% win rate on $120 average tickets clearly beats ops cost; fighting $12 charges with weak evidence does not.

Prevention economics deserve emphasis because representment is the most visible but least efficient lever. Issuer alert services, clear descriptors, accessible refunds, and proactive delivery communication stop disputes before they become chargebacks, protecting both money and ratio. Friendly-fraud detection adds another layer: recognising repeat disputers, matching dispute claims against usage and delivery evidence, and sharing signals through industry databases where permitted. Product teams should instrument the full funnel — customer contacts, refund requests, alerts received, chargebacks filed, representments won — because each stage has a different cost and a different fix. A merchant who only counts chargebacks is managing the last, most expensive stage of a problem that began with a confusing descriptor or an unanswered support email weeks earlier.

## Comparisons & trade-offs

| Response | When it wins | Cost | Effect on ratio |
|---|---|---|---|
| Refund before chargeback (alerts) | Customer already complaining to issuer | Amount only | Prevents chargeback |
| Accept chargeback | Weak evidence, low value | Amount + fee | Counts against ratio |
| Represent with evidence | Strong proof, higher value | Ops time, possible fees | Reversed if won |
| Fix root cause (UX, descriptors) | Recurring category pattern | Product effort | Durable reduction |
| Arbitration | Large amount, clear rule breach | High scheme fees | Final word |

## Failure modes & traps

- Unrecognisable billing descriptors — customers dispute charges they actually made; descriptor clarity is the cheapest dispute prevention.
- Refund paths harder than disputing, training customers to call their bank first.
- Evidence submitted as unstructured dumps instead of reason-code-specific proof with a concise summary.
- Missing representment deadlines because chargeback notifications sit in an unmonitored inbox or dashboard.
- Fighting every chargeback regardless of value or evidence, burning ops budget and issuer goodwill.
- Treating first-party misuse as pure fraud to block, without improving cancellation, trial, and renewal communication that causes much of it.

## Interview follow-ups

**Q: How would you cut a merchant's chargeback ratio in half?**
A: Decompose by reason code, fix the top category's root cause (descriptor, cancellation UX, delivery communication), add pre-dispute alerts with fast refunds, then represent selectively with strong evidence.

**Q: What evidence wins a goods-not-received representment?**
A: Proof of delivery to the cardholder's address on or before the dispute date, order and tracking records, and customer communications — organised against the reason code's specific requirements.

**Q: Why do issuers give temporary credit during investigation?**
A: Consumer-protection rules and scheme timelines require it in many markets; it also means merchants feel the debit before final adjudication, so cash-flow impact precedes the decision.

**Q: How does 3-D Secure change dispute outcomes?**
A: Authenticated transactions shift fraud liability to the issuer and many fraud chargebacks become invalid, though consumer-dispute categories remain merchant responsibility.

## Cheat sheet

- Lifecycle: complaint → issuer credit → chargeback + reason code → merchant debit → representment → decision/arbitration.
- Cardholder window ~120 days; merchant response ~30-45 days; deadlines are unforgiving.
- Prevention beats representment: clear descriptors, easy refunds/cancellation, pre-dispute alerts.
- Fight where P(win) x amount exceeds ops cost; evidence must match the reason code.
- Ratio near ~1% triggers scheme programmes — protect it like revenue.
