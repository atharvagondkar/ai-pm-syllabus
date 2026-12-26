---
title: Harness components as product decisions: loop, tools, state, verification, recovery
group: Latest — Dec 2026 update
order: 345
---
# Harness components as product decisions: loop, tools, state, verification, recovery

## Definition

The harness is everything around the model that turns text generation into a product: the agent loop (how steps iterate and when they stop), tool definitions and execution, state and memory management, context assembly, verification checks, permission and approval gates, retries and recovery, logging and tracing. "Model + harness = product" is the operative equation: the same model performs dramatically differently in two harnesses, and most harness choices are product decisions about reliability, cost, safety and user experience — not implementation details to leave to chance.

## Intuition

A race engine does not win races by itself; chassis, tyres, pit crew and race strategy decide whether power becomes lap times or a crash. Teams that attribute all quality to the model keep swapping engines while the steering is broken. When users say "the AI is unreliable", the cause is usually harness-level: no step limit so it loops, tools with vague descriptions so it miscalls, no verification so errors ship, no recovery so one timeout kills a ten-minute task. PMs who can name and tune harness components can improve products without waiting for a better model.

## Diagram

```text
harness = loop + tools + state + verification + recovery
            |       |       |           |              |
        each is a product decision (UX, cost, safety), not plumbing
```

## How it works / Formal theory

Decompose the harness into decision areas, each with metrics. **Loop:** max steps, stopping rules, replan triggers; watch steps-per-task distribution and loop rate. **Tools:** selection, descriptions, schemas, error messages returned to the model; watch tool-call success and wrong-tool rate. **Context/state:** what enters the window, compaction policy, memory; watch post-compaction errors. **Verification:** deterministic checks, verifier agents, human approval points; watch defect escape rate. **Recovery:** retry budgets, fallbacks, checkpointing; watch recovery rate after induced failures. **Permissions:** sandboxing, approval scopes; watch blocked-action and incident rates.

```
task success = f(model capability, loop policy, tool quality,
                 context quality, verification, recovery)
steps per task, cost per success, recovery rate,
defect escape rate, approval burden = harness health dashboard
```

Each component trades against the others: more verification raises success and latency; larger tool sets raise capability and wrong-tool errors; aggressive compaction cuts cost and continuity. The PM's job is setting these dials per task tier — a coding agent, a support agent and a payments agent should have visibly different harness configurations — and treating changes to any dial as a product release with eval gates, not a silent tweak. Tracing is the prerequisite: without per-step logs of context, tool calls and decisions, harness tuning is superstition.

## Worked example

Hypothetical: two teams ship the same model for invoice processing. Team A's harness: 50-step limit, 23 tools with one-line descriptions, no verification, retries unlimited. Result: 71% task success, median 14 steps, cost $0.42/invoice, occasional duplicate payments. Team B: 12-step limit with replan, 8 curated tools with examples and precise error messages, deterministic duplicate-check before payment, retry budget of 2 with escalation. Result: 93% success, median 6 steps, $0.19/invoice, zero duplicates in the trial. Same model, same prompts in spirit — the harness is the product difference, and Team B's advantage is entirely in decisions a PM can specify, measure and defend.

## Comparisons & trade-offs

| Component | Tighten it | Loosen it | Metric |
|---|---|---|---|
| Loop/step limit | Predictable cost, may stop early | Completes hard tasks, loops | Steps/task, loop rate |
| Tool set size | Fewer wrong calls | Broader capability | Wrong-tool rate |
| Verification | Fewer escaped defects, slower | Faster, riskier | Defect escape rate |
| Approvals | Safer, more friction | Smoother, more incidents | Approval burden, incidents |
| Compaction | Cheaper, forgetful | Faithful, expensive | Post-compaction errors |
| Retries | Resilient, costlier | Fails fast | Recovery rate |

## Failure modes & traps

- **Model-blaming:** swapping models while tool descriptions, limits and checks stay broken.
- **Unbounded loops:** no step/token/time budget; a confused agent burns money until a human notices.
- **Tool sprawl:** 60 tools, overlapping descriptions; selection accuracy collapses.
- **Verification as vibes:** asking the model "are you sure?" instead of deterministic checks on consequential actions.
- **Silent harness changes:** prompt/tool/loop tweaks shipped without evals, quality drifts unexplained.

## Interview follow-ups

**Q: Why did the same model perform differently in two products?** A: Harness differences — loop limits, tool quality, context assembly, verification, recovery and permissions. Model capability is an input, not the product.

**Q: Which harness dials do you set first?** A: Step/budget limits, curated tools with good errors, verification on irreversible actions, and tracing — safety and observability before cleverness.

**Q: How do you measure harness health?** A: Task success, steps and cost per success, recovery rate, defect escape rate, approval burden, loop rate — sliced by task type.

**Q: How do harness settings vary by risk tier?** A: High-stakes: fewer tools, mandatory verification/approval, tight budgets. Low-stakes: autonomy, speed, light checks with undo.

**Q: What is the PM's role versus engineering's here?** A: PM owns the trade-off settings and metrics per tier; engineering owns implementation. Unowned dials default to whatever the code happened to do.

## Operating notes

Assign an owner for harness configuration per product, with the same seriousness as API ownership. Maintain a harness changelog linked to eval results so quality movements can be attributed months later. Build a harness dashboard beside the model dashboard: steps per task, loop rate, tool error rate, recovery rate, approval burden and cost per success, sliced by task type. When incidents occur, classify them by harness component in the postmortem — loop, tools, state, verification, recovery, permissions — because the distribution of incident classes tells you where the next reliability investment belongs.

## Cheat sheet

- Model + harness = product; harness = loop, tools, state, verification, recovery, permissions.
- Every dial trades success against cost, latency, safety or friction.
- Configure per risk tier; version and eval-gate harness changes.
- Tracing first: no per-step logs, no tuning.
- Dashboard: success, steps, cost/success, recovery, escapes, approvals.
