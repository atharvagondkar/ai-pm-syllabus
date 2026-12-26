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

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Authorisation to Clearing to Settlement to Reconciliation" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Authorisation</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Clearing</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Settlement</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Reconciliation</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Authorisation → Clearing → Settlement → Reconciliation. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

At authorisation, the request carries card token/PAN, amount, merchant category code (MCC), merchant ID, and authentication data (for example 3-D Secure results). The issuer checks card status, available credit/balance, velocity and fraud rules, then responds with an approval code or a decline reason; the hold reduces available balance immediately. Authorisations have validity windows — often around 7 days for retail, longer for travel/hospitality with incremental authorisations. At clearing, the merchant (via acquirer) presents the transaction, usually in a daily batch; the scheme calculates interchange and fees and nets positions. Settlement then moves net funds between issuer and acquirer settlement accounts, and the acquirer credits the merchant per contract timing (T+1, T+2, or longer for risky merchants). Dual-message systems (most credit cards) separate authorisation and clearing; single-message systems (many debit/PIN networks) combine them, debiting immediately. Reversals cancel unused authorisation holds; refunds are separate credit transactions after settlement.

```
Day 0  Authorisation: hold placed, approval code issued
Day 0-1 Clearing: presentment batch, interchange calculated, positions netted
Day 1-3 Settlement: issuer -> acquirer (net), acquirer -> merchant (net of fees)
Later  Refund / chargeback: value moves back through the same chain
```

Key metrics: authorisation approval rate, decline-code mix, clearing-to-authorisation amount variance, settlement lag, and hold-release time after reversal.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Authorisation is a promise, clearing is the claim, settlement is the money. Confusing them causes the classic bugs: shipping on authorisation that later clears for a different amount, or forecasting cash from approvals that never clear.

**2.** Partial approvals, incremental authorisations (hotels, fuel), reversals and expiry windows exist because real commerce changes amounts after the first check. Product specs must state amount tolerance, capture window and reversal behaviour explicitly.

**3.** Reconciliation is a product feature, not back-office hygiene: merchants churn over unexplained settlement differences faster than over price. Every fee, reserve and adjustment needs a machine-readable reason.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: a hotel authorises $300 at check-in (room plus incidentals hold). The guest spends $40 at the bar; final bill $340 is cleared at checkout, and the unused portion of any larger hold is reversed. If instead the hotel had authorised only $260 and clears $340, the excess may be declined at clearing or incur scheme tolerance violations — hotels therefore use incremental authorisations. On the merchant side, a retailer clearing $50,000 on Monday with T+2 settlement sees funds Wednesday, net of roughly $1,250 in total fees at an assumed 2.5% blended rate; that two-day float is a working-capital cost the PM should count when comparing payout-speed features.

## Worked numerical: decision arithmetic

A merchant authorises ₹50,00,000 in a day across 10,000 orders (₹500 average). 96% clear in full, 2% clear partially at 80% of authorised value, 2% never clear (cancellations/expiry). Fees average 1.9% of cleared value.

| Item | Calculation |
|---|---|
| Full clears | ₹48,00,000 |
| Partial clears | ₹1,00,000 × 80% = ₹80,000 |
| Never cleared | ₹1,00,000 authorised, ₹0 settled |
| Cleared total | ₹48,80,000 |
| Fees | ₹48,80,000 × 1.9% = ₹92,720 |
| Merchant settlement | ₹47,87,280 |

**Formula:** Settlement = cleared value × (1 − fee rate). **Result:** ₹47,87,280, i.e. 95.7% of authorised value reaches the merchant.

Finance teams forecasting from authorisations overstate cash by ₹2,12,720 here (4.3%). The fix is reporting cleared and settled value as first-class metrics with authorisation-to-clearing conversion by cohort.

Sensitivity: if never-clear rate rises to 6% (e.g. long capture windows), cleared value falls to ₹46,80,000 and settlement to ₹45,91,080 — authorisation holds also anger cardholders whose limits stay blocked.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Phase | Timing | What moves | Failure looks like |
|---|---|---|---|
| Authorisation | Seconds, real time | Information + hold | Decline at checkout, lost sale |
| Clearing | Hours to days, batched | Transaction records | Amount mismatch, late presentment fees |
| Settlement | T+1 to T+3 typical | Net funds | Merchant cash-flow strain, reconciliation breaks |
| Reversal | Minutes to days | Hold release | Customer sees phantom pending charge |
| Refund | Days after settlement | Funds back to cardholder | "Where is my refund?" support contacts |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Auth-to-clear rate | Cleared value ÷ authorised value | By capture-window cohort |
| Decline rate by code | Issuer decline reasons segmented | No single code spiking |
| Settlement accuracy | Settled vs expected, unexplained diff | ≈0 unexplained |
| Time to settle | Authorisation → merchant funds | Within contract (T+n) |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Treating an authorisation as captured revenue; uncaptured authorisations expire and the sale evaporates.
- Clearing late (beyond scheme time limits) risking downgraded interchange or issuer chargeback rights.
- Holds not reversed after cancellation, freezing customer funds and generating complaints — especially fuel, hotel, and car-rental pre-authorisations.
- Amount mismatch between authorisation and clearing outside tolerance, causing declines or penalties.
- Duplicate clearing from retry bugs, double-charging customers; idempotency keys and reconciliation exist precisely for this.
- Promising merchants "instant settlement" without pricing the credit risk the acquirer takes by paying before issuer funds arrive.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: Why not settle instantly at authorisation?**
A: Netting thousands of transactions between banks is vastly cheaper and safer than gross real-time movement for every coffee; batch settlement also allows clearing corrections. Real-time rails exist, but card economics and risk allocation were built around the split.

**Q: A customer sees a pending charge for a cancelled order. Explain and fix.**
A: The authorisation hold was not reversed, or the issuer releases holds slowly. Fix: send reversals promptly on cancellation, show pending-state messaging with expected release timing, and monitor hold-release lag by issuer.

**Q: Approval rate is high but merchant complaints about missing funds rise. What do you check?**
A: Clearing completeness (authorised but never presented), settlement reports versus clearing batches, reserve holds, and chargeback deductions — the break is downstream of authorisation.

**Q: How does this differ for debit?**
A: Many debit transactions are single-message: authorisation and clearing combine and funds leave the account almost immediately, so holds and float behave differently and insufficient-funds declines are more common.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** Approval rate is 92% but merchant revenue is flat. What do you check?

*Worked solution:* Clearing conversion and amount integrity: partial captures, expired authorisations, duplicate reversals, and whether approvals shifted to low-value segments. Approvals are an information metric; cleared value is the money metric.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Authorisation = real-time approval + hold; clearing = presentment records; settlement = net funds movement.
- Authorisations expire (often ~7 days retail); capture or reverse before expiry.
- Merchant payout typically T+1 to T+3, net of interchange, scheme fees, markup.
- Reversal releases a hold; refund returns settled money — different operations.
- Watch: approval rate, decline mix, clearing variance, settlement lag, hold-release time.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- Reserve Bank of India — regulations, payment systems and consumer protection: https://www.rbi.org.in/
- National Payments Corporation of India — UPI, RuPay, IMPS and product statistics: https://www.npci.org.in/
- Visa — network rules, tokenisation and dispute resources (public pages): https://www.visa.com/
- Mastercard — network, tokenisation and chargeback resources (public pages): https://www.mastercard.com/
