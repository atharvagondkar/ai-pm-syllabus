---
title: Product sense cases
group: TRACK E — Interview and Career Execution
order: 265
---

# Product sense cases

## Definition

A product sense case is an interview exercise that tests how you identify user problems, segment users, generate and prioritise solutions, and define success — usually for a familiar product or a new feature area, in 30 to 45 minutes, with no data provided. For AI PM roles, the same exercise adds a second layer: where a model genuinely helps, what its errors cost, and how you would evaluate quality before and after launch.

## Intuition

Product sense is not taste; it is structured empathy plus trade-off discipline. Interviewers listen for whether you start from a specific user's painful moment or from features you happen to like, whether your segments differ in behaviour rather than demographics alone, and whether you can kill your own ideas with criteria. The AI layer separates candidates who sprinkle "add a chatbot" from those who ask what decision the model makes, what happens when it is wrong, and how anyone would know.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Clarify + segment to Pain + alternatives to Solution + AI fit to Metrics + risks" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Clarify + segment</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Pain + alternatives</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Solution + AI fit</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Metrics + risks</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Clarify + segment → Pain + alternatives → Solution + AI fit → Metrics + risks. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

A reliable structure, timed for a 40-minute round:

```
Clarify        3 min   product, platform, goal of the exercise, constraints
Goal & metric  4 min   company goal, north-star and guardrail metrics
Segments       6 min   3-4 behavioural segments, pick one with rationale
Pain points    8 min   journey walk-through, rank pains by frequency x severity
Solutions      10 min  3+ options incl. non-AI; AI only where it earns its place
Prioritise     5 min   impact/effort/confidence + error cost for AI options
Metrics & risk 4 min   success metric, guardrail, eval plan, rollout
```

Segment by behaviour and need, not age bands: for a payments app, "first-time senders anxious about errors", "frequent small-value senders", and "small merchants reconciling receipts" imply different pains and features. Rank pains explicitly — frequency multiplied by severity, discounted by how well current workarounds serve. When proposing AI solutions, state the model's job in one sentence ("extract payee details from a photo of an invoice"), its input, its output, the failure mode, and the human fallback. Prioritisation for AI features must include error cost: a wrong song recommendation and a wrong payment amount are not comparable risks, and saying so scores points.

Close with measurement: primary metric, guardrail, and for AI features an offline eval set plus online acceptance/edit rates before any claim of success.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Product-sense cases score structure under ambiguity: clarify the goal, segment users, find the sharpest pain, compare alternatives including doing nothing, then design — in that order.

**2.** AI product sense adds feasibility and failure thinking: data availability, eval design, latency/cost, human oversight and what happens when the model is wrong in a money context.

**3.** Metrics close the case: north-star, input metrics, guardrails (fraud, complaints, cost) and the experiment that would prove the idea.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical prompt: "Improve our banking app for small merchants." Clarify: goal is retention of merchants who also hold personal accounts; mobile only. Segments: market-stall sellers (cash-heavy, phone-only), online sellers (need reconciliation), service providers (invoice and chase payment). Pick online sellers: highest transaction volume, clearest pain. Journey pains: matching incoming payments to orders (daily, severe), chasing late payers, tax records. Solutions: (1) rule-based auto-matching on amount plus reference text; (2) model-based matching using payer name, timing, and history with a confidence score and one-tap confirm below threshold; (3) AI-drafted payment reminders. Prioritise (2) with (1) as fallback: hypothetical impact — reconciliation time from 40 to 10 minutes weekly for the segment; error cost contained because low-confidence matches require confirmation and every match is reversible. Metrics: weekly reconciled-transaction share, merchant retention at 90 days; guardrails: false-match rate under 0.5%, support contacts per merchant flat. Eval: 500 labelled historical transactions before launch, then acceptance rate of suggested matches.

## Worked numerical: decision arithmetic

Case drill: 'Improve activation for a payments app.' Funnel: 100,000 installs → 62,000 registered → 41,000 KYC complete → 28,000 first transaction → 19,000 monthly active. Biggest absolute leak is install→registration (38,000), but KYC→first-transaction conversion is 68% and registration→KYC 66%.

