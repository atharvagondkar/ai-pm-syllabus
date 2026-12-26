---
title: authorisation/clearing/settlement
group: TRACK D — Fintech Domain and Regional Depth
order: 228
---
# authorisation/clearing/settlement

## Definition

Authorisation, clearing, and settlement are the three phases of a card transaction. Authorisation is the real-time request in which the issuer approves or declines a specific amount on a specific card, placing a hold on funds or credit. Clearing is the exchange of final transaction records — the presentment — between acquirer and issuer through the scheme, confirming the amount actually to be paid, which may differ from the authorised amount (tips, hotel incidentals, partial shipments). Settlement is the actual movement of funds: issuers pay acquirers (net of interchange and fees, netted across all transactions), and acquirers pay merchants.

## Intuition

Authorisation is a promise checked in seconds; clearing is the invoice; settlement is the bank transfer. Separating them lets commerce feel instant while money moves in efficient batches. The separation also creates the product problems PMs actually manage: holds that linger on a customer's balance, authorisations that expire before capture, amounts that change between promise and invoice, and merchants waiting days for cash from sales they made today.

## Diagram

```text
Authorisation (hold + approval) -> clearing (presentment, netting)
  -> settlement (issuer -> acquirer -> merchant, net of fees)
```

## How it works / Formal theory

At authorisation, the request carries card token/PAN, amount, merchant category code (MCC), merchant ID, and authentication data (for example 3-D Secure results). The issuer checks card status, available credit/balance, velocity and fraud rules, then responds with an approval code or a decline reason; the hold reduces available balance immediately. Authorisations have validity windows — often around 7 days for retail, longer for travel/hospitality with incremental authorisations. At clearing, the merchant (via acquirer) presents the transaction, usually in a daily batch; the scheme calculates interchange and fees and nets positions. Settlement then moves net funds between issuer and acquirer settlement accounts, and the acquirer credits the merchant per contract timing (T+1, T+2, or longer for risky merchants). Dual-message systems (most credit cards) separate authorisation and clearing; single-message systems (many debit/PIN networks) combine them, debiting immediately. Reversals cancel unused authorisation holds; refunds are separate credit transactions after settlement.

```
Day 0  Authorisation: hold placed, approval code issued
Day 0-1 Clearing: presentment batch, interchange calculated, positions netted
Day 1-3 Settlement: issuer -> acquirer (net), acquirer -> merchant (net of fees)
Later  Refund / chargeback: value moves back through the same chain
```

Key metrics: authorisation approval rate, decline-code mix, clearing-to-authorisation amount variance, settlement lag, and hold-release time after reversal.

## Worked example

Hypothetical: a hotel authorises $300 at check-in (room plus incidentals hold). The guest spends $40 at the bar; final bill $340 is cleared at checkout, and the unused portion of any larger hold is reversed. If instead the hotel had authorised only $260 and clears $340, the excess may be declined at clearing or incur scheme tolerance violations — hotels therefore use incremental authorisations. On the merchant side, a retailer clearing $50,000 on Monday with T+2 settlement sees funds Wednesday, net of roughly $1,250 in total fees at an assumed 2.5% blended rate; that two-day float is a working-capital cost the PM should count when comparing payout-speed features.

## Comparisons & trade-offs

| Phase | Timing | What moves | Failure looks like |
|---|---|---|---|
| Authorisation | Seconds, real time | Information + hold | Decline at checkout, lost sale |
| Clearing | Hours to days, batched | Transaction records | Amount mismatch, late presentment fees |
| Settlement | T+1 to T+3 typical | Net funds | Merchant cash-flow strain, reconciliation breaks |
| Reversal | Minutes to days | Hold release | Customer sees phantom pending charge |
| Refund | Days after settlement | Funds back to cardholder | "Where is my refund?" support contacts |

## Failure modes & traps

- Treating an authorisation as captured revenue; uncaptured authorisations expire and the sale evaporates.
- Clearing late (beyond scheme time limits) risking downgraded interchange or issuer chargeback rights.
- Holds not reversed after cancellation, freezing customer funds and generating complaints — especially fuel, hotel, and car-rental pre-authorisations.
- Amount mismatch between authorisation and clearing outside tolerance, causing declines or penalties.
- Duplicate clearing from retry bugs, double-charging customers; idempotency keys and reconciliation exist precisely for this.
- Promising merchants "instant settlement" without pricing the credit risk the acquirer takes by paying before issuer funds arrive.

## Interview follow-ups

**Q: Why not settle instantly at authorisation?**
A: Netting thousands of transactions between banks is vastly cheaper and safer than gross real-time movement for every coffee; batch settlement also allows clearing corrections. Real-time rails exist, but card economics and risk allocation were built around the split.

**Q: A customer sees a pending charge for a cancelled order. Explain and fix.**
A: The authorisation hold was not reversed, or the issuer releases holds slowly. Fix: send reversals promptly on cancellation, show pending-state messaging with expected release timing, and monitor hold-release lag by issuer.

**Q: Approval rate is high but merchant complaints about missing funds rise. What do you check?**
A: Clearing completeness (authorised but never presented), settlement reports versus clearing batches, reserve holds, and chargeback deductions — the break is downstream of authorisation.

**Q: How does this differ for debit?**
A: Many debit transactions are single-message: authorisation and clearing combine and funds leave the account almost immediately, so holds and float behave differently and insufficient-funds declines are more common.

## Cheat sheet

- Authorisation = real-time approval + hold; clearing = presentment records; settlement = net funds movement.
- Authorisations expire (often ~7 days retail); capture or reverse before expiry.
- Merchant payout typically T+1 to T+3, net of interchange, scheme fees, markup.
- Reversal releases a hold; refund returns settled money — different operations.
- Watch: approval rate, decline mix, clearing variance, settlement lag, hold-release time.
