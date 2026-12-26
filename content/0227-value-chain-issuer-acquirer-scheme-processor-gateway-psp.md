---
title: Value chain (issuer, acquirer, scheme, processor, gateway, PSP)
group: TRACK D — Fintech Domain and Regional Depth
order: 227
---

# Value chain (issuer, acquirer, scheme, processor, gateway, PSP)

## Definition

The card payments value chain is the set of parties that together move money and information from a cardholder to a merchant: the issuer (the cardholder's bank, which extends credit or holds the deposit account), the acquirer (the merchant's bank or licensed acquirer, which contracts with the merchant and settles funds to it), the scheme (Visa, Mastercard, and domestic schemes, which set rules, brands, and network infrastructure), processors (which perform technical functions such as authorisation switching, clearing file handling, and fraud screening for issuers or acquirers), the payment gateway (the merchant-facing software that captures payment details and routes them securely), and the PSP — payment service provider — which bundles gateway, acquiring, risk, and reporting into one contract for the merchant.

## Intuition

Think of a card payment as two journeys: a fast information journey ("is this card good for this amount, right now?") and a slower money journey (funds moving days later). Each party exists because someone must hold risk or perform a specialised job: the issuer trusts the cardholder, the acquirer trusts the merchant, the scheme makes strangers trust each other's messages, and processors and gateways industrialise the plumbing. When a payment fails or a fee appears, locating which party owns that step tells you who can fix it and who gets paid for it.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Cardholder to Issuer ↔ Scheme to Acquirer / PSP to Merchant" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Cardholder</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Issuer ↔ Scheme</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Acquirer / PSP</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Merchant</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Cardholder → Issuer ↔ Scheme → Acquirer / PSP → Merchant. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

A typical e-commerce transaction flows: checkout → gateway tokenises card details and sends an authorisation request → acquirer (or its processor) forwards via the scheme network → issuer checks balance/credit, fraud signals, and card status, then approves or declines → response returns along the same path in seconds. Later, transactions are cleared (presented for payment) and settled (funds move, net of fees) through scheme settlement accounts, usually T+1 to T+3 for the merchant depending on contract and risk. Revenue splits at settlement: interchange flows from acquirer to issuer, scheme fees flow to the scheme, and the acquirer/PSP keeps a markup. Risk follows the same map: issuers carry cardholder credit and much fraud loss; acquirers carry merchant risk (if a merchant vanishes owing refunds and chargebacks, the acquirer pays); schemes carry systemic and rule-setting responsibility; gateways carry security obligations such as PCI DSS compliance for card data handling.

```
Merchant net = gross sales - interchange - scheme fees - acquirer/PSP markup
             - chargebacks - refunds - reserves held back
```

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Every party is a risk warehouse: issuers warehouse cardholder credit and fraud risk, acquirers warehouse merchant default and chargeback risk, schemes warehouse rule and interoperability risk, processors warehouse operational risk. Product decisions that move risk without pricing it always resurface as fees, reserves or declines.

**2.** Two-sided pricing is deliberate. Interchange subsidises cardholder adoption (rewards, interest-free period) because merchants value guaranteed payment and higher conversion; squeeze one side and the other side's participation falls.

**3.** Where you sit in the chain decides your data and your levers: gateways see checkout behaviour, acquirers see merchant risk, issuers see cardholder behaviour, schemes see everyone but operate through members.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: a merchant sells $100 of goods online. Interchange at an assumed 1.80% sends $1.80 to the issuer; scheme fees at an assumed 0.15% plus a fixed per-transaction fee take about $0.20; the PSP markup of 0.60% takes $0.60. The merchant is settled roughly $97.40, typically two days later, while the cardholder sees a $100 charge and pays the issuer weeks later under credit terms. If the cardholder disputes and wins a chargeback, the $100 is pulled back from the merchant (via the acquirer) plus a chargeback fee — which is why acquirers underwrite merchants and may hold rolling reserves on risky categories.

## Worked numerical: decision arithmetic

A PSP processes ₹10 crore/month for a merchant cohort at a blended 2.0% rate. Blended interchange averages 1.55%, scheme fees 0.18%, processing and gateway cost 0.07%, chargeback losses 0.05% of volume.

