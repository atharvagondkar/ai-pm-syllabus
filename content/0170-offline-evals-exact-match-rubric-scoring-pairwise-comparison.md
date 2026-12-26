---
title: Offline evals (exact match, rubric scoring, pairwise comparison)
group: TRACK B — AI Product Management (core to frontier)
order: 170
---


# Offline evals (exact match, rubric scoring, pairwise comparison)

## Definition
Offline evals measure system quality on fixed datasets before or outside production traffic. Three core scoring methods: exact match (output equals a reference, possibly after normalisation), rubric scoring (a human or model grades against defined criteria and levels), and pairwise comparison (a judge picks the better of two outputs, aggregated into win rates or ratings). Each answers a different question, and choosing wrongly manufactures misleading precision.

## Intuition
Exact match is a spelling test: unambiguous, narrow. Rubric scoring is a driving test: criteria, levels, examiner judgement. Pairwise comparison is a taste test between two recipes: easy to judge relatively, silent on whether either is actually good. A mature eval programme uses all three where each fits, the way a school uses spelling tests, driving tests and rankings for different purposes.


## How it works / Formal theory
Exact match suits determinate outputs: extracted fields, classifications, tool calls with canonical arguments, code that must pass tests. Normalise before comparing — whitespace, case, number formats, date formats — and consider semantic equivalence where formats legitimately vary. Its virtue is zero judge cost and perfect reproducibility; its vice is punishing correct answers in unexpected clothing, so it under-measures open-ended quality.

Rubric scoring suits judgement tasks. Quality hinges on rubric design: dimensions, anchored levels with examples, and severity rules. Scores can be absolute (1-5 per dimension) enabling thresholds and trend tracking, at the cost of rater or judge calibration work.

Pairwise comparison suits relative decisions — model A versus B, prompt v1 versus v2 — because judges compare more reliably than they score absolutely. Aggregate wins into win rates with confidence intervals, or fit Elo/Bradley-Terry ratings for many contenders. Control position bias by swapping order and averaging; a judge that prefers the first or longer answer will otherwise decide your roadmap.

```
win rate 54% on n=200 pairs: SE ~ 3.5 points (binomial approx., independent pairs) -> not yet a decision
win rate 58% on n=400 pairs: SE ~ 2.5 points -> probably real
```

Offline evals share limits: fixed datasets age, judges have biases, and none of it measures real user outcomes. They gate and compare; online metrics confirm.

## Worked example
Hypothetical: choosing between two models for a summarisation feature. Exact match is useless — many good summaries exist. Rubric scoring on 300 cases: model A averages 4.1, model B 4.0 on faithfulness, but raters disagree on what 4 versus 5 means, so the gap is within noise. Pairwise: judges prefer A in 57% of 400 comparisons, order-swapped, with faithfulness cited most often; A also costs 20% less. Decision: ship A, keep rubric scoring for absolute threshold monitoring in production sampling, because pairwise alone would not notice both models degrading together after a data change. Each method covered the others' blind spot.

A practical sequencing helps teams new to offline evals: begin with property checks and exact match where outputs are determinate, because they are cheap and unambiguous; add rubric scoring for the judgement dimensions users feel; introduce pairwise when a genuine model or prompt decision arrives. Building all three at once, before knowing which decisions they serve, produces infrastructure in search of a purpose. Each method should enter the programme attached to a named decision it will inform.

## Comparisons & trade-offs
| Method | Best for | Cost | Bias/failure |
|---|---|---|---|
| Exact match | Extraction, classification, tool args | Near zero | Punishes valid variation |
| Rubric scoring | Absolute quality, thresholds, trends | Rater/judge calibration | Scale drift, anchoring failures |
| Pairwise comparison | A/B model and prompt choices | Judge calls x pairs | Position/length bias, no absolute bar |
| Property checks | Must/must-not constraints | Rule writing | Only checks what you listed |

## Failure modes & traps
- **Exact match on open-ended tasks:** measuring phrasing conformity, calling it quality.
- **Unanchored rubrics:** 1-5 scales with no examples drift between raters and months.
- **Pairwise without order swapping:** position bias decides the winner.
- **Win rate without interval:** 52% on 100 pairs treated as a verdict.
- **Relative-only monitoring:** pairwise champion degrading in absolute terms, unnoticed.
- **Judge = contestant:** a model judging its own outputs, with self-preference unexamined.

## Deep dive: the mechanisms that decide quality

Most summaries of offline evals (exact match, rubric scoring, pairwise comparison) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Exact match and programmatic checks

