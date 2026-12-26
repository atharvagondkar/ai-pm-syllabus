---
title: take-home structure and presentation
group: TRACK E — Interview and Career Execution
order: 267
---

# take-home structure and presentation

## Definition

A take-home assignment is a written or prototype exercise completed over several days — typically a product proposal, analysis, or strategy memo — followed by a presentation and discussion. It tests depth that live cases cannot: research quality, written clarity, analytical rigour, and how you respond when your own work is challenged. Structure and presentation determine whether good thinking is visible or buried.

## Intuition

Reviewers read take-homes quickly and comparatively. The first page decides whether the rest gets careful attention. A strong submission behaves like a decision document, not a school essay: recommendation up front, evidence in the middle, risks and alternatives honestly treated, and an appendix for depth. In the presentation, the same logic applies — you are defending a decision, not reading slides aloud.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Problem framing to Analysis + options to Recommendation to Risks + roadmap" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Problem framing</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Analysis + options</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Recommendation</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Risks + roadmap</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Problem framing → Analysis + options → Recommendation → Risks + roadmap. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

A dependable document structure for a product take-home:

```
1. Recommendation (half page): what to build/do, for whom, expected outcome
2. Problem & evidence: user pain, data, market context, sizing
3. Options considered: 2-3, including do-nothing or non-AI option
4. Proposed solution: scope, user flow, model role if any, eval plan
5. Metrics: primary, guardrails, launch criteria, kill criteria
6. Risks & mitigations: technical, regulatory, adoption, cost
7. Roadmap: phased plan, dependencies, first 30/60/90 days
Appendix: research notes, calculations, wireframes, eval examples
```

Respect the stated limits — page count, time guidance, format. If the brief says four hours, a forty-hour submission signals poor judgement about effort allocation, and reviewers know. Show your assumptions explicitly with labelled estimates; a sizing calculation with visible inputs beats a precise-looking number from nowhere. For AI proposals, include the model's job, error modes, evaluation approach with sample cases, human oversight, and unit cost at expected volume. Cite sources for market claims; distinguish fact, estimate, and opinion typographically or verbally.

For presentation: ten to twelve slides maximum for thirty minutes, one message per slide stated as a headline sentence, appendix slides for anticipated deep dives. Rehearse to time, prepare for the three hardest objections, and bring a printed or shared copy of assumptions. When challenged, distinguish what you would change with new information from what you would defend — both answers score; reflexive defence of everything does not.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Take-homes score thinking quality and communication, not slide count: crisp problem framing, evidenced analysis, a clear recommendation, risks and a sequenced roadmap.

**2.** Time-box ruthlessly: the marginal slide after hour six rarely changes outcomes, while a clear executive summary on page one often does.

**3.** Show AI/fintech judgement explicitly — eval plan, unit economics, regulatory constraints — because generic product decks are indistinguishable.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical brief: "Propose an AI feature to reduce support costs for a retail bank, maximum six pages." Weak submission: six pages of chatbot market statistics ending with "build an AI assistant." Strong submission: page one recommends AI-drafted agent replies with human send-approval for the top five contact reasons, expected deflection of drafting time by 30% (labelled estimate from a 200-ticket sample you analysed), explicitly not customer-facing automation in phase one because advice-boundary risk. Evidence: contact-reason distribution, handle-time data, agent workflow pain. Options: customer-facing bot (rejected: trust and compliance), knowledge-search improvement (kept as phase two), agent copilot (chosen). Metrics: average handle time, first-contact resolution, agent edit rate of drafts, complaint rate as guardrail; launch gate: draft acceptance above 60% in shadow mode. Risks: hallucinated policy details mitigated by retrieval with citations and blocked topics. Roadmap in three phases with dependencies on knowledge-base cleanup. The recommendation is arguable — that is fine; it is specific, evidenced, and falsifiable.

## Worked numerical: decision arithmetic

