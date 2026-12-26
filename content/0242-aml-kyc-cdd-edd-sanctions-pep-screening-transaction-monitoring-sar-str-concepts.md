---
title: AML/KYC (CDD/EDD, sanctions/PEP screening, transaction monitoring, SAR/STR concepts)
group: TRACK D — Fintech Domain and Regional Depth
order: 242
---

# AML/KYC (CDD/EDD, sanctions/PEP screening, transaction monitoring, SAR/STR concepts)

## Definition

AML (anti-money-laundering) and KYC (know your customer) are the controls that prevent financial services being used to launder criminal proceeds or finance terrorism. KYC/CDD (customer due diligence) verifies identity and understands the customer's expected activity; EDD (enhanced due diligence) applies deeper scrutiny to higher-risk customers. Sanctions and PEP (politically exposed person) screening checks customers and transactions against watchlists. Transaction monitoring detects suspicious patterns in account activity. SAR/STR (suspicious activity/transaction reports) are the confidential filings made to the financial intelligence unit when suspicion cannot be dispelled.

## Intuition

Money laundering moves through placement (dirty money enters the system), layering (obscuring its origin through transactions), and integration (re-entering the economy as apparently clean funds). Controls map to those stages: onboarding checks who is placing money, monitoring watches layering behaviour, and reporting hands intelligence to authorities. The product tension is friction versus risk: every additional document request loses legitimate customers, while every gap invites criminals who specifically probe for the weakest onboarding in the market. Risk-based design — light checks for low-risk, deep checks where signals demand — is the only sustainable answer.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: CDD / KYC to Screening to Transaction monitoring to Investigation + SAR/STR" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">CDD / KYC</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Screening</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="81" text-anchor="middle" fill="currentColor" font-size="13">Transaction</text><text x="400" y="99" text-anchor="middle" fill="currentColor" font-size="13">monitoring</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="81" text-anchor="middle" fill="currentColor" font-size="13">Investigation +</text><text x="560" y="99" text-anchor="middle" fill="currentColor" font-size="13">SAR/STR</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: CDD / KYC → Screening → Transaction monitoring → Investigation + SAR/STR. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

CDD collects and verifies identity (document checks, liveness, database verification), beneficial ownership for businesses (typically owners above a threshold such as 25%), purpose of account, and expected activity profile. Risk rating combines customer type, geography, product, and channel to set review frequency and monitoring intensity. Screening runs at onboarding and continuously as lists update — sanctions lists (OFAC, UN, EU, local), PEP databases, adverse media — with fuzzy name matching tuned between missing true matches and drowning analysts in false positives. Transaction monitoring scenarios detect structuring (splitting transactions below reporting thresholds), rapid movement of funds, dormant-account activation, high-risk geography flows, and activity inconsistent with profile; alerts are investigated and either closed with rationale or escalated to SAR/STR filing within regulatory deadlines. Tipping off the customer about a report is prohibited. Record retention typically runs five years or more after relationship end.

```
Alert precision = true suspicious cases / total alerts investigated
False-positive burden = analyst hours per confirmed case
Risk rating = f(customer, geography, product, channel, behaviour)
```

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** AML is a detection system under extreme class imbalance: true laundering is rare, so alert precision, analyst workflow and feedback quality matter as much as model sophistication.

**2.** CDD establishes who the customer is and what activity to expect; EDD, sanctions/PEP screening and transaction monitoring test reality against that expectation. Weak onboarding data poisons every downstream control.

**3.** AI copilots fit evidence gathering, narrative drafting and alert triage; accountability for filing decisions stays human and auditable, with model outputs traceable to source records.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: a digital bank onboards 50,000 customers monthly with automated identity verification passing 92% straight through; the rest need document review or fail. Screening generates name-match alerts on 1.5% of onboardings, of which analysts confirm 2% as true matches requiring action — precision work (better matching, date-of-birth and nationality disambiguation) matters more than analyst headcount. In monitoring, a structuring scenario fires 3,000 alerts monthly with 1% becoming SARs; tuning thresholds and adding profile context cuts alerts 40% while SAR count holds, freeing analysts for complex layering investigations. The metrics that matter are detection quality and investigation timeliness, not alert volume.

Quality assurance and governance close the loop on AML operations. Independent testing samples closed alerts and filed reports to measure decision consistency; scenario governance reviews whether monitoring rules still match current typologies and the firm's risk assessment; and management information tracks alert ageing, backlog, SAR timeliness, and training completion for the board and regulators. Technology change — new screening vendors, AI-assisted investigation, data migrations — requires validation that detection coverage did not silently degrade, typically through parallel running and back-testing against known cases. The firms that pass regulatory examinations treat AML as a measured control system with owners, metrics, and evidence, rather than a team of analysts and a vendor contract.

