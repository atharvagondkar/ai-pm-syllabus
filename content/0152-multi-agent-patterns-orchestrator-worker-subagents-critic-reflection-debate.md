---
title: Multi-agent patterns (orchestrator–worker, subagents, critic/reflection, debate)
group: TRACK B — AI Product Management (core to frontier)
order: 152
---


# Multi-agent patterns (orchestrator–worker, subagents, critic/reflection, debate)

## Definition
Multi-agent patterns split work across several model instances with distinct roles and contexts. The main patterns: orchestrator–worker, where a lead agent decomposes a task, delegates subtasks to workers and synthesises results; subagents, workers with isolated context windows returning summaries; critic/reflection, a second pass that reviews and revises an output; and debate, where multiple agents argue positions and a judge or vote decides. A pattern is defined by who holds context, who decides, and what crosses each boundary.

## Intuition
A single agent with a huge context is one person researching, drafting and proofreading in one sitting, increasingly confused by their own notes. Multi-agent design is an org chart: a lead who briefs specialists, specialists who return memos rather than raw notebooks, and an editor who only checks. You pay coordination overhead to buy focus, parallelism and fresh eyes. Like an org chart, it can also buy meetings about meetings.


## How it works / Formal theory
The strongest reason for subagents is context isolation: a worker can burn 50,000 tokens exploring a codebase or literature and return a 500-token summary, keeping the orchestrator's context clean for decisions. Parallelism is second: independent subtasks run concurrently, so wall-clock time approaches the slowest worker rather than the sum. Specialisation is third: different prompts, tools and even models per role — a cheap fast model for extraction, a strong model for synthesis.

Costs scale just as concretely. Each agent re-reads its briefing, summaries lose detail, and the orchestrator can mis-decompose. Multi-agent research systems commonly report token use an order of magnitude above single-agent chat.

```
cost    ~ orchestrator tokens + sum(worker tokens) + synthesis tokens
latency ~ decomposition + max(worker latency) + synthesis   (if parallel)
gain    = coverage (parallel search) + verification (critic)
loss    = bad decomposition + summary information loss
```

Critic/reflection works when the critic has a different vantage: a rubric, the source material, or a checker tool such as tests, a calculator or retrieval. A critic with the same context and no rubric mostly agrees — self-preference bias. Debate helps where disagreement is checkable or well structured; on open-ended taste questions it produces longer text, not better answers, and a majority vote among correlated models is weak evidence.

Choose by task shape: breadth-first research suits orchestrator–worker; long-horizon coding suits a lead with subagents for exploration; high-stakes single outputs suit generate-then-critic; genuinely contested analysis may suit debate with a judge given explicit criteria.

## Worked example
Hypothetical: competitive research on 12 rival products. A single agent working sequentially takes about 36 minutes, and by product 8 its context is polluted and early details are being forgotten. Orchestrator–worker: 12 workers in parallel, each returning a structured one-page brief — pricing, positioning, evidence links — in about 4 minutes; the orchestrator synthesises a comparison in 3 more. Wall clock about 7 minutes, but token cost roughly 3-4x the single run because each worker re-reads instructions and sources. If the deliverable is a board one-pager, that trade is usually right; if it is a quick internal answer, it is waste. The PM decision is which tasks earn the multiplier, encoded as routing rules rather than left to user choice.

## Comparisons & trade-offs
| Pattern | Buys | Costs | Fails when |
|---|---|---|---|
| Orchestrator–worker | Coverage, parallelism | Decomposition errors, token multiplier | Subtasks are tightly coupled |
| Subagents, isolated context | Clean lead context | Summary loss | Detail matters more than gist |
| Critic/reflection | Error catching with rubric or tools | Latency, false alarms | Critic shares the blind spots |
| Debate | Surfaces counterarguments | Long, correlated, judge-dependent | No checkable criteria |
| Single agent | Simplicity, coherence | Context rot, sequential | Breadth or length is large |