Time allocation for an 8-hour take-home: framing/research 1.5h, analysis/modelling 2.5h, recommendation/roadmap 1.5h, deck building 1.5h, rehearsal/Q&A prep 1h. Deck: 10 content slides + appendix. Every slide title is a conclusion sentence.

| Item | Calculation |
|---|---|
| Total budget | 8 hours, time-boxed |
| Exec summary | Slide 1: recommendation + 3 reasons |
| Evidence | Numbers with sources/assumptions |
| Appendix | Depth for follow-up questions |

**Formula:** Score ≈ framing + evidence + recommendation clarity + delivery. **Result:** Structure beats volume.

Candidates who spend 90% of time on analysis and 10% on communication present worse than their thinking deserves.

Sensitivity: if the prompt is ambiguous, state assumptions explicitly rather than asking clarifying questions that may never be answered.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Choice | Advantage | Cost |
| --- | --- | --- |
| Recommendation-first memo | Reviewer grasps decision fast | Less narrative build-up |
| Chronological research report | Shows work thoroughly | Decision buried; skimmed |
| Prototype included | Tangible, memorable | Hours spent; may distract from analysis |
| Deep appendix | Depth available on demand | Main text must still stand alone |
| Many options analysed | Shows breadth | Dilutes the recommendation |
| One option, deeply defended | Clarity, conviction | Looks narrow if alternatives unexamined |

The central trade-off is completeness versus readability. Everything you know cannot fit; the skill being tested is precisely what you choose to surface. Cut background the reviewer already knows, keep anything that changes the decision.

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Framing clarity | Problem + success metric on slide 1-2 | Yes |
| Evidence density | Claims with numbers/assumptions | Every key claim |
| Recommendation | Single clear choice + alternatives rejected | With reasons |
| Delivery | Rehearsed to time limit | Q&A appendix ready |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- **Ignoring constraints:** page limit, deadline, or the actual question asked.
- **No recommendation:** balanced analysis that never lands; PMs are paid to decide.
- **Invented precision:** market sizes and savings with no inputs shown.
- **AI without evals:** model feature with no quality measurement, error handling, or cost estimate.
- **Copy-paste research:** generic industry text unconnected to this firm's product.
- **Slide-reading** in presentation; no headline messages, no timing discipline.
- **Defending every line** under questioning instead of updating where the challenge is right.
- **Confidentiality slips:** using a current employer's non-public data in the submission.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: "What would you cut if you had half the time?"**
Model answer: name the phase or feature you would drop and the metric consequence, showing you know where the value concentrates.

**Q: "Your key assumption is wrong. What breaks?"**
Model answer: identify the critical assumption — say, draft acceptance rate — the threshold below which the proposal fails, and how you would test it in two weeks.

**Q: "Why not the more ambitious option?"**
Model answer: error cost, trust, or dependency reasons with numbers, plus the trigger that would make the ambitious option right later.

**Q: "How would you measure success in 90 days?"**
Model answer: primary metric with baseline and target, guardrails, and the decision each outcome triggers — scale, iterate, or stop.

**Q: "What did you learn doing this exercise?"**
Model answer: one genuine insight about the firm's product or users from your research; it signals curiosity beyond the task.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** How many slides?

*Worked solution:* As few as the argument needs — typically 8-12 content slides for a 30-minute presentation, appendix for depth. Titles as conclusions let skimmers follow the logic.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Recommendation on page one; evidence, options, metrics, risks after.
- Show assumption inputs; label estimates; cite market claims.
- AI proposals need error modes, eval plan, oversight, unit cost.
- Respect page and time limits — effort judgement is being scored.
- Slides: headline sentences, 10–12 for 30 minutes, appendix for depth.
- Under challenge: update where right, defend where reasoned, never bluff.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- Google re:Work — structured interviewing and hiring research: https://rework.withgoogle.com/
- Amazon — Leadership Principles (primary employer source): https://www.amazon.jobs/content/en/our-workplace/leadership-principles
