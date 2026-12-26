---
title: interchange, scheme fees, processing costs
group: TRACK D — Fintech Domain and Regional Depth
order: 229
---

# interchange, scheme fees, processing costs

## Definition

Interchange is the fee paid by the merchant's acquirer to the cardholder's issuer on each card transaction, set by the scheme according to card type, merchant category, transaction channel, and region. Scheme fees (assessment and network fees) are paid to the scheme itself for using its brand, rules, and rails. Processing costs cover the technical work of authorisation, clearing, fraud screening, and gateway services, charged by processors, gateways, and acquirers. Together with the acquirer/PSP markup, these form the merchant discount rate — the total percentage a merchant surrenders from each sale.

## Intuition

Every card payment quietly pays three tolls: to the issuer for lending and risk, to the scheme for the network and trust rules, and to the plumbing providers for moving messages. The merchant sees one blended deduction, but the composition matters because each toll behaves differently: interchange varies by card (premium rewards cards cost more), scheme fees vary by transaction type and cross-border status, and processing is often a small fixed fee per transaction that punishes tiny ticket sizes. A PM who cannot decompose the rate cannot price, negotiate, or explain margins.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Merchant price to Interchange to Scheme fees to Acquirer margin" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Merchant price</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Interchange</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Scheme fees</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Acquirer margin</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Merchant price → Interchange → Scheme fees → Acquirer margin. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

Interchange tables are published by schemes and contain hundreds of categories: consumer credit vs debit, standard vs premium, card-present vs card-not-present, domestic vs cross-border, and special rates for sectors like charities, utilities, and transit. Regulated markets cap parts of it — the EU caps consumer debit interchange at 0.2% and credit at 0.3% for domestic consumer cards; other regions rely on scheme-set rates often between roughly 1% and 2.5% for credit. Scheme fees combine an ad-valorem assessment (basis points of volume) with per-transaction and per-authorisation fees, plus cross-border and currency-conversion assessments where relevant. Pricing models pass these through differently: interchange-plus-plus (IC++) itemises interchange, scheme fees, and markup; blended pricing charges one rate and lets the PSP absorb variance.

```
Merchant discount = interchange + scheme fees + processing + acquirer markup
Effective rate    = total fees / gross processed volume
Fixed-fee drag    = fixed fee per txn / average ticket size
```

One basis point (bp) is 0.01%; payments economics is argued in bps because volume turns bps into serious money.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Interchange is regulated or scheme-set wholesale pricing that varies by card type, merchant category, channel and geography; scheme fees layer per-transaction and ad-valorem charges on top. Blended pricing hides both, which is convenient until mix shifts.

**2.** Regulation caps differ sharply by region and card type — consumer debit/credit caps in some markets, unregulated commercial and cross-border interchange elsewhere — so the same product has different economics per corridor. Never import a margin assumption across borders.

**3.** Least-cost routing, tokenisation, network-token lifecycle management and retry logic are margin products: each recovered approval or cheaper route is worth more than equivalent sales effort at thin take rates.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: a merchant processes $1,000,000 monthly at a $50 average ticket (20,000 transactions). Interchange averages 1.70% ($17,000), scheme fees 0.20% plus $0.02 per transaction ($2,400), processing $0.05 per transaction ($1,000), and acquirer markup 0.40% ($4,000). Total fees $24,400, an effective rate of 2.44%. If the same volume came in $10 tickets (100,000 transactions), fixed fees rise from $1,400 to $7,000 and the effective rate climbs to about 3.0% — which is why micropayment and transit pricing needs special interchange categories or aggregation.

Two refinements matter in practice. First, interchange is not negotiated by merchants; it is set by schemes (or capped by regulators) and passed through, so merchant leverage applies only to acquirer markup and routing choices — a fact that shapes every pricing conversation. Second, the effective rate depends on transaction mix in ways monthly averages hide: a weekend of premium-card and cross-border sales can cost materially more per dollar than weekday domestic debit volume. Sophisticated merchants therefore forecast fees by segment, encourage lower-cost payment methods where rules permit, and review interchange qualification reports monthly to catch downgrade patterns — missing address-verification data, late clearing, or incorrect merchant category codes — before they compound into a permanently higher cost of acceptance.

## Worked numerical: decision arithmetic