## Failure modes & traps
- **Decomposition theatre:** splitting a task that needed one coherent line of reasoning into fragments nobody can reassemble.
- **Summary telephone game:** each handoff loses caveats; the final answer states confidently what a worker flagged as uncertain. Require evidence and uncertainty fields in worker output schemas.
- **Critic as rubber stamp:** same model, same context, no rubric — agreement, not verification.
- **Unbounded fan-out:** workers spawning workers. Cap depth, count and total budget at the orchestrator.
- **Blended accountability:** when output is wrong, no single trace explains it. Log briefs, worker outputs and synthesis inputs.
- **Paying 10x for 2%:** multi-agent machinery for tasks one well-prompted call already does at ceiling.

## Deep dive: the mechanisms that decide quality

Most summaries of multi-agent patterns (orchestrator–worker, subagents, critic/reflection, debate) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Orchestrator-worker decomposition

The orchestrator owns the plan, the budget, and the synthesis; workers own bounded subtasks with explicit inputs and output contracts. Quality lives in the decomposition: subtasks that are too broad duplicate work, subtasks that are too narrow drown the orchestrator in coordination. This pattern is split into its own deep dive in the companion page on orchestrator-worker and subagents.

The practical test for orchestrator-worker decomposition is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Critic and reflection loops

A critic — a separate model call, a rubric, or a deterministic checker — reviews output before it ships, and reflection feeds that critique back for revision. The loop only helps if the critic has information the generator lacked: a rubric, retrieved evidence, test results, or a different model's blind spots. Covered separately in the companion page on critic and reflection patterns.

Judge critic and reflection loops by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Debate and ensemble disagreement

Multiple agents arguing positions can surface considerations a single pass misses, but debate is the most expensive pattern per unit of quality and the hardest to evaluate, because fluent rhetoric is not evidence. Reserve it for genuinely contestable judgements, and score it against outcomes, not against how convincing the transcript reads. Covered separately in the companion page on debate patterns.

Judge debate and ensemble disagreement by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Coordination cost and context isolation

Every agent boundary costs tokens, latency, and information: workers see a slice of context, and the orchestrator must re-read their outputs. The compensating benefit is isolation — a worker's polluted context or runaway loop cannot contaminate the whole task. Multi-agent design is the art of buying isolation only where the failure it prevents is worth the coordination it costs.

The practical test for coordination cost and context isolation is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

## Formalism and measurement

If subtask successes are roughly independent, end-to-end success decays exponentially in the number of workers — the single most important equation in multi-agent design, and the reason decomposition must be justified rather than assumed.

$$
P(\text{all } k \text{ workers succeed}) = \prod_{i=1}^{k} p_i \approx p^{k}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: five workers each succeed 95% of the time. End-to-end success is 0.95^5 = 0.774 — nearly one task in four needs repair, retry, or human rescue, even though every component looks excellent in isolation. Add a critic that catches 80% of worker failures and routes them to a retry that succeeds 90% of the time, and per-worker effective success rises to 0.95 + 0.05 x 0.80 x 0.90 = 0.986, giving 0.986^5 = 0.932 end-to-end. The critic did not make any worker smarter; it converted silent failures into retries, which is where most multi-agent quality actually comes from.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Multi-agent patterns (orchestrator–worker, subagents, critic/reflection, debate) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Orchestrator</tspan><tspan x="72" dy="15">plans</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Workers execute</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Critic reviews</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Synthesis</tspan><tspan x="567" dy="15">delivered</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a pattern-selection record: for each workflow, which pattern was chosen, what single-agent baseline it beat, and at what cost multiple. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| End-to-end task success | Tasks completed acceptably without human rescue, over all tasks started | Early warning before users or auditors find the problem. |
| Coordination overhead | Orchestrator plus inter-agent tokens as a share of total task cost | Early warning before users or auditors find the problem. |
| Critic catch rate | Worker failures detected by review before delivery | Early warning before users or auditors find the problem. |

