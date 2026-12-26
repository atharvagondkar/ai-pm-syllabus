---
title: Continuous batching: iteration-level scheduling and the latency/throughput dial
group: Latest — Dec 2026 update
order: 388
---
# Continuous batching: iteration-level scheduling and the latency/throughput dial

> L11. Inference economics & vLLM for PMs (2026)

## Definition
Continuous batching (iteration-level scheduling) is the serving technique where requests join and leave the running batch at every token-generation step, rather than waiting for a fixed batch to finish entirely. As soon as one sequence emits its final token, a waiting request takes its slot in the next iteration. Combined with large batch sizes, it keeps the GPU saturated with useful work and is a primary reason modern serving engines achieve high throughput.

## Intuition
Static batching is a bus that leaves only when every passenger has reached their stop — short-trip riders wait for the longest journey. Continuous batching is a bus where passengers board and alight at every stop: seats never travel empty, but a fuller bus also stops more often, slightly slowing each individual trip.

## Diagram

```text
requests arrive continuously
        |
        v
scheduler admits/evicts per iteration (not per request)
        |
   dial: throughput up  <-->  per-request latency up
```

## How it works / Formal theory
LLM decode is memory-bandwidth-bound: generating one token requires reading all model weights, whether for 1 sequence or 64. Batching amortises that read across sequences, so throughput rises steeply with batch size until compute or KV-cache capacity binds. The cost is per-token latency: each iteration takes longer with more sequences, so time per output token (TPOT) degrades as batch grows. The scheduler's dial:

```
throughput ≈ batch_size ÷ iteration_time(batch_size)     # tokens/sec, rises then flattens
TPOT       ≈ iteration_time(batch_size)                   # per-user speed, worsens with batch
latency SLO + arrival rate → max sustainable batch → cost per token
```

Prefill (prompt processing) is compute-heavy and can stall decode iterations if scheduled naively; chunked prefill addresses that separately. Scheduling policies add fairness and priority: first-come-first-served is simple but lets long generations monopolise slots; priority tiers let paid or interactive traffic preempt batch/offline work, enabling product tiers — premium users get small-batch low latency, free or background jobs fill remaining capacity at high batch. The PM owns this dial through SLOs: define p95 TPOT/TTFT per tier, let engineering tune max batch and scheduler settings to meet them at minimum cost, and revisit when traffic mix shifts. Queueing matters at saturation: when arrivals exceed service rate, waiting time explodes non-linearly, so capacity planning targets utilisation with headroom rather than 100%.

## Worked example
Hypothetical: a serving GPU at batch 8 delivers 900 output tokens/sec with TPOT 9ms; at batch 64 it delivers 3,400 tokens/sec with TPOT 19ms; at batch 128, 4,200 tokens/sec with TPOT 30ms. An interactive chat tier promising fluid streaming needs TPOT under ~25ms, so batch caps near 96 for that pool. A nightly summarisation job has no latency SLO and runs at batch 128+ on spare capacity, cutting its cost per token roughly 4× versus small-batch serving. Same hardware, two products, separated by a scheduling policy the PM specified.

## Comparisons & trade-offs
| Batching regime | Throughput | Per-user latency | Use |
|---|---|---|---|
| No/small batch | Low; GPU mostly idle | Best TPOT | Premium interactive, low volume |
| Static batching | Medium; padding and straggler waste | Variable | Legacy serving |
| Continuous, large batch | High; near GPU saturation | Degraded TPOT, queueing at peaks | Cost-sensitive, batch/offline |
| Continuous + priority tiers | High overall | Protected for priority tier | Mixed free/paid or online/offline |

## Failure modes & traps
- **Throughput-maximal defaults:** batch tuned for tokens/sec while p95 latency breaches the product promise.
- **Straggler monopolisation:** a few very long generations occupy slots; need length-aware scheduling or step budgets.
- **Queueing cliff:** running at ~100% utilisation makes wait times explode with small arrival spikes; keep headroom.
- **One pool for all tiers:** free-tier floods degrade paid latency; priority scheduling or separate pools.
- **Benchmark mismatch:** vendor throughput at batch 256 quoted for a product whose SLO caps batch at 32.

Scheduling policy also encodes fairness between tenants: without per-tenant limits, one customer's batch flood fills the batch and degrades everyone's TPOT, a noisy-neighbour problem at token granularity. Token-bucket rate limits, weighted fair queueing, and per-tier batch pools are the standard defences. Long generations deserve explicit policy too — maximum output tokens per request by tier prevents a single runaway generation from occupying a slot for minutes. These are product rules with revenue consequences, so they belong in pricing and tier definitions, not buried in engine flags nobody reviews.

## Interview follow-ups
**Q: Why does batching make tokens cheaper?** A: Decode reads all weights per step regardless of batch size; more sequences per step amortise that memory traffic, raising tokens/sec per GPU until compute or KV capacity binds.
**Q: What is the latency/throughput dial in product terms?** A: Bigger batches cut cost per token but slow each user's stream; tiers can price that difference explicitly.
**Q: Chat p95 latency degrades at peak. Options?** A: Cap batch for the interactive pool, add priority scheduling, shed or queue batch work, add capacity, or route overflow to API — chosen by margin and SLO.
**Q: How do you set max batch size?** A: From the latency SLO: largest batch whose p95 TPOT/TTFT still meets tier promises at expected arrival rates, verified under load test.
**Q: Static versus continuous batching?** A: Continuous refills slots every iteration, eliminating straggler idle time; it is table stakes in modern engines.

## Cheat sheet
- Decode is bandwidth-bound; batching amortises weight reads across sequences.
- Throughput rises with batch; TPOT worsens — the scheduler dial is a product decision.
- Priority tiers: premium latency protected, batch work fills spare capacity.
- Keep utilisation headroom; queueing delay explodes near saturation.
- Benchmark throughput at the batch size your latency SLO actually allows.