Where correctness is mechanically definable — extracted fields, tool arguments, format, citations present — deterministic checks are cheap, unambiguous, and scalable. This method has its own companion deep dive.

Judge exact match and programmatic checks by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Rubric scoring

Where quality is judgement — helpfulness, tone, completeness — anchored rubrics with exemplars convert opinion into repeatable scores, applied by humans or calibrated judges. Covered in its own companion page.

The practical test for rubric scoring is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Pairwise comparison

Asking which of two outputs is better is easier and more reliable than absolute scoring for subjective quality, and directly matches ship-or-not decisions between variants. Covered in its own companion page.

Operationally, pairwise comparison should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Matching method to decision

The right question is not which method is best but which decision it informs: regression detection, variant selection, launch gating, or diagnosis. Method choice follows decision type, stakes, and scoring budget.

The practical test for matching method to decision is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

## Formalism and measurement

Every offline score carries sampling uncertainty; reporting the margin alongside the score prevents teams from chasing noise between variants.

$$
\text{Standard error of pass rate} = \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: variant A passes 87% and variant B passes 89% on 300 cases. Standard error near p = 0.88 is sqrt(0.88 x 0.12 / 300) = 1.9 points, so the 2-point gap is well within noise for independent samples. Paired comparison on the same cases sharpens the estimate — count cases where A and B disagree and test that asymmetry — and often shows the apparent winner is a coin flip. The product consequence: either enlarge the set, use paired analysis, or admit the variants are indistinguishable on quality and decide on cost, latency, or risk. Shipping B on a noise margin, then attributing next week's movement to B, is how eval programmes lose credibility.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Offline evals (exact match, rubric scoring, pairwise comparison) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Cases defined</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Score outputs</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Compare</tspan><tspan x="402" dy="15">variants</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Decide with</tspan><tspan x="567" dy="15">margins</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is an offline eval plan mapping each method — exact, rubric, pairwise — to its decisions, sets, and margins. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Score margins | Confidence intervals reported with every headline score | Early warning before users or auditors find the problem. |
| Method-decision fit | Each eval mapped to the decision it informs | Early warning before users or auditors find the problem. |
| Scoring cost per run | Human, judge, and compute cost per evaluation cycle | Early warning before users or auditors find the problem. |

The failure to design against first is this: variant decisions are made on differences smaller than sampling noise, and the programme's credibility erodes. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. When is exact match the wrong tool despite being cheap?**

Answer: When many correct answers exist in different words, or when surface match hides semantic error. Use it for structured extraction and format; use rubric or pairwise methods for judgement quality.

**Practice 2. A/B variants differ by 1 point on 200 cases. Ship the winner?**

Answer: Not on that evidence. Use paired analysis, enlarge the set, or decide on secondary criteria while stating quality is indistinguishable at current resolution.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether score margins is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit exact match and programmatic checks — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Which scoring method for which task?**
A: Exact match for determinate outputs, rubric for absolute quality and thresholds, pairwise for relative model/prompt decisions. Most programmes need all three.

**Q: Why do judges prefer pairwise?**
A: Comparison is an easier judgement than absolute scoring, so agreement and consistency rise. The cost is losing the absolute bar.

**Q: How do you control pairwise bias?**
A: Swap presentation order, blind model identity, watch length correlation, use enough pairs for the interval to exclude 50% before deciding.

**Q: Rubric scores drift upward over time. Why?**
A: Rater leniency, judge prompt changes, or genuinely better outputs. Anchored examples, calibration sets and frozen reference outputs separate the causes.

**Q: Offline evals say ship; what else before launch?**
A: Slice and harm checks, cost/latency verification, shadow or canary exposure, online metrics and rollback triggers. Offline gates, online confirms.

## Companion deep dives

This topic bundles distinct mechanisms that each merit separate treatment:

- [Exact match and programmatic evals](0170a-exact-match-and-programmatic-evals.html)
- [Rubric scoring evals](0170b-rubric-scoring-evals.html)
- [Pairwise comparison evals](0170c-pairwise-comparison-evals.html)

## Cheat sheet
- Exact match: determinate outputs, normalised, zero judge cost.
- Rubric: absolute quality and thresholds; anchors prevent drift.
- Pairwise: relative decisions; swap order, report intervals.
- 54% wins on 200 pairs is not yet a decision.
- Relative methods cannot detect joint degradation; keep an absolute bar.
- Offline evals gate and compare; online metrics confirm.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
