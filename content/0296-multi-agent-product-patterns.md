---
title: Multi-agent product patterns
group: Latest — Dec 2026 update
order: 296
---

# Multi-agent product patterns

Multi-agent product patterns are architectures where several specialised agents collaborate under some coordination scheme — orchestrator and workers, planner and executor, critic and generator, or peer handoffs — instead of one agent doing everything. The pattern choice determines cost, latency, reliability, and debuggability, and is justified only when it beats a single well-equipped agent on measured task outcomes.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Multi-agent product patterns flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Orchestrator</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Specialist</tspan><tspan x="240" dy="15">workers</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Shared state</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Verifier</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Multi-agent patterns trade coordination cost for parallelism, specialisation and independent verification. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Specialisation helps humans because attention and expertise are scarce; for agents, the analogous scarcities are context and reliability. Splitting work isolates context (each agent sees only what it needs), allows parallel execution, and lets different models or prompts optimise different subtasks. But every handoff loses information, multiplies cost, and adds failure modes. The mature position is sceptical: multi-agent is a tool for specific structural problems, not a default architecture or a marketing claim.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Orchestrator-worker

A lead decomposes, delegates and synthesises. Works when decomposition is natural and synthesis is verifiable; fails when the lead becomes a bottleneck or loses worker context.

### Handoffs and swarms

Peer agents transfer control with context. Flexible for conversation-shaped work, dangerous for loops, lost accountability and context bloat without transfer contracts.

### Critic and debate

Independent reviewers or adversarial debaters improve quality on verifiable tasks at multiplied cost. Gains must be measured against simply sampling the single agent more.

### Agents as tools

A specialist exposed as a callable tool keeps one controller accountable. Often the safest first step beyond a single agent.

### Shared state and blackboards

Common memory coordinates agents and creates conflict, staleness and permission problems. Ownership and write rules per state region are mandatory.

### When one agent wins

Sequential, context-heavy, low-parallelism tasks usually favour one strong agent with good tools. Multi-agent is a cost centre until evals prove otherwise.

## 3. How it works, formally

Common patterns and their product logic:

```
Orchestrator-worker: central agent decomposes, delegates, integrates
                     - control and coherence; orchestrator is bottleneck
Planner-executor:    plan first, then execute steps, replan on failure
                     - inspectable plan; plan quality caps outcome
Generator-critic:    one produces, another evaluates against rubric
                     - quality lift; cost roughly doubles per iteration
Peer handoff/swarm:  agents transfer control by expertise
                     - flexible; loop and accountability risks
Parallel specialists: independent subtasks run concurrently, results merged
                     - latency win; merge conflicts need resolution rules
```

Design decisions: task decomposition boundaries (split by expertise or context need, not by org chart), shared state design (what each agent sees, blackboard versus message passing), result contracts (structured outputs the integrator can verify), budgets per agent and overall, loop prevention (handoff limits, progress checks), and trace design so a failure can be attributed to a specific agent and handoff. Evaluation must compare against the single-agent baseline on completion, quality, cost per successful task, and latency; patterns that win on quality but triple cost need a value justification.

Start single-agent. Add agents when evidence shows context overload, parallelisable latency, or a verification gap that a critic demonstrably closes.

The quantitative core can be written compactly:

$$
\text{Net gain} = \Delta\text{quality value} - (\text{extra tokens} + \text{latency} + \text{coordination failures})
$$

Every added agent adds prompts, context transfer, failure modes and observability burden. Anthropic's multi-agent research system reported large gains on parallelisable research tasks at roughly an order of magnitude more tokens — the pattern pays where breadth and independence matter and taxes everything else.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Organisationally, multi-agent systems need an owner for the whole, not just owners per agent. Someone must own decomposition choices, result contracts, end-to-end evaluation, and the decision to simplify back to fewer agents when evidence warrants. Without that ownership, patterns accrete — a critic added here, a specialist there — until cost and complexity exceed the value any single addition created, and nobody can reconstruct why the system looks as it does.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a credit-memo drafting product. Single agent baseline: drafts from financials and policy documents; quality rubric score 3.6 of 5, frequent missed policy clauses. Multi-agent design: researcher agent extracts financial facts with citations; drafter writes the memo from facts only; critic agent checks memo against policy checklist and arithmetic, returning specific defects; drafter revises once. Measured hypothetically on 80 historical cases: rubric score 4.3, policy-clause misses down 70%, cost per memo up 2.4x, latency up from 40 to 95 seconds. Product decision: adopt for memos above a value threshold where quality justifies cost; keep single-agent for small cases. Note the discipline — pattern adopted selectively, on measured lift, with the baseline comparison stated.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: single agent solves 78% of research tasks at 0.40 dollars and 90 seconds. A five-worker system solves 88% at 3.20 dollars and 150 seconds. If a solved task is worth 25 dollars, expected value rises from USD 19.50-0.40=19.10$ to USD 22.00-3.20=18.80$ dollars: the impressive system loses. At 60 dollars per solved task it wins clearly. Multi-agent decisions are value-of-quality decisions; compute them per task class.

## 5. Code and artefacts

```python
async def research(question, lead, workers, verifier, budget):
    plan = lead.decompose(question, max_workers=budget.workers)
    results = await gather(*[
        w.run(subtask, token_cap=budget.per_worker)
        for w, subtask in zip(workers, plan.subtasks)])
    draft = lead.synthesise(results)          # citations required
    verdict = verifier.check(draft, results)  # independent context
    return draft if verdict.ok else lead.revise(draft, verdict.issues)
```

