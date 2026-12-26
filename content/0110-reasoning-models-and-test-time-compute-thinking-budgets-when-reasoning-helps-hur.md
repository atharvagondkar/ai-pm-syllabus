---
title: reasoning models and test-time compute (thinking budgets, when reasoning helps/hurts cost/latency)
group: TRACK B — AI Product Management (core to frontier)
order: 110
---
# reasoning models and test-time compute (thinking budgets, when reasoning helps/hurts cost/latency)

> B3. LLM and foundation-model fluency [P0/L2]

## Definition

Reasoning models are LLMs trained (via reinforcement learning on verifiable problems, distillation of reasoning traces, and related methods) to generate extended internal chain-of-thought before answering: decomposing problems, exploring approaches, checking intermediate results. Test-time compute is the inference compute spent per query — thinking tokens, self-consistency samples, search over solution paths — as opposed to training compute. A thinking budget caps that spend (tokens or effort level: low/medium/high). The paradigm shift: capability can be bought at inference time, per query, trading latency and cost for accuracy on hard problems.

## Intuition

Standard LLMs answer like a person forced to reply instantly; reasoning models answer like a person allowed to think, draft and check. For multi-step maths, code debugging, planning and analysis, thinking time converts directly into correctness — up to a point. For simple extraction, classification or chat, thinking tokens are pure waste: slower, pricier, sometimes worse (overthinking simple questions, talking itself out of correct answers). The PM skill is routing: match thinking budget to problem difficulty and value, per request, rather than setting one global model/effort for everything.

## How it works

Mechanisms: RL on tasks with verifiable rewards (maths answers, code tests) teaches effective reasoning strategies; process reward models score intermediate steps; self-consistency samples multiple solutions and votes; tree/beam search explores paths. Product controls: effort/budget parameters, max thinking tokens, streaming of summaries (raw traces may be hidden), and hybrid models that switch thinking on/off per request. Costs: thinking tokens are billed output tokens, often 5–50× the visible answer length; latency grows from ~1s to tens of seconds or minutes for deep research modes.

Where reasoning helps: multi-step quantitative problems, code generation/debugging, complex planning, document analysis requiring cross-referencing, agentic tool use with error recovery. Where it hurts or wastes: high-volume classification/extraction, latency-critical chat/voice, creative fluency tasks, simple factual recall (retrieval beats reasoning), and tasks where the bottleneck is missing information, not computation. Evaluation must be per task family: accuracy gain per thinking token, latency distribution, cost per successful outcome — the metric that decides routing policy.

Routing architecture: classifier or rules estimate difficulty/value; easy → small/fast model, no thinking; hard → reasoning model with budget scaled to stakes; verification steps (code execution, schema checks, second-model review) for high-value outputs. Budgets also need guardrails: runaway thinking loops, timeout fallbacks, and user-visible progress for long thinks.

## Diagram

```text
        [Task difficulty assessed]
            |
            v
        [Reasoning budget set]
            |
            v
        [Thinking tokens spent]
            |
            v
        < Answer quality vs cost/latency >
            |
            v
        [Route easy tasks to fast model]
```

## Worked example (hypothetical)

Hypothetical: an analyst copilot handling two workloads. Workload A: 100,000 simple document extractions/day. Fast model: 96.5% field accuracy, $0.002/request, 0.6s. Reasoning model high effort: 97.1%, $0.03/request, 9s — 15× cost for 0.6 points; rejected for A. Workload B: 2,000 complex credit-memo analyses/day. Fast model: 71% rubric pass. Reasoning medium budget: 86% pass, $0.35/request, 35s (acceptable async). Reasoning high: 88%, $0.90, 90s. Routing policy: A→fast, B→reasoning medium, with high reserved for memos above a loan-size threshold. Blended cost per successful outcome improves ~40% versus reasoning-everything, with quality concentrated where money is at stake. Numbers hypothetical; the routing logic is the deliverable.

## Comparisons & trade-offs

| Setting | Accuracy on hard tasks | Latency | Cost | Fits |
|---|---|---|---|---|
| Fast model, no thinking | Baseline | <1s | Lowest | Extraction, classification, chat |
| Reasoning, low budget | Moderate gain | Seconds | Low–medium | Everyday analysis |
| Reasoning, medium | Large gain | 10–60s | Medium–high | Code, memos, planning |
| Reasoning, high/deep research | Max gain, diminishing | Minutes | High | High-stakes, async work |
| Self-consistency (sample k, vote) | Gain on verifiable tasks | Parallelisable | k× tokens | Maths, structured decisions |

## Failure modes & traps

- Reasoning model for everything: cost/latency blow-up, overthinking simple tasks.
- Thinking budget uncapped in agentic loops: runaway spend per request.
- Assuming longer thought always helps; diminishing and occasionally negative returns past a point.
- Evaluating reasoning gains on benchmarks unlike your workload; measure per task family.
- Hiding latency: users need progress/streaming for long thinks, or abandonment.
- Reasoning over missing facts: computation cannot substitute for retrieval/tools.

## Interview follow-ups

**Q: When does test-time compute pay off?** A: Multi-step, verifiable, high-value problems — maths, code, planning, analysis — where accuracy gain per thinking token beats alternatives. It wastes money on simple, latency-critical or information-bound tasks. Route by difficulty and stakes.

**Q: How do you set thinking budgets?** A: Empirically per task family: sweep budgets on a golden set, plot accuracy vs cost/latency, pick the knee, and tier by request value. Cap budgets, add timeouts and fallbacks, monitor cost per successful outcome.

**Q: Reasoning model vs bigger standard model?** A: Different levers: parameters raise general capability; thinking time raises per-problem search/checking. For hard reasoning, test-time compute often wins per dollar; for knowledge/fluency, model scale and retrieval matter more. Evaluate on your tasks.

**Q: UX for long-thinking features?** A: Async patterns: progress states, streaming summaries, notifications on completion, cancellation, and honest time expectations. Never block a conversational UI for a minute of silent thought.

## Cheat sheet

- Reasoning models trade thinking tokens (cost/latency) for hard-task accuracy.
- Route by difficulty × value; cap budgets; measure cost per successful outcome.
- Helps: maths, code, planning, analysis. Wastes: extraction, chat, recall.
- Retrieval fixes missing facts; reasoning fixes multi-step computation.
- Diminishing returns: find the knee per task family on golden sets.
