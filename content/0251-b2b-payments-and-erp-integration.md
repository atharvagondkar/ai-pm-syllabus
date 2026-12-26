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

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Purchase order to Approval workflow to Payment execution to ERP reconciliation" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Purchase order</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Approval workflow</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Payment execution</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">ERP reconciliation</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Purchase order → Approval workflow → Payment execution → ERP reconciliation. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

The procure-to-pay chain: purchase order → goods receipt → invoice → three-way match → approval per delegation-of-authority policy → payment run (batch or API-triggered) → bank/PSP execution via local rails, SWIFT, or card/virtual-card → remittance advice to supplier → reconciliation back into ERP. Payment methods trade off cost, speed, data capacity, and acceptance: ACH/bank transfer (cheap, data-limited in some formats), real-time payments (fast, growing B2B use), wires (expensive, international), virtual cards (rich controls, interchange cost to supplier), and checks (persisting in some markets despite cost). ISO 20022 messaging improves remittance data richness across rails. Controls include segregation of duties (creator vs approver), bank-account validation and change verification (callback procedures against invoice fraud/BEC), sanctions screening, and duplicate-payment detection.

```
Cost per payment = bank/PSP fees + internal processing (labour, exceptions)
Straight-through rate = payments reconciled without manual touch / total
Early-payment discount value = discount % x 365 / days accelerated (annualised)
```

AP automation and embedded payments in ERP/procurement platforms compete with bank portals on workflow integration and supplier onboarding.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** B2B payments are workflow payments: purchase orders, approvals, remittance data and ERP posting matter as much as moving money; a fast payment with missing remittance data creates manual work at the receiver.

**2.** ISO 20022 rich data, virtual accounts and API-first bank connectivity turn reconciliation from detective work into matching — the integration depth is the moat.

**3.** Fraud in B2B is process fraud: vendor-bank-detail changes, invoice redirection and executive impersonation. Callback verification and dual approval are product controls, not bureaucracy.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: a manufacturer pays 2,000 supplier invoices monthly, average $4,000. Manual processing costs an assumed $12 per payment in labour and exceptions; ERP-integrated automation with straight-through reconciliation at 90% cuts that to $3, saving $18,000 monthly. Capturing 2%/10 net-30 early-payment discounts on a quarter of volume earns an annualised return above 30% on accelerated cash — attractive if liquidity allows. The same automation must verify supplier bank-detail changes out-of-band: a single diverted $200,000 payment erases a year of processing savings, which is why controls are features, not friction.

Supplier onboarding is the hidden bottleneck of B2B payment automation. Collecting and validating bank details, tax information, and remittance preferences for thousands of suppliers — and keeping them current — determines straight-through rates more than payment-rail choice. Network models that verify supplier identity once and reuse it across buyers attack this cost directly. Payment-method strategy should segment suppliers: strategic vendors on negotiated terms and bank transfer, long-tail suppliers on virtual cards or payment platforms, international suppliers through specialised cross-border providers. Measuring supplier experience — payment visibility, remittance clarity, query resolution — alongside buyer efficiency keeps the programme balanced, because suppliers who cannot reconcile payments eventually price that pain back into contracts.

## Worked numerical: decision arithmetic

A company pays 3,000 suppliers/month. Manual payment cost ₹850/invoice (entry, approval chasing, reconciliation); automated AP cost ₹210. Early-payment discount of 1% is available on 25% of ₹60 crore monthly spend if paid 20 days early; cost of capital 10%/year.

| Item | Calculation |
|---|---|
| Manual AP cost | 3,000 × ₹850 = ₹25,50,000 |
| Automated cost | 3,000 × ₹210 = ₹6,30,000 |
| Process saving | ₹19,20,000/month |
| Discount captured | ₹60 cr × 25% × 1% = ₹15,00,000 |
| Capital cost of early pay | ₹15 cr × 10% × 20/365 ≈ ₹8,21,918 |
| Net discount benefit | ≈₹6,78,082/month |

