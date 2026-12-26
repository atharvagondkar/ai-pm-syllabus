---
title: Agent harness engineering (runtime, state, tool execution, checks, recovery)
group: TRACK B — AI Product Management (core to frontier)
order: 156
---


# Agent harness engineering (runtime, state, tool execution, checks, recovery)

## Definition
The agent harness is everything around the model that turns text generation into reliable action: the runtime loop, context assembly, tool execution and validation, state persistence, permission and budget checks, error handling and recovery, logging and tracing. If the model is the engine, the harness is the rest of the car — brakes, steering, dashboard, seatbelts. Two products using the same model differ mostly in harness quality.

## Intuition
A brilliant analyst with no desk, no filing system, no phone etiquette and no manager will underperform a good analyst inside a well-run office. The harness is the office: how briefs arrive, what tools are on the desk, which forms need signatures, how work is filed, and what happens when something goes wrong at 2 a.m. PMs who only evaluate models are hiring analysts and ignoring the office.


## How it works / Formal theory
A production harness loop: assemble context (instructions, memory, retrieved data, tool definitions), call the model, parse its proposed action, run checks (schema validation, permission and envelope checks, policy filters), execute the tool with timeouts and retries, record the result in state and trace, and repeat until done, budget exhausted or escalation triggered.

Each stage has known engineering answers. Tool execution: timeouts per tool, retry only idempotent operations with backoff, circuit breakers for failing dependencies. Checks: validate arguments against schema and business rules before execution; verify results after (did the refund actually post?). Recovery: checkpoint state, resume after crashes, and define fallbacks — smaller model, cached answer, human handoff — per failure type. Context assembly: prune and summarise history, inject only relevant tools, and protect instruction hierarchy against injected content from tool results.

```
per-step reliability multiplies across steps (illustrative: assumes equal, independent per-step success probabilities):
0.99^20 = 0.82    0.995^20 = 0.90    0.999^20 = 0.98
harness work is how you move the base, step by step
```

That exponent is the argument for harness investment: in a 20-step task, lifting per-step reliability from 99% to 99.5% beats most model upgrades, and it is engineering you control. Observability belongs in the harness from day one: every step traced with inputs, outputs, latency, cost and check outcomes, because without traces every failure is an anecdote.

## Worked example
Hypothetical: an invoice-processing agent fails 18% of tasks. Tracing shows the model reasons fine; failures are a PDF parser timing out (7%), duplicate invoice creation on retry (5%), context overflow on long email threads (4%) and a currency field parsed as string (2%). Harness fixes: parser timeout with async fallback, idempotency key on invoice creation, thread summarisation before context assembly, schema coercion with validation. Failure rate falls to 4% with the same model and prompt. The roadmap lesson: instrument first, and expect the top fixes to be unglamorous plumbing.

One more harness responsibility deserves explicit naming: deterministic guardrails around nondeterministic components. Budgets, permission checks, schema validation, rate limits and output filters should behave identically on every run, so that when behaviour varies you know the variation came from the model, not the scaffolding. Teams often invert this — rigid prompts, loose runtime — and then cannot reproduce failures. Invert it back: flexible model, rigid harness, and every incident becomes diagnosable because the deterministic layer's logs can be trusted absolutely.

## Comparisons & trade-offs
| Investment | Reliability gain | Cost | When it dominates |
|---|---|---|---|
| Bigger model | Reasoning quality | Per-token, ongoing | Genuinely hard reasoning steps |
| Harness checks and recovery | Per-step reliability | Engineering time, once | Long tasks, real side effects |
| Better prompts | Behaviour shaping | Cheap, fragile | Early prototypes |
| More tools | Capability breadth | Selection accuracy, risk | Missing capability, not reliability |

## Failure modes & traps
- **No timeouts:** one hung tool hangs the task and the user's patience with it.
- **Retry everything:** non-idempotent retries create duplicates; classify operations first.
- **Checks only before execution:** never verifying the result landed; silent partial failures accumulate.
- **Context assembly as dumping:** full history plus all tools every turn — cost, latency and confusion.
- **Recovery as restart:** crashing runs restart and repeat side effects instead of resuming from checkpoints.
- **No trace, no learning:** failures cannot be clustered or counted, so the roadmap becomes opinion.
- **Harness logic in prompts:** budget and permission rules the model is asked to remember instead of the runtime enforcing.

## Deep dive: the mechanisms that decide quality

Most summaries of agent harness engineering (runtime, state, tool execution, checks, recovery) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Runtime loop and termination

The harness owns the loop: step limits, wall-clock limits, budget checks, and termination conditions that do not depend on the model deciding it is done. Most runaway-agent incidents are harness absences, not model surprises.

The practical test for runtime loop and termination is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Tool execution sandboxing

Tools execute with scoped credentials, input validation, output size limits, and timeouts, in an environment where a malformed or malicious call cannot reach beyond its remit. Treat every tool result as untrusted input on its way back into context.

Judge tool execution sandboxing by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Checks between steps

