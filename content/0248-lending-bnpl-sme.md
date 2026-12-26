---
title: lending (BNPL, SME)
group: TRACK D — Fintech Domain and Regional Depth
order: 248
---
# lending (BNPL, SME)

## Definition

Buy-now-pay-later (BNPL) lets consumers split purchases into instalments, typically interest-free if paid on schedule, with the provider paying the merchant upfront (minus a fee) and collecting from the consumer over weeks or months. SME lending provides working capital, term loans, invoice finance, and credit lines to small and medium businesses, underwritten on business cash flows, transaction data, and sometimes owner guarantees. Both segments grew by embedding credit at the point of need — checkout for consumers, platform/invoicing flows for businesses — and both attract regulatory attention as consumer-credit and affordability rules catch up with growth.

## Intuition

BNPL sells conversion to merchants and budgeting to consumers; the merchant fee funds the interest-free promise, and late fees plus credit losses are the cost of misjudging borrowers. SME lending sells speed and access: banks historically found small loans expensive to underwrite, so data-rich platforms — payment processors, marketplaces, accounting software — can assess cash flow in minutes and lend where banks declined. In both, the underwriting data advantage is the moat, and the temptation to grow volume by loosening standards is the trap, with losses arriving a few quarters later.

## Diagram

```text
BNPL/SME lending: merchant fee + interest - funding - credit/fraud loss
SME underwriting on cash-flow data; EL = PD x LGD x EAD
```

## How it works / Formal theory

BNPL flow: consumer selects instalments at checkout → provider runs identity, fraud, and affordability checks (soft bureau checks, repayment history within the provider, bank-data where consented) → merchant is paid upfront minus a merchant discount rate often in the 3-6% range → consumer repays in scheduled instalments; missed payments incur late fees, restricted future use, and increasingly bureau reporting. Revenue is merchant fees plus late fees and interest on longer-term products; costs are funding, credit losses, fraud, and servicing. SME lending underwriting uses bank-transaction categorisation, payment-processing volumes, accounting data, bureau files on business and owners, and sector risk; products include revenue-based advances (repaid as a share of card sales), invoice factoring, and term loans. Pricing reflects expected loss by segment, and collections/hardship processes determine realised LGD.

```
BNPL contribution/order = merchant fee + late/interest income
                          - funding - credit loss - fraud - servicing
SME expected loss = PD (cash-flow based) x LGD (guarantees/collateral) x EAD
```

Affordability regulation increasingly requires BNPL providers to assess repayment capacity and report to bureaus, closing the gap with other consumer credit.

## Worked example

Hypothetical: a BNPL provider processes a $200 order at a 4.5% merchant fee, earning $9. Funding for the instalment period costs an assumed $1.20, servicing $0.80, fraud $0.40, and expected credit loss at a 2.5% loss rate on the amount financed is $5. Contribution is about $1.60 per order before acquisition — viable at scale with repeat users, fragile if loss rates rise to 4% ($8), wiping out margin. Hence approval models, repeat-customer limits that graduate with repayment, and merchant-category risk pricing matter more than checkout conversion alone. For SME, a cafe borrowing $30,000 repaid from card sales shows daily revenue data that predicts stress weeks before missed payments, letting the lender adjust collections early.

Distribution partnerships define both segments' growth. BNPL lives or dies by checkout placement with large merchants and platforms, where integration quality, approval rates, and brand trust decide share against card instalment alternatives. SME lenders distribute through accounting platforms, payment processors, marketplaces, and bank referral arrangements, each with revenue-share and data-access terms that shape unit economics. Partner concentration risk mirrors funding concentration: losing a dominant merchant or platform can strand acquisition. Product teams should instrument partner-level approval, loss, and retention performance separately, because blended portfolio metrics hide partner-specific underwriting or customer-quality problems until they are expensive.

## Comparisons & trade-offs

| Product | Who pays | Underwriting data | Main risk | Regulation trend |
|---|---|---|---|---|
| BNPL pay-in-4 | Merchant fee, late fees | Bureau soft check, internal history | Consumer over-indebtedness, losses | Affordability + bureau reporting |
| BNPL longer-term interest | Consumer interest + merchant fee | Full credit assessment | Credit losses | Consumer-credit rules |
| Credit card instalments | Interest/interchange | Existing card relationship | Revolving debt | Established |
| SME term loan | Interest/fees | Cash flow, bureau, guarantees | Business failure | Conduct, disclosure |
| Revenue-based advance | Factor rate on sales | Processing volumes | Revenue collapse | Disclosure of true cost |
| Invoice finance | Discount/fees | Invoice quality, debtor strength | Debtor default, fraud | Assignment law |

## Failure modes & traps

- Growth underwritten by loosening approvals; losses surface after funding markets tighten.
- Consumers stacking multiple BNPL plans invisibly across providers — bureau reporting mitigates.
- Merchant-fee dependence: merchants renegotiate or drop BNPL when conversion lift is unproven.
- SME advances priced with factor rates customers cannot compare to APR-equivalent cost.
- Collections practices that breach hardship expectations and invite regulatory intervention.
- Funding concentration: warehouse facilities repricing or withdrawing in downturns exactly when losses rise.

## Interview follow-ups

**Q: How does BNPL make money if consumers pay no interest?**
A: Merchant discount fees fund the model, plus late fees and interest on longer products; profitability depends on credit losses and repeat usage, not checkout volume alone.

**Q: What data advantage do platform SME lenders have?**
A: Real-time revenue, invoicing, and account cash-flow data for underwriting and monitoring, plus repayment collected at source from sales flows — reducing PD uncertainty and LGD.

**Q: How should BNPL affordability be assessed?**
A: Income/expenditure or bank-data checks, existing commitments including other BNPL plans, and graduated limits based on repayment — proportionate to amount and frequency.

**Q: What kills BNPL/SME lenders in downturns?**
A: Rising losses meeting funding withdrawal; diversified funding, conservative leverage, and through-cycle underwriting are survival features.

## Cheat sheet

- BNPL: merchant fee (often ~3-6%) funds interest-free instalments; losses decide profit.
- Contribution = fees + late/interest − funding − credit loss − fraud − servicing.
- SME edge: cash-flow/processing data, repayment at source, early stress signals.
- Affordability checks and bureau reporting are closing BNPL's regulatory gap.
- Graduated limits on repayment history beat one-shot approval generosity.
- Funding diversification is a product-survival issue, not just treasury.
