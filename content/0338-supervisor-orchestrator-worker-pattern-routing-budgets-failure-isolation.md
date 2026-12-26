---
title: Supervisor / orchestrator–worker pattern: routing, budgets, failure isolation
group: Latest — Dec 2026 update
order: 338
---

# Supervisor / orchestrator–worker pattern: routing, budgets, failure isolation

The supervisor (orchestrator–worker) pattern places one coordinating agent in charge of decomposing a task, routing subtasks to specialist worker agents, tracking their progress and budgets, and synthesising results. Workers may be distinct models, prompts, tool sets or even vendor agents; the supervisor owns the plan, the user relationship and final accountability. It is a hierarchy, not a peer swarm: workers report up, they do not hand control sideways.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Supervisor / orchestrator–worker pattern: routing, budgets, failure isolation flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Supervisor</tspan><tspan x="85" dy="15">routes</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Workers execute</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Results</tspan><tspan x="395" dy="15">verified</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Synthesis</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Supervisor-worker patterns centralise routing, budgets and failure isolation under one accountable controller. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A good editor-in-chief does not write every story. She assigns the economics piece to the economics reporter, sets word counts and deadlines, kills a duplicated angle, and stitches the edition together. The value is specialisation plus coordination; the cost is that the editor becomes a bottleneck and a single point of misunderstanding. Supervisor architectures succeed when routing is reliable and workers are genuinely better at their slice than one generalist would be — different tools, data access, permissions or model strengths, not merely different persona adjectives in a prompt.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Routing quality

Task classification and worker selection decide most outcomes. Measure routing accuracy separately from worker quality.

### Worker contracts

Structured inputs, outputs, evidence requirements and token caps per worker. Prose handoffs lose information and inflate synthesis cost.

### Budget allocation

Per-worker and total budgets for tokens, time and tool calls, with degradation when budgets bind.

### Failure isolation

Worker failure, timeout or garbage output contained without sinking the task; retry, substitute or partial-result paths defined.

### Synthesis and verification

Supervisor merges with citations and checks consistency; independent verifier for high-stakes outputs.

### Supervisor bottleneck

Context overload and serial synthesis limit scale; hierarchical supervisors or streaming synthesis when breadth grows.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
P(\text{success}) = P(\text{route}) \times P(\text{workers}) \times P(\text{synthesis}) \quad \text{with isolation raising the worker term}
$$

Decompose success into routing, execution and synthesis to target investment. Failure isolation converts worker reliability from a product of terms toward graceful degradation with partial results.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Tune the supervisor like a product surface. Log every routing decision with the subtask text and chosen worker so misroutes can be labelled and turned into router evals. Review worker utilisation weekly: a worker receiving 2% of subtasks is either misdescribed or unnecessary, and both findings save money. Cap synthesis input by requiring workers to return evidence-linked summaries rather than raw dumps, and test synthesis separately with deliberately contradictory worker outputs to see whether the supervisor surfaces disagreement or averages it away. Revisit granularity quarterly, because stronger base models routinely make yesterday's specialist workers redundant.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a due-diligence assistant. The supervisor splits a target company review into financials, legal, market and technical workers running in parallel, each capped at a hypothetical USD 0.40 and 90 seconds. Single-agent baseline: 62% of reports pass analyst review, 6 minutes, USD 1.10 per report, so cost per accepted report is USD 1.77. Supervisor version: 78% pass, 2.5 minutes wall-clock, USD 1.85 per report, cost per accepted report USD 2.37. The PM must decide whether analyst time saved (hypothetical 25 minutes/report) justifies the higher compute cost. Routing errors account for 9% of failures (legal questions sent to the market worker), making the router, not the workers, the next investment.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: routing accuracy 92%, worker success 90%, synthesis fidelity 95%: end-to-end about 78.7%. Improving workers to 95% lifts to 83%; improving routing to 97% lifts to 83% as well. Measure each term before funding the fashionable one. Adding partial-result tolerance for non-critical workers gains more than either in many research tasks.

## 5. Code and artefacts

```python
async def supervise(task, router, workers, verifier, budget):
    assignments = router.assign(task, workers)     # measured accuracy
    results = await gather_isolated([
        w.run(a, token_cap=budget.share(a)) for w, a in assignments],
        timeout=budget.deadline)
    usable = [r for r in results if r.valid]       # isolate failures
    draft = synthesise(task, usable, require_citations=True)
    return verifier.check_or_revise(draft, usable)
```

