---
title: Sourcing from production
group: TRACK B — AI Product Management (core to frontier)
order: 167
---


# Sourcing from production

## Definition
Sourcing from production means building and refreshing eval datasets, failure taxonomies and training signals from real usage: sampled conversations, tool traces, user feedback, support tickets and incident reviews — with privacy controls. It is the discipline that keeps evaluation honest about the distribution users actually present, as opposed to the distribution the team imagines.

## Intuition
A restaurant that only tastes its own test kitchen food drifts from what customers eat. Production sourcing is tasting what actually leaves the pass, every day, including the dishes sent back. Your imagined user writes clean, complete, polite queries; your real user pastes screenshots, mixes languages, omits the crucial detail and asks three things at once.


## How it works / Formal theory
The pipeline: capture (logs of inputs, outputs, traces, outcomes, feedback), sample (stratified by intent, language, segment, outcome — including successes, not only failures), de-identify (strip personal data, secrets, identifiers before human review), label (against the failure taxonomy and rubrics), and route into golden sets, regression suites or fix backlogs.

Sampling design decides what you learn. Pure random sampling mirrors volume and drowns rare-but-critical slices; pure failure sampling teaches only pathology. A practical mix: majority stratified-random for representative measurement, deliberate oversampling of high-stakes intents, new features, low-confidence outputs and explicit negative feedback.

```
weekly sourcing mix (illustrative):
60% stratified random by intent/language
20% low-confidence or escalated cases
10% explicit negative feedback
10% new-feature / new-segment traffic
```

Privacy and consent are design constraints, not afterthoughts: minimise what is captured, redact before labelling, restrict access, set retention, honour deletion requests, and check that terms and regulation permit the use. In finance and health this gates the whole pipeline; synthetic or consented data may be required for some slices.

Production sourcing also closes the loop on fixes: a failure found in production becomes a regression case, the fix is verified against it, and the case stays in the suite so the failure cannot quietly return with the next model change.

## Worked example
Hypothetical: a team believes its assistant mainly answers balance and card questions, based on launch research. Production sampling shows 34% of traffic is actually dispute-related, 18% arrives in mixed Hindi-English, and 9% includes pasted third-party messages containing injection attempts. The golden set, built from imagined usage, covered none of these proportionally. Rebuilding strata from production reality drops measured quality from 91% to 83% — the system did not get worse; the measurement got honest. Roadmap reorders toward disputes and language handling, where users actually are.

One further discipline: preserve the context around sourced cases, not just the final exchange. A failure often only makes sense with the preceding turns, the retrieved documents, the tool results and the account state at that moment. Stripping context for convenience produces eval cases that cannot reproduce the failure, and fixes verified against them prove nothing. Capture the full episode under the same privacy controls, so a sourced case can be replayed faithfully in the eval environment.

## Comparisons & trade-offs
| Source | Realism | Bias risk | Privacy burden | Best for |
|---|---|---|---|---|
| Production logs | Highest | Survivorship: only users who tried | High; redaction required | Representative evals, failure discovery |
| Support tickets | High for pain points | Skews to failures and complainers | Medium | Edge cases |
| Synthetic generation | Controllable coverage | Reflects generator's imagination | Low | Adversarial, rare cases, augmentation |
| Expert-written cases | Domain-accurate | Expert blind spots | Low | Policy, compliance checks |
| User studies | Deep context | Small n, Hawthorne effect | Consent-based | Understanding, not measurement |

## Failure modes & traps
- **Failure-only sampling:** no base rate, so you cannot tell whether failures are 1% or 30% of traffic.
- **Privacy shortcuts:** raw conversations with personal data circulating for labelling; a breach waiting for a date.
- **Feedback literalism:** thumbs-down treated as ground truth without reading the case; feedback is a sampling signal, not a label.
- **Distribution lag:** sourcing from last year's usage while marketing just launched a new segment.
- **Leakage into training:** production eval cases fine-tuned on, then "improvement" measured on memorised cases.
- **No route to action:** samples collected, dashboards built, nothing becomes a regression case or a fix.

## Deep dive: the mechanisms that decide quality

Most summaries of sourcing from production stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Sampling strategy

