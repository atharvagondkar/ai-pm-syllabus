---
title: Agent evaluation (trajectory evaluation, task completion, tool-call correctness, cost/time per task)
group: TRACK B — AI Product Management (core to frontier)
order: 163
---


# Agent evaluation (trajectory evaluation, task completion, tool-call correctness, cost/time per task)

## Definition
Agent evaluation measures whether an autonomous system accomplishes tasks acceptably: task completion (did the goal get achieved, verified how), trajectory quality (were the steps sensible, safe and efficient), tool-call correctness (right tool, right arguments, right order), and cost/time per task. Unlike single-response evaluation, the unit is a multi-step episode with side effects, judged against an environment state, not just text.

## Intuition
Grading an agent by its final message is like grading a contractor by their invoice email. You check whether the work is actually done, whether they damaged anything on the way, how long they took and what they charged. Trajectory evaluation is inspecting the workmanship; task completion is checking the roof does not leak.


## How it works / Formal theory
A sound setup: a set of tasks in a reproducible environment (sandboxed tools, seeded data), success criteria checked programmatically where possible (database state, file contents, sent messages), and scoring across dimensions rather than one number.

```
report per task set:
  completion rate (verified state)      e.g. 82%
  partial credit distribution           (steps/goals achieved)
  tool-call precision/recall            (necessary vs made calls)
  harmful-action rate                   (wrong sends, deletes, spend)
  median + p90 cost and time per task
  escalation appropriateness            (asked when should, acted when should)
```

Trajectory judging — human or model — assesses step quality: redundant calls, ignored evidence, unsafe shortcuts, recovery from errors. It is diagnostic gold and expensive, so sample trajectories, oversampling failures. Beware rewarding lucky completion: an agent that reaches the right state via wrong actions will fail next time; trajectory scores catch that. Equally, penalising a sound trajectory that failed on an external outage teaches the wrong lesson; label environment failures separately.

Benchmarks (web, coding, computer-use suites) are useful for capability tracking and dangerous as product targets: tasks are public, contamination creeps in, and your users' distribution differs. Build a private task set from real usage, refreshed as usage shifts, and treat public benchmarks as a sanity signal.

Non-determinism demands repetition: run each task multiple times and report pass rates with spread. A task passed once in five is not "solved"; pass@k and pass^k (all k runs) answer different questions — capability ceiling versus production reliability.

## Worked example
Hypothetical: an agent resolves billing tickets in a sandbox with 120 seeded tasks. Completion by state check: 84%. Trajectory review of failures shows 6% looped on a lookup tool, 5% refunded the wrong invoice (argument error), 3% escalated unnecessarily, 2% claimed completion without acting. Tool-call precision 91%, recall 88%. Median cost Rs 14, p90 Rs 61; median time 90 seconds. Fixes target the refund argument validation first — highest harm — then loop detection. Re-run: completion 89%, harmful actions near zero, p90 cost Rs 44. Each number pointed at a different fix; a single blended score would have pointed at nothing.

Environment fidelity is the quiet determinant of agent eval validity. A sandbox whose tools always succeed, respond instantly and return clean data will certify agents that collapse against real latency, partial failures and malformed records. Inject realistic faults — timeouts, stale data, permission denials, ambiguous records — into the eval environment, and score recovery explicitly. An agent that completes 85% of clean tasks and recovers gracefully from faults is a better product than one completing 92% cleanly and failing catastrophically at the first timeout.

## Comparisons & trade-offs
| Method | Measures | Cost | Blind spot |
|---|---|---|---|
| State-check completion | Real goal achievement | Environment building | Path quality, luck |
| Trajectory judging | Step quality, safety | Human/model judge time | Final-state truth |
| Tool-call scoring | Selection/argument precision | Logging + labels | Whether calls served the goal |
| Public benchmarks | Capability comparison | Low | Your distribution, contamination |
| Production metrics | Real outcomes | Instrumentation | No counterfactual, slow signal |

## Failure modes & traps
- **Grading the final message:** fluent completion claims with nothing actually done.
- **Single-run verdicts:** nondeterminism makes one run anecdote; repeat and report spread.
- **Blended score:** completion, harm, cost averaged into meaninglessness.
- **Benchmark chasing:** optimising public tasks while private task performance stagnates.
- **Unsafe success counted as success:** right outcome, wrong recipient emailed on the way.
- **Stale task set:** evaluating last quarter's usage while the product and users moved on.

## Deep dive: the mechanisms that decide quality

Most summaries of agent evaluation (trajectory evaluation, task completion, tool-call correctness, cost/time per task) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Outcome versus trajectory scoring

Final-answer success hides lucky paths and near-misses; trajectory scoring examines tool choices, argument correctness, and step efficiency. You need both: outcomes for user value, trajectories for diagnosing why outcomes move.

Operationally, outcome versus trajectory scoring should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Task design and environment fidelity

Agent evals need environments — sandboxed tools, seeded data, deterministic fixtures — whose fidelity determines what the scores mean. An eval against mocked tools that never fail certifies behaviour production will not see.

