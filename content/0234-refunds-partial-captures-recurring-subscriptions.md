---
title: refunds, partial captures, recurring/subscriptions
group: TRACK D — Fintech Domain and Regional Depth
order: 234
---
# refunds, partial captures, recurring/subscriptions

## Definition

Refunds return settled funds from merchant to cardholder through the original payment method; partial captures settle only part of an authorised amount (for example, shipping one item of a multi-item order); recurring payments charge a stored credential on a schedule under a mandate the customer agreed to, as in subscriptions. Together they cover the money movements after the initial sale that most affect customer trust: getting money back, being charged only for what shipped, and being billed predictably until cancellation.

## Intuition

Customers judge a merchant less by the purchase than by the reversal: a fast, visible refund buys loyalty, while a slow opaque one manufactures chargebacks. Partial captures align charging with fulfilment, so customers are not lending merchants money for unshipped goods. Recurring billing is a promise renewed every cycle — each charge must be recognisable, expected, and stoppable, or it converts quietly into disputes and regulatory complaints.

## Diagram

```text
Refund: merchant releases -> acquirer/scheme -> issuer posts to card
Recurring: tokenised credential -> retries/dunning -> recovered revenue
```

## How it works / Formal theory

Refunds reference the original transaction, can be full or partial, and typically take 3-10 business days to appear depending on issuer processing, even though the merchant releases funds immediately; interchange is usually returned wholly or partly depending on scheme and region, while scheme and processing fees may not be. Refunding to the original instrument is a scheme rule and an anti-money-laundering control. Partial capture: authorise the full basket, capture per shipment; uncaptured remainder expires or is reversed, and multiple partial captures must not exceed the authorised amount beyond scheme tolerances. Recurring: initial customer-initiated transaction establishes a credential-on-file with mandate terms (amount or variability, frequency, cancellation method); subsequent merchant-initiated transactions reference that mandate, must be flagged correctly, and require network-token or account-updater maintenance to survive card reissue. Dunning — retry logic for failed renewals — recovers revenue but must respect scheme retry limits and customer consent.

```
Refund lag experienced = merchant release (instant) + acquirer/scheme (1-2d)
                         + issuer posting (varies by issuer; can take several days)
Involuntary churn saved = recovered retries / failed renewals attempted
```

## Worked example

Hypothetical: a subscription service with 200,000 subscribers at $15 monthly sees 6% of renewals fail initially, mostly expired or reissued cards. Network tokens plus account updater fix half before charging; smart retries over 10 days recover half the remainder. Involuntary churn falls from 6% to about 1.5% of renewals — roughly 9,000 subscribers and $135,000 monthly revenue retained. Meanwhile, adding renewal reminder emails and one-click cancellation raises voluntary cancellations slightly but cuts "cancelled recurring" chargebacks by 40%, a trade worth making because chargebacks cost fees, ratio headroom, and trust.

Operational detail separates smooth reversal experiences from complaint generators. Refund status should be visible in the customer's account or order history with the acquirer reference number, expected posting window, and amount breakdown when partial. Recurring billing needs pre-notification for amount changes, retry schedules that respect payday patterns without breaching scheme limits, and grace periods that preserve service while payment recovers. Partial captures require inventory and shipment systems to trigger capture events reliably, with authorisation expiry monitored so unshipped remainders are reversed promptly rather than lingering as pending holds. Each of these is a small product surface; together they determine whether customers trust the merchant with stored credentials — the asset subscription and repeat-purchase businesses are built on.

## Comparisons & trade-offs

| Mechanism | Customer sees | Merchant risk | Key control |
|---|---|---|---|
| Full refund | Money back in days | Lost sale, some fees unreturned | Original-instrument rule |
| Partial refund | Difference returned | Reconciliation complexity | Link to original txn |
| Partial capture | Charged per shipment | Authorisation expiry on remainder | Capture within validity/tolerance |
| Recurring (fixed) | Predictable charge | Disputes if mandate unclear | Mandate record, reminders, easy cancel |
| Recurring (variable) | Varying charge | Surprise-bill complaints | Pre-notification of amount changes |
| Dunning retries | Recovered service | Retry-limit breaches, annoyance | Scheme-compliant retry schedule |

## Failure modes & traps

- Refunding to a different card or bank account on request — a classic laundering and fraud pattern; schemes require original-instrument refunds.
- Promising "instant refunds" when issuer posting takes days; set expectations with tracking references (ARN) customers can quote to their bank.
- Capturing the full amount before shipping, then refunding unshipped items slowly — cash-flow friendly to the merchant, dispute bait from customers.
- Dark-pattern cancellation (call-to-cancel, hidden buttons) that converts voluntary churn into chargebacks and regulatory risk.
- Retry storms against declined cards breaching scheme limits and angering issuers.
- Storing raw card numbers for recurring billing instead of tokens, expanding PCI scope.

## Interview follow-ups

**Q: Why do refunds take days when payments feel instant?**
A: The merchant release is instant, but funds travel back through acquirer, scheme, and issuer posting cycles. Product fixes are expectation-setting, ARN sharing, and status visibility — plus instant-refund features where rails support them.

**Q: How do you reduce involuntary churn in subscriptions?**
A: Network tokens and account updater to prevent failures, pre-expiry card-update prompts, and compliant smart dunning — measured as recovery rate against a holdout.

**Q: Partial capture versus refund-after-full-capture?**
A: Partial capture charges only for what ships and avoids refund lag and fee leakage; full capture plus refund is simpler operationally but worse for customer cash flow and dispute rates.

**Q: What makes a recurring mandate defensible in a dispute?**
A: Recorded consent with terms, clear descriptor, renewal communication, usage evidence, and proof cancellation was available and honoured.

## Cheat sheet

- Refunds go to the original instrument; appearance takes ~3-10 business days end-to-end.
- Partial capture = charge per shipment within authorisation validity; remainder reversed/expired.
- Recurring needs mandate record, correct MIT flagging, tokens/account updater, easy cancellation.
- Dunning recovers revenue within scheme retry limits; measure recovery vs holdout.
- Easy refunds and cancellation prevent chargebacks — reversal UX is retention UX.
