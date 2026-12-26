---
title: Agent failure modes (loops, tool misuse, compounding errors, runaway cost)
group: TRACK B — AI Product Management (core to frontier)
order: 161
---


# Agent failure modes (loops, tool misuse, compounding errors, runaway cost)

## Definition
Agent failure modes are the characteristic ways autonomous, multi-step systems go wrong beyond single-response errors: loops that repeat actions without progress, tool misuse (wrong tool, wrong arguments, right tool for the wrong goal), compounding errors where an early mistake poisons later steps, and runaway cost where token, time or money spend escapes its budget. They arise from autonomy plus iteration: the system acts on its own outputs.

## Intuition
A chatbot's mistake is a wrong sentence. An agent's mistake is a wrong sentence it then believes, acts on, spends money on, and uses as evidence for the next step. Like a rumour inside a company, errors gain authority as they circulate. Designing agents means designing circuit breakers for your own system's momentum.


## How it works / Formal theory
Loops: the agent retries a failing action, oscillates between two states, or re-plans identically because the observation never changes. Detection is mechanical: hash recent action-observation pairs, cap steps, and require progress signals. Tool misuse spans selection errors, argument errors, and semantic misuse — using a send-email tool to "test" an address, or a delete tool where archive existed. Least-privilege tool design (separate read/write, no destructive tool when a reversible one suffices) prevents whole classes.

Compounding is arithmetic. With per-step success p over n steps, task success is p^n if errors are fatal, and worse, early errors are often not detected because later steps treat them as ground truth.

```
p=0.98, n=25 -> 0.60 task success (illustrative, assuming independent steps)
with a verifier catching 80% of step errors: effective p ~ 0.996 -> 0.90
```

Verification and checkpointing therefore beat raw model quality for long tasks. Runaway cost has three drivers: loops, context growth (each step re-sends a longer history, so cost per step rises), and fan-out (subagents spawning subagents). Budgets must be enforced in the runtime across tokens, calls, time and money, with graceful degradation — summarise, narrow scope, escalate — rather than a hard crash at the cap.

A failure taxonomy with counts is the management tool: classify every failed task (loop, tool selection, arguments, stale data, permission, external failure, reasoning) and fix the largest cluster first. Without counts, teams fix whichever failure they last saw in a demo.

## Worked example
Hypothetical: a research agent occasionally costs 40x the median task. Tracing 200 tasks: median cost Rs 18, but 6 tasks exceed Rs 500. All six looped: a search tool returned empty results, the agent rephrased and retried 60+ times, context ballooning each turn. Fixes: identical-action detection after 3 repeats, a per-task budget with escalation to a summary of findings so far, empty-result guidance in the tool response ("no results; try broader terms or conclude"), and context pruning. P99 cost falls from Rs 640 to Rs 95, median unchanged, task quality unchanged. The tail was a harness problem wearing a model costume.

## Comparisons & trade-offs
| Failure | Signature | Detection | Primary fix |
|---|---|---|---|
| Loop | Repeated action-observation pairs | Hashing, step caps | Progress checks, forced replan/escalate |
| Tool misuse | Wrong tool/args, destructive choice | Argument validation, audit | Least-privilege tools, caps, approvals |
| Compounding error | Early false "fact" drives later steps | Verifier steps, provenance | Checkpoints, evidence requirements |
| Runaway cost | Tail cost/time explosion | Budget meters, p99 alerts | Runtime budgets, context pruning |
| Silent partial failure | Task "done", subtask skipped | Completion criteria checks | Explicit done-conditions |

## Failure modes & traps
- **Step cap as only breaker:** stops loops but discards work; pair caps with escalation that preserves partial results.
- **Retrying non-idempotent tools** inside loops, multiplying side effects.
- **Context as error amplifier:** a wrong early conclusion sits in history, cited by every later step. Mark unverified claims; require evidence links.
- **Budget in the prompt:** the model cannot meter itself; enforce in runtime.
- **Averages hiding tails:** mean cost fine, p99 catastrophic. Monitor distributions.
- **Fixing anecdotes:** no failure taxonomy, so effort follows recency and volume of complaint, not frequency or severity.

## Deep dive: the mechanisms that decide quality

Most summaries of agent failure modes (loops, tool misuse, compounding errors, runaway cost) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Loops and non-termination

Agents repeat steps, oscillate between tools, or re-plan indefinitely. Detection needs step, time, and spend ceilings in the harness plus loop signatures — repeated identical calls — because the model inside the loop is the least reliable narrator of whether it is stuck.

The practical test for loops and non-termination is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Tool misuse and argument errors

Wrong tool, wrong arguments, right tool on the wrong entity: tool misuse converts reasoning errors into world-changing actions. Schema validation, entity confirmation for consequential calls, and least-privilege credentials bound the damage.

Operationally, tool misuse and argument errors should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Compounding errors

