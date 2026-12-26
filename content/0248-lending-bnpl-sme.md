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

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Checkout / application to Underwrite to Fund merchant / borrower to Repay + collect" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="81" text-anchor="middle" fill="currentColor" font-size="13">Checkout /</text><text x="80" y="99" text-anchor="middle" fill="currentColor" font-size="13">application</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Underwrite</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="81" text-anchor="middle" fill="currentColor" font-size="13">Fund merchant /</text><text x="400" y="99" text-anchor="middle" fill="currentColor" font-size="13">borrower</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Repay + collect</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Checkout / application → Underwrite → Fund merchant / borrower → Repay + collect. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

BNPL flow: consumer selects instalments at checkout → provider runs identity, fraud, and affordability checks (soft bureau checks, repayment history within the provider, bank-data where consented) → merchant is paid upfront minus a merchant discount rate often in the 3-6% range → consumer repays in scheduled instalments; missed payments incur late fees, restricted future use, and increasingly bureau reporting. Revenue is merchant fees plus late fees and interest on longer-term products; costs are funding, credit losses, fraud, and servicing. SME lending underwriting uses bank-transaction categorisation, payment-processing volumes, accounting data, bureau files on business and owners, and sector risk; products include revenue-based advances (repaid as a share of card sales), invoice factoring, and term loans. Pricing reflects expected loss by segment, and collections/hardship processes determine realised LGD.

```
BNPL contribution/order = merchant fee + late/interest income
                          - funding - credit loss - fraud - servicing
SME expected loss = PD (cash-flow based) x LGD (guarantees/collateral) x EAD
```

Affordability regulation increasingly requires BNPL providers to assess repayment capacity and report to bureaus, closing the gap with other consumer credit.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** BNPL is a three-sided bargain: merchants buy conversion, consumers buy budgeting, the provider warehouses credit and fraud risk funded by merchant fees. When merchant fees compress, someone else — consumer fees, losses or investors — pays.

**2.** SME lending's edge is data: payment flows, accounting records and marketplace sales underwrite cash flow that bureau files miss, but that data advantage must survive downturns when all cash flows fall together.

**3.** Regulatory perimeter is closing around BNPL in many markets — affordability checks, bureau reporting, dispute rights — so growth models built on regulatory arbitrage have expiry dates.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: a BNPL provider processes a $200 order at a 4.5% merchant fee, earning $9. Funding for the instalment period costs an assumed $1.20, servicing $0.80, fraud $0.40, and expected credit loss at a 2.5% loss rate on the amount financed is $5. Contribution is about $1.60 per order before acquisition — viable at scale with repeat users, fragile if loss rates rise to 4% ($8), wiping out margin. Hence approval models, repeat-customer limits that graduate with repayment, and merchant-category risk pricing matter more than checkout conversion alone. For SME, a cafe borrowing $30,000 repaid from card sales shows daily revenue data that predicts stress weeks before missed payments, letting the lender adjust collections early.

Distribution partnerships define both segments' growth. BNPL lives or dies by checkout placement with large merchants and platforms, where integration quality, approval rates, and brand trust decide share against card instalment alternatives. SME lenders distribute through accounting platforms, payment processors, marketplaces, and bank referral arrangements, each with revenue-share and data-access terms that shape unit economics. Partner concentration risk mirrors funding concentration: losing a dominant merchant or platform can strand acquisition. Product teams should instrument partner-level approval, loss, and retention performance separately, because blended portfolio metrics hide partner-specific underwriting or customer-quality problems until they are expensive.

## Worked numerical: decision arithmetic

A BNPL provider processes ₹50 crore/month, average order ₹4,000 (125,000 orders). Merchant fee 4.5%, funding cost 0.55% of volume, credit losses 1.9%, fraud 0.35%, servicing/ops 0.6%, late-fee income 0.4%.

| Item | Calculation |
|---|---|
| Merchant fee income | ₹50 cr × 4.5% = ₹2.25 cr |
| Late-fee income | 0.4% = ₹20 lakh |
| Funding | 0.55% = ₹27.5 lakh |
| Credit losses | 1.9% = ₹95 lakh |
| Fraud + ops | 0.95% = ₹47.5 lakh |
| Contribution | ₹2.45 cr − ₹1.70 cr = ₹75 lakh (1.5% of volume) |

