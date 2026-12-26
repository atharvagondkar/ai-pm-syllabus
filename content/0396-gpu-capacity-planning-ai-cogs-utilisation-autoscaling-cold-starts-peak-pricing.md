---
title: GPU capacity planning & AI COGS: utilisation, autoscaling, cold starts, peak pricing
group: Latest — Dec 2026 update
order: 396
---
# GPU capacity planning & AI COGS: utilisation, autoscaling, cold starts, peak pricing

> L11. Inference economics & vLLM for PMs (2026)

## Why this matters

GPU capacity planning & AI COGS: utilisation, autoscaling, cold starts, peak pricing is a load-bearing topic: interviewers probe it because it separates memorised vocabulary from judgement about a real product decision. A strong answer connects the concept to user value, metric movement, cost and risk — in that order — and states the trade-off explicitly instead of listing features.

## Core intuition

[P0] Capacity is the product constraint: forecast demand, utilisation targets, autoscaling lag, cold-start UX, reserved vs spot capacity. PM decisions: rate limits, queues, tiered latency, peak pricing. Metrics: utilisation, queue time, margin by cohort. Interview: do the cost/latency maths live and state the product decision it drives. Learn focus: plain-terms mechanics plus TTFT/TPOT, throughput and cost-per-task calculations. Source: vLLM documentation v0.34.0 (accessed Dec 2026) https://docs.vllm.ai/en/v0.34.0/features/automatic_prefix_caching/

Think of it as a contract: inputs you control, outputs you promise, and the conditions under which the promise fails. If you cannot state all three, you do not yet own the topic.

## Deep dive

- **[P0] Capacity is the product constraint** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Forecast demand** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Utilisation targets** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Autoscaling lag, cold-start UX, reserved vs spot capacity. PM decisions** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Tiered latency, peak pricing. Metrics** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Queue time, margin by cohort. Interview** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Do the cost/latency maths live and state the product decision it drives. Learn focus** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Plain-terms mechanics plus TTFT/TPOT** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Throughput and cost-per-task calculations. Source** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **VLLM documentation v0.34.0 (accessed Dec 2026) https://docs.vllm.ai/en/v0.34.0/features/automatic_prefix_caching/** — define it precisely, state when it applies, and name the failure mode when it is ignored.

## How to reason about it in an interview

1. **Clarify** — scope, users, scale, and the metric that defines success.
2. **Structure** — break GPU capacity planning & AI COGS: utilisation, autoscaling, cold starts, peak pricing into components or decision points before solving any of them.
3. **Quantify** — put rough numbers on user value, metric movement, cost and risk; labelled hypothetical numbers beat hand-waving.
4. **Decide** — pick an option, name what you are giving up, and state the evidence that would flip you.
5. **Guardrail** — failure modes, monitoring, rollback, and the human in the loop where one is needed.

## Worked example (hypothetical)

Suppose a team must apply GPU capacity planning & AI COGS: utilisation, autoscaling, cold starts, peak pricing under a fixed deadline with imperfect data. The winning move is rarely the most sophisticated option: it is the simplest version that (a) is measurable within one release cycle, (b) fails safely, and (c) leaves an upgrade path. State the baseline, the expected delta on the primary metric, the cost per unit of improvement, and the kill criterion before building. Numbers in an interview answer should be labelled as assumptions and sensitivity-checked: "if adoption is half my estimate, the decision still holds because...".

## Follow-up questions to expect

- How would you measure whether GPU capacity planning & AI COGS: utilisation, autoscaling, cold starts, peak pricing is working, and what is your guardrail metric?
- What breaks first at 10x scale, and what do you change then?
- What is the cheapest experiment that could prove your approach wrong?
- Where does a human need to stay in the loop, and what does that cost?
- How does this differ across AWS, Google Cloud and Azure if you had to deploy it tomorrow?

## Common traps

- Naming tools or frameworks instead of explaining the mechanism.
- Optimising one axis (user value) while silently wrecking another.
- No baseline: claiming improvement without stating "compared to what".
- Treating a demo result as production evidence; no eval, no monitoring, no rollback.

## Cheat sheet

| Question | One-line answer shape |
| --- | --- |
| What is it? | Problem, mechanism, boundary — in that order |
| Why now? | The metric or risk that changed |
| How measured? | Primary metric + guardrail + eval method |
| What breaks? | First failure at scale + mitigation |
| Trade-off? | What you gave up, and the flip condition |

## Mastery check

- Explain GPU capacity planning & AI COGS: utilisation, autoscaling, cold starts, peak pricing in 60 seconds without jargon, then again in 3 minutes with depth.
- Give one example where it is the wrong choice, and say what you would do instead.
- Sketch the measurement plan: metric, baseline, target, guardrail, review cadence.