An early mistake enters context and every later step reasons from it, so errors correlate instead of cancelling. Verification checkpoints, fresh-context restarts, and grounding later steps in systems of record rather than the agent's own summary break the compounding.

Judge compounding errors by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Runaway cost

Token and tool spend can explode through retries, fan-out, and context growth. Per-task budgets with hard stops, cost alerting by task type, and fan-out limits convert an unbounded liability into a bounded one.

Operationally, runaway cost should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Per-step error epsilon compounds over k steps, while expected cost depends on how far tasks typically get — together they explain why long-horizon agents fail expensively and why shortening horizons is a reliability strategy.

$$
P(\text{clean run}) = (1-\epsilon)^{k}, \qquad E[\text{cost}] = \sum_{i=1}^{k} c_i \cdot P(\text{reach step } i)
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a 25-step research agent with a modest 2% per-step error rate completes cleanly with probability 0.98^25 = 0.603. Four tasks in ten contain at least one error, and because errors compound through context, the visible failure often appears many steps after the cause, making naive debugging misleading. Insert verification checkpoints every five steps that catch 85% of accumulated errors and restart that segment from verified state, and the effective horizon shrinks to five steps: clean-segment probability 0.98^5 = 0.904, with recovery handling most of the rest. The design lesson generalises: cap the distance between groundings, because reliability is a function of unverified horizon length more than of model brilliance.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Agent failure modes (loops, tool misuse, compounding errors, runaway cost) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Detect anomaly</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Contain blast</tspan><tspan x="237" dy="15">radius</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Diagnose cause</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Fix and re-eval</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a failure-mode register: each mode, its detection signal, containment action, and the eval that proves the fix. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Loop and timeout rate | Tasks terminated by step, time, or budget ceilings | Early warning before users or auditors find the problem. |
| Cost per task distribution | p50, p95, and maximum spend by task type | Early warning before users or auditors find the problem. |
| Error position analysis | Where in the trajectory the first error occurred | Early warning before users or auditors find the problem. |

The failure to design against first is this: a looping agent burns budget and repeats side effects overnight because ceilings existed in documentation rather than in the harness. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects decide whether an agent feature survives contact with production. Every additional step multiplies the chance of a silent deviation, so reliability must be budgeted per step, not quoted per demo. Latency and cost also compound: a design that is charming at three tool calls can be unusable at thirty, both because the user waits and because each intermediate artefact becomes context that later steps must re-read. State is the third compounding quantity — the longer a task runs, the more its working memory diverges from the systems of record it touches, and the more a resume, retry, or partial failure needs an explicit reconciliation rule rather than a hopeful re-run. Finally, autonomy changes the user's job from doing to supervising, and supervision is itself work that must be designed, staffed, and measured; an agent that saves ten minutes of execution but creates twelve minutes of checking has negative value no matter how impressive the trajectory looks in a launch review.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Traces show failures at step 20 of 25. Fix step 20?**

Answer: Not first: find the first error, which is often far earlier and merely surfaces late. Error-position analysis on sampled traces, plus verification checkpoints, addresses causes; patching the visible step addresses symptoms.

**Practice 2. Why cap fan-out even when budget allows it?**

Answer: Parallel sub-agents multiply cost, coordination, and correlated-error surface, and make traces harder to audit. Fan-out should be justified by measured quality gain per cost multiple, with limits enforced in the harness.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether loop and timeout rate is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit loops and non-termination — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: An agent task succeeds 60% of the time. First move?**
A: Trace and classify failures before touching the model. With 25 steps, 98% per-step reliability already explains 60%; look for loops, tool errors and unverified early assumptions.

**Q: How do you prevent loops?**
A: Detect repeated action-observation pairs, cap steps and retries per tool, require progress signals, and escalate with partial results preserved rather than crashing.

**Q: How do you bound cost?**
A: Runtime budgets on tokens, calls, time and money per task, context pruning, fan-out caps, and p99 cost alerting. Degrade gracefully at the cap.

**Q: Tool misuse versus reasoning error?**
A: Misuse is often a design problem: too many similar tools, destructive tools where reversible ones exist, weak schemas. Fix the toolset before blaming the model.

**Q: What verification is worth its cost?**
A: Verifiers on irreversible or consequential steps — amounts, recipients, completion criteria. Cheap programmatic checks first, model critics where judgement is needed.

## Cheat sheet
- Autonomy plus iteration creates loops, misuse, compounding and runaway cost.
- Task success ~ p^n; verification raises effective p more than model swaps.
- Detect loops mechanically; escalate with partial work preserved.
- Least-privilege, reversible-first tool design prevents misuse classes.
- Budgets enforced in runtime; watch p99 cost, not the mean.
- Classify failures with counts; fix the largest cluster first.

## Sources

- Anthropic, “Building Effective Agents” (engineering guide): https://www.anthropic.com/engineering/building-effective-agents
- Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models” (2022): https://arxiv.org/abs/2210.03629
- Model Context Protocol documentation: https://modelcontextprotocol.io/
