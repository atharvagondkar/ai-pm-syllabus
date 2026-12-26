---
title: Fraud typologies (card-not-present, account takeover, synthetic identity, first-party misuse, scams/social engineering,
group: TRACK D — Fintech Domain and Regional Depth
order: 238
---

# Fraud typologies (card-not-present, account takeover, synthetic identity, first-party misuse, scams/social engineering,

## Definition

Fraud typologies are the recurring patterns by which payments fraud is committed. Card-not-present (CNP) fraud uses stolen card details online where no physical card is presented. Account takeover (ATO) compromises a victim's account credentials to transact or change payout details. Synthetic identity fraud fabricates a person from real and invented data to open accounts and build credit before busting out. First-party misuse (often called friendly fraud) is the genuine customer disputing a legitimate transaction. Scams and social engineering manipulate the victim into authorising payment themselves. Merchant fraud involves fake or collusive merchants laundering transactions or vanishing with settlement funds.

## Intuition

Each typology attacks a different assumption. CNP attacks "possession of card details equals the cardholder". ATO attacks "correct password equals the account owner". Synthetic identity attacks "this applicant is a real person who will repay". First-party misuse attacks "the customer is honest". Scams attack "authorised means intended". Merchant fraud attacks "the business is genuine". Defences only work when matched to the broken assumption — stronger card authentication does little against a victim being coached through a payment by a scammer, and the product metrics must separate these categories or improvements in one hide deterioration in another.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Attack / misuse to Signals + controls to Loss + liability to Learn + adapt" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Attack / misuse</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Signals + controls</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Loss + liability</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Learn + adapt</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Attack / misuse → Signals + controls → Loss + liability → Learn + adapt. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

CNP fraud monetises breached or phished card data, often tested with small transactions then scaled; defences are tokenisation, 3-D Secure, velocity checks, and ML scoring. ATO uses credential stuffing from breach corpora, phishing, and SIM-swap to defeat OTPs; defences are MFA, device recognition, breached-password screening, and step-up checks on sensitive changes like new payees or payout accounts. Synthetic identity exploits thin-file credit systems, aging accounts with small good behaviour before maxing out (bust-out); defences are identity-graph analytics, document/liveness verification, and bureau header data. First-party misuse hides inside dispute systems; defences are clear descriptors, easy refunds/cancellation, and evidence-based representment. Scams (investment, romance, impersonation, authorised push payment) exploit urgency and authority; defences are payee-name confirmation, warnings tuned to scam type, cooling-off periods, and behavioural analytics. Merchant fraud includes transaction laundering (processing for hidden businesses) and bust-out merchants; defences are KYB, category monitoring, and reserves.

```
Fraud loss rate (bps) = fraud losses / processed volume x 10,000
Detection trade-off:   catch rate vs false-positive (good customers blocked)
```

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Fraud typologies differ in who the adversary is: stolen credentials (CNP), hijacked accounts (ATO), fabricated identities (synthetic), genuine customers abusing refunds (first-party), and manipulated victims authorising payments themselves (scams/APP). Each needs different controls and liability logic.

**2.** Scam fraud breaks the authentication-equals-safety assumption: the genuine customer passes every check while being socially engineered. Controls shift to payee-risk warnings, confirmation-of-payee, cooling-off periods and behavioural anomaly detection.

**3.** Fraud migrates to the weakest channel after every control launch; measure displacement across channels, not just the targeted typology's decline.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: a payments firm sees fraud losses of 18 bps of volume. Decomposition shows CNP at 7 bps, ATO-driven payout fraud at 5 bps, first-party misuse at 4 bps, and scams at 2 bps. A single "tighten the ML threshold" project would cut CNP but raise false declines. Instead: 3-D Secure with risk-based exemptions targets CNP; device binding plus step-up verification on payout-account changes targets ATO; descriptor and cancellation fixes target first-party misuse; payee confirmation and scam warnings target authorised scams. Each intervention has its own metric, so the firm can see total loss fall to an assumed 11 bps without approval rates collapsing.

## Worked numerical: decision arithmetic

A bank sees 2,000,000 payments/month. APP scam rate is 0.02% of payments, average loss ₹85,000. A payee-warning + cooling-off intervention prevents 35% of scam losses but delays 1.5% of legitimate first-time payee payments; 8% of delayed users abandon, losing ₹400 lifetime value each.

| Item | Calculation |
|---|---|
| Scam cases | 2,000,000 × 0.02% = 400 |
| Scam losses | 400 × ₹85,000 = ₹3,40,00,000 |
| Prevented | 35% = ₹1,19,00,000 |
| Delayed legit payments | Assume 300,000 first-time payee × 1.5% = 4,500 |
| Abandonment cost | 4,500 × 8% × ₹400 = ₹1,44,000 |

**Formula:** Net benefit = prevented losses − friction cost. **Result:** ≈₹1.18 crore/month net — friction is cheap vs scam losses.

Even if abandonment cost were ten times larger, intervention wins. The real constraints are warning fatigue and false-positive targeting quality, which determine whether the 35% prevention holds.

Sensitivity: if scam average loss is ₹20,000 (small-ticket rail), prevented value falls to ₹28 lakh — still far above friction cost, but targeting precision matters more.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Typology | Broken assumption | Primary defence | Metric to watch |
|---|---|---|---|
| CNP fraud | Card details = cardholder | Tokenisation, 3DS, ML scoring | CNP fraud bps, approval rate |
| Account takeover | Password = owner | MFA, device signals, step-up | ATO rate, credential-stuffing blocks |
| Synthetic identity | Applicant is real | Identity graph, doc/liveness checks | Bust-out losses, thin-file approvals |
| First-party misuse | Customer is honest | Descriptors, easy refunds, evidence | Dispute rate by reason code |
| Scams/APP | Authorised = intended | Payee confirmation, warnings, delays | Scam losses, warning override rate |
| Merchant fraud | Business is genuine | KYB, monitoring, reserves | Merchant loss, laundering signals |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Fraud loss bps | Loss ÷ payment value, by typology | Falling without displacement |
| Scam prevention rate | Stopped ÷ attempted (estimated) | With warning-effectiveness audits |
| False-positive rate | Legit payments blocked/delayed | Guardrail per control |
| Victim reimbursement | Cases and time to resolution | Within regulatory expectations |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- One blended fraud rate hiding typology shifts — attackers move to whichever door is unwatched.
- Defences that punish good customers (blanket challenges, hard declines) while fraud adapts around them.
- Treating scam victims as careless users rather than designing friction at the moment of manipulation.
- OTP-only security against SIM-swap and real-time phishing kits that relay codes instantly.
- Synthetic-identity losses booked as ordinary credit losses, so fraud controls never see the pattern.
- Merchant onboarding speed prioritised until laundering or bust-out losses force abrupt terminations.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: Fraud is up 30% quarter on quarter. First moves?**
A: Decompose by typology, channel, geography, and entry point; check for a single attack campaign or control change; measure false-positive impact alongside losses before tightening anything globally.

**Q: Why doesn't 3-D Secure stop scams?**
A: The victim authenticates willingly under manipulation. Scam defence needs payee confirmation, contextual warnings, behavioural signals, and sometimes deliberate delay — friction aimed at the deception, not identity.

**Q: How do you distinguish first-party misuse from true fraud?**
A: Evidence: device/account history, delivery and usage records, prior undisputed transactions, and dispute patterns. Then fix causes — descriptors, cancellation — before labelling customers.

**Q: What makes synthetic identity hard to catch at onboarding?**
A: The identity has no victim to complain and may have a manufactured credit file. Detection relies on data inconsistencies, shared attributes across applications, and behaviour over time.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** Why can't better authentication solve APP scams?

*Worked solution:* The victim is genuinely authenticated and authorises the payment under manipulation. Defence must assess payee risk and transaction context, and interrupt the social-engineering script, not verify identity harder.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Typologies: CNP, ATO, synthetic identity, first-party misuse, scams/APP, merchant fraud.
- Each breaks a different assumption; match defence and metric to typology.
- Fraud rate in bps of volume; always pair with approval/false-positive rates.
- Authorised ≠ intended: scams need anti-manipulation friction, not just authentication.
- Attackers shift typologies; blended metrics hide the movement.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- Reserve Bank of India — regulations, payment systems and consumer protection: https://www.rbi.org.in/
- UK Financial Conduct Authority — Handbook and consumer-duty publications: https://www.fca.org.uk/
- National Payments Corporation of India — UPI, RuPay, IMPS and product statistics: https://www.npci.org.in/
- Bank for International Settlements / CPMI — payments, CBDC and financial-stability research: https://www.bis.org/
