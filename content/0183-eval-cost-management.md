---
title: Eval cost management
group: TRACK B — AI Product Management (core to frontier)
order: 183
---


# Eval cost management

## Definition
Eval cost management is controlling what measurement itself costs — human labelling, judge inference, eval infrastructure, engineering time — while preserving decision quality. Evals consume real budget: a nightly suite of 5,000 cases with a frontier judge model, plus human labelling, can rival the product's own inference bill. The discipline is spending measurement money where it changes decisions.

## Intuition
A hospital that ran every test on every patient would bankrupt itself and still miss diagnoses; good medicine orders tests whose results change treatment. Eval programmes fail the same way in both directions: gold-plated measurement of things nobody decides on, and starved measurement of the launch gate. Cost management is clinical judgement applied to your own instrumentation.


## How it works / Formal theory
Cost drivers: cases x labels per case x cost per label (human or judge), run frequency, judge model tier, trace storage, and engineering maintenance. Levers, in rough order of safety: tier suites by purpose (smoke on commit, full nightly, human-labelled on release); sample intelligently (stratified, failure-focused) instead of labelling everything; use cheaper judge models calibrated for the task, reserving frontier judges for hard categories; cache deterministic components; run pairwise only where relative decisions pending; shrink golden sets by removing redundant cases that never change outcomes.

```
eval spend per decision = total eval cost / decisions it informs
a Rs 2,00,000/month programme gating 20 launches and 100 fixes
is cheap; the same spend producing unread dashboards is waste
```

Statistical efficiency is the deepest lever: sequential testing, adequate-but-not-excessive sample sizes computed from the effect size worth detecting, and reuse of labelled data across questions. Human labelling concentrates where judgement is irreplaceable — calibration, adjudication, novel failures — while judges and programmatic checks carry volume.

Budget explicitly: eval spend as a line item with an owner, reported beside quality outcomes. When cuts come, cut by decision value: which measurement, if removed, changes nothing? That one goes first, whatever its pedigree.

## Worked example
Hypothetical: a team runs 8,000 judge-scored cases nightly on a frontier model, costing about Rs 3.6 lakh a month, plus ad-hoc human labelling. Audit: most cases never flip a decision; the smoke suite duplicates the nightly; pairwise comparisons run weekly with no pending choice. Redesign: 800-case smoke on merge with a mid-tier calibrated judge, 3,000-case full suite nightly, human labelling focused on 600 calibration and failure cases monthly, pairwise only during model decisions. Monthly cost falls to about Rs 1.1 lakh; launch decisions unchanged in back-testing, and freed budget funds the production quality sampling that was previously unaffordable. Measurement got cheaper and better simultaneously, because spend followed decisions.

One more saving hides in reuse: labelled cases, rubrics and judge configurations built for one feature often serve neighbouring features with modest adaptation, yet teams rebuild from scratch because assets are not catalogued. Maintain an internal registry of eval assets with owners and calibration status. Reuse cuts cost, but more importantly it makes quality numbers comparable across features, so leadership can see where the product is strong and where it is exposed.

## Comparisons & trade-offs
| Lever | Saving | Risk | Guardrail |
|---|---|---|---|
| Tier suites by cadence | High | Slow detection between full runs | Smoke covers must-pass |
| Cheaper calibrated judge | High | Judge bias on hard cases | Per-category calibration |
| Stratified sampling | Medium | Rare-slice blindness | Minimum per-slice samples |
| Smaller golden set | Medium | Resolution loss | Power calculation first |
| Human labels only for calibration | High | Novel failures missed | Failure-focused sampling |

## Failure modes & traps
- **Measuring everything, deciding nothing:** dashboards without gates or owners.
- **Frontier judge by default:** premium inference for checks a rule or small model handles.
- **Cutting calibration first:** cheapest line item, most expensive consequence — untrusted measurement.
- **Sample sizes by habit:** 10,000 cases where 800 resolve the decision; or 80 where 800 are needed.
- **Eval cost invisible:** buried in general inference spend, unowned and unoptimised.
- **False economy on must-pass suites:** saving rupees on safety checks that gate severity-5 harm.

