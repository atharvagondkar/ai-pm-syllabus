---
title: KV-cache tiering & offloading: GPU/CPU/disk cache hierarchies
group: Latest — Dec 2026 update
order: 393
---

# KV-cache tiering & offloading: GPU/CPU/disk cache hierarchies

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
KV-cache tiering stores attention cache across a memory hierarchy — hot blocks in GPU HBM, warm blocks in CPU RAM, cold blocks on local disk or network storage — so prefixes and long contexts can be retained far beyond GPU memory and reloaded instead of recomputed. Offloading moves blocks down tiers under memory pressure and promotes them on reuse. For PMs, tiering shapes the economics of long-context and cache-augmented products: hit rates by tier determine latency and cost.

## 2. Intuition
A chef keeps tonight's ingredients on the counter, staples in the pantry, and bulk goods in the basement. Counter space is tiny and fast; the basement is vast and slow. KV tiering is the same logistics for model memory: keep what is reused constantly on the GPU, and accept a fetch delay for the rest rather than cooking from scratch.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Tier hierarchy | GPU HBM (fast, scarce), CPU RAM (large, slower), disk/remote (vast, slowest) KV storage. | See failure table in section 9 |
| Offload & reload economics | Moving KV between tiers costs bandwidth and latency; reuse probability must justify it. | See failure table in section 9 |
| Session resumption | Tiered KV enables long pauses, multi-turn reuse and prefix sharing across requests/nodes. | See failure table in section 9 |

### 3.1 Tier hierarchy
GPU HBM (fast, scarce), CPU RAM (large, slower), disk/remote (vast, slowest) KV storage. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Offload & reload economics
Moving KV between tiers costs bandwidth and latency; reuse probability must justify it. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Session resumption
Tiered KV enables long pauses, multi-turn reuse and prefix sharing across requests/nodes. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="KV-cache tiering &amp; offloading: GPU/CPU/disk cache hierarchies diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Tier hierarchy</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Offload &amp; reload</tspan><tspan x="290" dy="15">economics</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Session resumption</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Each tier trades capacity against bandwidth and latency. GPU HBM offers terabytes/sec; CPU RAM over PCIe/NVLink is an order of magnitude slower; NVMe disk slower again; network storage slowest but effectively unbounded and shareable across machines. Reloading a cached prefix of length L tokens costs transfer time proportional to KV bytes (L × ~128KB/token for an 8B-class model), while recomputing it costs prefill compute. Tiering wins when transfer is faster or cheaper than recompute and when reuse probability justifies retention:

```
reload time ≈ KV bytes / tier bandwidth
recompute time ≈ prefill time for L tokens on GPU
keep in tier if P(reuse) × (recompute cost − reload cost) > storage + eviction cost
```

Workloads that benefit: cache-augmented generation (CAG) with a fixed corpus preloaded as KV, multi-turn agents with long histories resumed across sessions, document Q&A where the same large document is queried repeatedly, and shared system/tool prefixes across a fleet. Failure shape is the latency cliff: a request whose prefix sits on disk shows TTFT seconds worse than GPU-resident peers, so p95/p99 TTFT by tier-hit is the metric, alongside hit rate by tier and eviction rates. Policies matter: admission (what earns tier space), eviction (LRU and variants), and prefetching (promote likely-needed blocks during idle bandwidth). Multi-tenant concerns mirror prefix caching: shared tiers need isolation/salting for sensitive content, and a shared network cache is a data store subject to retention and deletion policy.

## 6. Deep mechanism: what experts actually manage
KV-cache tiering extends effective cache capacity beyond GPU memory by offloading blocks to CPU RAM or disk and reloading on reuse. It pays when prefixes or session contexts are reused after gaps — multi-turn conversations returning minutes later, shared document prefixes across users, agent state surviving pauses. It fails when reuse is rare or reload latency exceeds recompute cost: re-prefilling a 4k prefix may be faster than fetching it over a congested link. The design variables are admission policy (what earns tier space), eviction (LRU versus value-aware), and transfer scheduling that does not steal bandwidth from decode. Measure hit rate by tier and net latency saved versus recompute baseline.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
\text{Reuse wins iff } T_{reload} < T_{recompute}=\frac{\text{prefix tokens}}{\text{prefill throughput}}
$$

