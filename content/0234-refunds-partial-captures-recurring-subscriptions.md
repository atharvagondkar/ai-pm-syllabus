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

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Authorise / mandate to Capture (full/partial) to Refund / reversal to Retry + dunning" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Authorise / mandate</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="81" text-anchor="middle" fill="currentColor" font-size="13">Capture</text><text x="240" y="99" text-anchor="middle" fill="currentColor" font-size="13">(full/partial)</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Refund / reversal</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Retry + dunning</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Authorise / mandate → Capture (full/partial) → Refund / reversal → Retry + dunning. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

Refunds reference the original transaction, can be full or partial, and typically take 3-10 business days to appear depending on issuer processing, even though the merchant releases funds immediately; interchange is usually returned wholly or partly depending on scheme and region, while scheme and processing fees may not be. Refunding to the original instrument is a scheme rule and an anti-money-laundering control. Partial capture: authorise the full basket, capture per shipment; uncaptured remainder expires or is reversed, and multiple partial captures must not exceed the authorised amount beyond scheme tolerances. Recurring: initial customer-initiated transaction establishes a credential-on-file with mandate terms (amount or variability, frequency, cancellation method); subsequent merchant-initiated transactions reference that mandate, must be flagged correctly, and require network-token or account-updater maintenance to survive card reissue. Dunning — retry logic for failed renewals — recovers revenue but must respect scheme retry limits and customer consent.

```
Refund lag experienced = merchant release (instant) + acquirer/scheme (1-2d)
                         + issuer posting (varies by issuer; can take several days)
Involuntary churn saved = recovered retries / failed renewals attempted
```

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Refunds, reversals and chargebacks are different instruments: reversals cancel authorisations before clearing, refunds return cleared funds, chargebacks forcibly pull funds with fees and ratio damage. Steering customers to refunds is dispute prevention.

**2.** Partial captures and incremental authorisations model real fulfilment — split shipments, hotel incidentals, usage billing — but each variant needs explicit amount, timing and expiry rules in the spec or reconciliation breaks.

**3.** Subscription economics live in involuntary churn: expired cards, insufficient funds and issuer declines. Account updater, network tokens, smart retries timed to paydays and grace-period design recover more revenue than most acquisition campaigns.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: a subscription service with 200,000 subscribers at $15 monthly sees 6% of renewals fail initially, mostly expired or reissued cards. Network tokens plus account updater fix half before charging; smart retries over 10 days recover half the remainder. Involuntary churn falls from 6% to about 1.5% of renewals — roughly 9,000 subscribers and $135,000 monthly revenue retained. Meanwhile, adding renewal reminder emails and one-click cancellation raises voluntary cancellations slightly but cuts "cancelled recurring" chargebacks by 40%, a trade worth making because chargebacks cost fees, ratio headroom, and trust.

Operational detail separates smooth reversal experiences from complaint generators. Refund status should be visible in the customer's account or order history with the acquirer reference number, expected posting window, and amount breakdown when partial. Recurring billing needs pre-notification for amount changes, retry schedules that respect payday patterns without breaching scheme limits, and grace periods that preserve service while payment recovers. Partial captures require inventory and shipment systems to trigger capture events reliably, with authorisation expiry monitored so unshipped remainders are reversed promptly rather than lingering as pending holds. Each of these is a small product surface; together they determine whether customers trust the merchant with stored credentials — the asset subscription and repeat-purchase businesses are built on.

## Worked numerical: decision arithmetic

A subscription business bills 80,000 subscribers at ₹499/month. First-attempt success 88%. Smart retries recover 45% of failures over 10 days; account updater prevents 1.2 points of failure. Gross margin on retained revenue is 70%.

| Item | Calculation |
|---|---|
| Monthly billing | 80,000 × ₹499 = ₹3,99,20,000 |
| First-attempt failures | 12% = 9,600 subscribers (₹47,90,400) |
| Retry recovery | 45% = 4,320 subscribers (₹21,55,680) |
| Updater prevention | 1.2% × 80,000 = 960 subscribers (₹4,79,040) |
| Residual involuntary churn | 9,600 − 4,320 − 960 = 4,320 subscribers/month |