**Formula:** Net = process saving + discounts − cost of capital for early payment. **Result:** Automation pays twice: cost out, discounts in.

Annualised, 1% for 20 days is ~18% return on cash — usually beating idle balances. AP automation business cases should include discount capture and fraud reduction, not just headcount.

Sensitivity: if suppliers raise prices to fund discounts, benefit shrinks; measure net price paid, not discount headline.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Method | Cost | Speed | Data/remittance | Fits |
|---|---|---|---|---|
| ACH/local bank transfer | Low | Same/next day | Limited-moderate | Domestic supplier runs |
| Real-time payments | Low-moderate | Seconds | Moderate, improving | Urgent, payroll, refunds |
| Wire/SWIFT | High | Hours-days | Moderate | Cross-border, large value |
| Virtual card | Supplier bears interchange | Instant authorisation | Rich controls per payment | Travel, ad-hoc suppliers, rebates |
| Check | High internal cost | Days | Stub remittance | Legacy supplier bases |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Cost per invoice | Fully loaded AP cost | Falling with automation |
| Touchless rate | Invoices processed without manual touch | Rising by supplier segment |
| Discount capture rate | Available discounts actually taken | ≥90% of economic ones |
| Vendor-detail change fraud | Attempts blocked / losses | Zero losses; callbacks logged |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Supplier bank-detail change fraud (BEC/invoice fraud) bypassing email-based approval.
- Duplicate payments from invoice re-submission across channels; duplicate detection is core value.
- Remittance data truncated by rail formats, breaking supplier reconciliation and relationships.
- Approval policies configured in ERP but bypassed via bank-portal payments outside the system.
- ERP integration treated as file transfer rather than workflow: exceptions have no owner or queue.
- Sanctions screening gaps on supplier master data that changes after onboarding.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: Why is B2B payments slower to digitise than consumer?**
A: Approval controls, ERP diversity, remittance-data needs, supplier onboarding, and fraud risk make workflow integration the hard part; the rail is comparatively easy.

**Q: How do you prevent supplier payment fraud?**
A: Bank-account validation, out-of-band verification of detail changes, segregation of duties, anomaly detection on amounts/timing, and screening — layered, since email compromise defeats single checks.

**Q: Virtual cards for supplier payments — when do they win?**
A: Where control, instant issuance, and rebate economics outweigh supplier interchange resistance; not for large strategic suppliers with negotiating power.

**Q: What metrics define AP automation success?**
A: Cost per payment, straight-through reconciliation rate, duplicate/fraud losses prevented, discount capture, and supplier query volume.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** Why do corporates resist real-time B2B payments?

*Worked solution:* Treasury control: batch cycles enable netting, approval windows and liquidity forecasting. Speed without workflow and remittance data creates reconciliation and fraud risk; value is certainty and data, not raw speed.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- B2B = control, data, certainty; consumer = speed, simplicity.
- Chain: PO → invoice → three-way match → approval → payment → remittance → reconciliation.
- ISO 20022 enriches remittance data; straight-through rate is the efficiency metric.
- Bank-detail change fraud is the headline risk; verify out-of-band.
- Early-payment discounts annualise surprisingly high; compare against liquidity cost.
- Supplier experience metrics — payment visibility, remittance clarity, query volume — belong beside buyer efficiency in programme reporting.
- Duplicate-payment detection and approval-policy enforcement inside the ERP, not around it, prevent the costliest B2B errors.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- Bank for International Settlements / CPMI — payments, CBDC and financial-stability research: https://www.bis.org/
- SWIFT — gpi, ISO 20022 and cross-border payments: https://www.swift.com/
- Reserve Bank of India — regulations, payment systems and consumer protection: https://www.rbi.org.in/
- Monetary Authority of Singapore — regulation, payments and fintech guidance: https://www.mas.gov.sg/
