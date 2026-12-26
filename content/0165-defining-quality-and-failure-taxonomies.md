---
title: Defining quality and failure taxonomies
group: TRACK B — AI Product Management (core to frontier)
order: 165
---


# Defining quality and failure taxonomies

## Definition
Defining quality means stating, for a specific user and task, what a good output is, what failures matter and how much each matters. A failure taxonomy is the structured catalogue of ways outputs can go wrong — categories with definitions, examples and severity — used to label eval cases, cluster production errors and prioritise fixes. Together they convert "quality feels off" into countable, arguable facts.

## Intuition
A hospital does not track "bad outcomes" as one number; it distinguishes infection, medication error, delayed diagnosis and communication failure, because each has different causes, severity and fixes. AI quality needs the same discipline. Until failures have names, every review meeting relitigates impressions; once they have names and counts, the roadmap writes itself.


## How it works / Formal theory
Start from the task and its stakes. For a support assistant: correctness (factually right), groundedness (supported by retrieved sources), completeness (all parts answered), tone, policy compliance, and action correctness if tools are involved. Each dimension needs a rubric with anchored levels — what a 1, 3 and 5 look like, with examples — because unanchored scales drift between raters and over time.

The taxonomy is built bottom-up from real failures, not invented top-down in a workshop. Sample outputs, label what went wrong in plain language, cluster into categories, then formalise: each category gets a definition, inclusion and exclusion rules, examples and counterexamples, and a severity weight reflecting user harm.

```
quality score = sum over dimensions (weight x dimension score)
harm-weighted failure rate = sum(severity_i x count_i) / total outputs
```

Severity weighting is the PM's key judgement: a wrong refund amount and a slightly stiff tone are both "failures" but must never count equally. Taxonomies also need an "other" bucket whose size you monitor; when "other" exceeds roughly 10% of failures, the taxonomy no longer describes reality and needs revision. Version the taxonomy, because changing categories breaks trend lines — keep mappings from old to new.

Slices matter as much as categories: quality by language, user segment, intent and input difficulty. A taxonomy without slicing hides concentrated harm inside acceptable averages.

## Worked example
Hypothetical: a loan-eligibility assistant's outputs are sampled: 400 responses labelled. Failure clusters: invented policy details 11%, correct policy but missing a required disclosure 8%, arithmetic errors in EMI calculation 6%, tone too casual for a rejection 4%, other 3%. Severity weights: invented policy and missing disclosure are compliance-grade (weight 5), arithmetic weight 3, tone weight 1. Harm-weighted, invented policy dominates despite similar counts. Fixes follow the weighted ranking: retrieval grounding and disclosure templates first, calculator tool second, tone prompt last. Without the taxonomy, the team would have polished tone because it was most visible in demos.

Quality definitions also need an owner and a review rhythm, because they encode policy that changes. When regulation, pricing or product scope shifts, yesterday's rubric silently grades against yesterday's rules, and teams optimise toward compliance with a ghost. Put the quality definition under the same change control as the product spec: versioned, reviewed when policy moves, and communicated to everyone labelling or judging. The taxonomy is a living document or it is a historical artefact; there is no third state.

## Comparisons & trade-offs
| Approach | Signal | Cost | Weakness |
|---|---|---|---|
| Single satisfaction score | Overall trend | Low | No diagnosis, hides severity |
| Dimension rubrics | Where quality is weak | Rubric design, rater training | Drift without anchors |
| Failure taxonomy with counts | What to fix first | Labelling effort | Needs maintenance as product changes |
| Severity-weighted harm rate | Risk-aligned priority | Judgement calls on weights | Weights can be gamed or disputed |

## Failure modes & traps
- **Taxonomy from imagination:** categories invented in a workshop that match no real failure; build from sampled outputs.
- **Overlapping categories:** raters cannot choose consistently, counts become noise. Test with inter-rater agreement.
- **Equal weighting:** cosmetic and compliance failures averaged together.
- **"Other" bucket ignored:** taxonomy silently stops describing the product.
- **No severity or slice view:** concentrated harm to a small segment invisible in the average.
- **Unversioned changes:** category edits break every trend chart and launch comparison.

## Deep dive: the mechanisms that decide quality

Most summaries of defining quality and failure taxonomies stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Quality is multi-dimensional