Deterministic checks — schema validation, policy rules, invariant assertions — run between model steps, where they are cheap and unambiguous. Asking the model to check itself is a complement, never a substitute, for checks code can perform exactly.

Operationally, checks between steps should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Recovery and partial-failure semantics

Retries with backoff, circuit breakers for failing tools, compensation actions for partial completion, and a defined terminal state for every failure path. The question is never whether steps fail, but whether the system fails into a known, reconciled state or an unknown one.

Judge recovery and partial-failure semantics by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Each step has a failure probability f and a recovery probability r; the harness earns its keep by raising r — through retries, fallbacks, and compensation — which is usually cheaper than lowering f by buying a bigger model.

$$
P(\text{task completes}) = \prod_{i=1}^{k} \left(1 - f_i \cdot (1 - r_i)\right)
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a ten-step agent workflow where each step fails 3% of the time with no recovery: completion is 0.97^10 = 0.737. Add harness recovery — retry with backoff, fallback tool, or safe default — that rescues 80% of step failures, and effective per-step failure falls to 0.03 x 0.20 = 0.006, giving completion of 0.994^10 = 0.942. Alternatively, upgrade the model to halve step failures to 1.5% with no recovery: 0.985^10 = 0.860, at higher per-token cost forever. The harness investment dominates on both reliability and unit economics, which is why experienced teams staff harness engineering as a product surface rather than treating it as glue code.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Agent harness engineering (runtime, state, tool execution, checks, recovery) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Runtime loop</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Tool execution</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Checks and</tspan><tspan x="402" dy="15">guards</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Recovery path</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a harness specification: loop limits, tool contracts, inter-step checks, and the recovery semantics for every failure path. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Step failure and recovery rates | Failures per step type; share rescued by retry or fallback | Early warning before users or auditors find the problem. |
| Terminal-state distribution | How tasks end: completed, escalated, aborted, timed out | Early warning before users or auditors find the problem. |
| Cost per completed task | Total runtime cost divided by successful completions | Early warning before users or auditors find the problem. |

The failure to design against first is this: the agent loop has no enforced termination or budget, so a confused task burns spend and side effects until a human notices. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects decide whether an agent feature survives contact with production. Every additional step multiplies the chance of a silent deviation, so reliability must be budgeted per step, not quoted per demo. Latency and cost also compound: a design that is charming at three tool calls can be unusable at thirty, both because the user waits and because each intermediate artefact becomes context that later steps must re-read. State is the third compounding quantity — the longer a task runs, the more its working memory diverges from the systems of record it touches, and the more a resume, retry, or partial failure needs an explicit reconciliation rule rather than a hopeful re-run. Finally, autonomy changes the user's job from doing to supervising, and supervision is itself work that must be designed, staffed, and measured; an agent that saves ten minutes of execution but creates twelve minutes of checking has negative value no matter how impressive the trajectory looks in a launch review.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. A tool times out after possibly completing its write. Retry?**

Answer: Only if the write is idempotent or you can query its status first. Otherwise retry risks duplication; the harness should reconcile — check state, then decide — and record the ambiguity in the trace for audit.

**Practice 2. Why are inter-step deterministic checks worth their latency?**

Answer: They catch the failures code can define exactly — schema violations, policy breaches, impossible values — before those errors compound into later steps' context. A millisecond check that prevents a ten-step cascade is the cheapest reliability in the system.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether step failure and recovery rates is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit runtime loop and termination — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Model versus harness — where do you invest?**
A: Instrument first. If failures are reasoning, model and prompts; if they are timeouts, duplicates, context and validation — the usual majority — harness. Per-step reliability compounds across steps.

**Q: What checks run before a tool executes?**
A: Schema validation, permission and envelope checks, business-rule caps, and injection screening on arguments derived from untrusted content.

**Q: How do you handle a failing dependency mid-task?**
A: Timeout, bounded retry if idempotent, circuit breaker, then a designed fallback: queue for later, degrade gracefully, or escalate with state preserved.

**Q: What must every trace contain?**
A: Task and step IDs, context version, model and prompt versions, proposed action, check outcomes, tool result, latency and cost — enough to replay and to cluster failures.

**Q: Build or buy the harness?**
A: Buy commodity loop and tracing; build the parts encoding your permissions, business rules and recovery semantics, because those are your product's risk model.

## Cheat sheet
- Harness = loop, context, tool execution, checks, state, recovery, traces.
- Per-step reliability compounds: 0.99^20 = 0.82; plumbing moves the base.
- Timeouts everywhere; retry only idempotent operations.
- Validate before execution, verify after.
- Checkpoint and resume; never restart into duplicate side effects.
- Trace every step or fly blind.

## Sources

- Anthropic, “Building Effective Agents” (engineering guide): https://www.anthropic.com/engineering/building-effective-agents
- Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models” (2022): https://arxiv.org/abs/2210.03629
- Model Context Protocol documentation: https://modelcontextprotocol.io/
