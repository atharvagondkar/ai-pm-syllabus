---
title: Refresh discipline (eval sets)
group: TRACK B — AI Product Management (core to frontier)
order: 169
---


# Refresh discipline (eval sets)

## Definition
Refresh discipline is the scheduled, owned process of keeping eval assets — golden datasets, rubrics, taxonomies, judge prompts and thresholds — current as the product, users, data, policy and models change. It includes adding cases from new failures, retiring stale ones, re-labelling when policy shifts, and versioning every change so score movements remain interpretable.

## Intuition
An eval set is a map, and the territory keeps moving: new features, new user segments, new slang, new regulations, new model behaviour. A map from last year does not merely become less useful; it becomes actively misleading, because teams navigate confidently by it. Refresh discipline is the unglamorous cartography schedule that keeps the map worth trusting. Nobody celebrates it, which is exactly why it needs an owner and a cadence rather than good intentions.


## How it works / Formal theory
Decay has identifiable sources. Product change: new capabilities have no coverage, retired features still consume cases. Distribution shift: marketing launches, seasonality and language mix alter what representative means. Policy change: yesterday's correct refusal is today's wrong one. Model change: new failure modes appear that the taxonomy has no name for. Each source implies a refresh trigger, and triggers beat calendars alone — though a calendar backstop catches what triggers miss.

A workable cadence: continuous intake of production failures into a candidate pool; weekly or fortnightly triage adding regression cases; monthly review of slice coverage against current traffic; quarterly re-baselining with a frozen trend slice preserved for comparison. Every change is versioned with a changelog: cases added, retired, re-labelled and why.

```
score change = real quality change + dataset change + rubric change
versioning and a frozen slice let you decompose the three
```

Without decomposition, a score drop after a refresh triggers panic or dismissal, both wrong. Report dual scores during transitions: old set and new set in parallel for at least one cycle. Ownership matters: a named eval owner, with refresh work in the roadmap as capacity, not squeezed into spare time. Judge prompts and rubrics refresh too — a judge calibrated against last year's rubric silently grades against a ghost.

Retirement deserves equal care. Cases that test retired behaviour punish correct responses and teach teams to ignore red results. Archive retired cases with reasons; never silently delete, because audit and trend reconstruction may need them.

## Worked example
Hypothetical: a support assistant's golden set is built at launch, then untouched for eight months while the product adds dispute handling, a new language and a policy change on goodwill refunds. Scores sit reassuringly at 90%. A refresh adds 180 cases from recent production, retires 60 stale ones and re-labels 40 under new policy. New score: 81%, with dispute handling at 68%. Dual reporting shows the frozen launch slice still at 89%, proving the drop is coverage honesty, not a sudden regression. The team fixes dispute flows, and the refreshed set becomes the launch gate. The eight months of 90% were the dangerous period: confidence without coverage.

Refresh work also needs protection from a subtle political failure: scores usually drop after an honest refresh, and the team that refreshed gets blamed for the drop. Leadership must pre-commit to interpreting post-refresh baselines as improved measurement, or rational teams will quietly stop refreshing and scores will stay flattering. State this in the eval charter: a refresh that lowers the score has succeeded, and the response is fixing exposed gaps, not interrogating the cartographer.

## Comparisons & trade-offs
| Approach | Currency | Trend comparability | Cost | Risk |
|---|---|---|---|---|
| Never refresh | Decays silently | Perfect, meaningless | Zero | Confident navigation by old map |
| Continuous unversioned edits | High | Destroyed | Low | Score changes uninterpretable |
| Versioned refresh + frozen slice | High | Preserved via dual reporting | Moderate process | Process skipped under deadline pressure |
| Full rebuild periodically | High at rebuild | Broken each time | High, spiky | Knowledge loss between rebuilds |

## Failure modes & traps
- **Refresh without versioning:** scores move and nobody can say why; trust in evals collapses.
- **Only adding, never retiring:** stale cases punish correct new behaviour and inflate set size and run cost.
- **Refreshing cases but not rubrics/judges:** new cases graded by old definitions.
- **No owner:** refresh is everyone's intention and nobody's calendar entry.
- **Refreshing only after incidents:** coverage gaps discovered by users, repeatedly.
- **Breaking the trend slice:** editing the frozen comparison set, losing the ability to decompose score changes.

