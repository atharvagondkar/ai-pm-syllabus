---
title: Agent harness as product surface
group: Latest — Dec 2026 update
order: 289
---
# Agent harness as product surface

## Definition

The agent harness is the runtime scaffolding around a language model that turns it into an agent: the loop that calls the model, executes tools, manages state and context, enforces permissions, handles errors, and records traces. As a product surface, the harness is where reliability, safety, cost, and user experience are actually determined — the model proposes, but the harness disposes.

## Intuition

Two products using the identical model can differ enormously in quality because their harnesses differ. One retries intelligently, validates tool arguments, compacts context before it rots, and asks approval before irreversible actions; the other loops forever, burns budget, and fails silently. For PMs, this means the harness is not engineering plumbing beneath product concern — its behaviours are product decisions: what the agent may do unattended, what it must confirm, how it recovers, and what evidence it leaves.

## Diagram

```text
Harness = loop + tools + state/checkpoints + context assembly
  + permissions + observability; the product surface around the model
```

## How it works

A harness typically comprises these components, each with product-level choices:

```
Loop:        perceive-plan-act-observe cycle, step limits, stop conditions
Tools:       registry, schemas, argument validation, timeouts, retries
State:       conversation/task state, checkpointing, resumability
Context:     assembly, compaction, retrieval injection, token budgets
Permissions: allowed actions, approval gates, sandbox boundaries
Recovery:    error handling, fallback paths, escalation to humans
Observability: traces of model calls, tool calls, costs, decisions
```

Product decisions live in every row. Step limits trade completeness against runaway cost. Approval gates trade autonomy against risk — payments, deletions, and external messages usually gate; reads and drafts usually do not. Context compaction strategy determines whether long tasks degrade gracefully. Retry policy decides whether a flaky tool becomes a brief delay or a failed task. Trace design determines whether failures are debuggable and auditable, which in regulated settings is a launch requirement, not a nicety.

Evaluate the harness, not just the model: task completion rate, steps per task, cost per successful task, recovery rate after tool errors, and approval-gate precision (how often gated actions were actually risky). A model upgrade tested inside a weak harness shows muted gains; harness improvements often beat model swaps on cost per successful task.

## Worked example (hypothetical)

Hypothetical: an operations agent resolves payment exceptions by reading case data, querying transaction systems, drafting resolutions, and executing refunds up to a limit. Harness decisions: refunds above 50 require human approval; every tool call is schema-validated and logged with case ID; step limit 25 with graceful handoff summary on exhaustion; context compacted by summarising resolved sub-cases; tool timeouts retry twice with backoff, then escalate. Measured over a hypothetical pilot of 1,000 cases: completion without human touch 62%, cost per resolved case down 45% versus manual handling, zero refunds above limit executed without approval, recovery from tool errors in 89% of affected tasks. The model was a commodity choice; the harness design produced the safety case and the economics.

## Comparisons & trade-offs

| Harness choice | Benefit | Cost/risk |
| --- | --- | --- |
| Tight step limits | Bounded cost, predictable | Complex tasks truncated |
| Generous autonomy | Speed, less human load | Error blast radius grows |
| Approval gates on risky actions | Safety, auditability | Friction, queue delays |
| Aggressive context compaction | Long tasks survive | Detail loss, subtle errors |
| Rich tracing | Debuggability, compliance | Storage cost, privacy handling |
| Minimal harness (raw loop) | Fast to build | Fragile, unmeasurable, unsafe |

Trade-off: harness sophistication versus time to first value. Start with the safety-critical subset — permissions, logging, step and budget limits, escalation — and add recovery and compaction sophistication as task length and volume grow. Skipping the safety subset to ship faster is borrowing against incident risk.

## Failure modes & traps

- **Model-only evaluation:** benchmarking the model while the harness fails tasks.
- **Unbounded loops:** no step, time, or budget limits; runaway cost incidents.
- **Silent failure:** errors swallowed, user told the task completed.
- **Permission sprawl:** agent granted broad tool access for convenience.
- **Context rot ignored:** long tasks degrade with no compaction strategy.
- **No traces:** failures undebuggable, audits impossible, improvement guesswork.
- **Approval fatigue:** gating everything, so humans rubber-stamp without reading.
- **Retry storms:** naive retries multiplying load on a struggling dependency.

## Interview follow-ups

**Q: "What is an agent harness and why should a PM care?"**
Model answer: the runtime around the model — loop, tools, state, permissions, recovery, traces — where reliability, safety, and cost are determined; its behaviours are product decisions.

**Q: "How would you evaluate an agent product?"**
Model answer: task completion, cost per successful task, steps per task, recovery rate, gate precision — measured on representative tasks, not model benchmarks alone.

**Q: "Where do you put approval gates?"**
Model answer: irreversible, high-value, or externally visible actions; reads and drafts flow freely; tune by measured gate precision.

**Q: "Model upgrade or harness improvement first?"**
Model answer: diagnose failure clusters from traces; if failures are loop, tool, or context issues, harness work wins on cost per successful task.

**Q: "How do you bound agent cost?"**
Model answer: step limits, token budgets, per-task cost ceilings, model routing by difficulty, and kill switches on anomaly.

## Cheat sheet

- Harness = loop, tools, state, context, permissions, recovery, traces.
- Model proposes, harness disposes; harness behaviour is product behaviour.
- Evaluate cost per successful task, completion, recovery, gate precision.
- Safety subset first: permissions, logging, limits, escalation.
- Approval gates on irreversible/high-value actions; avoid gate fatigue.
- Diagnose failures from traces before buying a bigger model.
