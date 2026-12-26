---
title: Exact match and programmatic evals
group: TRACK B — AI Product Management (core to frontier)
order: 170.1
---

# Exact match and programmatic evals

## Definition

Exact match and programmatic evaluation score outputs with deterministic checks: extracted fields equal expected values, tool arguments match schema and intent, citations exist and resolve, formats validate, calculations recompute. These checks are the cheapest, fastest, most reproducible layer of any eval programme, and they should run on every change. Their limitation is equally clear: they measure only what can be mechanically specified, and surface equality is neither necessary nor sufficient for semantic correctness in open-ended generation. The craft is knowing which quality claims are mechanical — and therefore must be checked mechanically — and refusing to let convenient checks substitute for judgement where judgement is required.

## Deep dive: the mechanisms that decide quality

Most summaries of exact match and programmatic evals stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### What exact match measures well

Structured extraction, classification labels, tool-call arguments, identifiers, dates, amounts, and format compliance. Where a canonical answer exists, exactness is the right standard and partial credit needs explicit justification.

The practical test for what exact match measures well is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Normalisation and equivalence

Case, whitespace, date formats, currency representation, and synonym equivalence must be normalised before comparison, or the metric punishes correct answers and rewards formatting luck.

The practical test for normalisation and equivalence is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Programmatic semantic checks

Beyond string equality: recompute figures, verify citations support claims, check policy rules, validate against systems of record. These checks encode domain truth in code.

The practical test for programmatic semantic checks is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Coverage honesty

Report what fraction of quality the checks cover. A suite that is 100% programmatic on a judgement task measures the measurable and ignores the important.

Operationally, coverage honesty should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Per-field accuracy compounds into per-record accuracy; a form with twelve fields at 98% each yields only about 78% fully correct records, which is the number downstream processes experience.

$$
\text{Field accuracy} = \frac{\text{fields exactly correct after normalisation}}{\text{total fields}}, \qquad \text{record accuracy} = \prod_{\text{fields}} a_f \text{ (approx.)}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: an invoice-extraction feature reports 97.5% field accuracy across ten fields. Fully correct invoices are roughly 0.975^10 = 77.6%, so nearly a quarter need human correction — matching operations' complaint that the feature 'always needs checking'. Field-level analysis shows amount and tax fields at 93% while others exceed 99%; targeted fixes there lift record accuracy above 90%. Exact-match evaluation, decomposed by field, located the problem precisely because it is mechanical. The same decomposition instinct — which component, which slice — generalises to every eval method.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Exact match and programmatic evals flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Output produced</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Checks run</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Pass or fail</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Field accuracy</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a programmatic check suite: normalisation rules, field-level reporting, semantic validators, and coverage statement. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Field and record accuracy | Exact correctness per field and per complete record | Early warning before users or auditors find the problem. |
| Check coverage | Share of quality claims covered by programmatic checks | Early warning before users or auditors find the problem. |
| False failure rate | Correct outputs failed by normalisation gaps | Early warning before users or auditors find the problem. |

The failure to design against first is this: exact-match scores look excellent while semantic quality — the part users judge — goes unmeasured. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Exact match is 99% but users complain about answers. Explanation?**

Answer: The checks cover format and extraction while complaints concern reasoning, completeness, or tone. Coverage honesty would have flagged the gap; add rubric or pairwise evaluation for judgement dimensions.

**Practice 2. Why normalise before comparing?**

Answer: To measure correctness rather than formatting coincidence. Unnormalised exact match creates false failures that erode trust in the suite and hide real regressions in noise.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether field and record accuracy is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit what exact match measures well — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Failure modes and traps

- Normalisation gaps failing correct answers and training teams to ignore red.
- Partial-credit rules invented ad hoc, making scores incomparable over time.
- Programmatic checks substituting for judgement evaluation on open-ended tasks.
- Checks encoding outdated business rules, punishing correct new behaviour.

The common thread is that each failure is detectable before it is expensive, provided the metrics above are actually watched by a named owner. Treat this list as a pre-mortem checklist at design review: for every item, point to the control, the signal, and the response — or record the residual risk explicitly at the right authority level.

## Interview questions and model answers

**Q: Exact match versus rubric scoring: decision rule?**
A: If a canonical answer or mechanical validator exists, exact and programmatic checks win on cost and reproducibility. If quality is judgement among many acceptable outputs, rubric or pairwise methods are required.

**Q: How do you handle multiple correct formats?**
A: Normalisation and equivalence classes defined explicitly, tested with examples, and versioned — so equivalence is policy, not accident.

## Cheat sheet

- What exact match measures well: Structured extraction, classification labels, tool-call arguments, identifiers, dates, amounts, and format compliance.
- Normalisation and equivalence: Case, whitespace, date formats, currency representation, and synonym equivalence must be normalised before comparison, or the metric punishes correct answers and rewards formatting luck.
- Programmatic semantic checks: Beyond string equality: recompute figures, verify citations support claims, check policy rules, validate against systems of record.
- Coverage honesty: Report what fraction of quality the checks cover.
- Measure against the simpler baseline; complexity must earn its cost.
- Bound the downside in code and process, not in intentions.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
