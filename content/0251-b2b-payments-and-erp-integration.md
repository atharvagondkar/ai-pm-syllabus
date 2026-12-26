---
title: B2B payments and ERP integration
group: TRACK D — Fintech Domain and Regional Depth
order: 251
---
# B2B payments and ERP integration

## Definition

B2B payments are payments between businesses — supplier payments, payroll, contractor payouts, intercompany transfers, marketplace seller settlements — typically larger, less frequent, and more information-rich than consumer payments. ERP integration connects payment execution to enterprise resource planning systems (SAP, Oracle, NetSuite, Microsoft Dynamics) where purchase orders, invoices, approvals, and ledgers live, so payments are initiated, approved, executed, and reconciled inside business workflows rather than re-keyed into bank portals.

## Intuition

Consumer payments optimise for seconds and simplicity; B2B payments optimise for control, data, and certainty. A finance team paying 500 suppliers cares that each payment carries the right remittance information, passed approval policy, hit the correct bank account (fraudsters target changed supplier bank details), and reconciles automatically. The money movement itself is often the easy part — the workflow, controls, and data around it are the product.

## Diagram

```text
PO -> goods receipt -> invoice -> three-way match -> approval
  -> payment run (local rails / SWIFT / cards) -> reconciliation
```

## How it works / Formal theory

The procure-to-pay chain: purchase order → goods receipt → invoice → three-way match → approval per delegation-of-authority policy → payment run (batch or API-triggered) → bank/PSP execution via local rails, SWIFT, or card/virtual-card → remittance advice to supplier → reconciliation back into ERP. Payment methods trade off cost, speed, data capacity, and acceptance: ACH/bank transfer (cheap, data-limited in some formats), real-time payments (fast, growing B2B use), wires (expensive, international), virtual cards (rich controls, interchange cost to supplier), and checks (persisting in some markets despite cost). ISO 20022 messaging improves remittance data richness across rails. Controls include segregation of duties (creator vs approver), bank-account validation and change verification (callback procedures against invoice fraud/BEC), sanctions screening, and duplicate-payment detection.

```
Cost per payment = bank/PSP fees + internal processing (labour, exceptions)
Straight-through rate = payments reconciled without manual touch / total
Early-payment discount value = discount % x 365 / days accelerated (annualised)
```

AP automation and embedded payments in ERP/procurement platforms compete with bank portals on workflow integration and supplier onboarding.

## Worked example

Hypothetical: a manufacturer pays 2,000 supplier invoices monthly, average $4,000. Manual processing costs an assumed $12 per payment in labour and exceptions; ERP-integrated automation with straight-through reconciliation at 90% cuts that to $3, saving $18,000 monthly. Capturing 2%/10 net-30 early-payment discounts on a quarter of volume earns an annualised return above 30% on accelerated cash — attractive if liquidity allows. The same automation must verify supplier bank-detail changes out-of-band: a single diverted $200,000 payment erases a year of processing savings, which is why controls are features, not friction.

Supplier onboarding is the hidden bottleneck of B2B payment automation. Collecting and validating bank details, tax information, and remittance preferences for thousands of suppliers — and keeping them current — determines straight-through rates more than payment-rail choice. Network models that verify supplier identity once and reuse it across buyers attack this cost directly. Payment-method strategy should segment suppliers: strategic vendors on negotiated terms and bank transfer, long-tail suppliers on virtual cards or payment platforms, international suppliers through specialised cross-border providers. Measuring supplier experience — payment visibility, remittance clarity, query resolution — alongside buyer efficiency keeps the programme balanced, because suppliers who cannot reconcile payments eventually price that pain back into contracts.

## Comparisons & trade-offs

| Method | Cost | Speed | Data/remittance | Fits |
|---|---|---|---|---|
| ACH/local bank transfer | Low | Same/next day | Limited-moderate | Domestic supplier runs |
| Real-time payments | Low-moderate | Seconds | Moderate, improving | Urgent, payroll, refunds |
| Wire/SWIFT | High | Hours-days | Moderate | Cross-border, large value |
| Virtual card | Supplier bears interchange | Instant authorisation | Rich controls per payment | Travel, ad-hoc suppliers, rebates |
| Check | High internal cost | Days | Stub remittance | Legacy supplier bases |

## Failure modes & traps

- Supplier bank-detail change fraud (BEC/invoice fraud) bypassing email-based approval.
- Duplicate payments from invoice re-submission across channels; duplicate detection is core value.
- Remittance data truncated by rail formats, breaking supplier reconciliation and relationships.
- Approval policies configured in ERP but bypassed via bank-portal payments outside the system.
- ERP integration treated as file transfer rather than workflow: exceptions have no owner or queue.
- Sanctions screening gaps on supplier master data that changes after onboarding.

## Interview follow-ups

**Q: Why is B2B payments slower to digitise than consumer?**
A: Approval controls, ERP diversity, remittance-data needs, supplier onboarding, and fraud risk make workflow integration the hard part; the rail is comparatively easy.

**Q: How do you prevent supplier payment fraud?**
A: Bank-account validation, out-of-band verification of detail changes, segregation of duties, anomaly detection on amounts/timing, and screening — layered, since email compromise defeats single checks.

**Q: Virtual cards for supplier payments — when do they win?**
A: Where control, instant issuance, and rebate economics outweigh supplier interchange resistance; not for large strategic suppliers with negotiating power.

**Q: What metrics define AP automation success?**
A: Cost per payment, straight-through reconciliation rate, duplicate/fraud losses prevented, discount capture, and supplier query volume.

## Cheat sheet

- B2B = control, data, certainty; consumer = speed, simplicity.
- Chain: PO → invoice → three-way match → approval → payment → remittance → reconciliation.
- ISO 20022 enriches remittance data; straight-through rate is the efficiency metric.
- Bank-detail change fraud is the headline risk; verify out-of-band.
- Early-payment discounts annualise surprisingly high; compare against liquidity cost.
- Supplier experience metrics — payment visibility, remittance clarity, query volume — belong beside buyer efficiency in programme reporting.
- Duplicate-payment detection and approval-policy enforcement inside the ERP, not around it, prevent the costliest B2B errors.
