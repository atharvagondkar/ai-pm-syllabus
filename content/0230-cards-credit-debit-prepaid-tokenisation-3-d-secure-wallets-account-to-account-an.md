---
title: cards (credit/debit/prepaid), tokenisation, 3-D Secure, wallets, account-to-account and real-time payments (PayNow/FAST,
group: TRACK D — Fintech Domain and Regional Depth
order: 230
---
# cards (credit/debit/prepaid), tokenisation, 3-D Secure, wallets, account-to-account and real-time payments (PayNow/FAST,

## Definition

This page maps the main ways consumers pay: credit cards (borrow now, repay later, issuer carries credit risk), debit cards (spend from a deposit account), prepaid cards (spend a pre-loaded balance), and the technologies layered on them — tokenisation, which replaces the card number with a device- or merchant-specific token; 3-D Secure, the issuer authentication protocol for online payments; and wallets, which store tokenised credentials for one-tap payment. Against cards stand account-to-account (A2A) real-time payment systems that move money directly between bank accounts in seconds: PayNow/FAST in Singapore, UPI in India, SEPA Instant in Europe, and the New Payments Platform (NPP) in Australia.

## Intuition

Cards sell a bundle: payment, credit, rewards, dispute rights, and global acceptance, funded largely by interchange. A2A rails sell a narrower thing — fast, cheap, final movement of money — funded by low per-transaction fees and public or consortium infrastructure. Tokenisation and wallets make cards safer and smoother without changing that bundle; 3-D Secure trades a little checkout friction for fraud liability shift. The product question is always which bundle the use case needs: a merchant may prefer cheap final A2A for bill payment yet still want card acceptance for discretionary e-commerce where credit and chargeback rights drive conversion.

## Diagram

```text
Cards: payment + credit + rewards + dispute rights (interchange-funded)
A2A rails: fast, cheap, final money movement (weak reversal rights)
Tokenisation + 3-D Secure + wallets sit on top of card rails
```

## How it works / Formal theory

Tokenisation: a token service provider maps a token (DPAN for devices, network token for merchants) to the real PAN in a vault; tokens are domain-restricted, so a stolen token cannot be replayed elsewhere, and cryptograms prove each transaction's authenticity. Network tokens also update automatically when cards are reissued, lifting approval rates. 3-D Secure 2.x sends rich device and transaction data to the issuer, which risk-scores silently in most cases (frictionless flow) and challenges only when needed (OTP, banking-app approval); successful authentication generally shifts fraud liability to the issuer. Wallets (Apple Pay, Google Pay, PayPal, regional wallets) combine tokenisation, biometric device unlock, and stored credentials. A2A real-time rails share a pattern: alias addressing (mobile number, email, QR code), 24x7 instant clearing, immediate availability to the payee, and irrevocability — which cuts fraud chargebacks but raises authorised-push-payment scam risk, since a tricked payer's payment is final.

```
Card merchant cost   ~ interchange + scheme + markup   (illustrative; often ~1.5-3%, varies by market, card type and pricing plan)
A2A merchant cost    ~ flat/low fee                    (illustrative; often <0.5% or fixed, scheme/market dependent)
Card settlement      T+1..T+3, reversible via chargeback
A2A settlement       seconds, generally final
```

## Worked example

Hypothetical: an online grocer with $80 average baskets pays an assumed 2.2% blended card cost, $1.76 per order. Offering PayNow-style A2A at an assumed flat $0.30 saves $1.46 per shifted order; if 30% of 100,000 monthly orders shift, saving is about $43,800 monthly. But if removing card prominence drops conversion by even 1% of orders, lost margin on 1,000 baskets at an assumed 25% gross margin ($20,000) eats half the saving, and refund handling on final payments needs new processes. The winning design is usually choice architecture — both options, incentives for A2A — not forced migration.

## Comparisons & trade-offs

| Rail | Speed/finality | Merchant cost | Consumer protection | Strength |
|---|---|---|---|---|
| Credit card | T+1..3, chargebacks | Highest | Strong dispute rights, credit float | Conversion, big-ticket, travel |
| Debit card | Fast debit, limited disputes | Moderate (often capped) | Moderate | Everyday spend control |
| Prepaid | Pre-funded | Moderate | Limited | Budgeting, inclusion, gifting |
| Wallet (card-funded) | As underlying card | As underlying card | As underlying card | One-tap UX, token security |
| A2A real-time | Seconds, final | Lowest | Weak reversal rights; scam risk | Bills, P2P, QR retail, payouts |

## Failure modes & traps

- Assuming A2A finality is pure benefit; scams and mistaken payments become customer-loss events with reputational cost.
- 3-D Secure challenge flows that destroy mobile conversion when issuers over-challenge; monitor frictionless rate by issuer.
- Storing raw PANs instead of tokens, expanding PCI DSS scope and breach impact.
- Treating wallets as a separate rail in reporting when economics still follow the underlying card.
- Ignoring alias/QR standards differences per market (PayNow QR, UPI QR, SEPA QR) when designing cross-border checkout.
- Prepaid products launched without clear fee and expiry disclosure, attracting regulatory attention.

## Interview follow-ups

**Q: Why haven't real-time A2A rails replaced cards in e-commerce?**
A: Cards bundle credit, rewards, and dispute protection that drive conversion, and interchange funds that bundle. A2A wins where price and finality matter most — bills, P2P, in-person QR — and grows in e-commerce as request-to-pay and consumer protections mature.

**Q: What does tokenisation actually buy a merchant?**
A: Lower fraud from stolen credentials, higher approval rates (network tokens stay current after reissue), and reduced PCI scope — measurable in approval-rate and fraud-rate deltas.

**Q: How do you balance 3-D Secure fraud reduction against conversion loss?**
A: Use risk-based exemptions where allowed, monitor challenge and abandonment rates by issuer and segment, and compare fraud saved against margin lost — the optimum differs by ticket size and category.

**Q: Compare UPI and PayNow at product level.**
A: Both are alias/QR-based instant A2A systems; UPI is app- and PSP-driven at massive scale with collect requests, PayNow sits on FAST bank rails with mobile/NRIC/UEN proxies. Design lessons: addressing simplicity and merchant QR standards decide adoption.

## Cheat sheet

- Credit = payment + credit + rewards + disputes; A2A = fast, cheap, final movement.
- Tokenisation: domain-restricted substitute numbers + cryptograms; lifts approvals, cuts PCI scope.
- 3-D Secure 2: risk-based, mostly frictionless; authentication shifts fraud liability to issuer.
- PayNow/FAST (SG), UPI (IN), SEPA Instant (EU), NPP (AU): seconds, 24x7, generally irrevocable.
- Merchant choice is bundle economics vs conversion, not fee alone.
