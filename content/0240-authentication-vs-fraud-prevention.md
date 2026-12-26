---
title: authentication vs fraud prevention
group: TRACK D — Fintech Domain and Regional Depth
order: 240
---

# authentication vs fraud prevention

## Definition

Authentication verifies that a user is who they claim to be — through something they know (password, PIN), have (device, token, card), or are (biometrics). Fraud prevention is the broader discipline of stopping illegitimate transactions and account abuse, including cases where authentication succeeds. The distinction matters because much modern fraud passes authentication legitimately: victims manipulated into approving payments, attackers using stolen credentials correctly, or genuine customers misusing dispute rights. Authentication answers "is this the account holder?"; fraud prevention asks "should this action happen at all?"

## Intuition

A locked door with the right key still opens for a burglar who stole the key, and for a homeowner being coerced. Authentication is the lock; fraud prevention is the whole security system — alarms, cameras, neighbourhood watch, and judgement about unusual behaviour. Product teams that conflate the two over-invest in login friction and under-invest in transaction monitoring, payee checks, and scam interventions, then wonder why losses persist despite strong MFA.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Identity proofing to Authentication to Risk signals to Authorisation decision" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Identity proofing</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Authentication</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Risk signals</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="81" text-anchor="middle" fill="currentColor" font-size="13">Authorisation</text><text x="560" y="99" text-anchor="middle" fill="currentColor" font-size="13">decision</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Identity proofing → Authentication → Risk signals → Authorisation decision. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

Authentication strength is graded by factors and phishing resistance. Passwords alone are weak against credential stuffing; SMS OTP is vulnerable to SIM-swap and real-time relay phishing; authenticator-app TOTP resists SIM-swap but not relay; passkeys/WebAuthn bind credentials to the genuine site/device and are phishing-resistant. Regulatory frameworks such as PSD2 strong customer authentication (SCA) in Europe require two independent factors for many electronic payments, with risk-based exemptions. Fraud prevention layers around authentication: device and behavioural signals, transaction risk scoring, payee-name confirmation, velocity limits, cooling-off periods for new payees or limit increases, and analyst review. Step-up authentication — challenging only when risk signals fire — balances security against friction better than blanket challenges.

```
Risk decision = f(authentication strength, device trust, behaviour,
                  transaction context, payee risk, amount vs history)
Low risk -> approve silently | Medium -> step-up challenge | High -> review/decline
```

Liability rules connect the two: successful strong authentication often shifts fraud liability (for example 3-D Secure liability shift to issuers), which creates commercial incentives to authenticate even where fraud prevention would prefer other controls.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Authentication answers 'is this the account holder?'; fraud prevention answers 'should this transaction happen?' Conflating them produces strong login security around manipulated or coerced payments.

**2.** Phishing-resistant authentication (passkeys/FIDO2) removes credential theft economics, but session hijacking, malware and social engineering remain — hence continuous, risk-based signals after login.

**3.** Step-up design is a conversion product: challenge the risky minority with low-friction factors, keep the trusted majority frictionless, and measure completion by segment to avoid excluding legitimate users with older devices or accessibility needs.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: a bank forces OTP on every payment. Account-takeover fraud falls, but scam losses — victims reading OTPs to impersonators — keep rising, and payment completion drops 4% from friction. The redesign: passkeys for login, silent device/behavioural checks for routine payments to known payees, step-up plus a contextual warning and payee-name confirmation for new payees, and a cooling-off delay for large first payments. In this hypothetical outcome, total fraud falls further than under blanket OTP while completion recovers, because friction is concentrated where manipulation and takeover risk actually live.

Recovery and enrolment deserve equal billing with login in any authentication strategy. Attackers who cannot break passkeys will target account recovery — email reset links, support-desk identity checks, SIM-swap against SMS fallback, and new-device enrolment. Each recovery path should be at least as strong as the authentication it restores, with cooling-off periods and notifications to existing devices when credentials change. Fraud prevention then watches the seams: a password reset followed by a new payee and a large payment is a pattern no single control catches alone. Designing these journeys as one system — enrolment, authentication, recovery, and transaction risk — is what separates mature account security from a strong front door beside an open window.

## Worked numerical: decision arithmetic

A bank has 1,000,000 monthly logins. Password+SMS OTP: account-takeover rate 0.03% of accounts/month, average loss ₹60,000, login success 96%. Passkeys for 60% of users cut ATO on those accounts by 85% and raise their login success to 98.5%; support calls for login issues fall 30% on passkey users (baseline 20,000 calls/month at ₹250).

