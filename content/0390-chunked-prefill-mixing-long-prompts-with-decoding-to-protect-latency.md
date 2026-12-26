---
title: Chunked prefill: mixing long prompts with decoding to protect latency
group: Latest — Dec 2026 update
order: 390
---
# Chunked prefill: mixing long prompts with decoding to protect latency

> L11. Inference economics & vLLM for PMs (2026)

## Definition
Chunked prefill splits the processing of a long prompt into smaller chunks interleaved with decode steps for other requests, instead of running the entire prefill as one blocking operation. In mixed workloads — interactive chat sharing GPUs with document Q&A or agent steps carrying huge contexts — it prevents one large prompt from freezing token generation for everyone else, protecting tail latency at a small cost to peak throughput.

## Intuition
A single customer ordering catering for 200 people should not close the coffee counter for twenty minutes. Chunked prefill is the kitchen interleaving the catering prep between regular orders: the big job finishes slightly later, and nobody's coffee goes cold meanwhile.

## Diagram

```text
long prompt prefill --chunked--> interleaved with decode steps
  decode of running requests keeps flowing (latency protected)
```

## How it works / Formal theory
Prefill is compute-bound and parallel across prompt tokens; decode is bandwidth-bound and sequential per token. A scheduler running a 32K-token prefill in one go may occupy the GPU for hundreds of milliseconds, during which every decoding sequence stalls — visible as streaming freezes and p95/p99 inter-token latency spikes. Chunked prefill caps prefill tokens per scheduling step (a token budget, e.g. mixing a chunk of prefill with the current decode batch up to a total budget), so decode iterations keep flowing:

```
step budget B tokens: allocate decode sequences first, fill remainder with prefill chunk
stall per step ≈ time to process B tokens, bounded and predictable
trade-off: slightly lower peak throughput, much better tail latency (p95/p99 TPOT, TTFT for others)
```

The chunk size is the dial: smaller chunks smooth latency further but add scheduling overhead and can delay the long prompt's own TTFT; larger chunks approach the old blocking behaviour. Workload mix decides value: pure chat with short prompts gains little; mixed chat plus long-document or long-agent-context traffic gains a lot. It composes with continuous batching and prefix caching — cached prefix tokens need no prefill at all, shrinking the chunk problem. PM relevance is SLO design: if the product promises fluid streaming while also accepting 100K-token documents on the same fleet, chunked prefill (or separate pools) is how both promises coexist; measure inter-token latency percentiles under realistic mixed load, not in homogeneous benchmarks.

## Worked example
Hypothetical: a fleet serves chat (median prompt 600 tokens) plus document analysis (median 28K tokens). Without chunking, document prefills stall decode: chat p99 inter-token latency hits 1.4s, users see frozen streams, and complaints spike despite fine averages. Enabling chunked prefill with a step budget that reserves decode capacity brings chat p99 inter-token latency to 220ms; document TTFT rises from 2.1s to 2.6s median, acceptable for an analysis feature with progress UI. Overall throughput falls ~4%. The PM trade is explicit: 4% capacity for a streaming experience that does not freeze — and separate pools remain the fallback if document volume grows to dominate.

## Comparisons & trade-offs
| Approach | Tail latency (mixed load) | Throughput | Complexity |
|---|---|---|---|
| Full prefill blocking | Poor; decode stalls | Highest peak | None |
| Chunked prefill | Protected p95/p99 | Slightly lower | Scheduler tuning |
| Separate pools by workload | Protected by isolation | Utilisation loss per pool | Capacity management |
| Prefill/decode disaggregation | Protected, specialised hardware | High at scale | Highest operational complexity |

## Failure modes & traps
- **Average-latency blindness:** means look fine while p99 streaming freezes; measure inter-token percentiles under mixed load.
- **Chunk too small:** scheduling overhead and delayed long-prompt TTFT; tune budget against both SLOs.
- **Homogeneous benchmarks:** tuning on chat-only load, then shipping document features onto the same fleet.
- **Ignoring prefix cache interaction:** cached prefixes shrink prefill; size chunks for uncached reality.
- **Fairness starvation:** endless decode priority starves long prefills; budgets must guarantee prefill progress.

Operationally, chunked prefill interacts with admission control: when many long prompts arrive together, the scheduler must decide whose chunks proceed and whose wait, which is a fairness and tiering decision disguised as a kernel parameter. Premium interactive tenants should see their decode protected first; batch document jobs absorb delay. Expose the relevant knobs — maximum prefill chunk, decode priority, per-tenant budgets — as policy the PM can reason about, and load-test the exact mix of prompt lengths production sends, including the pathological 95th-percentile document, before promising streaming quality in a contract.

## Interview follow-ups
**Q: Why do long prompts hurt other users?** A: Prefill is a large compute burst; run blocking, it stalls decode iterations for every concurrent sequence, spiking tail inter-token latency.
**Q: Chunked prefill versus separate pools?** A: Chunking shares capacity efficiently with a small throughput cost; separate pools isolate completely but waste utilisation — choose by mix stability and SLO strictness.
**Q: What do you measure to tune it?** A: p95/p99 inter-token latency and TTFT by workload class under realistic mixed load, plus throughput delta.
**Q: When is chunking unnecessary?** A: Homogeneous short-prompt workloads, or where prefix caching already removes most prefill.
**Q: Product implication for document features?** A: Progress UI and TTFT expectations can absorb slightly slower long-prompt starts in exchange for protecting interactive tiers.

## Cheat sheet
- Prefill = compute burst; decode = steady stream. Blocking prefill freezes streams.
- Chunked prefill: token budget per step, decode protected, prefill interleaved.
- Cost: small throughput loss and slower long-prompt TTFT; gain: tail latency.
- Tune under mixed-load percentiles, not averages or homogeneous benchmarks.
- Alternatives: separate pools, disaggregated prefill/decode at scale.