Isolated gathering with deadlines, validity filtering and citation-required synthesis. Log routing decisions with outcomes so router training data accumulates from production.

## 6. Options, comparisons and trade-offs

| Architecture | Specialisation | Coordination cost | Failure isolation | Best for |
|---|---|---|---|---|
| Single agent | None | Zero | N/A | Coherent, sequential tasks |
| Supervisor–worker | High | Supervisor tokens + routing | Strong | Parallelisable, heterogeneous subtasks |
| Swarm/handoffs | Medium | Context transfer each hop | Weak | Conversational routing |
| Fixed pipeline | High | Low, predetermined | Strong | Stable, known workflows |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Supervisor bottleneck:** every worker result re-enters one context window; synthesis quality collapses on large outputs.
- **Routing theatre:** workers differ only by prompt adjectives, not tools/data/model — paying multi-agent cost for one agent in costumes.
- **Budget leakage:** retries and rework loops quietly triple cost; no per-worker or per-task hard caps.
- **Silent partial failure:** synthesis papers over a failed worker with plausible text instead of flagging the missing section.
- **Decomposition errors:** the plan itself is wrong, so flawless workers execute the wrong task graph.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Approve supervisor designs with decomposed success metrics, budget policy and partial-result semantics. Fund routing evals and worker contracts before adding workers.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Routing accuracy | Supervisor quality | Confusion matrix by task class |
| Worker result validity rate | Contract quality | Invalid results isolated, counted |
| Synthesis fidelity audit | Merge quality | Citation and consistency checks |
| Cost per successful task | Budget discipline | By worker count tier |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify routing accuracy — supervisor quality; enforce: confusion matrix by task class.
- Verify worker result validity rate — contract quality; enforce: invalid results isolated, counted.
- Verify synthesis fidelity audit — merge quality; enforce: citation and consistency checks.
- Verify cost per successful task — budget discipline; enforce: by worker count tier.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Supervisor or swarm?**

Model answer: Supervisor when accountability, budgets and synthesis quality matter; swarm only where peer negotiation genuinely beats central routing and loops are controlled. Default supervisor.

Follow-up to expect: Scaling limit? Hierarchical supervisors with the same contracts recursively.

**Q2. Worker returns confident garbage. Containment?**

Model answer: Validity checks, evidence requirements, cross-worker consistency, verifier review and isolation so one bad result cannot poison synthesis.

Follow-up to expect: Detection data? Worker validity rate by task class feeds routing.

### Rapid-fire follow-ups

**Q: When does orchestration beat one strong agent?** A: When subtasks are parallelisable, need different tools/data/permissions, or exceed one context window — and evals show success gain exceeding coordination cost.

**Q: How do you measure routing quality?** A: Labelled subtask set with correct worker; track routing accuracy, misroute-attributed failures, and worker utilisation balance.

**Q: What happens when a worker fails?** A: Bounded retries, fallback worker or degraded delivery with explicit gaps; never silent fabrication in synthesis.

**Q: How do you control cost?** A: Per-worker and per-task budgets, model tiering (cheap workers, strong supervisor), and cost-per-success as the headline metric.

**Q: How do you debug a bad final answer?** A: Trace the task graph: was decomposition, routing, a worker, or synthesis at fault? Each stage needs its own logged inputs, outputs and eval slice.

## 10. Practice problems with solutions

**Problem 1.** Route 0.9, workers 0.9, synthesis 0.95. End-to-end?

Solution: $0.9\times0.9\times0.95\approx77\%$.

**Problem 2.** One of five workers times out. Behaviour?

Solution: Partial synthesis with disclosure if task allows; retry or substitute if critical.

**Problem 3.** Synthesis context overflows. Fixes?

Solution: Structured worker results, hierarchical synthesis, evidence compression.

## 11. Cheat sheet

- Supervisor owns plan, routing, budgets, synthesis, accountability.
- Success multiplies across decomposition × workers × synthesis — measure each.
- Parallel dispatch cuts latency to max(worker), not sum.
- Isolate worker context; mediate shared state through the supervisor.
- Headline metric: cost and latency per successful task, not per call.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Routing quality, Worker contracts, Budget allocation, Failure isolation, Synthesis and verification, Supervisor bottleneck); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, How We Built Our Multi-Agent Research System: [https://www.anthropic.com/engineering/multi-agent-research-system](https://www.anthropic.com/engineering/multi-agent-research-system)
- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- Wu et al., AutoGen: [https://arxiv.org/abs/2308.08155](https://arxiv.org/abs/2308.08155)