| Item | Calculation |
|---|---|
| Baseline ATO cases | 300/month |
| Baseline losses | 300 × ₹60,000 = ₹1,80,00,000 |
| Passkey-covered cases avoided | 300 × 60% × 85% = 153 |
| Loss saving | 153 × ₹60,000 = ₹91,80,000 |
| Support saving | 20,000 × 60% × 30% × ₹250 = ₹9,00,000 |
| Total monthly benefit | ≈₹1,00,80,000 |

**Formula:** Benefit = ATO losses avoided + support saving + conversion lift. **Result:** ≈₹1 crore/month at 60% adoption.

Adoption is the multiplier: at 20% adoption benefit falls to about ₹33.6 lakh. Enrolment UX and recovery flows, not cryptography, decide realised security.

Sensitivity: weak account recovery (SMS reset) can reintroduce the vulnerability passkeys removed; recovery must be at least as strong as the factor it replaces.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Control | Stops | Does not stop | Friction |
|---|---|---|---|
| Password | Casual unauthorised access | Stuffing, phishing, scams | Low-medium |
| SMS OTP | Some credential attacks | SIM-swap, relay phishing, scams | Medium |
| Passkeys/WebAuthn | Phishing, stuffing, replay | Coerced/genuine-user scams | Low |
| Transaction monitoring | ATO misuse, mule patterns, anomalies | Well-mimicked low-value fraud | None until flagged |
| Payee confirmation | Misdirected and some scam payments | Victim overriding warnings | Low |
| Cooling-off/delays | Urgency-driven scams | Patient attackers | Medium, targeted |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| ATO rate | Confirmed takeovers ÷ active accounts | Falling with passkey adoption |
| Login success rate | By factor and segment | No exclusion of legit users |
| Step-up completion | Challenged users who complete | High, with fallbacks |
| Recovery abuse | Resets leading to takeover | Near-zero |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Declaring victory after MFA rollout while scam and first-party losses — untouched by authentication — dominate.
- SMS OTP as the sole second factor for high-value actions despite SIM-swap risk.
- Blanket challenges that train users to approve reflexively, destroying the warning value of step-ups.
- Authentication data siloed from fraud models, so a brand-new device plus new payee plus unusual amount is never seen as one picture.
- Recovery flows weaker than login: attackers reset credentials through support desks and email links.
- Measuring authentication success rate instead of fraud loss and completion rate together.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: If authentication is strong, why is fraud still high?**
A: Because attackers use genuine credentials, manipulate genuine users, or exploit recovery and enrolment flows. Fraud prevention must assess the action's legitimacy, not only identity.

**Q: Passkeys versus OTP — what changes for fraud?**
A: Passkeys remove phishing and credential replay; they do not stop a victim authorising a scam payment. Pair them with transaction-level controls.

**Q: How do you decide when to step up authentication?**
A: Risk signals: new device, new payee, amount anomaly, behavioural mismatch. Challenge the risky minority hard; let routine activity flow, preserving both security attention and conversion.

**Q: Where does liability shift distort product decisions?**
A: Teams may authenticate to shift liability rather than to reduce total fraud, adding friction that costs conversion. Measure system-wide loss and completion, not only who pays.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** Why is SMS OTP weak despite being 'two-factor'?

*Worked solution:* SIM swap, phishing relay and SS7 interception defeat it, and it proves possession of a phone number, not the device or person. It remains better than password-only, but phishing-resistant factors are the target state.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Authentication = identity proof; fraud prevention = should this action happen?
- Phishing resistance ladder: password < SMS OTP < TOTP < passkeys/WebAuthn.
- SCA regimes (e.g. PSD2) mandate two factors with risk-based exemptions.
- Step-up on risk signals beats blanket challenges for security and conversion.
- Scams pass authentication; payee checks, warnings, and delays are the counter.
- Guard recovery/enrolment flows as fiercely as login.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- NIST — AI Risk Management Framework and digital-identity guidance: https://www.nist.gov/
- Reserve Bank of India — regulations, payment systems and consumer protection: https://www.rbi.org.in/
- Monetary Authority of Singapore — regulation, payments and fintech guidance: https://www.mas.gov.sg/
- UK Financial Conduct Authority — Handbook and consumer-duty publications: https://www.fca.org.uk/