Compare reload time against re-prefill time for the same prefix; tiering only helps on the right side of this inequality.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a legal document-QA product loads 40K-token contracts repeatedly. Recomputing prefill per question costs ~3.5s TTFT and substantial compute. With tiering, contract KV blocks persist on NVMe after first load; reload takes ~0.6s, and hot contracts promote to GPU memory during active matters. Measured: 78% of questions hit disk-or-better tiers, median TTFT falls from 3.5s to 0.8s, prefill compute falls 65%. The p99 tail is first-ever contract loads at 3.8s, handled with progress UI and pre-warming on upload. Storage cost for retained KV is tracked per customer and folded into tier pricing, since heavy archivists consume disk that light users subsidise otherwise.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: 12k-token shared policy-document prefix, prefill throughput 9,000 tok/s gives recompute 1.33s. CPU-tier reload of about 1.9GB KV at effective 8GB/s = 0.24s plus overhead — clear win, TTFT falls about 1s on hits. Disk tier at 1.2GB/s = 1.6s — slower than recompute, so disk tier disabled for this prefix size. Hit rate 61% of requests; capacity: CPU tier holds 400 such prefixes. Policy: admit prefixes with observed reuse above threshold, evict by value density (hits x tokens saved per GB).

## 9. Comparisons, trade-offs and failure modes
| Tier | Capacity | Reload speed | Best for |
|---|---|---|---|
| GPU HBM | GBs–tens of GB | Fastest (no reload) | Active sequences, hot prefixes |
| CPU RAM | Hundreds of GB | Fast transfer | Warm prefixes, session resume |
| NVMe disk | TBs | Moderate | Document/corpus KV, CAG |
| Network/object storage | Effectively unbounded | Slowest; shareable fleet-wide | Cold archives, cross-node sharing |
| Recompute (no cache) | Infinite | Prefill compute cost | Rarely reused, short prefixes |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Latency cliffs | **Latency cliffs:** tier misses produce TTFT outliers that averages hide; report TTFT by hit tier. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Eviction thrash | **Eviction thrash:** working set larger than tiers cycle blocks without reuse; admission policy matters more than raw capacity. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Storage cost surprise | **Storage cost surprise:** retained KV per customer grows unbounded without retention limits and pricing. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Privacy in shared tiers | **Privacy in shared tiers:** cached KV encodes content; isolation, encryption, and deletion must cover every tier. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Stale corpus KV | **Stale corpus KV:** document updated but cached KV retained; version keys must include document version. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Latency cliffs:** tier misses produce TTFT outliers that averages hide; report TTFT by hit tier.
- **Eviction thrash:** working set larger than tiers cycle blocks without reuse; admission policy matters more than raw capacity.
- **Storage cost surprise:** retained KV per customer grows unbounded without retention limits and pricing.
- **Privacy in shared tiers:** cached KV encodes content; isolation, encryption, and deletion must cover every tier.
- **Stale corpus KV:** document updated but cached KV retained; version keys must include document version.

Prefetching and admission policies can be driven by product signals: a document opened in the UI, a matter scheduled for tomorrow, a customer entering a known workflow — each predicts KV reuse better than generic recency. Expose cache-warming hooks to the product layer where privacy permits. Conversely, speculative retention of every user's context indefinitely creates a growing stored-data liability; retention windows tied to subscription tier align the storage bill with revenue and give customers a comprehensible policy.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Latency SLO missed at peak | Batch/chunk settings, capacity headroom, tier separation | Throughput benchmarks hiding queueing |
| Cost/token above plan | Utilisation, cache hit rate, output length, retries | Buying GPUs to fix prompt architecture |
| Context-length feature requested | KV arithmetic, quantisation, concurrency impact | Promising context the fleet cannot serve |
| New serving technique proposed | Benchmark on own workload shape at SLO | Adopting peak-number marketing |

## 11. Code / artefact

