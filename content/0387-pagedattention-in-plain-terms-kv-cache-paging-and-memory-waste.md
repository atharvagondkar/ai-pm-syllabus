---
title: PagedAttention in plain terms: KV-cache paging and memory waste
group: Latest — Dec 2026 update
order: 387
---
# PagedAttention in plain terms: KV-cache paging and memory waste

> L11. Inference economics & vLLM for PMs (2026)

## Definition
PagedAttention is vLLM's memory-management technique for the KV cache — the stored key/value tensors that let a transformer attend to earlier tokens without recomputing them. Instead of reserving one contiguous memory block per request sized for the maximum sequence length, PagedAttention splits each sequence's KV cache into fixed-size blocks (pages) allocated on demand and mapped through a block table, exactly as operating systems page virtual memory. This near-eliminates fragmentation waste and lets many more requests share one GPU.

## Intuition
Reserving a whole hotel floor for every guest who might bring friends wastes most rooms. Paging is booking rooms as guests actually arrive, wherever they fit, with a directory saying who is where. The GPU's memory — the scarce resource in LLM serving — stops being stranded in half-empty reservations.

## Diagram

```text
KV cache as fixed blocks (pages), allocated on demand
  sequence A: [blk][blk][blk]     no giant pre-reserved slab
  sequence B: [blk][blk]          -> less waste, more concurrency
```

## How it works / Formal theory
KV cache size per token is determined by model architecture:

```
KV bytes/token = 2 (K and V) × layers × KV_heads × head_dim × bytes_per_element
example: 2 × 32 × 8 × 128 × 2 bytes (FP16) = 131,072 bytes ≈ 128 KB/token
a 4,000-token sequence → ~512 MB of KV cache
```

With contiguous allocation, a system must reserve for the maximum length (say 8,192 tokens) or risk failure, while typical sequences use a fraction — internal fragmentation — and freed blocks of mismatched sizes strand memory externally. Reported waste in naive systems reaches 60–80% of KV memory. Paging with small blocks (commonly 16 tokens) bounds waste to under one block per sequence. Consequences PMs feel: concurrency per GPU rises several-fold, which divides cost per request; long-context requests stop evicting everyone else; and block sharing enables prefix caching, where sequences with a common prefix point at the same physical blocks copy-on-write style. The trade-off is engineering complexity inside the engine — attention kernels must gather from scattered blocks — but as a consumer of vLLM you simply benefit. What still bites: KV cache competes with model weights for GPU memory, so context length, batch size, and model size trade against each other in one budget:

```
GPU memory = weights + KV cache pool + activations/overhead
max concurrent tokens ≈ KV pool bytes ÷ KV bytes per token
```

A 70B model in FP16 needs ~140GB of weights alone, spanning multiple GPUs before a single token is cached; quantisation and KV compression exist precisely to rebalance this budget.

## Worked example
Hypothetical: a 32-layer model with 128KB KV per token runs on an 80GB GPU; weights take 16GB (8B model, FP16), leaving ~60GB for KV after overhead. Token capacity ≈ 60GB ÷ 128KB ≈ 470,000 tokens. At an average sequence of 2,000 tokens, that is roughly 235 concurrent sequences. Under naive max-length reservation at 8,192 tokens per request, the same pool admits only ~57 requests regardless of actual length — a 4× concurrency difference from memory management alone, flowing straight into cost per request at fixed latency.

## Comparisons & trade-offs
| Allocation scheme | Memory waste | Concurrency | Complexity |
|---|---|---|---|
| Contiguous max-length reservation | Very high (internal fragmentation) | Low | Simple |
| Contiguous exact-size with compaction | Medium (external fragmentation, copying cost) | Medium | Medium |
| PagedAttention (block table) | Under one block per sequence | High; enables prefix sharing | Engine-internal complexity |

## Failure modes & traps
- **Context-length marketing:** advertising 128K context while KV capacity means a handful of such requests saturate the GPU; price and rate-limit by tokens, not requests.
- **Weights crowd out cache:** bigger model, less room for KV, lower concurrency — total throughput can fall as model size rises.
- **Ignoring KV in capacity plans:** sizing GPUs by weights alone and discovering concurrency limits in production.
- **Block-size amnesia in comparisons:** vendor throughput claims at short sequences do not transfer to long-context workloads; benchmark at your length distribution.

For product planning, KV arithmetic converts context-window marketing into capacity truth: doubling advertised context roughly halves the number of full-length sequences a GPU can hold, so context tiers should be priced and rate-limited as memory reservations, not free features. Prompt-length discipline in agent design — summarising history, retrieving instead of stuffing — is therefore a direct COGS lever. When evaluating models, KV bytes per token belongs on the comparison sheet beside quality scores: an architecture with fewer KV heads serves materially more concurrency on the same fleet.

## Interview follow-ups
**Q: Explain PagedAttention to an executive in two minutes.** A: Each conversation needs memory for its history; old systems reserved worst-case space per user and wasted most of the GPU. Paging allocates memory in small blocks as conversations actually grow, so several times more users share each GPU and cost per request falls.
**Q: Why does context length eat capacity?** A: KV cache grows linearly with tokens — around 128KB/token for a typical 8B-class model — so long prompts directly displace other requests.
**Q: What product decisions does this drive?** A: Token-based rate limits and pricing, context-length tiers, and prompt-length discipline in agent design.
**Q: How does paging enable prefix caching?** A: Shared prefixes reference the same physical blocks instead of duplicating KV memory per request.
**Q: Bigger model or more concurrency?** A: Compare quality gain against throughput loss from reduced KV pool, measured as cost per successful task at your latency SLO.

## Cheat sheet
- KV cache ≈128KB/token for an 8B-class FP16 model; scales with layers × KV heads.
- Paging bounds waste to <1 block/sequence vs 60–80% waste in naive allocation.
- GPU memory = weights + KV pool + overhead; concurrency is a memory budget.
- Long context displaces other requests — price and limit by tokens.
- Block sharing underpins prefix caching.
