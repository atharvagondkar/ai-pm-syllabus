---
title: Why evals are now a core PM skill
group: TRACK B — AI Product Management (core to frontier)
order: 164
---


# Why evals are now a core PM skill

## Definition
Evals are systematic measurements of AI system quality: curated test sets, scoring rubrics, human and model judges, and production quality monitoring, used to decide what to build, whether a change helped, and whether to ship. They are now a core PM skill because AI products are probabilistic: behaviour cannot be fully specified in advance, so defining and measuring "good" becomes the product definition itself.

## Intuition
Traditional software PMs write requirements and engineering verifies them deterministically: the button either works or it does not. An AI feature is more like hiring and training a team member whose judgement you shape but never fully script. Evals are the performance-management system: what good looks like, how you sample the work, how you know training helped. A PM who cannot run that system is managing by anecdote.


## How it works / Formal theory
The shift has four causes. First, specification moved: prompts and models do not encode behaviour the way code does, so the eval set is the closest thing to a spec — it says what quality means on cases that matter. Second, change is constant and risky: model swaps, prompt edits and retrieval changes can improve one slice and regress another silently; only regression evals catch this before users do. Third, demos lie: a feature that dazzles on ten hand-picked examples can fail on the long tail of real inputs, and evals are how you see the tail before launch. Fourth, trade-offs are quantitative: quality versus cost versus latency decisions need numbers per segment, not opinions.

The PM's specific contribution is not writing judge code; it is defining quality. What counts as a failure for this user and task? Which slices matter (new users, regional languages, high-value accounts)? What threshold blocks launch? Those are product decisions that engineers cannot make alone, and if the PM does not make them, they get made by default — by whatever the benchmark or the loudest stakeholder rewards.

```
PM owns:  quality definition, slices, thresholds, launch call
Eng owns: eval infrastructure, judges, pipelines
Shared:   error analysis, failure taxonomy, fix prioritisation
```

Career-wise, eval fluency is also a differentiator: it signals you can ship probabilistic products responsibly, which is precisely what hiring managers for AI PM roles probe. The skill stack is learnable: failure taxonomies, golden datasets, judge calibration, error analysis and online metrics — the topics that follow in this syllabus.

## Worked example
Hypothetical: a team swaps to a cheaper model for a support assistant. Demo conversations look identical; the PM without evals ships and saves 30% on inference. The PM with evals runs 600 golden cases first: overall quality drops 1 point, but refund-related answers drop 9 points and Hindi-language quality drops 12. Decision: route refund and Hindi traffic to the stronger model, cheap model elsewhere — capturing most of the saving without the hidden regressions. Same model swap, opposite outcomes, decided entirely by measurement the PM insisted on.

## Comparisons & trade-offs
| Practice | Traditional PM | AI PM with evals | AI PM without |
|---|---|---|---|
| Spec | Requirements doc | Eval set plus rubric as living spec | Prompt tweaks and hope |
| Change safety | QA pass/fail | Regression suites per slice | Users find regressions |
| Launch call | Feature complete | Thresholds on quality, harm, cost | Demo looked good |
| Prioritisation | Roadmap opinion | Largest failure cluster first | Loudest anecdote first |
| Vendor/model choice | Feature checklist | Bake-off on own eval set | Benchmark marketing |

## Failure modes & traps
- **Evals as engineering's problem:** quality definition defaults to generic benchmarks that do not reflect your users.
- **Demo-driven shipping:** hand-picked examples substituting for representative measurement.
- **One blended score:** slice regressions hidden inside a stable average.
- **Eval set built once:** frozen while users, data and product move; scores become fiction.
- **Measuring what is easy:** exact-match on tasks where judgement matters, because rubrics take effort.
- **No threshold, no decision:** dashboards nobody acts on; evals must gate launches and prioritise fixes or they are decoration.

## Deep dive: the mechanisms that decide quality

Most summaries of why evals are now a core pm skill stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### From vibes to measurement

Traditional software quality is largely deterministic: the same input yields the same output, so unit tests suffice. AI features are probabilistic, so quality is a distribution that must be sampled, scored, and tracked — evaluation is the discipline that makes that distribution manageable.