**Formula:** Contribution = merchant + late fees − funding − credit − fraud − ops. **Result:** 1.5% margin — healthy but loss-sensitive.

A 1-point rise in credit losses (to 2.9%) cuts contribution by ₹50 lakh, two-thirds of profit. Underwriting discipline in growth phases decides survival in downturns.

Sensitivity: if merchant fees compress to 3.5% under competition, contribution falls to ₹25 lakh (0.5%) — thin enough that funding-cost rises erase it.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Product | Who pays | Underwriting data | Main risk | Regulation trend |
|---|---|---|---|---|
| BNPL pay-in-4 | Merchant fee, late fees | Bureau soft check, internal history | Consumer over-indebtedness, losses | Affordability + bureau reporting |
| BNPL longer-term interest | Consumer interest + merchant fee | Full credit assessment | Credit losses | Consumer-credit rules |
| Credit card instalments | Interest/interchange | Existing card relationship | Revolving debt | Established |
| SME term loan | Interest/fees | Cash flow, bureau, guarantees | Business failure | Conduct, disclosure |
| Revenue-based advance | Factor rate on sales | Processing volumes | Revenue collapse | Disclosure of true cost |
| Invoice finance | Discount/fees | Invoice quality, debtor strength | Debtor default, fraud | Assignment law |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Credit loss rate | Net losses ÷ originated volume, by vintage | Within pricing assumptions |
| Merchant fee yield | Fees ÷ volume | Vs loss + funding stack |
| Repeat-user share | Orders from returning users | Quality of growth |
| Hardship/complaint rate | Per 10k active borrowers | Conduct guardrail |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Growth underwritten by loosening approvals; losses surface after funding markets tighten.
- Consumers stacking multiple BNPL plans invisibly across providers — bureau reporting mitigates.
- Merchant-fee dependence: merchants renegotiate or drop BNPL when conversion lift is unproven.
- SME advances priced with factor rates customers cannot compare to APR-equivalent cost.
- Collections practices that breach hardship expectations and invite regulatory intervention.
- Funding concentration: warehouse facilities repricing or withdrawing in downturns exactly when losses rise.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: How does BNPL make money if consumers pay no interest?**
A: Merchant discount fees fund the model, plus late fees and interest on longer products; profitability depends on credit losses and repeat usage, not checkout volume alone.

**Q: What data advantage do platform SME lenders have?**
A: Real-time revenue, invoicing, and account cash-flow data for underwriting and monitoring, plus repayment collected at source from sales flows — reducing PD uncertainty and LGD.

**Q: How should BNPL affordability be assessed?**
A: Income/expenditure or bank-data checks, existing commitments including other BNPL plans, and graduated limits based on repayment — proportionate to amount and frequency.

**Q: What kills BNPL/SME lenders in downturns?**
A: Rising losses meeting funding withdrawal; diversified funding, conservative leverage, and through-cycle underwriting are survival features.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** BNPL growth is 40% and losses look stable. What worries you?

*Worked solution:* Vintage dilution: rapid growth means most balances are young and unseasoned. Judge losses by origination cohort at equal age, and watch first-instalment defaults as the earliest signal.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- BNPL: merchant fee (often ~3-6%) funds interest-free instalments; losses decide profit.
- Contribution = fees + late/interest − funding − credit loss − fraud − servicing.
- SME edge: cash-flow/processing data, repayment at source, early stress signals.
- Affordability checks and bureau reporting are closing BNPL's regulatory gap.
- Graduated limits on repayment history beat one-shot approval generosity.
- Funding diversification is a product-survival issue, not just treasury.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- Reserve Bank of India — regulations, payment systems and consumer protection: https://www.rbi.org.in/
- UK Financial Conduct Authority — Handbook and consumer-duty publications: https://www.fca.org.uk/
- ASIC — Australian financial-services and consumer-credit guidance: https://asic.gov.au/
- Monetary Authority of Singapore — regulation, payments and fintech guidance: https://www.mas.gov.sg/