| Item | Calculation |
|---|---|
| Gross revenue | ₹10,00,00,000 × 2.0% = ₹20,00,000 |
| Interchange | 1.55% = ₹15,50,000 |
| Scheme fees | 0.18% = ₹1,80,000 |
| Processing | 0.07% = ₹70,000 |
| Chargeback loss | 0.05% = ₹50,000 |
| Contribution | ₹20,00,000 − ₹18,50,000 = ₹1,50,000 (15 bps) |

**Formula:** Contribution margin = blended rate − interchange − scheme − processing − losses. **Result:** 15 basis points of volume — thin, volume-dependent economics.

A 10 bps interchange increase on this mix wipes out two-thirds of contribution. That is why PSPs obsess over card mix, routing, tokenisation-driven approval lift and value-added services rather than headline rate alone.

Sensitivity: shifting 20% of volume to account-to-account rails at 0.4% all-in cost, priced at 0.9%, adds 20% × 50 bps = 10 bps of blended contribution — nearly doubling margin if conversion holds.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Party | Owns relationship with | Earns from | Bears risk of |
|---|---|---|---|
| Issuer | Cardholder | Interchange, interest, card fees | Credit loss, much fraud |
| Acquirer | Merchant | Markup on transactions | Merchant default, chargebacks |
| Scheme | Issuers + acquirers | Scheme/assessment fees | Network integrity, rules |
| Processor | Issuers/acquirers (B2B) | Per-transaction processing fees | Operational reliability |
| Gateway | Merchant (software) | SaaS/per-transaction fees | PCI DSS, uptime |
| PSP | Merchant (bundled) | Blended rate margin | Combined acquiring + gateway risk |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Approval rate | Approved ÷ attempted authorisations | By issuer/scheme/segment |
| Net take rate | Contribution ÷ processed volume (bps) | Vs pricing model |
| Chargeback ratio | Chargebacks ÷ transactions | Below scheme thresholds |
| Settlement timeliness | % settled on contracted day | ≥99.9% |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Confusing gateway with acquirer: a gateway alone cannot settle funds; without acquiring, there is no merchant account to pay into.
- Assuming the scheme holds the money — schemes set rules and net settlement positions; funds move between banks.
- Blended PSP pricing hiding interchange variation, so merchants cannot see why premium or cross-border cards cost more (interchange-plus pricing exposes this).
- Underestimating acquirer risk: high chargeback ratios can trigger reserves, delayed settlement, or account termination regardless of gateway quality.
- Treating authorisation approval as guaranteed payment; clearing, settlement, refunds, and chargebacks can still reverse value.
- Forgetting processors in incident analysis — an issuer-side processor outage looks like mass declines at every merchant simultaneously.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: A merchant's approval rate drops 5 points overnight. Where do you look?**
A: Segment declines by issuer, scheme, geography, and decline code; check gateway/processor incidents, 3-D Secure changes, and whether one issuer or processor is driving it before touching merchant integration.

**Q: Why do issuers earn interchange?**
A: It compensates them for credit provision, fraud losses, rewards, and the interest-free period, and incentivises issuing cards consumers want to hold — balancing the two-sided market.

**Q: PSP versus direct acquiring — how should a merchant choose?**
A: PSP for speed, bundled risk and tooling, simpler onboarding; direct acquirer plus gateway for volume pricing transparency and control, at the cost of more integration and underwriting effort.

**Q: Who loses money on a fraudulent transaction?**
A: Usually the issuer if the cardholder disputes, shifting to the merchant/acquirer in card-not-present cases without liability-shifting authentication, or to the merchant for first-party misuse that is not upheld.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** A merchant demands interchange-plus pricing. When is that good for the PSP too?

*Worked solution:* When volume is large and mix is stable: transparency wins the deal, the PSP keeps a defined markup, and interchange changes pass through instead of compressing margin. It is bad when the merchant then cherry-picks only cheap volume to you.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Issuer = cardholder's bank; acquirer = merchant's bank; scheme = rules + network; gateway = capture software; PSP = bundle.
- Authorisation is information; clearing/settlement is money, typically days later.
- Merchant net = gross − interchange − scheme fees − markup − chargebacks/refunds.
- Acquirers underwrite merchant risk; issuers carry credit/fraud risk.
- Approval ≠ final payment: chargebacks can reverse settled funds.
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
