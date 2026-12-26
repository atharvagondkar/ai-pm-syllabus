---
title: token budgeting and token economics (yield per token)
group: TRACK B — AI Product Management (core to frontier)
order: 129
---
# Token budgeting and token economics (yield per token)

## Definition

Token budgeting is allocating a finite token allowance across system instructions, examples, retrieved context, history, tool results, and output, per request and per product. Token economics evaluates whether those tokens earn their keep: yield per token is the useful outcome — successful tasks, resolved tickets, correct extractions — produced per thousand tokens consumed, counting input, output, retries, and reasoning tokens. Because providers price input and output differently and output is usually several times dearer, token decisions are margin decisions, and a PM who cannot model them cannot price an AI feature.

## Intuition

Tokens are the raw material your factory burns. Input tokens are ingredients delivered to the line; output tokens are finished goods that cost more to produce. A recipe using twice the ingredients for a 2% better product may be culinary genius and commercial folly. Yield per token asks the factory question: how many good units per tonne of input — and which ingredient is actually contributing?

## How it works

Build the unit model first. For each request type, measure average and p95 input/output tokens, cache hit rate (cached input often discounted heavily), retry rate, and success rate. Then:

```
cost per request       = in_tokens x p_in x (1 - cache_discount x hit_rate)
                       + out_tokens x p_out
cost per success       = cost per request / success_rate
yield per 1K tokens    = successes / (total tokens / 1000)
gross margin per user  = revenue per user - requests x cost per request - review cost
```

Budget allocation follows marginal value. Ablate context components on the golden set: remove few-shot examples, halve retrieved passages, summarise history, shorten output spec — and keep each component only if its quality gain per token beats alternatives. Output discipline is usually the richest vein: verbose answers, exposed reasoning, and repeated caveats burn the expensive token type. Structured short outputs, length caps, and "answer, then optional detail on request" patterns cut cost and often improve user experience simultaneously.

Model routing is token economics at the portfolio level: small models for classification and extraction, frontier models for hard reasoning, reasoning budgets matched to difficulty. Batch APIs (asynchronous, often ~50% cheaper) suit offline workloads; prompt caching suits stable system prompts and document prefixes; both change the optimal design if planned for rather than discovered later.

Forecasting matters as much as optimisation: usage grows with engagement, power users cost disproportionately, and a viral feature can turn a rounding-error line item into the largest cost in the P&L. Set per-user and per-feature budgets, alerts on cost per success drift, and graceful degradation (smaller model, shorter context) when budgets bind.

## Diagram

```text
        [Tokens in/out measured]
            |
            v
        [Cache hit rate + retries]
            |
            v
        [Cost per request]
            |
            v
        [Cost per success]
            |
            v
        [Yield per 1K tokens optimised]
```

## Worked example

Hypothetical: an assistant costs $0.045 per request at 82% success, so $0.055 per success, on 4 million requests/month = $180,000. Ablation finds: few-shot examples (800 input tokens) add 3 points of success — keep. Retrieved passages beyond the top 4 (2,400 tokens) add 0.3 points — cut to top 4. Output verbosity averages 650 tokens; a tighter format spec brings 380 with equal satisfaction — cut. History summarisation halves history tokens at equal quality. New cost: $0.026 per request at 81.6% success = $0.032 per success, saving roughly $92,000/month, which funds human review for the hardest slice. Hypothetical numbers; ablation-driven budgeting is the method.

## Comparisons & trade-offs

| Lever | Saves | Risks | Measure |
|---|---|---|---|
| Fewer retrieved passages | Input tokens, latency | Missed evidence | Success vs passage count |
| Shorter outputs | Expensive output tokens | Missing nuance | Satisfaction, follow-up rate |
| Smaller/routed models | Both token types' price | Quality on hard tail | Success by difficulty slice |
| Prompt caching | Input cost on stable prefixes | Stale prefix design | Cache hit rate |
| Batch API | ~Half price, async | Latency | SLA fit per workload |

## Failure modes & traps

- Optimising cost per request while success rate falls faster — cost per success is the metric.
- Counting only model tokens, ignoring retries, guardrails, embeddings, and human review.
- Letting output verbosity grow because demos look impressive.
- No per-user budgets, so a few power users or an abuse loop set your cloud bill.
- Caching unstable prefixes and wondering why hit rates are near zero.
- Pricing the product before modelling token costs at realistic engagement.

## Interview follow-ups

**Q1. How do you budget tokens?** Measure tokens and success by request type, ablate each context component for marginal yield, and allocate where quality per token is highest.

**Q2. Input versus output token strategy?** Output is pricier; I enforce length and format discipline, and use caching plus retrieval precision on the input side.

**Q3. How does routing fit token economics?** Match model price to task difficulty; blended cost per success beats any single-model choice when difficulty varies.

**Q4. What alerts do you set?** Cost per success, tokens per request, cache hit rate, and per-user spend anomalies, with degradation paths defined in advance.

**Q5. How do you price an AI feature?** From cost per success at forecast engagement, plus review and infrastructure, with margin headroom for usage growth and model price changes.

## Cheat sheet

- Cost per success = cost per request ÷ success rate. Optimise that.
- Yield per token: ablate every context component; keep what earns.
- Output tokens cost most; format and length discipline pays.
- Routing, caching, batch pricing change the optimum — design for them.
- Per-user/feature budgets with graceful degradation.
