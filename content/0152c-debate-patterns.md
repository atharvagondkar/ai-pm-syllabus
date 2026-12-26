---
title: Debate patterns
group: TRACK B — AI Product Management (core to frontier)
order: 152.3
---

# Debate patterns

## Definition

Debate patterns set multiple agents arguing opposing positions, with a judge — human, model, or rubric — selecting or synthesising the outcome. The appeal is real: adversarial argument surfaces considerations, evidence, and failure modes that a single reasoning pass misses, much as red teams improve human decisions. The costs are equally real: debate is the most token-hungry pattern per task, the hardest to evaluate, and vulnerable to rhetoric defeating evidence, especially when the judge shares the debaters' biases. Debate earns its place on genuinely contestable, high-stakes judgements — strategy choices, risk assessments, ambiguous classifications — and is usually waste on tasks with checkable answers, where verification beats argument.

## Deep dive: the mechanisms that decide quality

Most summaries of debate patterns stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Position assignment and diversity

Debaters need genuinely different positions, evidence access, or model families; identical agents performing disagreement produce choreography. Assign positions explicitly and reward evidence, not fluency.

Operationally, position assignment and diversity should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Judge design

The judge decides what debate optimises. Rubrics scoring evidence quality, responsiveness to counterarguments, and calibration beat judges scoring persuasiveness, which selects for rhetoric.

The practical test for judge design is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Rounds and convergence

Bound rounds, require engagement with the strongest opposing point, and define convergence or escalation when disagreement persists. Persistent disagreement is itself a signal to escalate to humans.

Judge rounds and convergence by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Evaluation against outcomes

Debate quality must be scored against ground truth or downstream outcomes where available, not transcript impressiveness. Without outcome scoring, debate is unfalsifiable.

Judge evaluation against outcomes by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Debate pays only when accuracy improvement, weighted by decision stakes, exceeds its considerable cost — a bar most routine tasks cannot clear.

$$
\text{Debate value} = \Delta \text{decision accuracy} \times \text{stakes} - \text{debate cost}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: on ambiguous credit-policy edge cases, single-agent judgement matches expert panels 81% of the time; structured debate with evidence rubrics reaches 87%. At 2,000 cases monthly with average stakes of USD 500 in loss difference, accuracy gain is worth 0.06 x 2,000 x 500 = USD 60,000 monthly against debate cost of about USD 9,000 — clearly worthwhile. Apply the same debate to routine document classification where a verifier already achieves 99%: accuracy gain near zero, cost pure waste. The pattern is a scalpel for contestable judgement, not a general quality tonic.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Debate patterns flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Positions</tspan><tspan x="72" dy="15">argued</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Evidence</tspan><tspan x="237" dy="15">weighed</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Judge decides</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Outcome scored</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a debate protocol: position assignment, evidence rules, judge rubric, round bounds, and outcome evaluation. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Decision accuracy versus baseline | Debate outcomes against expert or ground-truth labels | Early warning before users or auditors find the problem. |
| Cost per debated decision | Total debate spend divided by decisions | Early warning before users or auditors find the problem. |
| Judge bias probes | Verdict sensitivity to rhetoric, length, and order | Early warning before users or auditors find the problem. |

The failure to design against first is this: fluent rhetoric defeats evidence because the judge rewards persuasiveness, and debate becomes expensive theatre. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects decide whether an agent feature survives contact with production. Every additional step multiplies the chance of a silent deviation, so reliability must be budgeted per step, not quoted per demo. Latency and cost also compound: a design that is charming at three tool calls can be unusable at thirty, both because the user waits and because each intermediate artefact becomes context that later steps must re-read. State is the third compounding quantity — the longer a task runs, the more its working memory diverges from the systems of record it touches, and the more a resume, retry, or partial failure needs an explicit reconciliation rule rather than a hopeful re-run. Finally, autonomy changes the user's job from doing to supervising, and supervision is itself work that must be designed, staffed, and measured; an agent that saves ten minutes of execution but creates twelve minutes of checking has negative value no matter how impressive the trajectory looks in a launch review.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. When is debate the wrong pattern despite high stakes?**

Answer: When answers are checkable: verification, retrieval, and deterministic tests beat argument. Debate is for contestable judgement where evidence must be weighed, not facts retrieved.

**Practice 2. Debaters converge quickly every time. Healthy?**

Answer: Suspicious: positions may lack genuine diversity or incentives reward agreement. Check position assignment, model diversity, and whether dissent is scored as valuable.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether decision accuracy versus baseline is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit position assignment and diversity — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Failure modes and traps

- Judge rewarding fluency and confidence over evidence quality.
- Debaters sharing model, context, and blind spots performing disagreement.
- Unbounded rounds with no convergence or escalation rule.
- No outcome evaluation, so debate quality is asserted from transcript polish.

The common thread is that each failure is detectable before it is expensive, provided the metrics above are actually watched by a named owner. Treat this list as a pre-mortem checklist at design review: for every item, point to the control, the signal, and the response — or record the residual risk explicitly at the right authority level.

## Interview questions and model answers

**Q: Debate versus critic pattern?**
A: Critic loops fix checkable defects against rubrics and evidence; debate weighs contestable judgement. Choose by whether correctness is verifiable or arguable.

**Q: How do you stop rhetoric winning?**
A: Evidence-based judge rubrics, citation requirements, length controls, order randomisation, and outcome scoring against ground truth wherever it exists.

## Cheat sheet

- Position assignment and diversity: Debaters need genuinely different positions, evidence access, or model families; identical agents performing disagreement produce choreography.
- Judge design: The judge decides what debate optimises.
- Rounds and convergence: Bound rounds, require engagement with the strongest opposing point, and define convergence or escalation when disagreement persists.
- Evaluation against outcomes: Debate quality must be scored against ground truth or downstream outcomes where available, not transcript impressiveness.
- Measure against the simpler baseline; complexity must earn its cost.
- Bound the downside in code and process, not in intentions.

## Sources

- Anthropic, “Building Effective Agents” (engineering guide): https://www.anthropic.com/engineering/building-effective-agents
- Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models” (2022): https://arxiv.org/abs/2210.03629
- Model Context Protocol documentation: https://modelcontextprotocol.io/
