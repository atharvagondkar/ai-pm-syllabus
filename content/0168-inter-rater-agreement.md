---
title: Inter-rater agreement
group: TRACK B — AI Product Management (core to frontier)
order: 168
---


# Inter-rater agreement

## Definition
Inter-rater agreement measures how consistently independent human labellers assign the same labels to the same items. It tells you whether your rubric and taxonomy describe something real and communicable, or whether labels are one rater's opinion. Common measures: raw percent agreement, Cohen's kappa for two raters, Fleiss' kappa for many, and Krippendorff's alpha for varied data types and missing labels.

## Intuition
If two referees watching the same match cannot agree on what counts as a foul, the problem is the rulebook, not the referees — and any league table built on their calls is fiction. Agreement statistics are how you find out whether your quality rubric is a rulebook or a Rorschach test, before you build launch decisions on it.


## How it works / Formal theory
Raw agreement overstates reliability when one label dominates: if 90% of outputs are "acceptable", two lazy raters agree 82% by chance alone. Kappa corrects for chance agreement:

```
kappa = (observed agreement - chance agreement) / (1 - chance agreement)
kappa 1.0 = perfect, 0 = chance-level
rough convention only (bands are context-dependent, not universal thresholds): <0.4 poor, 0.4-0.6 moderate, 0.6-0.8 substantial, >0.8 strong
```

The guide is convention, not law; what matters is fitness for the decision. Launch gating on a rubric with kappa 0.35 is coin-flipping with extra steps. Diagnose disagreement before averaging it away: read the disagreed items. Patterns reveal rubric gaps (undefined boundary), taxonomy overlap (two categories fit), rater drift (one rater systematically harsher), or genuinely ambiguous items that need an adjudication rule.

Process: train raters on anchored examples, double-label a sample (10-20% is common), compute agreement per category — overall kappa hides one broken category — adjudicate disagreements into rubric clarifications, and re-measure. For model judges, the same logic applies: judge-human agreement is the calibration target, and human-human agreement is its ceiling; a judge cannot meaningfully agree with humans more than humans agree with each other.

## Worked example
Hypothetical: two raters label 200 assistant responses as acceptable or failure. They agree on 170 (85%). But 80% of items are acceptable, so chance agreement is about 0.8^2 + 0.2^2 = 68%. Kappa = (0.85 - 0.68) / (1 - 0.68) = 0.53 — moderate, not the strong reliability 85% suggested. Reviewing the 30 disagreements shows most involve "missing disclosure" cases one rater counts as failure and the other as acceptable. The rubric is clarified: missing required disclosure is always failure. Re-labelling a fresh sample gives kappa 0.78. The fix was a sentence in the rubric, found only because agreement was measured honestly.

Agreement should also be tracked over time, not measured once at programme launch. Raters drift, rubrics get informal amendments in chat threads, and new raters absorb local habits. A monthly agreement sample — a fixed set of items re-labelled blind — catches drift while it is still a training conversation rather than a data-quality incident. Plot agreement per category on the same dashboard as quality itself; when the instrument wobbles, every number downstream wobbles with it, and the team should see that connection routinely.

## Comparisons & trade-offs
| Measure | Handles | Strength | Weakness |
|---|---|---|---|
| Percent agreement | Any | Intuitive | Inflated by dominant labels |
| Cohen's kappa | Two raters, categorical | Chance-corrected | Sensitive to prevalence |
| Fleiss' kappa | Many raters | Chance-corrected | Assumes same raters per item |
| Krippendorff's alpha | Many raters, missing data, ordinal | Most general | Less intuitive to stakeholders |
| Per-category agreement | Diagnosis | Finds broken categories | Needs enough items per category |

## Failure modes & traps
- **Reporting raw agreement only:** 90% agreement that is mostly chance.
- **Overall kappa hiding a broken category:** one label nobody can apply consistently.
- **Blaming raters for rubric gaps:** disagreement is usually a definition problem; read the items.
- **Adjudicating without updating the rubric:** same disagreement returns next batch.
- **Chasing kappa by collapsing categories:** merging labels raises agreement and destroys diagnostic value.
- **Expecting judge-human agreement above human-human:** the ceiling is set by your own rubric clarity.

## Deep dive: the mechanisms that decide quality

Most summaries of inter-rater agreement stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Chance correction

