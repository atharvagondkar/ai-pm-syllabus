---
title: Orchestrator-worker and subagents
group: TRACK B — AI Product Management (core to frontier)
order: 152.1
---

# Orchestrator-worker and subagents

## Definition

The orchestrator-worker pattern splits a task between a coordinating agent that plans, delegates, and synthesises, and worker agents (subagents) that execute bounded subtasks in isolated contexts. It is the most widely used multi-agent pattern because it mirrors how human teams already divide research, analysis, and drafting work — and because context isolation is a genuine engineering benefit: each worker reads deeply into its slice without polluting the coordinator's context with raw material. The pattern succeeds when decomposition is clean, output contracts are explicit, and the orchestrator's synthesis is evaluated as rigorously as the workers' outputs. It fails when decomposition is arbitrary, workers duplicate or contradict each other, and coordination cost exceeds the value of parallelism.

## Deep dive: the mechanisms that decide quality

Most summaries of orchestrator-worker and subagents stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Decomposition quality

Subtasks should be independently executable, collectively exhaustive, and sized so each worker can succeed reliably. Decomposition is a product decision about where the natural seams in the work are; bad seams create duplication, gaps, and synthesis nightmares.

Operationally, decomposition quality should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Output contracts

Each worker returns a specified artefact — findings with citations, a table, a draft section — not a stream of consciousness. Contracts make synthesis mechanical enough to evaluate and failures localisable to a worker.

Operationally, output contracts should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Context isolation and its price

Workers see only their slice, protecting the orchestrator from context bloat and one worker's confusion from contaminating others. The price is that workers cannot see each other's findings, so cross-cutting insights must be recovered at synthesis.

Operationally, context isolation and its price should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Parallelism economics

Workers run concurrently, cutting wall-clock time, but total token cost rises with coordination and duplicated context. Parallelism buys latency, not efficiency; justify it on deadline value.

The practical test for parallelism economics is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

## Formalism and measurement

Wall-clock time follows the slowest worker, while cost sums all workers — the pattern trades money for time and isolation, and both sides of the trade should be measured.

$$
T_{\text{wall}} \approx T_{\text{plan}} + \max_i T_{\text{worker},i} + T_{\text{synthesis}}, \qquad C_{\text{total}} = C_{\text{orch}} + \sum_i C_{\text{worker},i}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a market-research task done by one agent takes 22 minutes and USD 4.10 in tokens, with quality limited by context crowding. An orchestrator with five parallel workers finishes in 7 minutes — planning 1, slowest worker 4, synthesis 2 — at USD 11.60 total cost, with better citation coverage. If the deliverable feeds a same-day decision, the 2.8x cost for 3.1x speed and higher quality is rational; for a weekly background report, the single agent wins. Pattern choice is economics per use case, not architecture identity.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Orchestrator-worker and subagents flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Orchestrator</tspan><tspan x="72" dy="15">plans</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Workers execute</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Artefacts</tspan><tspan x="402" dy="15">returned</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Synthesis</tspan><tspan x="567" dy="15">delivered</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a decomposition template: subtask definitions, output contracts, worker budgets, and synthesis rubric. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Worker success rate | Subtasks returning contract-conforming artefacts | Early warning before users or auditors find the problem. |
| Synthesis quality | Final output quality versus worker artefact quality | Early warning before users or auditors find the problem. |
| Cost multiple versus single agent | Total cost divided by single-agent baseline | Early warning before users or auditors find the problem. |

The failure to design against first is this: workers duplicate effort and contradict each other because decomposition and contracts were left to the orchestrator's improvisation. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects decide whether an agent feature survives contact with production. Every additional step multiplies the chance of a silent deviation, so reliability must be budgeted per step, not quoted per demo. Latency and cost also compound: a design that is charming at three tool calls can be unusable at thirty, both because the user waits and because each intermediate artefact becomes context that later steps must re-read. State is the third compounding quantity — the longer a task runs, the more its working memory diverges from the systems of record it touches, and the more a resume, retry, or partial failure needs an explicit reconciliation rule rather than a hopeful re-run. Finally, autonomy changes the user's job from doing to supervising, and supervision is itself work that must be designed, staffed, and measured; an agent that saves ten minutes of execution but creates twelve minutes of checking has negative value no matter how impressive the trajectory looks in a launch review.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. When does orchestrator-worker beat a single agent?**

Answer: When subtasks are genuinely parallelisable, context isolation protects quality, and latency or coverage gains justify the cost multiple — verified against a single-agent baseline on golden tasks.

**Practice 2. Synthesis quality lags worker quality. Diagnosis?**

Answer: The orchestrator is compressing away nuance or lacking a rubric. Require structured worker artefacts with citations, evaluate synthesis separately, and consider a critic pass on the final output.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether worker success rate is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit decomposition quality — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Failure modes and traps

- Decomposition by surface features instead of natural seams, creating overlapping workers.
- No output contracts, so synthesis becomes creative writing over incompatible artefacts.
- Unbounded worker fan-out converting a cost problem into an incident.
- Orchestrator context stuffed with raw worker transcripts, recreating the crowding isolation was meant to prevent.

The common thread is that each failure is detectable before it is expensive, provided the metrics above are actually watched by a named owner. Treat this list as a pre-mortem checklist at design review: for every item, point to the control, the signal, and the response — or record the residual risk explicitly at the right authority level.

## Interview questions and model answers

**Q: How many workers is too many?**
A: When marginal workers add coordination and synthesis burden faster than coverage — measured by end-to-end success and cost per success as worker count varies on golden tasks. Reliability multiplies down with each required worker.

**Q: Subagents versus tools: where is the line?**
A: Tools execute specified operations deterministically; subagents pursue bounded goals with judgement. If you can specify the operation exactly, use a tool — cheaper, testable, and safer.

## Cheat sheet

- Decomposition quality: Subtasks should be independently executable, collectively exhaustive, and sized so each worker can succeed reliably.
- Output contracts: Each worker returns a specified artefact — findings with citations, a table, a draft section — not a stream of consciousness.
- Context isolation and its price: Workers see only their slice, protecting the orchestrator from context bloat and one worker's confusion from contaminating others.
- Parallelism economics: Workers run concurrently, cutting wall-clock time, but total token cost rises with coordination and duplicated context.
- Measure against the simpler baseline; complexity must earn its cost.
- Bound the downside in code and process, not in intentions.

## Sources

- Anthropic, “Building Effective Agents” (engineering guide): https://www.anthropic.com/engineering/building-effective-agents
- Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models” (2022): https://arxiv.org/abs/2210.03629
- Model Context Protocol documentation: https://modelcontextprotocol.io/
