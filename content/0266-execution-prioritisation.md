---
title: execution/prioritisation
group: TRACK E — Interview and Career Execution
order: 266
---

# execution/prioritisation

## Definition

Execution and prioritisation interviews test how you decide what to build, in what order, with limited engineering capacity and imperfect information. Typical prompts: a metric dropped, two teams want the same engineers, a launch must be cut to hit a date, or a roadmap must be defended against a senior stakeholder's pet feature. The interviewer is scoring judgement under constraint — criteria, sequencing, communication, and what you deliberately do not do.

## Intuition

Prioritisation is the visible part of strategy. Anyone can rank a list when impact is free; the skill is pricing opportunity cost. Every yes is a no to something else, and senior PMs say the no out loud, with the metric consequence attached. Execution questions similarly probe whether you manage dependencies, risks, and stakeholders proactively or discover problems at the deadline.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Goal + constraints to Options + scoring to Trade-offs stated to Decision + review" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Goal + constraints</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Options + scoring</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Trade-offs stated</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Decision + review</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Goal + constraints → Options + scoring → Trade-offs stated → Decision + review. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

Use an explicit scoring frame, then sanity-check it against strategy. A common form is RICE:

```
RICE score = (Reach x Impact x Confidence) / Effort
Reach      = users or transactions affected per quarter
Impact     = expected movement per user (use a 0.25-3 scale or a metric delta)
Confidence = 0-100%, based on evidence quality
Effort     = person-months across eng, design, data, risk review
```

For AI features, add two terms the generic frame misses: **error cost** (expected loss from wrong outputs at launch quality) and **eval readiness** (whether you can even measure quality before shipping). A feature with high RICE but no eval set is not ready to rank first; its first milestone is the eval.

For metric-drop prompts, use a decomposition before proposing fixes: segment by platform, geography, cohort, and funnel step; check instrumentation and external events; only then hypothesise causes ranked by evidence. For resource-conflict prompts, sequence by dependency and reversibility: unblock other teams first, ship reversible slices early, and negotiate scope before dates. Communication is part of the answer: who hears what, when, in which forum, with what decision ask.

State your criteria before your ranking. Interviewers forgive a debatable ranking; they do not forgive an unexplained one.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Execution cases test prioritisation under scarcity: impact, confidence, effort, risk and dependencies scored explicitly, with what you would not do stated as clearly as what you would.

**2.** Fintech execution adds non-negotiables — regulatory deadlines, risk controls, partner dependencies — that outrank growth features regardless of RICE scores.

**3.** Strong answers include sequencing, owners, success metrics and a review trigger: the condition under which you would reverse the decision.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: you have one squad for a quarter and three candidates. (A) AI dispute-evidence summariser for operations: reach 40,000 cases/quarter, saves 6 minutes each, confidence 70% from a pilot, effort 2 person-months. (B) Onboarding document-check improvement: reach 120,000 applicants, completion +2 points expected, confidence 50%, effort 3 person-months. (C) Merchant dashboard redesign: reach 8,000 merchants, impact unclear, confidence 30%, effort 4 person-months.

Rough value maths, labelled hypothetical: A saves 40,000 × 6 min = 4,000 hours/quarter at 70% confidence. B yields 2,400 extra completed onboardings/quarter at 50% confidence. If an operations hour costs 25 and a completed onboarding is worth 60 in expected margin, A ≈ 70,000 expected value, B ≈ 72,000 — close. Tie-break on risk and sequencing: A has a pilot and an eval set, ships in half the time, and frees operations capacity; B depends on a vendor model update. Sequence A first, run B's discovery and eval build in parallel with remaining capacity, defer C with a written rationale to its stakeholder. That sequencing story is the answer, not the arithmetic alone.

## Worked numerical: decision arithmetic

Prioritisation drill: 5 initiatives scored impact (users × value) and effort (engineer-weeks). A: impact 90, effort 6. B: 70/3. C: 120/12. D: regulatory must-do, effort 4. E: 40/2. Capacity 14 engineer-weeks this quarter.

