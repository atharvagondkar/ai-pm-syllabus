---
title: agent harness engineering (runtime, state, tool execution, checks, recovery)
group: TRACK B — AI Product Management (core to frontier)
order: 156
---

# Agent harness engineering (runtime, state, tool execution, checks, recovery)

## Definition
The agent harness is everything around the model that turns text generation into reliable action: the runtime loop, context assembly, tool execution and validation, state persistence, permission and budget checks, error handling and recovery, logging and tracing. If the model is the engine, the harness is the rest of the car — brakes, steering, dashboard, seatbelts. Two products using the same model differ mostly in harness quality.

## Intuition
A brilliant analyst with no desk, no filing system, no phone etiquette and no manager will underperform a good analyst inside a well-run office. The harness is the office: how briefs arrive, what tools are on the desk, which forms need signatures, how work is filed, and what happens when something goes wrong at 2 a.m. PMs who only evaluate models are hiring analysts and ignoring the office.

## Diagram

```text
User task -> [Harness: context assembly -> model -> tool execution
             -> checks/guardrails -> state/checkpoint -> recovery]
Loop until done / step, cost or time limit; every step traced
```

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

## Interview follow-ups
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
