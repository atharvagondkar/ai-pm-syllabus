---
title: treasury/liquidity basics
group: TRACK D — Fintech Domain and Regional Depth
order: 235
---
# treasury/liquidity basics

## Definition

Treasury and liquidity basics concern how a financial institution or payments company ensures it always has cash, in the right currency and account, at the right time, to meet settlement obligations, customer withdrawals, and operating needs — without holding so much idle cash that returns suffer. Liquidity is the ability to convert assets to cash quickly without large loss; treasury is the function managing funding, cash positions, FX, and interest-rate risk. For payments businesses the core problem is timing mismatch: money is promised to merchants and customers before it arrives from schemes, banks, or counterparties.

## Intuition

A payments company can be profitable and still die on a Tuesday because settlement funds land Wednesday. Treasury is the discipline of never being surprised by that Tuesday. Every product promise — instant payouts, weekend settlement, multi-currency balances — is secretly a treasury commitment to pre-fund, borrow, or hold buffers. Product managers who understand float, cut-off times, and safeguarding can price speed honestly instead of discovering its cost during a liquidity squeeze.

## Diagram

```text
Inflows due vs outflows due, per currency per day -> net position
Pre-funded balances cost float; LCR = HQLA / 30-day stressed outflows
```

## How it works / Formal theory

Core concepts: intraday liquidity (funds needed within the day as payments settle in batches or real time), nostro account funding across currencies and banks, safeguarding/segregation of client money from operating money (a regulatory requirement for e-money and payment institutions in many regimes), and liquidity buffers sized to stressed outflows. Banks face formal ratios under Basel III: the Liquidity Coverage Ratio requires high-quality liquid assets at least equal to 30 days of stressed net outflows, and the Net Stable Funding Ratio matches long-term assets with stable funding. Payments firms face lighter but real versions: safeguarding audits, own-funds requirements, and settlement-bank exposure limits.

```
LCR = high-quality liquid assets / 30-day stressed net cash outflows  (>= 100%)
Float cost = average pre-funded balance x funding rate x days / 365
Net settlement position = inflows due - outflows due, per currency per day
```

Cash forecasting combines known settlement calendars (scheme cycles, weekends, holidays per currency), expected volumes, refund/chargeback outflows, and FX conversion timing. Funding tools include operating cash, revolving credit facilities, intraday credit from settlement banks, and sweeping idle balances into interest-bearing or money-market placements within safeguarding rules.

## Worked example

Hypothetical: a PSP settles $10 million daily to merchants on T+1 while scheme funds arrive T+2, so it permanently pre-funds roughly one day of volume. At an assumed 5% annual funding cost, carrying $10 million costs $500,000 a year — about 1.4 basis points of the $3.65 billion annual volume, which must be recovered in pricing. Offering instant payouts to 20% of merchants adds weekend and intraday buffers, raising average pre-funding to $13 million and cost to $650,000. If instant payout is priced at an assumed 0.5% fee on that volume, it earns far more than its treasury cost — but only because someone modelled the float before launching the feature.

## Comparisons & trade-offs

| Lever | Liquidity effect | Cost/risk |
|---|---|---|
| Larger cash buffers | Survives volume spikes, bank delays | Idle cash drag, lower return |
| Credit facilities | Covers peaks without permanent cash | Commitment fees, covenants, renewal risk |
| Faster merchant payout | Competitive feature | Pre-funding cost, credit exposure to merchants |
| Multi-currency accounts | Avoids forced FX timing | Fragmented balances, more forecasting |
| Sweeping idle balances | Earns yield on float | Must respect safeguarding; access delays |
| Netting flows | Reduces gross funding need | Requires offsetting corridors/currencies |

## Failure modes & traps

- Confusing safeguarded client money with operating cash; using it for expenses is a regulatory breach, not a treasury optimisation.
- Forecasting on average volumes and being caught by payday, sales events, or a single large merchant's payout day.
- Ignoring currency holidays: funds in one centre cannot settle while its payment system is closed.
- Single settlement-bank concentration — one bank's outage or de-risking decision freezes payouts.
- Pricing instant payout as pure margin without float, fraud, and chargeback exposure during the pre-funded window.
- FX conversion timed after payout promises, turning currency moves into losses.

## Interview follow-ups

**Q: Why does payout speed cost money?**
A: Paying merchants before scheme/bank funds arrive means pre-funding from own cash or credit. The cost is balance x funding rate x time, plus risk during the window — priced into instant-payout fees.

**Q: What is safeguarding and why does it matter to product?**
A: Client funds must be segregated and protected if the firm fails. It constrains what balances can be used for, which accounts product flows can touch, and how yield on float may be earned.

**Q: How would you forecast daily liquidity need?**
A: Settlement calendars per currency, expected volumes with seasonality, known large payouts, refund/chargeback outflows, and stress scenarios — then buffer to a chosen percentile, not the mean.

**Q: What do LCR and NSFR do at bank level?**
A: LCR ensures liquid assets cover 30 days of stressed outflows; NSFR ensures stable funding for longer-term assets. Both exist so liquidity crises do not become solvency crises.

## Cheat sheet

- Liquidity = right cash, right currency, right account, right time.
- Float cost = pre-funded balance x funding rate x days/365; price payout speed from it.
- Safeguarded client money is never operating cash.
- Basel III: LCR >= 100% (30-day stress), NSFR for stable funding.
- Watch settlement calendars, currency holidays, and single-bank concentration.
- Product promises about speed are treasury commitments; model them before launch.

## Sources

- Basel Framework, Liquidity Coverage Ratio (HQLA vs 30-day stressed net outflows, minimum 100% absent stress): https://beta.bis.org/committees/bcbs/basel-framework/81477/chapter-no-footnotes.pdf
