---
title: merchant acquiring and onboarding
group: TRACK D — Fintech Domain and Regional Depth
order: 232
---

# merchant acquiring and onboarding

## Definition

Merchant acquiring is the business of enabling merchants to accept card (and increasingly other) payments: underwriting the merchant, providing the merchant account and payment processing, settling funds, and carrying the risk that the merchant fails to deliver goods, generates chargebacks, or disappears. Onboarding is the front door of that business — identity and business verification (KYB), beneficial-owner checks, category and website review, pricing, contract, technical integration, and activation — balancing conversion speed against fraud and credit risk.

## Intuition

An acquirer is quietly lending to every merchant it signs: it settles funds for sales today while chargeback liability stretches months into the future. If the merchant vanishes, the acquirer refunds cardholders. That single fact explains onboarding friction, rolling reserves, settlement delays for risky categories, and sudden account terminations that merchants experience as arbitrary. Good acquiring product design makes risk visible and graduated — instant approval for low-risk sellers with limits that grow with history, deeper review where ticket size, delivery delay, or category demands it — instead of one slow gate for everyone.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Application + KYC to Underwriting to Integration + go-live to Monitoring + reserves" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Application + KYC</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Underwriting</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="81" text-anchor="middle" fill="currentColor" font-size="13">Integration +</text><text x="400" y="99" text-anchor="middle" fill="currentColor" font-size="13">go-live</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="81" text-anchor="middle" fill="currentColor" font-size="13">Monitoring +</text><text x="560" y="99" text-anchor="middle" fill="currentColor" font-size="13">reserves</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Application + KYC → Underwriting → Integration + go-live → Monitoring + reserves. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

Onboarding checks typically include: business registration and beneficial ownership, sanctions/PEP and adverse-media screening, MCC assignment (which drives interchange and risk appetite), website/app review for prohibited goods and clear refund policies, financial assessment for larger merchants, and bank-account verification for settlement. Risk tiering then sets commercial terms: pricing model, settlement lag, reserve percentage, transaction limits, and monitoring intensity. Ongoing monitoring watches chargeback ratio (chargebacks divided by transactions — scheme programmes penalise ratios approaching roughly 0.9-1% for many categories), refund rates, average ticket shifts, and fulfilment complaints. Expected loss framing:

```
Acquirer expected loss = P(merchant failure) x (unfulfilled sales + chargebacks)
                         - reserves held - recoveries
Chargeback ratio       = chargebacks in month / transactions in month
```

PayFac (payment facilitator) models let platforms onboard sub-merchants under a master account, taking on first-line underwriting and monitoring in exchange for speed and revenue share — the model behind many marketplace and SaaS payments offerings.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Acquirer onboarding is underwriting disguised as UX: identity, beneficial ownership, business model, expected volume, delivery timelines and chargeback exposure decide pricing, reserves and settlement delay before the first transaction.

**2.** Time-to-first-transaction is the growth metric, but loosening checks to win it converts directly into fraud, laundering and scheme fines. Tiered onboarding — instant for low-risk, enhanced review for high-risk categories — resolves the tension honestly.

**3.** Post-onboarding monitoring is where acquiring risk is actually managed: volume spikes, ticket-size shifts, refund/chargeback ratios and descriptor complaints trigger reviews, reserves or termination.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: two applicants. A neighbourhood bakery, $8 average ticket, card-present, settles next day with no reserve after automated KYB in minutes. An online seller of event tickets, $220 average ticket, events six months out, is approved with T+7 settlement and a 10% rolling reserve released after 180 days, because unfulfilled-sales exposure is large: at $200,000 monthly volume, a failure could leave over $1 million of future-event chargebacks. Same acquirer, radically different terms — driven by delivery delay and ticket size, not by distrust of the individuals. As the ticket seller builds a clean year of history, terms can be renegotiated downward, which the product should surface proactively.

Onboarding design also has a lifecycle dimension: approval is the start of monitoring, not the end of judgement. Periodic reviews re-verify ownership, refresh screening, and compare actual processing behaviour against the profile declared at application — volume, ticket size, geography, refund patterns. A merchant approved for domestic retail sales that suddenly processes high-value cross-border transactions is either growing legitimately or laundering, and the acquirer's systems must distinguish the two quickly. Graduated trust works in both directions: clean history earns faster settlement and higher limits, while deteriorating signals tighten terms before losses crystallise. Communicating these mechanics transparently at sign-up — what triggers review, reserve, or delay — prevents the sense of arbitrary punishment that drives merchants to competitors.

## Worked numerical: decision arithmetic