**Formula:** Recovered margin = recovered revenue × gross margin. **Result:** Retries + updater protect ≈₹18.4 lakh margin/month.

Every point of payment success is 800 subscribers ≈ ₹3.99 lakh revenue monthly, compounding through retention. Dunning is a core product surface, not a billing afterthought.

Sensitivity: aggressive daily retries raise issuer complaints and can trigger scheme retry limits; recovery curves flatten after a few attempts, so marginal attempts should be spaced and capped.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Mechanism | Customer sees | Merchant risk | Key control |
|---|---|---|---|
| Full refund | Money back in days | Lost sale, some fees unreturned | Original-instrument rule |
| Partial refund | Difference returned | Reconciliation complexity | Link to original txn |
| Partial capture | Charged per shipment | Authorisation expiry on remainder | Capture within validity/tolerance |
| Recurring (fixed) | Predictable charge | Disputes if mandate unclear | Mandate record, reminders, easy cancel |
| Recurring (variable) | Varying charge | Surprise-bill complaints | Pre-notification of amount changes |
| Dunning retries | Recovered service | Retry-limit breaches, annoyance | Scheme-compliant retry schedule |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| First-attempt success | Approved first tries ÷ billed | By issuer and card age |
| Involuntary churn | Payment-failure cancellations ÷ base | Falling with dunning quality |
| Retry recovery rate | Recovered ÷ initially failed | By attempt number |
| Refund cycle time | Request → funds available | Within promised window |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Refunding to a different card or bank account on request — a classic laundering and fraud pattern; schemes require original-instrument refunds.
- Promising "instant refunds" when issuer posting takes days; set expectations with tracking references (ARN) customers can quote to their bank.
- Capturing the full amount before shipping, then refunding unshipped items slowly — cash-flow friendly to the merchant, dispute bait from customers.
- Dark-pattern cancellation (call-to-cancel, hidden buttons) that converts voluntary churn into chargebacks and regulatory risk.
- Retry storms against declined cards breaching scheme limits and angering issuers.
- Storing raw card numbers for recurring billing instead of tokens, expanding PCI scope.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: Why do refunds take days when payments feel instant?**
A: The merchant release is instant, but funds travel back through acquirer, scheme, and issuer posting cycles. Product fixes are expectation-setting, ARN sharing, and status visibility — plus instant-refund features where rails support them.

**Q: How do you reduce involuntary churn in subscriptions?**
A: Network tokens and account updater to prevent failures, pre-expiry card-update prompts, and compliant smart dunning — measured as recovery rate against a holdout.

**Q: Partial capture versus refund-after-full-capture?**
A: Partial capture charges only for what ships and avoids refund lag and fee leakage; full capture plus refund is simpler operationally but worse for customer cash flow and dispute rates.

**Q: What makes a recurring mandate defensible in a dispute?**
A: Recorded consent with terms, clear descriptor, renewal communication, usage evidence, and proof cancellation was available and honoured.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** Why not retry failed payments hourly until success?

*Worked solution:* Issuer risk systems flag retry storms, schemes cap attempts, and customers experience it as harassment or double-charge fear. Timed, capped retries with clear communication recover nearly as much at far lower risk.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Refunds go to the original instrument; appearance takes ~3-10 business days end-to-end.
- Partial capture = charge per shipment within authorisation validity; remainder reversed/expired.
- Recurring needs mandate record, correct MIT flagging, tokens/account updater, easy cancellation.
- Dunning recovers revenue within scheme retry limits; measure recovery vs holdout.
- Easy refunds and cancellation prevent chargebacks — reversal UX is retention UX.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- Visa — network rules, tokenisation and dispute resources (public pages): https://www.visa.com/
- Mastercard — network, tokenisation and chargeback resources (public pages): https://www.mastercard.com/
- Reserve Bank of India — regulations, payment systems and consumer protection: https://www.rbi.org.in/
- National Payments Corporation of India — UPI, RuPay, IMPS and product statistics: https://www.npci.org.in/