## Deep dive: the mechanisms that decide quality

Most summaries of refresh discipline) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Why eval sets rot

Production traffic, user behaviour, policies, and the model itself all change; an unrefreshed set gradually measures a world that no longer exists, certifying quality where users no longer are.

Judge why eval sets rot by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Refresh cadence and triggers

Combine scheduled refresh with event triggers: new feature launch, policy change, traffic-mix shift, model migration. Each trigger should add cases for the new reality before scores are quoted about it.

Judge refresh cadence and triggers by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Label revalidation

Correct answers change when policies, prices, and products change. Revalidate labels on a cadence, especially for cases encoding facts, or the set will punish the system for being current.

Operationally, label revalidation should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Comparability across versions

Refreshing breaks naive trend lines. Keep a frozen core for comparability alongside refreshed slices, and report both, so improvement claims survive scrutiny.

The practical test for comparability across versions is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

## Formalism and measurement

A simple staleness index forces the refresh conversation: as the share of cases reflecting today's traffic and policy falls, so does the meaning of every score computed on the set.

$$
\text{Staleness} = 1 - \frac{\text{cases reflecting current traffic and policy}}{\text{total cases}}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a golden set built a year ago has 600 cases. Since then a new product line contributes 25% of traffic with no cases, a policy change invalidates labels on 60 cases, and a language launch adds traffic the set never samples. Staleness is at least 35% by any honest count, yet the dashboard still reports 94% pass with two-decimal confidence. Refreshing — adding 150 cases for the new slices, relabelling the 60, freezing a 300-case core for trend comparability — typically drops the headline score several points. That drop is not a quality regression; it is the measurement becoming true again, and leadership should be briefed to expect it before the refresh, not surprised after.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Refresh discipline) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Monitor drift</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Refresh cases</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Revalidate</tspan><tspan x="402" dy="15">labels</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Version the set</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a refresh calendar with event triggers, frozen-core policy, and label revalidation ownership. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Staleness index | Share of cases not reflecting current traffic or policy | Early warning before users or auditors find the problem. |
| Frozen-core versus refreshed scores | Both reported to separate system change from set change | Early warning before users or auditors find the problem. |
| Label invalidation rate | Cases whose correct answer changed on revalidation | Early warning before users or auditors find the problem. |

The failure to design against first is this: the eval set certifies last year's product while this year's users meet unmeasured failure modes. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Scores drop after a refresh. Did quality regress?**

Answer: Probably measurement improved. Compare frozen-core scores across the boundary: if the core is stable and new slices score lower, you discovered unmeasured weakness, which is the refresh working.

**Practice 2. What triggers an out-of-cycle refresh?**

Answer: Model migration, policy or pricing change, new language or segment launch, or a production incident class absent from the set — anything that changes what correct behaviour means.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether staleness index is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit why eval sets rot — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How often should eval sets refresh?**
A: Continuous failure intake, regular triage into regression cases, monthly slice-coverage review against traffic, quarterly re-baseline — plus trigger-based refresh on product, policy or model changes.

**Q: Score dropped after a refresh. Regression?**
A: Decompose: dual-report old and new sets, check the frozen slice. Usually coverage got honest; treat the new baseline as truth and fix the exposed gaps.

**Q: Who owns refresh?**
A: A named eval owner with roadmap capacity. Shared ownership without a name means decay.

**Q: What gets refreshed besides cases?**
A: Rubrics, taxonomy, judge prompts and calibration, slice definitions and launch thresholds — the whole measurement stack.

**Q: How do you retire a case?**
A: Archive with reason and version, keep it out of scoring, preserve for audit. Never silently delete.

## Cheat sheet
- Eval assets decay with product, distribution, policy and model change.
- Triggers plus calendar backstop; named owner with real capacity.
- Version everything; changelog cases added, retired, re-labelled.
- Frozen trend slice plus dual reporting decomposes score changes.
- Retire stale cases deliberately; archive, do not delete.
- Refresh rubrics and judges alongside cases.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