The failure to design against first is this: the team adopts multi-agent architecture for fashion, pays the coordination tax on every task, and never measures against the single-agent baseline it replaced. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects decide whether an agent feature survives contact with production. Every additional step multiplies the chance of a silent deviation, so reliability must be budgeted per step, not quoted per demo. Latency and cost also compound: a design that is charming at three tool calls can be unusable at thirty, both because the user waits and because each intermediate artefact becomes context that later steps must re-read. State is the third compounding quantity — the longer a task runs, the more its working memory diverges from the systems of record it touches, and the more a resume, retry, or partial failure needs an explicit reconciliation rule rather than a hopeful re-run. Finally, autonomy changes the user's job from doing to supervising, and supervision is itself work that must be designed, staffed, and measured; an agent that saves ten minutes of execution but creates twelve minutes of checking has negative value no matter how impressive the trajectory looks in a launch review.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. When does adding a second agent reduce quality?**

Answer: When the task is not decomposable, when the second agent shares the first's blind spots (same model, same context, no new information), or when coordination losses — summarisation, dropped context, conflicting edits — exceed the isolation benefit. The test is empirical: beat the single-agent baseline on a golden set at an acceptable cost multiple, or simplify.

**Practice 2. Your five-worker pipeline succeeds 77% end-to-end. Leadership wants 95%. What are your levers?**

Answer: Raise per-worker success (better tools, narrower subtasks), add verification with retry so failures become recoverable, reduce k by merging workers whose isolation buys little, or add a human gate for the residual. The equation says per-worker success must reach about 99% for 95% end-to-end at k=5 without recovery — usually verification-plus-retry is the cheapest path there.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether end-to-end task success is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit orchestrator-worker decomposition — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: When is multi-agent worth it?**
A: Breadth across many independent subtasks, context pressure from exploration, or verification value from a critic with tools or a rubric. Not for tightly coupled reasoning that belongs in one head.

**Q: How do you brief a worker?**
A: Objective, scope boundaries, output schema, evidence requirements, budget, and what to do when blocked. Vague briefs are the top cause of useless worker output.

**Q: Debate versus critic?**
A: Critic for checking a draft against criteria; debate for contested questions where counterarguments themselves are the value, judged against stated criteria.

**Q: How do you control cost?**
A: Per-task token budgets, cheaper models for workers, caps on fan-out and depth, and routing rules so only qualifying tasks receive multi-agent treatment.

**Q: How do you evaluate a multi-agent system?**
A: End-task quality plus per-role diagnostics: decomposition quality, worker output quality sampled independently, synthesis faithfulness to worker evidence, and cost and latency per task.

## Companion deep dives

This topic bundles distinct mechanisms that each merit separate treatment:

- [Orchestrator-worker and subagents](0152a-orchestrator-worker-and-subagents.html)
- [Critic and reflection patterns](0152b-critic-and-reflection-patterns.html)
- [Debate patterns](0152c-debate-patterns.html)

## Cheat sheet
- Patterns: orchestrator–worker, isolated subagents, critic/reflection, debate.
- Real benefits: context isolation, parallelism, specialisation, verification.
- Real costs: token multiplier, summary loss, decomposition errors.
- A critic needs a rubric, tools or a different vantage, else it rubber-stamps.
- Worker briefs: objective, boundaries, schema, evidence, budget.
- Cap fan-out, depth and spend at the orchestrator; log every handoff.

## Sources

- Anthropic, “How we built our multi-agent research system”: https://www.anthropic.com/engineering/multi-agent-research-system
- Anthropic, “Building Effective Agents”: https://www.anthropic.com/engineering/building-effective-agents
- Shinn et al., “Reflexion: Language Agents with Verbal Reinforcement Learning” (2023): https://arxiv.org/abs/2303.11366
