---
title: inference economics
group: TRACK B — AI Product Management (core to frontier)
order: 203
---
# inference economics

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Inference economics is the cost structure of running AI models in production: cost per token, per request and per successful task, driven by model size, context length, output length, batching, caching, hardware utilisation and provider pricing. It determines gross margin, pricing viability and which product designs are affordable at scale.

## Intuition
Training is a headline; inference is the rent. Every user action that calls a model spends money, and AI features invert normal software economics: marginal cost is real, variable and sometimes larger than revenue per user. Products that ignore inference economics grow into losses; products that design for it — shorter contexts, smaller models, caching, asynchronous batching — turn cost into a competitive weapon.

## Diagram

```text
Cost/task = (input tok x p_in + output tok x p_out) x calls x retries
Margin = (price - inference - infra - support) / price
```

## How it works / Formal theory
Cost drivers: **input tokens** (system prompt, history, retrieved chunks — often the hidden bulk), **output tokens** (usually priced several times input), **model tier**, **latency requirements** (real-time premium versus batch discounts, often ~50% for async), **caching** (prompt/prefix caching can cut repeated input cost sharply), and **utilisation** if self-hosting (GPU cost per hour divided by achieved throughput; idle capacity is pure loss). Unit economics:

```
cost per task = (input_tokens × p_in + output_tokens × p_out) × calls_per_task × retry_factor
gross margin = (price − inference − infra − support) ÷ price
```

Levers: route to smaller models, compress context, retrieve fewer and better chunks, cap output length, cache prefixes and common answers, batch offline work, use structured outputs to cut retries, and design UX that avoids speculative generation nobody reads. Measure cost per successful task, not per call: a cheap model needing three retries and a human fix may cost more than a frontier model succeeding once. Forecast with volume scenarios; usage-based features need per-user cost guardrails, rate limits and abuse controls because a single heavy user or bot can erase margin.

## Worked example (hypothetical)
Hypothetical: document Q&A feature, 100,000 questions monthly. Naive design: 8,000 input tokens (whole document) + 500 output, frontier pricing assumed $3/$15 per million tokens: cost per question = 0.008×3 + 0.0005×15 = $0.0315, monthly $3,150. Optimised: retrieval sends 1,500 tokens, prefix cache hits on system prompt, mid-tier model at $0.50/$1.50 per million: ≈ 0.0015×0.5 + 0.0005×1.5 = $0.0015, monthly $150 — a 21× reduction with equal measured answer quality (hypothetical). The product decision was context design, not model negotiation.

## Comparisons & trade-offs
| Lever | Saving potential | Quality risk | Effort |
|---|---|---|---|
| Model routing / smaller models | 5–20× | Medium, slice-dependent | Medium |
| Context compression, better retrieval | 2–5× | Low if done well | Medium |
| Prompt/prefix caching | Up to ~90% of cached input | None | Low |
| Batch/async processing | ~50% typical | None, latency only | Low |
| Output caps, structured formats | 20–50% | Low | Low |
| Self-hosting open weights | Varies | Ops and capability risk | High |

## Failure modes & traps
- **Free-tier inference bleed**: unlimited AI usage on flat pricing; heavy users and bots consume margin.
- **Context creep**: history and retrieval grow unbounded; cost per request doubles while quality flatlines or drops.
- **Retry multiplication**: malformed outputs and agent loops silently multiply calls per task.
- **Latency premium by default**: real-time frontier calls for work that could batch overnight.
- **Cost measured per call**, hiding failed tasks, human fixes and support cost.

## Interview follow-ups
**Q: How do you estimate AI feature margin?** A: Tokens per task by component, calls and retries per task, model mix after routing, cache hit rate, then volume scenarios against price; include support and human-review cost.
**Q: Usage grows 10×. What breaks first?** A: Margin if pricing is flat, rate limits, and tail latency; pre-build routing, caching, budgets and usage tiers.
**Q: Self-host or API?** A: API until volume, data control or latency justify operating GPUs at high utilisation; self-hosting at low utilisation is usually dearer.
**Q: How do you cut cost without hurting quality?** A: Context discipline, caching, routing with eval gates, output caps — measured on golden sets before and after.

## Cheat sheet
- Cost/task = tokens × price × calls × retries; output tokens cost most.
- Input context is the hidden bulk; retrieve less, cache prefixes.
- Batch async work; reserve real-time frontier for interactive need.
- Optimise cost per successful task, including human fixes.
- Per-user budgets and abuse controls protect margin.

## Metrics and rollout
Instrument tokens, calls, cache hits, retries and cost per task, per feature and per customer segment, with alerts on cost-per-successful-task drift. Put inference cost into product reviews next to revenue so trade-offs are visible. Roll out cost optimisations behind eval gates: shadow, canary, then full, verifying quality slices hold. Revisit pricing when model prices fall — decide explicitly whether savings drop to margin, fund quality, or lower price to grow, rather than letting the default happen by accident.

## Cost governance in practice
Give every feature and major customer segment a visible inference budget with alerts at 50, 80 and 100 percent, and a named owner who can explain variance. Show engineers cost impact in development — token counts per test run, cost per eval — so efficiency is designed in rather than retrofitted. Finance partnership matters: forecast inference as a variable cost tied to usage drivers, with scenarios for model price changes in both directions. When costs spike, diagnose by component — context growth, retry loops, traffic mix, abuse — before reaching for quality cuts. The cheapest token is the one never sent; the most expensive is the one that produces a wrong answer requiring human repair.