Correctness, groundedness, tone, safety, latency, and cost trade against each other; a single score hides which dimension moved. Define dimensions explicitly and set floors per dimension, so a gain in fluency cannot silently purchase a loss in safety.

The practical test for quality is multi-dimensional is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Failure taxonomy as shared language

Named failure classes — hallucinated policy, missing disclosure, wrong entity, refusal of valid request — let product, engineering, and risk discuss the same object and prioritise by frequency times severity.

The practical test for failure taxonomy as shared language is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Severity weighting

Not all failures are equal: a formatting slip and a wrong financial figure cannot count identically. Severity tiers with explicit weights make aggregate scores reflect user harm rather than counting convenience.

The practical test for severity weighting is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Taxonomy maintenance

New capabilities create new failure classes; retire classes that no longer occur and split classes that hide distinct causes. A frozen taxonomy slowly becomes a museum of last year's problems.

Operationally, taxonomy maintenance should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Weighting failure-class rates r by severity w produces an aggregate that moves when harm moves — provided the weights are debated explicitly rather than inherited from counting convenience.

$$
\text{Weighted failure score} = \sum_{j} w_j \cdot r_j, \qquad \sum_j w_j = 1
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a support assistant's failures are 6% tone slips (weight 1), 2% incomplete answers (weight 3), and 0.4% wrong refund figures (weight 25). Unweighted failure rate is 8.4%, dominated by tone. Weighted harm per hundred responses = 6 x 1 + 2 x 3 + 0.4 x 25 = 6 + 6 + 10 = 22 units, with wrong figures contributing nearly half. A prompt change that halves tone slips but raises wrong figures to 0.6% improves the unweighted rate to 5.6% while weighted harm rises to 3 + 6 + 15 = 24. Without severity weights, the team ships a change that makes users worse off and celebrates the dashboard.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Defining quality and failure taxonomies flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">User outcome</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Quality</tspan><tspan x="237" dy="15">dimensions</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Failure</tspan><tspan x="402" dy="15">taxonomy</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Scoring rubric</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a quality definition document: dimensions, floors, failure taxonomy with examples, and severity weights with owners. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Failure rate by class | Incidence per class, severity-weighted and raw | Early warning before users or auditors find the problem. |
| Taxonomy coverage | Share of sampled failures fitting an existing class | Early warning before users or auditors find the problem. |
| Severity-weighted score trend | Aggregate harm index over time, by slice | Early warning before users or auditors find the problem. |

The failure to design against first is this: a single aggregate score improves while the most harmful failure class quietly grows. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Two teams dispute whether an output is a failure. Resolution path?**

Answer: It is a taxonomy gap: add the boundary case to the rubric with a ruling and rationale, measure inter-rater agreement on that class, and version the change so scores remain comparable.

**Practice 2. Why set floors per quality dimension?**

Answer: Because aggregates permit forbidden trades. A safety or groundedness floor makes some regressions unshippable regardless of gains elsewhere, which matches how users and regulators actually judge.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether failure rate by class is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit quality is multi-dimensional — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you define quality for a new AI feature?**
A: From task and stakes: dimensions that matter, anchored rubrics with examples, severity weights for failures, and slices where harm could concentrate. Then validate against real outputs.

**Q: How is a failure taxonomy built?**
A: Bottom-up: sample outputs, label failures in plain language, cluster, formalise with definitions and examples, check rater agreement, version it.

**Q: Why severity-weight failures?**
A: Because counts alone mislead: ten tone slips matter less than one invented policy. Weighting aligns the roadmap with user harm and regulatory risk.

**Q: When do you revise the taxonomy?**
A: When "other" grows beyond about 10% of failures, when the product gains new capabilities or users, or when raters consistently disagree on a boundary.

**Q: Quality definition versus eval set — which first?**
A: Definition first, briefly; then the eval set tests whether the definition survives contact with real cases. Iterate both together.

## Cheat sheet
- Quality = dimensions, anchored rubrics, severity weights, slices.
- Build taxonomies bottom-up from sampled real failures.
- Harm-weighted failure rate beats raw counts for prioritisation.
- Monitor the "other" bucket; over ~10% means revise.
- Version the taxonomy; map old categories to new.
- Averages hide concentrated harm; always slice.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