An acquirer prices a merchant at interchange-plus-plus: interchange 1.60%, scheme fees 0.22% + ₹2/transaction, markup 0.35%. Average ticket ₹1,000, volume 20,000 transactions/month (₹2 crore).

| Item | Calculation |
|---|---|
| Interchange | ₹2,00,00,000 × 1.60% = ₹3,20,000 |
| Scheme ad-valorem | 0.22% = ₹44,000 |
| Scheme fixed | 20,000 × ₹2 = ₹40,000 |
| Markup | 0.35% = ₹70,000 |
| Merchant total cost | ₹4,74,000 = 2.37% effective |
| Acquirer gross margin | ₹70,000 before processing/risk costs |

**Formula:** Effective rate = interchange + scheme % + fixed fee ÷ ticket + markup. **Result:** 2.37% at ₹1,000 ticket; fixed fees punish small tickets.

At a ₹250 average ticket the ₹2 fixed fee alone is 0.80%, pushing effective cost above 2.97%. Small-ticket merchants need different pricing, ticket consolidation or account-to-account rails — one rate card cannot serve both.

Sensitivity: a mix shift raising interchange to 1.85% (more premium credit) lifts merchant cost to 2.62% under pass-through pricing, but under a 2.37% blended rate it would erase the acquirer's entire markup.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Component | Set by | Paid to | Varies with |
|---|---|---|---|
| Interchange | Scheme (or regulator cap) | Issuer | Card type, MCC, channel, region |
| Scheme fees | Scheme | Scheme | Volume, txn count, cross-border, currency |
| Processing | Processor/gateway contract | Processor/gateway | Per-transaction, features used |
| Acquirer markup | Negotiation | Acquirer/PSP | Volume, risk, contract model |
| Blended rate | PSP | PSP (absorbs variance) | Ticket mix hidden from merchant |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Effective merchant rate | Total fees ÷ volume | By ticket-size band |
| Net margin (bps) | Contribution ÷ volume | Vs floor by segment |
| Card-mix index | Premium/commercial share | Early warning on margin |
| Cost per transaction | Processing + scheme fixed | Vs fixed-fee recovery |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Quoting a headline blended rate while premium, corporate, and cross-border cards settle far above it.
- Forgetting fixed per-transaction fees when modelling low-ticket businesses; the effective rate explodes.
- Downgrades: late clearing, missing data fields, or non-qualified transactions pushing interchange into higher categories.
- Comparing PSP quotes without normalising card mix, refund/chargeback fees, and settlement timing.
- Assuming interchange caps in one region apply globally; cross-border and commercial cards are often uncapped.
- Surcharging or steering customers to cheaper payment methods where scheme rules or local law prohibit it.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: Why is interchange higher for premium rewards cards?**
A: Issuers fund rewards, benefits, and the interest-free period from interchange; schemes set higher rates on premium tiers, and merchants accept them because those cardholders spend more — a two-sided-market balance regulators sometimes contest.

**Q: A merchant's effective rate rose but the contract rate did not change. Why?**
A: Mix shift — more premium/cross-border/corporate cards, smaller tickets raising fixed-fee drag, or downgrades from late clearing. Decompose by interchange category before renegotiating.

**Q: IC++ versus blended pricing for a growing merchant?**
A: Blended for simplicity and predictability at low volume; IC++ for transparency and savings at scale, since the merchant benefits directly from cheaper card mix and negotiated markup.

**Q: How would you reduce a merchant's cost of acceptance?**
A: Route to local acquiring, enable cheaper local payment methods, fix downgrade causes, use network tokens to lift approvals, negotiate markup with volume data, and revisit pricing model — in that diagnostic order.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** Why do merchants hate blended pricing at scale but love it at start?

*Worked solution:* Blended pricing buys simplicity and predictability when volume is small; at scale, mix variation means overpaying on cheap debit volume and losing visibility into which behaviour (premium cards, cross-border) drives cost.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Merchant discount = interchange (to issuer) + scheme fees (to scheme) + processing + markup.
- EU consumer caps: 0.2% debit / 0.3% credit domestic; elsewhere credit interchange often ~1-2.5%.
- Fixed per-transaction fees dominate small tickets; compute effective rate, not headline rate.
- 1 bp = 0.01%; small bps x large volume = the business.
- Downgrades and mix shift explain most "my rate went up" mysteries.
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
- European Central Bank — payments, TARGET, digital euro and SEPA publications: https://www.ecb.europa.eu/
