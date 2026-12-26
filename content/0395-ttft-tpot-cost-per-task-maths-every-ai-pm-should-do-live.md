---
title: TTFT, TPOT & cost-per-task maths every AI PM should do live
group: Latest — Dec 2026 update
order: 395
---
# TTFT, TPOT & cost-per-task maths every AI PM should do live

> L11. Inference economics & vLLM for PMs (2026)

## Definition
TTFT (time to first token) and TPOT (time per output token) decompose LLM latency into the wait before generation starts and the speed of generation thereafter. Together with throughput, concurrency, and GPU price, they let a PM convert any serving setup into cost per task, cost per successful task, and gross margin — live, on a whiteboard, under questioning. This arithmetic is the core quantitative skill of AI product management.

## Intuition
TTFT is how long the restaurant takes to bring the first dish; TPOT is the pace courses arrive after. Users forgive a short wait if food then flows; they abandon when nothing arrives or the flow stutters. Finance cares about a third number: how many tables each kitchen serves per hour, which sets cost per meal.

## Diagram

```text
TTFT = time to first token     TPOT = time per output token
latency ~= TTFT + output_tokens x TPOT
cost/task = (in_tokens x p_in + out_tokens x p_out) / success rate
```

## How it works / Formal theory
End-to-end latency for a streamed response:

```
latency ≈ queue wait + TTFT + (output_tokens − 1) × TPOT
TTFT    ≈ queue + prefill time (grows with prompt length, shrinks with cache hits)
TPOT    ≈ decode step time (grows with batch size and model size)
throughput (tokens/sec/GPU) ≈ batch_size / TPOT at that batch
```

Cost conversion from GPU rental:

```
cost per 1M output tokens = GPU $/hour × 1e6 / (tokens/sec × 3600)
cost per task = (input_tokens×p_in + output_tokens×p_out)  [API]
              or GPU $/hour ÷ tasks/hour at target utilisation  [self-host]
cost per successful task = total spend / successful tasks
gross margin = (price − fully loaded cost per task) / price
```

Fluency means holding reference magnitudes: interactive streaming feels fluid around TPOT 20–50ms (20–50 tokens/sec/user); TTFT under ~1s feels responsive, beyond ~3s needs progress UI; a GPU at $2/hour delivering 3,000 output tokens/sec produces tokens at about $0.19 per million. Sensitivity analysis is the interview skill: 10× usage at fixed price, output length doubling (reasoning models), cache-hit rate falling, utilisation dropping from 60% to 30% (doubling self-host unit cost). Always state assumptions — token counts per task, success rate, utilisation, price — and show which assumption the decision is most sensitive to. Include the full cost stack where material: input tokens, tool calls, judge/eval overhead, human review, retries. Retries deserve emphasis: a 10% retry rate is a 10% cost multiplier hiding in reliability data.

## Worked example
Hypothetical: price an AI support-resolution feature. Per task: 4,000 input tokens, 600 output tokens, success rate 85%. API prices (hypothetical): $1.50/1M input, $6/1M output. Cost per task = 4,000×1.5e-6 + 600×6e-6 = $0.006 + $0.0036 ≈ $0.0096. Cost per successful task ≈ $0.0113. At a price of $0.10 per resolution, gross margin on inference alone is ~89% — healthy. Stress it: reasoning mode triples output tokens to 1,800 and success rises to 90%: cost per success becomes (0.006 + 0.0108)/0.90 ≈ $0.0187, still fine. The dangerous sensitivity is elsewhere: if average input balloons to 40K tokens via full-document context, input cost alone is $0.06/task and margin collapses — hence retrieval and prefix caching are margin features, and the PM who did this maths live catches it in design review.

## Comparisons & trade-offs
| Lever | Latency effect | Cost effect | Watch out |
|---|---|---|---|
| Smaller/faster model | TTFT and TPOT improve | Falls | Quality delta on hard slices |
| Larger batch | TPOT worsens | Cost/token falls | Tail latency, queueing |
| Prefix caching | TTFT falls on hits | Input cost falls | Hit-rate discipline |
| Shorter outputs | End-to-end falls | Output cost falls | Completeness/quality |
| Streaming UI | Perceived latency falls | Neutral | Does not fix slow TTFT |
| Speculative decoding | TPOT improves at low batch | May rise at saturation | Acceptance rate by workload |

## Failure modes & traps
- **Mean latency:** p95 TTFT/TPOT by slice is what users feel; averages hide document-length and peak-hour tails.
- **Token-count amnesia:** pricing from output tokens while input context dominates the bill.
- **Utilisation-free self-host maths:** cost per token at 100% utilisation quoted for a fleet running at 40%.
- **Success-free costing:** cheap tasks that fail are not cheap; divide by successes.
- **Retry invisibility:** reliability retries multiplying spend outside the pricing model.

Whiteboard fluency also means converting between units without hesitation: tokens per second to tasks per hour, GPU hours to monthly COGS, latency percentiles to user experience. Practise with your own product's numbers until the conversions are reflexes, and keep a one-page reference of current unit prices, token counts per task, and success rates. In interviews and design reviews, the candidate who states assumptions, does the arithmetic visibly, and identifies the binding sensitivity is demonstrating exactly the judgement the role requires.

## Interview follow-ups
**Q: Price this AI feature and defend margin at 10× usage.** A: State tokens/task, success rate, unit prices, cost per successful task, margin; then show sensitivities — input length, output length, utilisation, cache hits — and which guardrails (budgets, tiering, routing) protect margin at scale.
**Q: TTFT is 4s, TPOT is great. Problem?** A: Yes for interactive use: long silent wait drives abandonment; fix with caching, shorter prompts, faster prefill, or progress/streaming UX.
**Q: How fast must streaming be?** A: TPOT roughly 20–50ms feels fluid; beyond ~100ms/token reading outpaces generation and users perceive lag.
**Q: Self-host or API on cost?** A: Convert both to cost per successful task at forecast utilisation and volume shape; break-even volume decides.
**Q: Output tokens doubled after enabling reasoning. Response?** A: Recompute cost per success with the quality gain; budget reasoning by task value and route easy tasks to fast paths.

## Cheat sheet
- Latency ≈ queue + TTFT + (output−1)×TPOT. Report percentiles by slice.
- Cost/1M tokens = GPU $/hour ×1e6 ÷ (tokens/sec ×3600).
- Cost per successful task = spend ÷ successes; include retries and review.
- Reference: TPOT 20–50ms fluid; TTFT <1s responsive; input length is the margin killer.
- Always show assumptions and the sensitivity that matters most.