Sample where learning is: failures, escalations, low-confidence outputs, and new traffic patterns, plus a random baseline slice to keep rates honest. Pure random sampling wastes labelling on cases you already understand.

Operationally, sampling strategy should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Privacy and consent in sourcing

Production data carries personal information; sourcing pipelines need redaction, access control, retention limits, and a lawful basis. Build these in from the start — retrofitting privacy onto a beloved dataset is painful and sometimes impossible.

Judge privacy and consent in sourcing by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Labelling production cases

Production cases arrive without ground truth; labelling needs the same rubric discipline as any annotation, with adjudication for ambiguous cases. The label is a product decision about correct behaviour, not a clerical act.

Operationally, labelling production cases should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Closing the loop visibly

Sourced cases should change something: a prompt, a guardrail, a routing rule, a roadmap priority. Track conversion from sourced failure to shipped fix, or sourcing becomes archival rather than improvement.

Judge closing the loop visibly by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Sourcing efficiency is measured in decisions changed per labelling hour, which is why failure-biased sampling beats random sampling once baseline rates are known.

$$
\text{Learning yield} = \frac{\text{new failure classes or fixes}}{\text{cases labelled}}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: labelling 1,000 random production conversations at 94% success yields about 60 failures, most from two known classes. Labelling 1,000 cases sampled from escalations, negative feedback, and low-confidence outputs yields perhaps 620 failures spanning nine classes, three previously unseen. Same labelling budget, roughly ten times the failure yield and the discovery of new classes — provided a small random slice is retained to estimate true rates, because failure-biased samples cannot tell you prevalence. Mature sourcing runs both: biased sampling for discovery, random sampling for measurement, and never confuses the two.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Sourcing from production flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Production</tspan><tspan x="72" dy="15">traces</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Sample failures</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Label and</tspan><tspan x="402" dy="15">cluster</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Add to eval set</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a production-sourcing pipeline: sampling rules, redaction, labelling workflow, and failure-to-fix tracking. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Sourcing yield | New failure classes or fixes per hundred labelled cases | Early warning before users or auditors find the problem. |
| Time to eval inclusion | Days from production failure to golden-set case | Early warning before users or auditors find the problem. |
| Redaction audit pass rate | Sampled sourced cases passing privacy checks | Early warning before users or auditors find the problem. |

The failure to design against first is this: sourced production data leaks personal information into datasets, prompts, or vendor systems without controls. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Why keep a random slice if failure-biased sampling yields more?**

Answer: Prevalence estimation. Biased samples discover what can go wrong; only representative samples say how often. Decisions need both numbers.

**Practice 2. A sourced case contains sensitive personal data essential to the failure. Keep it?**

Answer: Keep the failure, transform the data: redact or synthesise an equivalent case preserving the failure mechanism, under access control and retention limits. Never let dataset convenience override privacy obligations.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether sourcing yield is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit sampling strategy — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you sample production for evals?**
A: Stratified random by intent, language and segment for base rates, plus oversamples of high-stakes, low-confidence, escalated and negatively-rated cases. Report strata separately.

**Q: Privacy controls before labelling?**
A: Capture minimisation, automated redaction of identifiers and secrets, access control, retention limits, deletion honouring, and legal basis checked per use.

**Q: Production data versus synthetic?**
A: Production for realism and base rates; synthetic for coverage of rare, dangerous or private cases. Validate synthetic cases against real failure patterns.

**Q: Measured quality dropped after re-sourcing. Did the product regress?**
A: Probably measurement got honest. Re-baseline, explain the distribution change, and judge future changes against the new set.

**Q: How does a production failure become permanent protection?**
A: It becomes a labelled regression case in the suite, the fix is verified against it, and it stays as a must-pass gate for future model and prompt changes.

## Cheat sheet
- Real usage distribution beats imagined usage every time.
- Stratified sampling for base rates; oversample high-stakes and failure signals.
- Redact and govern before humans label; privacy gates the pipeline.
- Feedback is a sampling signal, not a ground-truth label.
- Every production failure becomes a regression case.
- Re-sourcing may lower scores; that is honesty, not regression.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
