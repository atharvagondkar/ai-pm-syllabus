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

```text
RICE = (Reach x Impact x Confidence) / Effort
Execution case: diagnose metric move -> segment -> cause -> action
```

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

## Worked example (hypothetical)

Hypothetical: you have one squad for a quarter and three candidates. (A) AI dispute-evidence summariser for operations: reach 40,000 cases/quarter, saves 6 minutes each, confidence 70% from a pilot, effort 2 person-months. (B) Onboarding document-check improvement: reach 120,000 applicants, completion +2 points expected, confidence 50%, effort 3 person-months. (C) Merchant dashboard redesign: reach 8,000 merchants, impact unclear, confidence 30%, effort 4 person-months.

Rough value maths, labelled hypothetical: A saves 40,000 × 6 min = 4,000 hours/quarter at 70% confidence. B yields 2,400 extra completed onboardings/quarter at 50% confidence. If an operations hour costs 25 and a completed onboarding is worth 60 in expected margin, A ≈ 70,000 expected value, B ≈ 72,000 — close. Tie-break on risk and sequencing: A has a pilot and an eval set, ships in half the time, and frees operations capacity; B depends on a vendor model update. Sequence A first, run B's discovery and eval build in parallel with remaining capacity, defer C with a written rationale to its stakeholder. That sequencing story is the answer, not the arithmetic alone.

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

## Failure modes & traps

- **Ranking without criteria,** or inventing criteria after choosing favourites.
- **False precision:** scores to two decimal places built on guessed inputs; use ranges and sensitivity.
- **Ignoring dependencies** — the top item blocks on another team's quarter.
- **No cut line:** everything is priority one; capacity maths absent.
- **Metric-drop panic:** proposing fixes before segmenting and checking instrumentation.
- **Stakeholder amnesia:** no plan for telling the team whose feature lost.
- **AI readiness blindness:** ranking a model feature first with no eval set, no fallback, no error-cost estimate.
- **Date-first thinking:** committing to a launch date before scope and risk are priced.

## Interview follow-ups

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

## Cheat sheet

- Criteria first, ranking second; show capacity maths and the cut line.
- RICE = (Reach × Impact × Confidence) / Effort; add error cost and eval readiness for AI.
- Metric drop: instrumentation, segmentation, external events, then hypotheses.
- Sequence by dependency and reversibility; negotiate scope before dates.
- Name opportunity cost in the stakeholder's own metric.
- Pay for platform/eval options deliberately, with a kill criterion.