Judge from vibes to measurement by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Evals as product specification

A golden dataset with scoring rubrics is the most precise spec an AI feature can have: it says, in executable form, what good looks like across representative, edge, and adversarial cases. Teams that write evals early discover requirement ambiguity while it is still cheap.

Operationally, evals as product specification should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Evals as launch and rollback authority

Without pre-agreed thresholds, launch decisions become opinion contests won by seniority or demo polish. Eval gates convert go/no-go into evidence, and rollback triggers convert incidents into procedure.

The practical test for evals as launch and rollback authority is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Evals as compounding asset

Every production failure added to the set makes the next regression cheaper to catch. The eval suite appreciates with use, unlike prompts and models, which depreciate as providers change them.

Operationally, evals as compounding asset should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

A useful mental model: eval value rises with coverage and scoring trustworthiness, and falls when results arrive too late to affect the decision they were meant to inform.

$$
\text{Decision quality} \propto \frac{\text{representative cases} \times \text{scoring reliability}}{\text{decision latency}}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a team ships prompt changes weekly based on a 40-case eval scored by one engineer. A change that truly harms quality by 5 percentage points will often look neutral or positive on 40 cases — the standard error at 80% pass rate is sqrt(0.8 x 0.2 / 40) = 6.3 points, larger than the effect. Expanding to 400 representative cases cuts standard error to 2 points, making a 5-point regression visible. The investment was not 'more testing' in the abstract; it was buying the statistical resolution to make weekly decisions at all. Below that resolution, the team is not iterating — it is random-walking with confidence.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Why evals are now a core PM skill flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Define quality</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Build eval set</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Gate releases</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Learn from</tspan><tspan x="567" dy="15">failures</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is an eval charter: what quality means, the golden set, scoring method, gate thresholds, and who can override them. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Eval coverage | Share of production traffic types represented in the eval set | Early warning before users or auditors find the problem. |
| Gate pass/fail discipline | Releases blocked or rolled back by eval thresholds | Early warning before users or auditors find the problem. |
| Failure-to-eval conversion | Production failures added to the suite within a week | Early warning before users or auditors find the problem. |

The failure to design against first is this: the team ships on demo quality, discovers regressions from customers, and cannot tell whether the next change helped. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Why is the PM, not only engineering, accountable for evals?**

Answer: Because evals encode product judgement: which cases matter, what counts as failure, and what trade-off between error types is acceptable. Engineering owns the machinery; the PM owns the definition of good.

**Practice 2. Your eval set passes at 96% but users complain. First hypothesis?**

Answer: Coverage or scoring mismatch: the set under-represents the complaining slice, or the rubric rewards behaviour users dislike. Sample production failures and compare distributions before tuning the model.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether eval coverage is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit from vibes to measurement — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Why must PMs own evals rather than delegate to engineering?**
A: Defining quality — failures, slices, thresholds, launch criteria — is product judgement. Engineering owns infrastructure; if PMs abdicate the definition, benchmarks and anecdotes define the product.

**Q: How do evals change your roadmap process?**
A: Failure-cluster sizes prioritise fixes, regression suites gate changes, and model or vendor decisions become bake-offs on our own cases with cost and latency attached.

**Q: A stakeholder wants to ship based on a great demo. Response?**
A: Show the eval results on representative and adversarial slices, name the known failure rate and its cost, and agree the threshold explicitly — ship if the numbers clear it, with monitoring and rollback if not.

**Q: What eval skills should an AI PM build first?**
A: Error analysis and failure taxonomies, golden dataset design, rubric writing, judge calibration basics, and reading online quality metrics by slice.

**Q: How do evals relate to product sense?**
A: They operationalise it. Product sense says what good means for this user; evals make that definition testable, trackable and arguable with evidence.

## Cheat sheet
- Probabilistic products cannot be fully specced; evals are the living spec.
- PM owns quality definition, slices, thresholds and the launch call.
- Model/prompt changes regress silently; regression evals catch it first.
- Demos hide the long tail; representative eval sets reveal it.
- Quality-cost-latency trade-offs need numbers per slice.
- Eval fluency is a hiring differentiator for AI PM roles.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
