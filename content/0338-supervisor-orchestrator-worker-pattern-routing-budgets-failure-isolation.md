---
title: Supervisor / orchestrator–worker pattern: routing, budgets, failure isolation
group: Latest — Dec 2026 update
order: 338
---
# Supervisor / orchestrator–worker pattern: routing, budgets, failure isolation

## Definition

The supervisor (orchestrator–worker) pattern places one coordinating agent in charge of decomposing a task, routing subtasks to specialist worker agents, tracking their progress and budgets, and synthesising results. Workers may be distinct models, prompts, tool sets or even vendor agents; the supervisor owns the plan, the user relationship and final accountability. It is a hierarchy, not a peer swarm: workers report up, they do not hand control sideways.

## Intuition

A good editor-in-chief does not write every story. She assigns the economics piece to the economics reporter, sets word counts and deadlines, kills a duplicated angle, and stitches the edition together. The value is specialisation plus coordination; the cost is that the editor becomes a bottleneck and a single point of misunderstanding. Supervisor architectures succeed when routing is reliable and workers are genuinely better at their slice than one generalist would be — different tools, data access, permissions or model strengths, not merely different persona adjectives in a prompt.

## Diagram

```text
              supervisor (routes, budgets, isolates failure)
              /          |           \
        worker A     worker B     worker C
        (scoped)     (scoped)     (scoped)
```

## How it works / Formal theory

The supervisor receives the goal, produces a task graph (sequential, parallel or conditional branches), and dispatches subtasks with scoped context, tool permissions and per-worker budgets (tokens, time, money, retries). Workers return structured results with confidence and evidence. The supervisor validates, merges, requests rework, or escalates. Routing can be rule-based (task type to worker), classifier-based, or model-decided; each step trades flexibility for predictability.

```
P(task success) approx P(correct decomposition)
                x product over workers P(worker success)
                x P(correct synthesis)
cost = supervisor tokens + sum(worker tokens) + retry costs
latency(parallel)   approx supervisor + max(worker latencies) + synthesis
latency(sequential) approx supervisor + sum(worker latencies) + synthesis
```

Key PM decisions: worker granularity (too fine and coordination overhead dominates; too coarse and specialisation is fictional), parallel vs sequential dispatch, per-worker budget caps, partial-failure UX (deliver 4 of 5 sections with a flagged gap, or fail whole?), and routing-quality measurement — a misrouted subtask fails no matter how good the worker is. Failure isolation is the pattern's promise: a crashing research worker should not corrupt the writing worker's state, so workers get isolated context and the supervisor mediates all shared state. Model tiering usually follows: a strong supervisor for planning and synthesis, cheaper workers for bounded extraction or drafting.

## Worked example

Hypothetical: a due-diligence assistant. The supervisor splits a target company review into financials, legal, market and technical workers running in parallel, each capped at a hypothetical $0.40 and 90 seconds. Single-agent baseline: 62% of reports pass analyst review, 6 minutes, $1.10 per report, so cost per accepted report is $1.77. Supervisor version: 78% pass, 2.5 minutes wall-clock, $1.85 per report, cost per accepted report $2.37. The PM must decide whether analyst time saved (hypothetical 25 minutes/report) justifies the higher compute cost. Routing errors account for 9% of failures (legal questions sent to the market worker), making the router, not the workers, the next investment.

## Comparisons & trade-offs

| Architecture | Specialisation | Coordination cost | Failure isolation | Best for |
|---|---|---|---|---|
| Single agent | None | Zero | N/A | Coherent, sequential tasks |
| Supervisor–worker | High | Supervisor tokens + routing | Strong | Parallelisable, heterogeneous subtasks |
| Swarm/handoffs | Medium | Context transfer each hop | Weak | Conversational routing |
| Fixed pipeline | High | Low, predetermined | Strong | Stable, known workflows |

## Failure modes & traps

- **Supervisor bottleneck:** every worker result re-enters one context window; synthesis quality collapses on large outputs.
- **Routing theatre:** workers differ only by prompt adjectives, not tools/data/model — paying multi-agent cost for one agent in costumes.
- **Budget leakage:** retries and rework loops quietly triple cost; no per-worker or per-task hard caps.
- **Silent partial failure:** synthesis papers over a failed worker with plausible text instead of flagging the missing section.
- **Decomposition errors:** the plan itself is wrong, so flawless workers execute the wrong task graph.

## Interview follow-ups

**Q: When does orchestration beat one strong agent?** A: When subtasks are parallelisable, need different tools/data/permissions, or exceed one context window — and evals show success gain exceeding coordination cost.

**Q: How do you measure routing quality?** A: Labelled subtask set with correct worker; track routing accuracy, misroute-attributed failures, and worker utilisation balance.

**Q: What happens when a worker fails?** A: Bounded retries, fallback worker or degraded delivery with explicit gaps; never silent fabrication in synthesis.

**Q: How do you control cost?** A: Per-worker and per-task budgets, model tiering (cheap workers, strong supervisor), and cost-per-success as the headline metric.

**Q: How do you debug a bad final answer?** A: Trace the task graph: was decomposition, routing, a worker, or synthesis at fault? Each stage needs its own logged inputs, outputs and eval slice.

## Operating notes

Tune the supervisor like a product surface. Log every routing decision with the subtask text and chosen worker so misroutes can be labelled and turned into router evals. Review worker utilisation weekly: a worker receiving 2% of subtasks is either misdescribed or unnecessary, and both findings save money. Cap synthesis input by requiring workers to return evidence-linked summaries rather than raw dumps, and test synthesis separately with deliberately contradictory worker outputs to see whether the supervisor surfaces disagreement or averages it away. Revisit granularity quarterly, because stronger base models routinely make yesterday's specialist workers redundant.

## Cheat sheet

- Supervisor owns plan, routing, budgets, synthesis, accountability.
- Success multiplies across decomposition × workers × synthesis — measure each.
- Parallel dispatch cuts latency to max(worker), not sum.
- Isolate worker context; mediate shared state through the supervisor.
- Headline metric: cost and latency per successful task, not per call.