Raw agreement flatters reliability when one label dominates; kappa and alpha correct for chance so the number reflects shared judgement rather than shared base rates.

Judge chance correction by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Per-category diagnosis

Overall agreement hides the one broken category. Per-class agreement, plus reading disagreed items, locates whether the problem is rubric ambiguity, taxonomy overlap, or rater drift.

Operationally, per-category diagnosis should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Adjudication into rubric change

Disagreements are data about the rubric. Each adjudication should produce a clarification, an anchored example, or a taxonomy change — otherwise the same disagreement recurs every batch.

Operationally, adjudication into rubric change should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Ceiling for automated judges

Human-human agreement caps meaningful judge-human agreement. A judge cannot be more right than the rubric is clear, which makes agreement work a prerequisite for judge calibration.

Operationally, ceiling for automated judges should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Cohen's kappa: observed agreement p_o corrected by chance agreement p_e. The formula is simple; the discipline is computing it per category and acting on what disagreements reveal.

$$
\kappa = \frac{p_o - p_e}{1 - p_e}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: two raters agree on 170 of 200 responses, 85% raw agreement, but 80% of items are acceptable so chance agreement is 0.8^2 + 0.2^2 = 0.68. Kappa = (0.85 - 0.68) / (1 - 0.68) = 0.53 — moderate reliability wearing the costume of strong reliability. Reading the 30 disagreements shows most involve missing disclosures; clarifying that missing required disclosure is always a failure lifts kappa on a fresh sample to 0.78. Note the sequence: measure, read disagreements, fix the rubric, re-measure. Teams that skip the reading step and merely retrain raters are treating a definition problem as a people problem.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Inter-rater agreement flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Raters label</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Agreement</tspan><tspan x="237" dy="15">measured</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Disagreements</tspan><tspan x="402" dy="15">read</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Rubric</tspan><tspan x="567" dy="15">clarified</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is an agreement report: per-class kappa, disagreement examples, rubric changes made, and re-measurement results. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Kappa or alpha overall and per class | Chance-corrected agreement, segmented by category | Early warning before users or auditors find the problem. |
| Adjudication rate | Share of items needing a third ruling | Early warning before users or auditors find the problem. |
| Agreement drift | Monthly re-labelling of a fixed blind sample | Early warning before users or auditors find the problem. |

The failure to design against first is this: launch decisions rest on labels whose rubric nobody can apply consistently, so the metric is noise with decimals. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Kappa is 0.45 but raw agreement is 88%. Which do you report to leadership?**

Answer: Both, with the explanation: dominant labels inflate raw agreement, kappa shows the rubric needs work before labels can gate decisions. Then show the disagreement analysis and the fix.

**Practice 2. Can an LLM judge exceed human-human agreement usefully?**

Answer: It can exceed it numerically by learning one rater's habits, but that is overfitting to a person, not exceeding the rubric's clarity. Judge-human agreement should be interpreted against the human-human ceiling.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether kappa or alpha overall and per class is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit chance correction — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Why not just percent agreement?**
A: Dominant labels inflate it; kappa corrects for chance. With 80% acceptable, 85% raw agreement is kappa 0.53 — moderate, a very different conclusion.

**Q: Kappa is 0.45. What do you do?**
A: Read disagreed items, find whether it is rubric ambiguity, category overlap or rater drift, clarify with anchored examples, retrain, re-measure per category.

**Q: What kappa do you need to ship decisions on labels?**
A: Depends on stakes; substantial (0.6+) for launch gating is a reasonable bar, higher for safety labels. Below that, fix the rubric before trusting the metric.

**Q: How does agreement relate to LLM judges?**
A: Human-human agreement is the ceiling; calibrate judge-human agreement against it, per category, and investigate where the judge diverges systematically.

**Q: Raters disagree because items are genuinely ambiguous. Then?**
A: Add an adjudication rule or an explicit "borderline" label with defined handling; do not force false precision into the data.

## Cheat sheet
- Agreement measures whether the rubric is a rulebook or an opinion.
- Kappa corrects for chance: (observed - chance) / (1 - chance).
- Read disagreed items; disagreement usually indicts definitions.
- Report per category; overall figures hide broken labels.
- Human-human agreement caps meaningful judge-human agreement.
- Clarify rubric, retrain, re-measure — in that loop.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