A PSP onboards 1,000 merchants/month. Automated KYC approves 78% instantly at ₹300 cost each; 22% need manual review at ₹2,500 each. Fraudulent merchants that slip through average ₹4,00,000 loss; current slip rate is 0.4% of onboarded merchants.

| Item | Calculation |
|---|---|
| Automated cost | 780 × ₹300 = ₹2,34,000 |
| Manual cost | 220 × ₹2,500 = ₹5,50,000 |
| Onboarding cost total | ₹7,84,000 (₹784/merchant) |
| Expected fraud loss | 1,000 × 0.4% × ₹4,00,000 = ₹16,00,000 |
| All-in cost/merchant | (₹7,84,000 + ₹16,00,000) ÷ 1,000 = ₹2,384 |

**Formula:** All-in acquisition cost = onboarding cost + expected fraud loss, per merchant. **Result:** Fraud leakage costs 2× the entire onboarding operation.

Cutting manual review to save ₹5.5 lakh while doubling slip rate to 0.8% adds ₹16 lakh of losses. The optimisation target is review precision — reviewing the right 22% — not review elimination.

Sensitivity: if average fraud loss is ₹10 lakh (high-ticket categories), expected loss becomes ₹40 lakh and reserves/settlement delays for those categories pay for themselves immediately.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Model | Onboarding speed | Who underwrites | Merchant experience | Fits |
|---|---|---|---|---|
| Direct acquirer | Days-weeks | Acquirer | Full contract, negotiated pricing | Larger merchants |
| PSP aggregator | Minutes-hours | PSP | Blended pricing, platform rules | SMB, e-commerce |
| PayFac/platform | Minutes (embedded) | Platform + acquirer | Native in product, revenue share | Marketplaces, SaaS |
| ISO/agent-led | Varies | Acquirer | Sales-led, variable quality | Traditional retail |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Time to first transaction | Application → first live payment | Median by risk tier |
| Auto-approval rate | No-touch approvals ÷ applications | With slip-rate guardrail |
| Merchant fraud slip rate | Confirmed bad merchants ÷ onboarded | Near-zero, by category |
| Chargeback ratio | Per merchant, rolling | Below scheme monitoring levels |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Optimising onboarding conversion by skipping KYB depth, then absorbing fraud-ring and bust-out merchant losses.
- Wrong MCC assignment causing interchange overcharges or scheme fines for miscategorised businesses.
- Reserves and settlement delays imposed without explanation, destroying merchant trust and triggering churn.
- Monitoring only chargebacks, which lag; refund spikes and complaint signals warn earlier.
- PayFac platforms underestimating their liability for sub-merchant losses and compliance obligations.
- Terminating merchants abruptly without wind-down handling for in-flight refunds and payouts.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: Why do acquirers hold reserves?**
A: Because settlement precedes the end of chargeback liability. Reserves collateralise the exposure if the merchant fails or disputes spike, sized by delivery delay, ticket, category, and history.

**Q: How would you speed up onboarding without raising losses?**
A: Risk-tiered flows: automated KYB and instant low-limit activation for low-risk profiles, progressive limits as volume and history prove out, and manual review reserved for signals that actually predict loss.

**Q: A merchant's chargeback ratio hits 1.2%. What happens?**
A: Scheme monitoring programmes, possible fines, acquirer remediation plan, reserves or settlement delay, and termination if not cured — plus root-cause work on descriptors, fulfilment, and refund accessibility.

**Q: What does a PayFac gain and risk?**
A: Gains embedded payments revenue and control of onboarding UX; risks underwriting liability, compliance duties, and operational burden for sub-merchant monitoring.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** A high-growth merchant wants T+0 settlement and no reserve. Your answer?

*Worked solution:* Price the risk, don't just refuse: offer faster settlement against a reserve, guarantee, or higher rate, with step-downs as chargeback history proves out. Settlement speed is credit; underwrite it like credit.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Acquirer settles today, carries chargeback liability for months — hence underwriting and reserves.
- Onboarding = KYB + ownership + MCC + business review + settlement-account verification.
- Terms (lag, reserve, limits) price delivery delay, ticket size, category, history.
- Chargeback ratio near ~1% triggers scheme programmes; monitor refunds as early warning.
- PayFac: platform onboards sub-merchants, shares revenue and liability.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- Reserve Bank of India — regulations, payment systems and consumer protection: https://www.rbi.org.in/
- Monetary Authority of Singapore — regulation, payments and fintech guidance: https://www.mas.gov.sg/
- UK Financial Conduct Authority — Handbook and consumer-duty publications: https://www.fca.org.uk/
- Visa — network rules, tokenisation and dispute resources (public pages): https://www.visa.com/
- Mastercard — network, tokenisation and chargeback resources (public pages): https://www.mastercard.com/
