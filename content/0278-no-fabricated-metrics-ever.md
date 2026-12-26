---
title: no fabricated metrics, ever
group: TRACK E — Interview and Career Execution
order: 278
---

# no fabricated metrics, ever

## Definition

"No fabricated metrics, ever" is an absolute rule for career materials: every number on your CV, profile, portfolio, and in interviews must be real, attributable, and defensible — measured by you, reported by a system you can name, or clearly labelled as an estimate with its basis. Rounding honestly is fine; inventing, inflating, or borrowing numbers is disqualifying, particularly in finance where integrity is a regulated expectation.

## Intuition

Fabricated metrics feel like a victimless shortcut until they meet the verification machinery of hiring: reference checks, background screening, probing follow-ups, and colleagues who were on the same project. A single invented number, once doubted, contaminates every true claim beside it — the interviewer cannot know which others are invented. The expected value is therefore terrible: small short-term gain against catastrophic, permanent credibility loss in an industry that shares information.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Real baselines to Honest attribution to Ranges + caveats to Verifiable claims" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Real baselines</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Honest attribution</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Ranges + caveats</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Verifiable claims</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Real baselines → Honest attribution → Ranges + caveats → Verifiable claims. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

Classify every number you use into three tiers and handle each correctly:

```
Measured:   from dashboards, experiments, finance reports you accessed
            -> state value, period, and attribution method
Estimated:  your calculation from partial data
            -> label as estimate, show inputs, give a range
Unknown:    team or company result you did not measure
            -> describe scope and your contribution without a number,
               or cite the public source if one exists
```

Attribution honesty is the subtle part. "Completion rose 13 points during the quarter I led onboarding" may be true while implying sole causation. Stronger and safer: "Completion rose from 61% to 74% after the document-check redesign I led; a phased rollout let us attribute most of the gain to the change, with marketing mix as a checked confounder." That sentence survives a referee call.

Maintain a private evidence file: for each public number, the source, date, definition, and who could confirm it. Review it before interviews. When a number is confidential, use percentages, ranges, or indexed values ("indexed to 100 at launch, reached 134") — or describe the method and direction without magnitude, saying plainly that the absolute figure is not yours to share. Interviewers respect that boundary; it signals exactly the conduct regulated firms want.

If you discover an error in something published, correct it promptly and visibly. An honest correction is a credibility deposit.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Fabricated metrics are career-ending when discovered — in reference checks, background verification, or follow-up questions that collapse invented numbers.

**2.** Honest quantification is usually sufficient: baselines, ranges, team attribution and caveats make real numbers more credible, not less.

**3.** Keep a private evidence file for every public claim: source, date, your role, calculation. If you cannot evidence it, soften or remove it.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical temptation: your fraud-queue project coincided with company fraud losses falling 18%, driven mostly by a separate rules overhaul. Writing "reduced fraud losses 18%" would be fabrication by attribution. The honest version is stronger anyway: "Redesigned analyst review queue with model-scored prioritisation; alerts per analyst down 30%, confirmed-fraud catch rate held at 82% through phased rollout; estimated 4,000 analyst hours saved quarterly based on handle-time sampling." Every element is checkable: queue metrics, catch rate, sampling method. In the interview, follow-ups about method become opportunities rather than traps. Note also what the honest version does for your referee: they can confirm it without hesitation, which is precisely what reference checks reward.

## Worked numerical: decision arithmetic

Claim audit: 20 quantified claims across CV/LinkedIn/portfolio. Evidence file supports 16 fully, 3 are team results needing attribution language, 1 cannot be sourced and is removed. Audit time 2 hours; risk removed: a single collapsed claim in a final round or reference check.

| Item | Calculation |
|---|---|
| Fully evidenced | 16/20 |
| Attribution fixes | 3 claims reworded |
| Removed | 1 unsourceable claim |
| Audit cost | 2 hours |

**Formula:** Credibility = evidenced claims ÷ total claims. **Result:** Target 100% evidenced or honestly hedged.

Interviewers probe numbers precisely because fabrication is common; surviving probes with sources and caveats differentiates senior candidates.

Sensitivity: estimates are legitimate when labelled as estimates with method; the sin is false precision, not approximation.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Practice | Short-term effect | Verification outcome |
| --- | --- | --- |
| Invented metric | Impressive bullet | Collapses under probing or reference |
| Inflated rounding (13% -> "over 20%") | Stronger claim | Mismatch with referee's memory |
| Borrowed team/company result | Big number | Attribution questions expose it |
| Labelled estimate with inputs | Slightly softer claim | Survives; shows analytical rigour |
| Indexed/percentage for confidential | Signal preserved | Respected; conduct signal positive |
| No number, clear scope/method | Modest bullet | Credible; invites good follow-ups |

The apparent trade-off — honesty versus competitiveness — is mostly illusory. Precise, method-backed numbers read as more senior than round, huge ones, because experienced interviewers know what real product metrics look like: specific baselines, defined periods, guardrails that held.

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Evidence coverage | Claims with source file | 100% |
| Attribution honesty | Team vs personal labelled | Every claim |
| Consistency | Same numbers across surfaces | Exact |
| Probe survival | Follow-up questions answerable | Rehearsed |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- **Attribution theft:** company or team results claimed as personal impact.
- **Cherry-picked windows:** the best week presented as the sustained result.
- **Denominator games:** percentage gains on tiny bases without stating the base.
- **Metric invention under pressure** in a live interview when asked for a number you do not have; say you do not have it and explain how you would get it.
- **Inconsistent numbers** across CV, profile, portfolio, and spoken answers.
- **Confidential absolutes** shared to sound impressive, breaching employer trust.
- **Estimate drift:** a labelled estimate hardening into a stated fact over retellings.
- **Borrowed benchmarks** presented as your product's performance.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: "How exactly was that metric measured?"**
Model answer: definition, system of record, period, and segment — answered crisply because the evidence file exists.

**Q: "How much of that improvement was you?"**
Model answer: separate your decision from team execution and external factors; quantify attribution where the rollout design allows, admit where it does not.

**Q: "What was the baseline and over what period?"**
Model answer: baseline value, window, and whether the result sustained or decayed.

**Q: "That number seems high for a team your size."**
Model answer: walk the inputs calmly; if it is an estimate, show the calculation and range rather than defending false precision.

**Q: "What metrics do you not have that you wish you did?"**
Model answer: name the missing measurement and the instrumentation you would add — honesty about gaps is itself a senior signal.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** You influenced a result but did not own it. Wording?

*Worked solution:* 'Contributed to X, which achieved Y; my part was Z.' Precise attribution reads as senior honesty and survives reference checks.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Three tiers: measured (state method), estimated (label, show inputs), unknown (no number).
- Attribution: separate your decision, team execution, external factors.
- Keep a private evidence file: source, date, definition, confirmer per number.
- Confidential figures become percentages, ranges, or indexed values.
- Same numbers on every surface, every retelling.
- Correct errors visibly and promptly; never invent under live pressure.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- Google re:Work — structured interviewing and hiring research: https://rework.withgoogle.com/
- LinkedIn Help — profile and Page guidance: https://www.linkedin.com/help/linkedin