| Item | Calculation |
|---|---|
| D first | Regulatory deadline, 4 weeks |
| Remaining capacity | 10 weeks |
| B + A | 3 + 6 = 9 weeks, impact 160 |
| Alternative C alone | 12 weeks exceeds remaining; impact 120 |
| E | Fits leftover 1? No — 2 weeks; defer or descope |

**Formula:** Choose max impact within capacity after must-dos: D + B + A. **Result:** Impact 160 + compliance, 13/14 weeks used.

Explicit capacity arithmetic and a named deferral list are what interviewers score; vague 'prioritise by impact' answers fail.

Sensitivity: if A's impact confidence is low (untested assumption), a 1-week discovery spike before committing 6 weeks changes the optimal portfolio.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Frame | Best for | Blind spot |
| --- | --- | --- |
| RICE | Comparing features on one roadmap | Ignores strategy, dependencies, error cost |
| Impact/effort matrix | Fast workshop alignment | Vague axes, gaming by advocates |
| Kano | Delight vs hygiene features | Needs survey data; weak on cost |
| MoSCoW | Scope cuts against a fixed date | "Must" inflation without a forcing limit |
| Cost of delay / WSJF | Sequencing, queue economics | Needs credible delay estimates |
| North-star decomposition | Metric-drop diagnosis | Not a feature-ranking tool |

Trade-off to name explicitly: optimisation versus option value. A slightly lower-scoring platform or eval investment may unlock three future features; pure RICE ranking starves it. Say when you are paying for options and what would prove the option worthless.

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Scoring transparency | Impact/effort/confidence shown | Every option |
| Must-dos honoured | Regulatory/risk items sequenced first | Always |
| Deferrals named | Explicit not-doing list | With rationale |
| Review trigger | Reversal condition stated | Per decision |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- **Ranking without criteria,** or inventing criteria after choosing favourites.
- **False precision:** scores to two decimal places built on guessed inputs; use ranges and sensitivity.
- **Ignoring dependencies** — the top item blocks on another team's quarter.
- **No cut line:** everything is priority one; capacity maths absent.
- **Metric-drop panic:** proposing fixes before segmenting and checking instrumentation.
- **Stakeholder amnesia:** no plan for telling the team whose feature lost.
- **AI readiness blindness:** ranking a model feature first with no eval set, no fallback, no error-cost estimate.
- **Date-first thinking:** committing to a launch date before scope and risk are priced.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: "A senior leader insists their feature goes first. What do you do?"**
Model answer: understand the underlying goal, show the opportunity cost in their metric's terms, offer a smaller slice or a dated slot, and escalate with a written trade-off if still blocked — then commit to the final call.

**Q: "Your top metric dropped 8% week on week. First hour?"**
Model answer: verify instrumentation, segment by platform/cohort/funnel step, check releases and external events, then form ranked hypotheses with owners.

**Q: "How do you handle estimates that keep slipping?"**
Model answer: reference-class forecasting, slicing scope, explicit risk buffers on dependencies, and early-warning checkpoints with pre-agreed scope cuts.

**Q: "When do you ship something you know is imperfect?"**
Model answer: when the imperfection is bounded, reversible, monitored, and the cost of delay exceeds the error cost — with guardrails and a rollback trigger stated in advance.

**Q: "How do you say no to a good idea?"**
Model answer: acknowledge value, show the queue and the cut line, give the condition or date for reconsideration, and record it so it is not relitigated weekly.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** Two stakeholders demand conflicting top priorities. Your move?

*Worked solution:* Surface the trade-off with shared scoring and capacity maths, recommend, and escalate the decision — not the conflict — with options and consequences priced.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Criteria first, ranking second; show capacity maths and the cut line.
- RICE = (Reach × Impact × Confidence) / Effort; add error cost and eval readiness for AI.
- Metric drop: instrumentation, segmentation, external events, then hypotheses.
- Sequence by dependency and reversibility; negotiate scope before dates.
- Name opportunity cost in the stakeholder's own metric.
- Pay for platform/eval options deliberately, with a kill criterion.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- Google re:Work — structured interviewing and hiring research: https://rework.withgoogle.com/
- Amazon — Leadership Principles (primary employer source): https://www.amazon.jobs/content/en/our-workplace/leadership-principles
