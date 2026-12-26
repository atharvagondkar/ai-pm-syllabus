---
title: PagedAttention in plain terms: KV-cache paging and memory waste
group: Latest — Dec 2026 update
order: 387
---

# PagedAttention in plain terms: KV-cache paging and memory waste

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
PagedAttention is vLLM's memory-management technique for the KV cache — the stored key/value tensors that let a transformer attend to earlier tokens without recomputing them. Instead of reserving one contiguous memory block per request sized for the maximum sequence length, PagedAttention splits each sequence's KV cache into fixed-size blocks (pages) allocated on demand and mapped through a block table, exactly as operating systems page virtual memory. This near-eliminates fragmentation waste and lets many more requests share one GPU.

## 2. Intuition
Reserving a whole hotel floor for every guest who might bring friends wastes most rooms. Paging is booking rooms as guests actually arrive, wherever they fit, with a directory saying who is where. The GPU's memory — the scarce resource in LLM serving — stops being stranded in half-empty reservations.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| KV cache | Per-token key/value tensors for every layer; grows with context and concurrency, dominates GPU memory. | See failure table in section 9 |
| Paging | Fixed-size blocks allocated on demand via block tables, like OS virtual memory; near-zero fragmentation. | See failure table in section 9 |
| Sharing | Common prefixes share physical blocks copy-on-write: parallel sampling and shared system prompts get cheaper. | See failure table in section 9 |

### 3.1 KV cache
Per-token key/value tensors for every layer; grows with context and concurrency, dominates GPU memory. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Paging
Fixed-size blocks allocated on demand via block tables, like OS virtual memory; near-zero fragmentation. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Sharing
Common prefixes share physical blocks copy-on-write: parallel sampling and shared system prompts get cheaper. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="PagedAttention in plain terms: KV-cache paging and memory waste diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">KV cache</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Paging</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Sharing</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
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

## 6. Deep mechanism: what experts actually manage
PagedAttention (Kwon et al., SOSP 2023) applies operating-system virtual memory to the KV cache: instead of reserving a contiguous buffer sized for maximum sequence length, cache is stored in fixed-size blocks mapped through a block table, allocated as sequences grow and freed as they finish. The original paper reported prior systems wasting most KV memory to fragmentation and over-reservation, and 2-4x throughput gains at equal latency. For PMs the translation is capacity: paging determines how many concurrent long-context users fit on a GPU, hence cost per task and whether a context-length feature is affordable. Block sharing additionally makes shared prefixes and multi-sample decoding materially cheaper.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
M_{KV}=2\times L\times H_{kv}\times d_{head}\times T\times B\ \text{bytes}
$$

KV memory: 2 (K and V) x layers L x KV heads x head dim x tokens T x bytes per element B. Compute it before promising context lengths.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a 32-layer model with 128KB KV per token runs on an 80GB GPU; weights take 16GB (8B model, FP16), leaving ~60GB for KV after overhead. Token capacity ≈ 60GB ÷ 128KB ≈ 470,000 tokens. At an average sequence of 2,000 tokens, that is roughly 235 concurrent sequences. Under naive max-length reservation at 8,192 tokens per request, the same pool admits only ~57 requests regardless of actual length — a 4× concurrency difference from memory management alone, flowing straight into cost per request at fixed latency.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical model: 40 layers, 8 KV heads, head dim 128, FP16 (2 bytes). Per token: 2x40x8x128x2 = 163,840 bytes, about 160KB. A 32k-token context needs about 5.2GB KV per sequence; 24 concurrent such sequences need 126GB — beyond one 80GB GPU before weights. Options priced: cap context at 16k, quantise KV to FP8 (halves to 2.6GB/sequence), or accept 12 concurrency. Paging does not repeal arithmetic; it stops waste from multiplying it.

## 9. Comparisons, trade-offs and failure modes
| Allocation scheme | Memory waste | Concurrency | Complexity |
|---|---|---|---|
| Contiguous max-length reservation | Very high (internal fragmentation) | Low | Simple |
| Contiguous exact-size with compaction | Medium (external fragmentation, copying cost) | Medium | Medium |
| PagedAttention (block table) | Under one block per sequence | High; enables prefix sharing | Engine-internal complexity |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Context-length marketing | **Context-length marketing:** advertising 128K context while KV capacity means a handful of such requests saturate the GPU; price and rate-limit by tokens, not requests. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Weights crowd out cache | **Weights crowd out cache:** bigger model, less room for KV, lower concurrency — total throughput can fall as model size rises. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Ignoring KV in capacity plans | **Ignoring KV in capacity plans:** sizing GPUs by weights alone and discovering concurrency limits in production. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Block-size amnesia in comparisons | **Block-size amnesia in comparisons:** vendor throughput claims at short sequences do not transfer to long-context workloads; benchmark at your length distribution. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Context-length marketing:** advertising 128K context while KV capacity means a handful of such requests saturate the GPU; price and rate-limit by tokens, not requests.
- **Weights crowd out cache:** bigger model, less room for KV, lower concurrency — total throughput can fall as model size rises.
- **Ignoring KV in capacity plans:** sizing GPUs by weights alone and discovering concurrency limits in production.
- **Block-size amnesia in comparisons:** vendor throughput claims at short sequences do not transfer to long-context workloads; benchmark at your length distribution.

For product planning, KV arithmetic converts context-window marketing into capacity truth: doubling advertised context roughly halves the number of full-length sequences a GPU can hold, so context tiers should be priced and rate-limited as memory reservations, not free features. Prompt-length discipline in agent design — summarising history, retrieving instead of stuffing — is therefore a direct COGS lever. When evaluating models, KV bytes per token belongs on the comparison sheet beside quality scores: an architecture with fewer KV heads serves materially more concurrency on the same fleet.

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
| KV GB per sequence at p95 context | Directly tied to kv cache and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| max concurrency per GPU | Directly tied to paging and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| block utilisation/fragmentation | Directly tied to sharing and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| context-length feature cost | Directly tied to kv cache and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| OOM/preemption rate | Directly tied to paging and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Explain PagedAttention to an executive in two minutes.** A: Each conversation needs memory for its history; old systems reserved worst-case space per user and wasted most of the GPU. Paging allocates memory in small blocks as conversations actually grow, so several times more users share each GPU and cost per request falls.
**Q: Why does context length eat capacity?** A: KV cache grows linearly with tokens — around 128KB/token for a typical 8B-class model — so long prompts directly displace other requests.
**Q: What product decisions does this drive?** A: Token-based rate limits and pricing, context-length tiers, and prompt-length discipline in agent design.
**Q: How does paging enable prefix caching?** A: Shared prefixes reference the same physical blocks instead of duplicating KV memory per request.
**Q: Bigger model or more concurrency?** A: Compare quality gain against throughput loss from reduced KV pool, measured as cost per successful task at your latency SLO.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for pagedattention in plain terms and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- KV cache ≈128KB/token for an 8B-class FP16 model; scales with layers × KV heads.
- Paging bounds waste to <1 block/sequence vs 60–80% waste in naive allocation.
- GPU memory = weights + KV pool + overhead; concurrency is a memory budget.
- Long context displaces other requests — price and limit by tokens.
- Block sharing underpins prefix caching.
- Split the bundle: KV cache; Paging; Sharing — own and measure each separately.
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