The practical test for task design and environment fidelity is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Cost, time, and step efficiency

An agent that succeeds in forty steps at ten times the cost may be worse than one succeeding slightly less often in eight. Score quality per unit cost and time, or optimisation will buy success at unsustainable prices.

Operationally, cost, time, and step efficiency should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Variance and repeatability

Agents are stochastic: the same task run five times yields a distribution, not a verdict. Report pass rates over repeated runs with confidence intervals, especially before comparing model or prompt variants.

Judge variance and repeatability by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

pass@k measures whether at least one of k attempts succeeds (capability ceiling); pass^k measures whether all k succeed (reliability floor). Production autonomy lives or dies by the second, demos quote the first.

$$
\text{pass@}k = 1 - (1-p)^{k}, \qquad \text{pass}^{\wedge}k = p^{k}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: an agent succeeds on a task type with per-run probability p = 0.80. pass@5 = 1 - 0.2^5 = 0.99968, which looks like mastery in a benchmark table. pass^5 = 0.8^5 = 0.328: run the same task five times in production and at least one failure is the norm. If the product promise is unattended completion, the reliability floor is the number that matters, and closing the gap means verification, retries with checks, and narrower task scope — not celebrating the ceiling. Reporting both numbers, with cost per successful task, is the minimum honest scorecard for agent evaluation.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Agent evaluation (trajectory evaluation, task completion, tool-call correctness, cost/time per task) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Golden tasks</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Run</tspan><tspan x="237" dy="15">trajectories</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Score outcomes</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Analyse</tspan><tspan x="567" dy="15">failures</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is an agent eval suite: golden tasks with sandboxed environments, outcome and trajectory scoring, repeated-run reporting, and cost accounting. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Task success rate with intervals | Pass rate over repeated runs, with confidence intervals | Early warning before users or auditors find the problem. |
| Tool-call correctness | Right tool, right arguments, right entity, per call | Early warning before users or auditors find the problem. |
| Cost and time per success | Total spend and latency divided by successful tasks | Early warning before users or auditors find the problem. |

The failure to design against first is this: a single successful demo run is treated as a reliability estimate, and production variance arrives as a surprise. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects decide whether an agent feature survives contact with production. Every additional step multiplies the chance of a silent deviation, so reliability must be budgeted per step, not quoted per demo. Latency and cost also compound: a design that is charming at three tool calls can be unusable at thirty, both because the user waits and because each intermediate artefact becomes context that later steps must re-read. State is the third compounding quantity — the longer a task runs, the more its working memory diverges from the systems of record it touches, and the more a resume, retry, or partial failure needs an explicit reconciliation rule rather than a hopeful re-run. Finally, autonomy changes the user's job from doing to supervising, and supervision is itself work that must be designed, staffed, and measured; an agent that saves ten minutes of execution but creates twelve minutes of checking has negative value no matter how impressive the trajectory looks in a launch review.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Vendor claims 99% on their agent benchmark. Your questions?**

Answer: Task similarity to yours, environment fidelity, runs per task, pass@k versus pass^k, cost per success, and whether failures were inspected. Then run your own golden tasks; vendor benchmarks measure vendor conditions.

**Practice 2. Trajectory scores improve while outcomes stay flat. Interpretation?**

Answer: The agent is taking cleaner paths to the same results — possibly valuable for cost and auditability, possibly rubric gaming. Check cost per success and failure taxonomy before celebrating; optimise outcomes, use trajectories to explain them.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether task success rate with intervals is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit outcome versus trajectory scoring — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you evaluate an agent before launch?**
A: Private task set in a sandboxed environment, programmatic state checks for completion, sampled trajectory judging, tool-call precision/recall, harmful-action rate, cost/time distributions, repeated runs.

**Q: Pass@k versus pass^k?**
A: Pass@k asks if it can succeed in k tries — capability. Pass^k asks if it succeeds every time — reliability. Production cares about the second; research headlines quote the first.

**Q: Completion is high but users unhappy. Why?**
A: Check trajectory quality, harmful side actions, latency and cost, escalation behaviour and communication quality. The goal metric may be narrower than the user's goal.

**Q: How do you judge trajectories at scale?**
A: Programmatic checks first (redundant calls, budget, policy violations), model judges calibrated against human labels for judgement calls, humans on sampled failures.

**Q: How often do you refresh the task set?**
A: Continuously from production failures and new use cases; version it so score changes are interpretable, and keep a frozen slice for trend comparison.

## Cheat sheet
- Unit of evaluation is the episode: state-verified completion first.
- Report completion, partial credit, tool precision/recall, harm, cost/time.
- Trajectory judging catches lucky success and unsafe paths.
- Repeat runs; pass^k is the production number.
- Private task set from real usage; public benchmarks are a sanity check.
- Separate environment failures from agent failures.

## Sources

- Anthropic, “Building Effective Agents”: https://www.anthropic.com/engineering/building-effective-agents
- Liu et al., “AgentBench: Evaluating LLMs as Agents” (2023): https://arxiv.org/abs/2308.03688
- Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models” (2022): https://arxiv.org/abs/2210.03629