Note the budget object and the independent verifier: unbounded fan-out is how multi-agent demos become invoices. Cap workers, tokens per worker and total wall-clock, and require workers to return structured results with evidence, not prose the lead must re-read at full price.

## 6. Options, comparisons and trade-offs

| Pattern | Strength | Cost/risk |
| --- | --- | --- |
| Single agent + tools | Simple, cheap, coherent | Context overload, no verification |
| Orchestrator-worker | Control, parallel workers | Bottleneck, integration burden |
| Planner-executor | Inspectable, resumable | Bad plans executed faithfully |
| Generator-critic | Measurable quality lift | Cost/latency multiply per round |
| Peer handoff | Flexible expertise routing | Loops, diffuse accountability |
| Parallel specialists | Latency reduction | Merge conflicts, duplicated work |

Central trade-off: quality and parallelism against cost, latency, and failure surface. Every additional agent is another probabilistic component whose errors compound; reliability maths punishes long chains of individually decent agents. Verification points and result contracts are how patterns earn back that reliability.

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Multi-agent by fashion:** five agents where one with good tools suffices.
- **Handoff information loss:** context summarised into uselessness at each transfer.
- **Looping peers** passing a task back and forth without progress checks.
- **Cost explosion:** critic iterations and parallel workers without budgets.
- **Unattributable failures:** traces that cannot show which agent erred.
- **No baseline comparison:** pattern adopted without single-agent benchmark.
- **Shared-state chaos:** agents overwriting each other's work silently.
- **Accountability diffusion:** no single owner for the final outcome.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Approve multi-agent designs only with a single-agent baseline, per-task-class value maths and trace tooling that shows each agent's contribution. Sequence adoption: agents-as-tools first, orchestrator-worker for parallel breadth, swarms last and rarely.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Quality delta vs single agent | Whether coordination pays | No delta, no extra agents |
| Tokens and cost per successful task | Coordination tax | Cap fan-out by task value tier |
| Worker result acceptance rate | Decomposition quality | Low acceptance means bad subtask contracts |
| Loop and duplicate-work rate | Coordination failures | Alert on repeated subtasks across workers |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify quality delta vs single agent — whether coordination pays; enforce: no delta, no extra agents.
- Verify tokens and cost per successful task — coordination tax; enforce: cap fan-out by task value tier.
- Verify worker result acceptance rate — decomposition quality; enforce: low acceptance means bad subtask contracts.
- Verify loop and duplicate-work rate — coordination failures; enforce: alert on repeated subtasks across workers.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. When do multi-agent systems actually win?**

Model answer: Parallelisable breadth, independent verification and genuine specialisation with clean interfaces — research, large codebases, document review. They lose on sequential context-heavy work where transfer loss and coordination tax dominate.

Follow-up to expect: How do you prove it? Same tasks, same grader, single-agent baseline, cost and latency reported beside quality.

**Q2. How do you stop agent loops in handoff patterns?**

Model answer: Transfer contracts with state summaries, hop budgets, loop detection on repeated intents, a named accountable owner per task and escalation after the budget — enforced by the harness, not by prompting politely.

Follow-up to expect: Who owns the user outcome? One agent or the orchestrator, always named.

### Rapid-fire follow-ups

**Q: "When do multiple agents beat one?"**
Model answer: context isolation, parallel latency, specialisation, or a verification gap — demonstrated against a single-agent baseline on quality and cost per successful task.

**Q: "Which pattern for a research-and-report product?"**
Model answer: orchestrator with parallel researcher workers and a critic on the final report, with result contracts and per-agent budgets.

**Q: "How do you prevent agent loops?"**
Model answer: handoff limits, progress checks against task state, budget ceilings, and escalation when iterations stop improving quality.

**Q: "How do you evaluate a multi-agent system?"**
Model answer: end-task completion and quality versus baseline, cost and latency per success, plus per-agent and handoff failure attribution from traces.

**Q: "What is the biggest hidden cost?"**
Model answer: information loss and error compounding at handoffs, plus debugging complexity; structured result contracts and tracing mitigate both.

## 10. Practice problems with solutions

**Problem 1.** Quality rises 5 points, cost triples from 1 to 3 dollars, task value 30 dollars. Net?

Solution: Gain $0.05\times30=1.50$ versus extra 2 dollars: negative. Reject or restrict to higher-value tasks.

**Problem 2.** Five workers each 90% reliable, all results required. Joint success?

Solution: $0.9^5\approx59\%$ before synthesis. Design partial-result tolerance.

**Problem 3.** First multi-agent pattern to ship?

Solution: Agents-as-tools or orchestrator-worker with caps; keep one accountable controller.

## 11. Cheat sheet

- Start single-agent; add agents on measured evidence, not fashion.
- Patterns: orchestrator-worker, planner-executor, generator-critic, handoff, parallel.
- Split by context need or expertise; define structured result contracts.
- Budgets per agent and overall; loop prevention and progress checks.
- Always benchmark against single-agent baseline on cost per successful task.
- Trace every handoff so failures are attributable.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Orchestrator-worker, Handoffs and swarms, Critic and debate, Agents as tools, Shared state and blackboards, When one agent wins); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, How We Built Our Multi-Agent Research System: [https://www.anthropic.com/engineering/multi-agent-research-system](https://www.anthropic.com/engineering/multi-agent-research-system)
- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- Wu et al., AutoGen: [https://arxiv.org/abs/2308.08155](https://arxiv.org/abs/2308.08155)
