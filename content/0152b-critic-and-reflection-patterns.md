---
title: Critic and reflection patterns
group: TRACK B — AI Product Management (core to frontier)
order: 152.2
---

# Critic and reflection patterns

## Definition

Critic and reflection patterns add a review loop to generation: a critic — a separate model call, a rubric-driven judge, a deterministic checker, or a test suite — evaluates output, and the generator revises in light of the critique. Reflection extends this across attempts, carrying lessons from failures into subsequent tries. These patterns are the multi-agent family's quality engine, but only when the critic knows something the generator did not: a rubric, retrieved evidence, executable tests, or a differently-biased model's perspective. A critic that merely re-reads the output with the same blind spots produces agreement theatre — extra cost, extra latency, and unearned confidence.

## Deep dive: the mechanisms that decide quality

Most summaries of critic and reflection patterns stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Critic information advantage

The critic must bring new information: tests that run, sources that check claims, rubrics that encode standards, or tools that verify figures. Without an information advantage, critique is a second opinion from the same mind.

Operationally, critic information advantage should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Revision loop design

Bound iterations, require the generator to address each critique point explicitly, and stop when the critic passes the output or budget expires. Unbounded loops oscillate; unrecorded loops cannot be audited.

Judge revision loop design by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Reflection memory

Carrying structured lessons from failed attempts — what was tried, why it failed — into retries converts repetition into learning. Reflection stored as free text decays into superstition; store it as tested rules where possible.

Operationally, reflection memory should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Critic calibration

Critics have false-positive and false-negative rates like any classifier. Measure them against human judgement, per failure class, before letting a critic gate output.

Operationally, critic calibration should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

With first-pass success p, critic detection rate d on failures, and revision success r, the loop's value factorises — and collapses if any term is near zero, however impressive the architecture diagram.

$$
P(\text{ship clean}) = p + (1-p) \cdot d \cdot r
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: first-pass success is 78%. A rubric-and-evidence critic detects 70% of failures, and revision fixes 80% of detected ones: ship-clean probability = 0.78 + 0.22 x 0.70 x 0.80 = 0.903. A same-model critic without new information detects only 25% of failures (shared blind spots): 0.78 + 0.22 x 0.25 x 0.80 = 0.824, at similar cost. The difference between a quality engine and theatre is the detection term, and detection comes from information advantage — tests, evidence, rubrics — not from asking the model to try harder.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Critic and reflection patterns flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Draft generated</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Critic reviews</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Revision made</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Pass or</tspan><tspan x="567" dy="15">escalate</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a critic design: information sources, rubric, iteration bounds, calibration results, and escalation on loop exhaustion. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Critic detection rate | Share of real failures the critic catches, by class | Early warning before users or auditors find the problem. |
| Revision success rate | Detected failures fixed without new defects | Early warning before users or auditors find the problem. |
| Loop cost per clean output | Total generation plus critique cost per accepted result | Early warning before users or auditors find the problem. |

The failure to design against first is this: the critic shares the generator's blind spots, approves flawed output, and the loop manufactures confidence instead of quality. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects decide whether an agent feature survives contact with production. Every additional step multiplies the chance of a silent deviation, so reliability must be budgeted per step, not quoted per demo. Latency and cost also compound: a design that is charming at three tool calls can be unusable at thirty, both because the user waits and because each intermediate artefact becomes context that later steps must re-read. State is the third compounding quantity — the longer a task runs, the more its working memory diverges from the systems of record it touches, and the more a resume, retry, or partial failure needs an explicit reconciliation rule rather than a hopeful re-run. Finally, autonomy changes the user's job from doing to supervising, and supervision is itself work that must be designed, staffed, and measured; an agent that saves ten minutes of execution but creates twelve minutes of checking has negative value no matter how impressive the trajectory looks in a launch review.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Critic approves 98% of outputs. Working?**

Answer: Check detection rate against seeded failures and human audit. Near-universal approval usually means the critic lacks information advantage or the rubric is toothless.

**Practice 2. When is reflection worth its cost?**

Answer: When tasks repeat with learnable structure and failures are diagnosable. Store lessons as structured, tested rules; unstructured reflection text accumulates superstition.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether critic detection rate is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit critic information advantage — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Failure modes and traps

- Critic with no information advantage approving generator blind spots.
- Unbounded revision loops oscillating between two flawed versions.
- Critique points ignored silently by the generator with no requirement to address them.
- Reflection memory accumulating untested folk rules that degrade later attempts.

The common thread is that each failure is detectable before it is expensive, provided the metrics above are actually watched by a named owner. Treat this list as a pre-mortem checklist at design review: for every item, point to the control, the signal, and the response — or record the residual risk explicitly at the right authority level.

## Interview questions and model answers

**Q: Critic versus self-review in one prompt?**
A: Separate critic calls with rubrics and evidence outperform self-review because they change the information and incentives; self-review mostly ratifies the draft. Measure detection rates to prove it on your tasks.

**Q: How do you bound loop cost?**
A: Iteration caps, budget ceilings in the harness, and escalation to humans or simpler fallbacks on exhaustion — decided before deployment, not during a runaway.

## Cheat sheet

- Critic information advantage: The critic must bring new information: tests that run, sources that check claims, rubrics that encode standards, or tools that verify figures.
- Revision loop design: Bound iterations, require the generator to address each critique point explicitly, and stop when the critic passes the output or budget expires.
- Reflection memory: Carrying structured lessons from failed attempts — what was tried, why it failed — into retries converts repetition into learning.
- Critic calibration: Critics have false-positive and false-negative rates like any classifier.
- Measure against the simpler baseline; complexity must earn its cost.
- Bound the downside in code and process, not in intentions.

## Sources

- Anthropic, “Building Effective Agents” (engineering guide): https://www.anthropic.com/engineering/building-effective-agents
- Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models” (2022): https://arxiv.org/abs/2210.03629
- Model Context Protocol documentation: https://modelcontextprotocol.io/