## Deep dive: the mechanisms that decide quality

Most summaries of eval cost management stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Eval cost components

Human labelling, judge inference, environment compute, and engineering maintenance. Judge-scored evals at scale can rival feature inference cost if designed carelessly.

Operationally, eval cost components should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Tiering by decision value

Fast deterministic checks everywhere, judge scoring on release candidates, human review on high-stakes slices. Tiering matches spend to the decision each tier informs.

Judge tiering by decision value by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Sampling and caching

Score samples rather than everything, cache unchanged case results, and use sequential testing to stop early when verdicts are clear. Statistical efficiency is cost efficiency.

The practical test for sampling and caching is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Cost per decision framing

The right denominator is decisions improved, not cases scored. An expensive eval that prevents one bad launch is cheap; a cheap eval nobody trusts is waste.

Judge cost per decision framing by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Writing the cost equation exposes the levers: case count, judge choice, and human slice size — each tunable against the statistical resolution the decision needs.

$$
\text{Eval cost per release} = n_{\text{cases}} \times \left(c_{\text{inference}} + c_{\text{judge}}\right) + c_{\text{human slice}}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a 2,000-case suite with frontier-model judging at USD 0.06 per case plus USD 0.02 inference costs USD 160 per run; run on every commit, 40 times weekly, that is USD 6,400 weekly. Tiering — 300 deterministic and small-judge cases per commit at USD 0.01, full suite nightly, human review of 100 high-stakes cases weekly at USD 2 each — costs roughly 40 x 3 + 7 x 160 + 200 = USD 1,440 weekly, preserving release-gate resolution where it matters. The saving came from matching evaluation intensity to decision stakes, not from evaluating less where it counts.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Eval cost management flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Eval budget</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Tiered scoring</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Sample smartly</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Track cost per</tspan><tspan x="567" dy="15">decision</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is an eval budget with tiering rules, sampling policy, and cost-per-decision reporting. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Eval spend per release | Fully loaded evaluation cost by tier | Early warning before users or auditors find the problem. |
| Cost per blocked regression | Spend divided by regressions caught pre-release | Early warning before users or auditors find the problem. |
| Judge cost share | Judging cost as a share of total eval spend | Early warning before users or auditors find the problem. |

The failure to design against first is this: evaluation is cut wholesale in a budget round because its value was never expressed per decision. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Finance asks why evals cost so much. Your answer structure?**

Answer: Cost per decision and per blocked regression, tiering already applied, and the expected cost of one escaped severe failure. Frame evals as insurance with measured payout, not overhead.

**Practice 2. Where is the first saving usually found?**

Answer: Running full judge-scored suites on every commit. Tier by stakes: fast checks continuously, full suites at release gates, humans on high-stakes slices.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether eval spend per release is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit eval cost components — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you control eval costs?**
A: Tier suites, sample by decision need, calibrate cheaper judges, reserve humans for calibration and novel failures, and budget eval spend explicitly against decisions informed.

**Q: Where do you cut first?**
A: Measurement that changes no decision — duplicate suites, unpending comparisons, unread dashboards. Never calibration or must-pass safety checks.

**Q: Sample size for an eval?**
A: From the effect size worth detecting and required confidence; compute it rather than defaulting to round thousands.

**Q: Judge model tier choice?**
A: Cheapest judge whose per-category agreement with humans clears the bar for that decision; frontier judges for hard or high-stakes categories.

**Q: How do you justify eval budget to leadership?**
A: Cost per decision informed, incidents prevented, regressions caught pre-launch, and quality movement per rupee — measurement as insurance with a claims record.

## Cheat sheet
- Spend measurement money where it changes decisions.
- Tier suites: smoke, nightly full, human-labelled release.
- Calibrated cheaper judges; humans for calibration and novelty.
- Sample sizes from power calculations, not habit.
- Budget evals explicitly; report cost per decision.
- Cut decision-free measurement first; protect calibration.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