## Worked numerical: decision arithmetic

A bank generates 30,000 monitoring alerts/month. Analysts clear 12 alerts/day each; 22 working days. Alert precision (true suspicious) is 2%. A triage model auto-closes 45% of alerts with 99.5% accuracy on that subset; each analyst costs ₹1,20,000/month fully loaded.

| Item | Calculation |
|---|---|
| Analyst capacity | 12 × 22 = 264 alerts/month each |
| Analysts needed now | 30,000 ÷ 264 ≈ 114 |
| After auto-close | 16,500 alerts → ≈63 analysts |
| Capacity released | ≈51 analysts ≈ ₹61,20,000/month |
| Missed true cases in auto-closed | 13,500 × 0.5% error × 2% precision ≈ 1.35 cases/month |

**Formula:** Capacity = alerts ÷ (alerts/day × days); risk = auto-closed × error rate × precision. **Result:** Huge capacity gain, small but real miss risk to govern.

The governance question is whether ~1.35 missed suspicious cases/month is within risk appetite and defensible to regulators, with sampling QA on auto-closures. Redeploy released capacity to complex investigations, not just headcount cuts.

Sensitivity: if precision is 5% not 2%, missed cases rise to ~3.4/month; auto-close thresholds must be set per scenario risk, not globally.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Control | When | Catches | Cost/friction |
|---|---|---|---|
| CDD/KYC | Onboarding | Anonymous/fake identity, unknown ownership | Document friction, drop-off |
| EDD | High-risk customers | PEP corruption risk, complex structures | Slow, intrusive, expensive |
| Sanctions/PEP screening | Onboarding + continuous + payments | Listed persons/entities | False-positive investigations |
| Transaction monitoring | Ongoing | Layering, structuring, mule activity | Alert volume, analyst cost |
| SAR/STR filing | On suspicion | Feeds law-enforcement intelligence | Confidential, deadline-bound |
| Periodic review | Risk-based cycle | Changed circumstances | Customer re-contact burden |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Alert precision | SAR/STR-worthy ÷ alerts reviewed | Rising by scenario |
| Auto-close QA error | Sampled misses ÷ sampled closures | Below agreed tolerance |
| Time to file | Detection → SAR/STR submission | Within regulatory deadlines |
| Backlog age | Oldest unreviewed alert | No aged high-risk backlog |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Onboarding growth targets overriding CDD quality; remediation programmes years later cost multiples.
- Screening tuned so loosely that analysts rubber-stamp alerts, missing true sanctions matches in the noise.
- Monitoring scenarios never tuned after launch, generating alert floods with near-zero SAR conversion.
- Beneficial ownership taken on trust for layered corporate structures.
- Tipping off customers during investigations or account exits, a criminal offence in many regimes.
- Exiting whole customer categories (de-risking) without individual assessment, pushing activity to less visible channels and harming legitimate users.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: How do you balance onboarding conversion against AML risk?**
A: Risk-based tiering: automated verification and low limits for low-risk profiles, step-up checks as limits and risk signals grow, and measured drop-off by step so friction is spent where risk actually is.

**Q: Alert volumes are overwhelming analysts. What do you fix first?**
A: Scenario tuning and data quality — thresholds, profile context, duplicate suppression, better screening match logic — measuring SAR conversion and missed-case sampling before adding headcount.

**Q: What makes a good SAR?**
A: Clear narrative of who, what, when, why it is suspicious, amounts and instruments, and supporting documents — filed on time, without tipping off. Quality over defensive volume.

**Q: Why screen continuously, not just at onboarding?**
A: Lists change, customers become PEPs, and risk profiles evolve; a clean onboarding check decays immediately.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** Why not just lower monitoring thresholds to catch more laundering?

*Worked solution:* Alert volume explodes, precision collapses, analysts drown, and true cases wait longer. Detection quality is precision at manageable volume, tuned by scenario with feedback from filed reports.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Laundering stages: placement → layering → integration; controls map to each.
- CDD verifies identity/ownership/purpose; EDD for high-risk; risk rating drives intensity.
- Screening: sanctions/PEP/adverse media at onboarding, continuously, and on payments.
- Monitoring scenarios catch structuring, rapid movement, profile inconsistency.
- SAR/STR: confidential, deadline-bound, never tip off.
- Tune for precision and detection quality, not alert counts.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- FATF — AML/CFT standards and guidance: https://www.fatf-gafi.org/
- Reserve Bank of India — regulations, payment systems and consumer protection: https://www.rbi.org.in/
- Monetary Authority of Singapore — regulation, payments and fintech guidance: https://www.mas.gov.sg/
- UK Financial Conduct Authority — Handbook and consumer-duty publications: https://www.fca.org.uk/