```python
# Capacity maths every AI PM should be able to run live
def kv_gb_per_sequence(layers, kv_heads, head_dim, tokens, bytes_per_elem=2):
    return 2 * layers * kv_heads * head_dim * tokens * bytes_per_elem / 1e9

def gpus_needed(peak_tok_s, tok_s_per_gpu_at_slo, target_utilisation):
    import math
    return math.ceil(peak_tok_s / (tok_s_per_gpu_at_slo * target_utilisation))

def cost_per_success(attempt_cost, success_rate):
    return attempt_cost / success_rate

# Example: 40 layers, 8 KV heads, head_dim 128, 32k context, FP16
print(round(kv_gb_per_sequence(40, 8, 128, 32768), 2), "GB KV per sequence")
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| hit rate by tier | Directly tied to tier hierarchy and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| reload vs recompute latency | Directly tied to offload & reload economics and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| tier capacity utilisation | Directly tied to session resumption and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| eviction churn | Directly tied to tier hierarchy and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| TTFT saved on hits | Directly tied to offload & reload economics and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: When is KV tiering worth it?** A: Repeated long prefixes/contexts where reload beats recompute: document Q&A, CAG corpora, resumed agent sessions; not for short one-off prompts.
**Q: What metrics do you watch?** A: Hit rate by tier, TTFT percentiles by hit tier, eviction rate, storage per customer, and prefill compute saved.
**Q: How do you handle the cold-load tail?** A: Pre-warm on upload, progress UI, admission of likely-reused content, and pricing that reflects storage.
**Q: Tiering versus bigger GPU memory?** A: Tiering extends effective capacity orders of magnitude cheaper per GB, at reload latency; GPU memory is for the hot working set.
**Q: Privacy requirements?** A: Per-tenant isolation/salting, encryption at rest, retention and erasure covering disk/network tiers.

**Q: Why does decode speed depend on batch size?** A: Decode is bandwidth-bound: weights are loaded per step and amortised across batch sequences. Larger batches raise throughput while per-user token rate falls past saturation.

**Q: When does self-hosting beat APIs on cost?** A: Above break-even volume at achievable utilisation, fully loaded with operations and idle capacity. Below it, justify by control/privacy/customisation explicitly.

**Q: What breaks first as context grows?** A: KV memory and prefill latency: concurrency collapses and TTFT rises. Price context features with KV arithmetic before committing.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** TTFT 0.8s, TPOT 45ms, output 600 tokens. Total latency?

**Solution.** About 0.8 + 0.045x600 = 27.8s. Suitable for async generation, not interactive chat; shorten output, stream with partial value, or cut TPOT.

**Problem 2.** Attempt cost USD 0.020, success 70% versus rival USD 0.013, success 52%. Cheaper per success?

**Solution.** First: 0.020/0.70 = USD 0.0286. Rival: 0.013/0.52 = USD 0.0250. Rival wins per success despite lower reliability — if retry UX and severe-error rates allow.

**Problem 3.** Peak 24,000 tok/s, per-GPU 3,000 tok/s at SLO, target utilisation 60%. Fleet?

**Solution.** 24,000/(3,000x0.6) = 13.3, so 14 GPUs peak; then model trough utilisation and autoscaling economics.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for kv-cache tiering & offloading and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Hierarchy: GPU HBM → CPU RAM → NVMe → network; capacity up, bandwidth down.
- Keep blocks when P(reuse) × (recompute − reload) beats storage cost.
- Metrics: hit rate and TTFT percentiles by tier; watch latency cliffs.
- Version cache keys with document/prompt versions; pre-warm predictable loads.
- Retained KV is stored customer data: price it, protect it, delete it on request.
- Split the bundle: Tier hierarchy; Offload & reload economics; Session resumption — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention, SOSP 2023 (arXiv:2309.06180).
- vLLM documentation (docs.vllm.ai) — serving configuration, prefix caching, speculative decoding, metrics; verify flags against your installed version.
- Leviathan et al., Fast Inference from Transformers via Speculative Decoding, ICML 2023 (arXiv:2211.17192).
- Orca (Yu et al., OSDI 2022) — iteration-level scheduling lineage for continuous batching.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