| Item | Calculation |
|---|---|
| Install→register | 62% |
| Register→KYC | 66% |
| KYC→first txn | 68% |
| First txn→active | 68% |
| Fixing KYC completion +10 pts | 41,000→47,200 KYC; at 68% → +4,216 first txns |

**Formula:** Impact = segment size × conversion lift × downstream conversion. **Result:** Prioritise by absolute user impact, not % alone.

Structured funnel arithmetic in a case separates senior answers from feature brainstorms. Always carry the numbers through downstream steps.

Sensitivity: if KYC drop-off is regulatory (document rejection), UX fixes will not move it — diagnose cause before prescribing design.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Approach | Strength | Weakness |
| --- | --- | --- |
| Feature-first brainstorm | Fast, energetic | No user, no prioritisation logic |
| Segment-then-pain structure | Clear rationale, defensible cuts | Slower start; needs time discipline |
| AI for every pain | Sounds modern | Ignores error cost and simpler rules |
| Rules before models | Cheap, predictable, auditable | Caps out on messy real-world inputs |
| Model with confidence + fallback | Scales, contains errors | Needs eval set and UX for uncertainty |

The key trade-off to voice: depth on one segment versus breadth across many. Interviewers reward an explicit choice with a reason ("I will go deep on online sellers because volume and pain concentrate there; flag me if you want the stall-seller view") over shallow coverage of everything.

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Structure | Clarify→segment→pain→solution→metrics | Visible signposting |
| Quantification | Funnel/market maths attempted | With stated assumptions |
| AI judgement | Feasibility, evals, failure modes | In fintech context |
| Guardrails | Risk/complaint/cost metrics named | Every case |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- **Solutioneering:** opening with features before naming a user or pain.
- **Demographic segments** ("millennials", "Gen Z") with no behavioural difference.
- **No prioritisation:** five solutions, all "important", no criteria or cut.
- **AI as magic:** no input, output, error mode, or eval; "the model will personalise it."
- **Vanity metrics:** downloads or clicks with no retention, revenue, or task-success link.
- **Ignoring the business model:** proposals that cost more per user than the segment is worth.
- **Forgetting trust in finance:** auto-actions on money with no confirmation, undo, or audit trail.
- **Running out of time** before metrics; protect the last four minutes.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: "How would you validate this pain exists?"**
Model answer: triangulate — support-ticket themes, funnel drop-off at the reconciliation step, five merchant interviews, and a concierge test manually matching transactions for ten merchants to measure time saved.

**Q: "Your model is wrong 5% of the time. Acceptable?"**
Model answer: depends on error type and reversibility. False matches that misstate records are costly, so gate by confidence and confirm; measure false-match rate as a guardrail with a pre-agreed ceiling.

**Q: "Engineering says the model takes two quarters. What ships first?"**
Model answer: rule-based matching plus a clean manual-match UX; it captures the clearest cases, generates labelled data, and de-risks the model investment.

**Q: "How do you know this segment is worth it?"**
Model answer: size it — merchants in segment, transactions per month, retention delta needed to cover build and inference cost — with assumptions labelled.

**Q: "What would you measure in the first two weeks?"**
Model answer: suggestion acceptance rate, false-match reports, time-to-reconcile in a sampled diary study, and support contacts; retention is a 90-day read, not a launch metric.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** How do you open a product-sense case?

*Worked solution:* Restate the goal, clarify constraints and success metric, name segments, then state your plan for the answer. Two minutes of framing buys thirty minutes of coherent exploration.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Structure: clarify, goal/metric, segments, pains, solutions, prioritise, measure.
- Segments differ by behaviour and need; pick one and say why.
- Rank pains by frequency × severity, minus workaround quality.
- Every AI idea: job, input, output, error cost, fallback, eval.
- Include a non-AI option; rules often ship first and generate labels.
- Protect final minutes for primary metric, guardrail, and rollout.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- Google re:Work — structured interviewing and hiring research: https://rework.withgoogle.com/
- Amazon — Leadership Principles (primary employer source): https://www.amazon.jobs/content/en/our-workplace/leadership-principles
