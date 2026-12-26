---
title: KV-cache tiering & offloading: GPU/CPU/disk cache hierarchies
group: Latest — Dec 2026 update
order: 393
---
# KV-cache tiering & offloading: GPU/CPU/disk cache hierarchies

> L11. Inference economics & vLLM for PMs (2026)

## Definition
KV-cache tiering stores attention cache across a memory hierarchy — hot blocks in GPU HBM, warm blocks in CPU RAM, cold blocks on local disk or network storage — so prefixes and long contexts can be retained far beyond GPU memory and reloaded instead of recomputed. Offloading moves blocks down tiers under memory pressure and promotes them on reuse. For PMs, tiering shapes the economics of long-context and cache-augmented products: hit rates by tier determine latency and cost.

## Intuition
A chef keeps tonight's ingredients on the counter, staples in the pantry, and bulk goods in the basement. Counter space is tiny and fast; the basement is vast and slow. KV tiering is the same logistics for model memory: keep what is reused constantly on the GPU, and accept a fetch delay for the rest rather than cooking from scratch.

## Diagram

```text
GPU KV cache (hot) --> CPU RAM (warm) --> disk (cold)
  reuse across requests/sessions; eviction + hit-rate economics
```

## How it works / Formal theory
Each tier trades capacity against bandwidth and latency. GPU HBM offers terabytes/sec; CPU RAM over PCIe/NVLink is an order of magnitude slower; NVMe disk slower again; network storage slowest but effectively unbounded and shareable across machines. Reloading a cached prefix of length L tokens costs transfer time proportional to KV bytes (L × ~128KB/token for an 8B-class model), while recomputing it costs prefill compute. Tiering wins when transfer is faster or cheaper than recompute and when reuse probability justifies retention:

```
reload time ≈ KV bytes / tier bandwidth
recompute time ≈ prefill time for L tokens on GPU
keep in tier if P(reuse) × (recompute cost − reload cost) > storage + eviction cost
```

Workloads that benefit: cache-augmented generation (CAG) with a fixed corpus preloaded as KV, multi-turn agents with long histories resumed across sessions, document Q&A where the same large document is queried repeatedly, and shared system/tool prefixes across a fleet. Failure shape is the latency cliff: a request whose prefix sits on disk shows TTFT seconds worse than GPU-resident peers, so p95/p99 TTFT by tier-hit is the metric, alongside hit rate by tier and eviction rates. Policies matter: admission (what earns tier space), eviction (LRU and variants), and prefetching (promote likely-needed blocks during idle bandwidth). Multi-tenant concerns mirror prefix caching: shared tiers need isolation/salting for sensitive content, and a shared network cache is a data store subject to retention and deletion policy.

## Worked example
Hypothetical: a legal document-QA product loads 40K-token contracts repeatedly. Recomputing prefill per question costs ~3.5s TTFT and substantial compute. With tiering, contract KV blocks persist on NVMe after first load; reload takes ~0.6s, and hot contracts promote to GPU memory during active matters. Measured: 78% of questions hit disk-or-better tiers, median TTFT falls from 3.5s to 0.8s, prefill compute falls 65%. The p99 tail is first-ever contract loads at 3.8s, handled with progress UI and pre-warming on upload. Storage cost for retained KV is tracked per customer and folded into tier pricing, since heavy archivists consume disk that light users subsidise otherwise.

## Comparisons & trade-offs
| Tier | Capacity | Reload speed | Best for |
|---|---|---|---|
| GPU HBM | GBs–tens of GB | Fastest (no reload) | Active sequences, hot prefixes |
| CPU RAM | Hundreds of GB | Fast transfer | Warm prefixes, session resume |
| NVMe disk | TBs | Moderate | Document/corpus KV, CAG |
| Network/object storage | Effectively unbounded | Slowest; shareable fleet-wide | Cold archives, cross-node sharing |
| Recompute (no cache) | Infinite | Prefill compute cost | Rarely reused, short prefixes |

## Failure modes & traps
- **Latency cliffs:** tier misses produce TTFT outliers that averages hide; report TTFT by hit tier.
- **Eviction thrash:** working set larger than tiers cycle blocks without reuse; admission policy matters more than raw capacity.
- **Storage cost surprise:** retained KV per customer grows unbounded without retention limits and pricing.
- **Privacy in shared tiers:** cached KV encodes content; isolation, encryption, and deletion must cover every tier.
- **Stale corpus KV:** document updated but cached KV retained; version keys must include document version.

Prefetching and admission policies can be driven by product signals: a document opened in the UI, a matter scheduled for tomorrow, a customer entering a known workflow — each predicts KV reuse better than generic recency. Expose cache-warming hooks to the product layer where privacy permits. Conversely, speculative retention of every user's context indefinitely creates a growing stored-data liability; retention windows tied to subscription tier align the storage bill with revenue and give customers a comprehensible policy.

## Interview follow-ups
**Q: When is KV tiering worth it?** A: Repeated long prefixes/contexts where reload beats recompute: document Q&A, CAG corpora, resumed agent sessions; not for short one-off prompts.
**Q: What metrics do you watch?** A: Hit rate by tier, TTFT percentiles by hit tier, eviction rate, storage per customer, and prefill compute saved.
**Q: How do you handle the cold-load tail?** A: Pre-warm on upload, progress UI, admission of likely-reused content, and pricing that reflects storage.
**Q: Tiering versus bigger GPU memory?** A: Tiering extends effective capacity orders of magnitude cheaper per GB, at reload latency; GPU memory is for the hot working set.
**Q: Privacy requirements?** A: Per-tenant isolation/salting, encryption at rest, retention and erasure covering disk/network tiers.

## Cheat sheet
- Hierarchy: GPU HBM → CPU RAM → NVMe → network; capacity up, bandwidth down.
- Keep blocks when P(reuse) × (recompute − reload) beats storage cost.
- Metrics: hit rate and TTFT percentiles by tier; watch latency cliffs.
- Version cache keys with document/prompt versions; pre-warm predictable loads.
- Retained KV is stored customer data: price it, protect it, delete it on request.
