---
title: cards (credit/debit/prepaid), tokenisation, 3-D Secure, wallets, account-to-account and real-time payments (PayNow/FAST,
group: TRACK D — Fintech Domain and Regional Depth
order: 230
---

# cards (credit/debit/prepaid), tokenisation, 3-D Secure, wallets, account-to-account and real-time payments (PayNow/FAST,

## Definition

This page maps the main ways consumers pay: credit cards (borrow now, repay later, issuer carries credit risk), debit cards (spend from a deposit account), prepaid cards (spend a pre-loaded balance), and the technologies layered on them — tokenisation, which replaces the card number with a device- or merchant-specific token; 3-D Secure, the issuer authentication protocol for online payments; and wallets, which store tokenised credentials for one-tap payment. Against cards stand account-to-account (A2A) real-time payment systems that move money directly between bank accounts in seconds: PayNow/FAST in Singapore, UPI in India, SEPA Instant in Europe, and the New Payments Platform (NPP) in Australia.

## Intuition

Cards sell a bundle: payment, credit, rewards, dispute rights, and global acceptance, funded largely by interchange. A2A rails sell a narrower thing — fast, cheap, final movement of money — funded by low per-transaction fees and public or consortium infrastructure. Tokenisation and wallets make cards safer and smoother without changing that bundle; 3-D Secure trades a little checkout friction for fraud liability shift. The product question is always which bundle the use case needs: a merchant may prefer cheap final A2A for bill payment yet still want card acceptance for discretionary e-commerce where credit and chargeback rights drive conversion.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Card / wallet / A2A to Tokenise + authenticate to Authorise to Settle + protect" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Card / wallet / A2A</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="81" text-anchor="middle" fill="currentColor" font-size="13">Tokenise +</text><text x="240" y="99" text-anchor="middle" fill="currentColor" font-size="13">authenticate</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Authorise</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Settle + protect</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Card / wallet / A2A → Tokenise + authenticate → Authorise → Settle + protect. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

Tokenisation: a token service provider maps a token (DPAN for devices, network token for merchants) to the real PAN in a vault; tokens are domain-restricted, so a stolen token cannot be replayed elsewhere, and cryptograms prove each transaction's authenticity. Network tokens also update automatically when cards are reissued, lifting approval rates. 3-D Secure 2.x sends rich device and transaction data to the issuer, which risk-scores silently in most cases (frictionless flow) and challenges only when needed (OTP, banking-app approval); successful authentication generally shifts fraud liability to the issuer. Wallets (Apple Pay, Google Pay, PayPal, regional wallets) combine tokenisation, biometric device unlock, and stored credentials. A2A real-time rails share a pattern: alias addressing (mobile number, email, QR code), 24x7 instant clearing, immediate availability to the payee, and irrevocability — which cuts fraud chargebacks but raises authorised-push-payment scam risk, since a tricked payer's payment is final.

```
Card merchant cost   ~ interchange + scheme + markup   (illustrative; often ~1.5-3%, varies by market, card type and pricing plan)
A2A merchant cost    ~ flat/low fee                    (illustrative; often <0.5% or fixed, scheme/market dependent)
Card settlement      T+1..T+3, reversible via chargeback
A2A settlement       seconds, generally final
```

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Tokenisation replaces the PAN with a domain-restricted surrogate, so stolen tokens are useless elsewhere and lifecycle events (reissue, expiry) update automatically — approval lift and fraud reduction in one mechanism.

**2.** 3-D Secure shifts liability and adds friction; the product craft is risk-based exemption and frictionless flows so only genuinely risky transactions see a challenge. Challenge everything and conversion pays for fraud you might not have had.

**3.** Account-to-account real-time rails (UPI in India, PayNow/FAST in Singapore, SEPA Instant in Europe) remove interchange and chargeback mechanics but also remove credit and buyer protection — they suit different jobs, not simply cheaper cards.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: an online grocer with $80 average baskets pays an assumed 2.2% blended card cost, $1.76 per order. Offering PayNow-style A2A at an assumed flat $0.30 saves $1.46 per shifted order; if 30% of 100,000 monthly orders shift, saving is about $43,800 monthly. But if removing card prominence drops conversion by even 1% of orders, lost margin on 1,000 baskets at an assumed 25% gross margin ($20,000) eats half the saving, and refund handling on final payments needs new processes. The winning design is usually choice architecture — both options, incentives for A2A — not forced migration.

## Worked numerical: decision arithmetic

An e-commerce merchant runs 100,000 checkout attempts/month, average ₹1,200. Baseline approval 84%. Network tokens lift approval 2.1 points; risk-based 3DS challenges 15% of attempts with 78% challenge completion, cutting fraud losses from 0.32% to 0.18% of approved value.

| Item | Calculation |
|---|---|
| Baseline approved value | 84,000 × ₹1,200 = ₹10,08,00,000 |
| With tokens | 86,100 × ₹1,200 = ₹10,33,20,000 |
| Incremental sales | ₹25,20,000/month |
| Fraud saving | 0.14% × ₹10,33,20,000 ≈ ₹1,44,648 |
| Challenge abandonment | 15,000 × 22% = 3,300 attempts at risk |

**Formula:** Net effect = approval lift value + fraud saving − challenge abandonment cost. **Result:** Strongly positive if abandonment is mostly would-be declines/fraud.

The arithmetic warns against blanket challenges: challenging 100% at 78% completion would strand 22,000 attempts. Risk-based selection concentrates friction where fraud probability justifies it.

Sensitivity: if token lift is only 0.7 points, incremental sales fall to ₹8,40,000 — still large versus implementation cost, which is why tokenisation is usually the first approval project.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Rail | Speed/finality | Merchant cost | Consumer protection | Strength |
|---|---|---|---|---|
| Credit card | T+1..3, chargebacks | Highest | Strong dispute rights, credit float | Conversion, big-ticket, travel |
| Debit card | Fast debit, limited disputes | Moderate (often capped) | Moderate | Everyday spend control |
| Prepaid | Pre-funded | Moderate | Limited | Budgeting, inclusion, gifting |
| Wallet (card-funded) | As underlying card | As underlying card | As underlying card | One-tap UX, token security |
| A2A real-time | Seconds, final | Lowest | Weak reversal rights; scam risk | Bills, P2P, QR retail, payouts |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Approval rate | By token vs PAN, issuer, channel | Token cohort ≥ PAN cohort |
| Challenge rate / completion | 3DS challenged and completed | Low challenge, high completion |
| Fraud bps | Fraud loss ÷ approved value | Falling post-3DS |
| A2A share & success | Rail mix and completion rate | By use case, not vanity |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Assuming A2A finality is pure benefit; scams and mistaken payments become customer-loss events with reputational cost.
- 3-D Secure challenge flows that destroy mobile conversion when issuers over-challenge; monitor frictionless rate by issuer.
- Storing raw PANs instead of tokens, expanding PCI DSS scope and breach impact.
- Treating wallets as a separate rail in reporting when economics still follow the underlying card.
- Ignoring alias/QR standards differences per market (PayNow QR, UPI QR, SEPA QR) when designing cross-border checkout.
- Prepaid products launched without clear fee and expiry disclosure, attracting regulatory attention.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: Why haven't real-time A2A rails replaced cards in e-commerce?**
A: Cards bundle credit, rewards, and dispute protection that drive conversion, and interchange funds that bundle. A2A wins where price and finality matter most — bills, P2P, in-person QR — and grows in e-commerce as request-to-pay and consumer protections mature.

**Q: What does tokenisation actually buy a merchant?**
A: Lower fraud from stolen credentials, higher approval rates (network tokens stay current after reissue), and reduced PCI scope — measurable in approval-rate and fraud-rate deltas.

**Q: How do you balance 3-D Secure fraud reduction against conversion loss?**
A: Use risk-based exemptions where allowed, monitor challenge and abandonment rates by issuer and segment, and compare fraud saved against margin lost — the optimum differs by ticket size and category.

**Q: Compare UPI and PayNow at product level.**
A: Both are alias/QR-based instant A2A systems; UPI is app- and PSP-driven at massive scale with collect requests, PayNow sits on FAST bank rails with mobile/NRIC/UEN proxies. Design lessons: addressing simplicity and merchant QR standards decide adoption.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** When should a merchant push A2A over cards at checkout?

*Worked solution:* High-ticket, low-dispute, repeat-trust purchases where interchange saving exceeds conversion and protection loss. For first-time, high-consideration or travel purchases, card credit and chargeback rights are part of the product the customer is buying.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Credit = payment + credit + rewards + disputes; A2A = fast, cheap, final movement.
- Tokenisation: domain-restricted substitute numbers + cryptograms; lifts approvals, cuts PCI scope.
- 3-D Secure 2: risk-based, mostly frictionless; authentication shifts fraud liability to issuer.
- PayNow/FAST (SG), UPI (IN), SEPA Instant (EU), NPP (AU): seconds, 24x7, generally irrevocable.
- Merchant choice is bundle economics vs conversion, not fee alone.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- National Payments Corporation of India — UPI, RuPay, IMPS and product statistics: https://www.npci.org.in/
- Reserve Bank of India — regulations, payment systems and consumer protection: https://www.rbi.org.in/
- Monetary Authority of Singapore — regulation, payments and fintech guidance: https://www.mas.gov.sg/
- PCI Security Standards Council — PCI DSS and payment-security standards: https://www.pcisecuritystandards.org/
- European Central Bank — payments, TARGET, digital euro and SEPA publications: https://www.ecb.europa.eu/
