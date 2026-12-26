---
title: Chunked prefill: mixing long prompts with decoding to protect latency
group: Latest — Dec 2026 update
order: 390
---

# Chunked prefill: mixing long prompts with decoding to protect latency

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Chunked prefill splits the processing of a long prompt into smaller chunks interleaved with decode steps for other requests, instead of running the entire prefill as one blocking operation. In mixed workloads — interactive chat sharing GPUs with document Q&A or agent steps carrying huge contexts — it prevents one large prompt from freezing token generation for everyone else, protecting tail latency at a small cost to peak throughput.

## 2. Intuition
A single customer ordering catering for 200 people should not close the coffee counter for twenty minutes. Chunked prefill is the kitchen interleaving the catering prep between regular orders: the big job finishes slightly later, and nobody's coffee goes cold meanwhile.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Prefill vs decode interference | Long prompt processing blocks token generation for everyone sharing the GPU. | See failure table in section 9 |
| Chunking | Split prefill into token-budget chunks interleaved with decode steps. | See failure table in section 9 |
| Latency protection | Decode TPOT stays smooth; TTFT for long prompts stretches — choose who waits. | See failure table in section 9 |

### 3.1 Prefill vs decode interference
Long prompt processing blocks token generation for everyone sharing the GPU. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Chunking
Split prefill into token-budget chunks interleaved with decode steps. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Latency protection
Decode TPOT stays smooth; TTFT for long prompts stretches — choose who waits. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Chunked prefill: mixing long prompts with decoding to protect latency diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Prefill vs decode</tspan><tspan x="95" dy="15">interference</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Chunking</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Latency protection</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Prefill is compute-bound and parallel across prompt tokens; decode is bandwidth-bound and sequential per token. A scheduler running a 32K-token prefill in one go may occupy the GPU for hundreds of milliseconds, during which every decoding sequence stalls — visible as streaming freezes and p95/p99 inter-token latency spikes. Chunked prefill caps prefill tokens per scheduling step (a token budget, e.g. mixing a chunk of prefill with the current decode batch up to a total budget), so decode iterations keep flowing:

```
step budget B tokens: allocate decode sequences first, fill remainder with prefill chunk
stall per step ≈ time to process B tokens, bounded and predictable
trade-off: slightly lower peak throughput, much better tail latency (p95/p99 TPOT, TTFT for others)
```

The chunk size is the dial: smaller chunks smooth latency further but add scheduling overhead and can delay the long prompt's own TTFT; larger chunks approach the old blocking behaviour. Workload mix decides value: pure chat with short prompts gains little; mixed chat plus long-document or long-agent-context traffic gains a lot. It composes with continuous batching and prefix caching — cached prefix tokens need no prefill at all, shrinking the chunk problem. PM relevance is SLO design: if the product promises fluid streaming while also accepting 100K-token documents on the same fleet, chunked prefill (or separate pools) is how both promises coexist; measure inter-token latency percentiles under realistic mixed load, not in homogeneous benchmarks.

## 6. Deep mechanism: what experts actually manage
Prefill is compute-bound and bursty; decode is bandwidth-bound and latency-sensitive. A single 32k-token prefill executed monolithically stalls every decoding sequence on the GPU, spiking their inter-token latency. Chunked prefill slices prefill into budgeted chunks mixed with decode work each step, bounding decode stall at the cost of longer time-to-first-token for the long prompt itself. The PM framing: chunk size allocates pain between the user who submitted the long document and everyone already streaming. Interactive products protect decode; document-ingestion pipelines may favour prefill throughput. Tune with mixed-workload load tests, not single-request benchmarks.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
\text{Decode stall}\approx\frac{\text{chunk tokens}}{\text{prefill throughput}},\quad TTFT_{long}\approx\frac{\text{prompt tokens}}{\text{chunk rate share}}
$$

Smaller chunks bound stall tighter but stretch long-prompt TTFT; the chunk budget is the dial between the two user groups.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a fleet serves chat (median prompt 600 tokens) plus document analysis (median 28K tokens). Without chunking, document prefills stall decode: chat p99 inter-token latency hits 1.4s, users see frozen streams, and complaints spike despite fine averages. Enabling chunked prefill with a step budget that reserves decode capacity brings chat p99 inter-token latency to 220ms; document TTFT rises from 2.1s to 2.6s median, acceptable for an analysis feature with progress UI. Overall throughput falls ~4%. The PM trade is explicit: 4% capacity for a streaming experience that does not freeze — and separate pools remain the fallback if document volume grows to dominate.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical mixed load: 40 decoding chats plus periodic 24k-token document uploads. Without chunking, upload events spike chat TPOT p99 from 55ms to 640ms — visible freezing. Chunk budget 512 tokens/step: TPOT p99 88ms, document TTFT rises 1.9s to 3.4s. Chunk 2,048: TPOT p99 210ms, TTFT 2.3s. Product choice: 512 for the chat surface, separate prefill-heavy pool for bulk ingestion. Both numbers belong in the launch review; neither appears in vendor benchmarks.

## 9. Comparisons, trade-offs and failure modes
| Approach | Tail latency (mixed load) | Throughput | Complexity |
|---|---|---|---|
| Full prefill blocking | Poor; decode stalls | Highest peak | None |
| Chunked prefill | Protected p95/p99 | Slightly lower | Scheduler tuning |
| Separate pools by workload | Protected by isolation | Utilisation loss per pool | Capacity management |
| Prefill/decode disaggregation | Protected, specialised hardware | High at scale | Highest operational complexity |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Average-latency blindness | **Average-latency blindness:** means look fine while p99 streaming freezes; measure inter-token percentiles under mixed load. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Chunk too small | **Chunk too small:** scheduling overhead and delayed long-prompt TTFT; tune budget against both SLOs. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Homogeneous benchmarks | **Homogeneous benchmarks:** tuning on chat-only load, then shipping document features onto the same fleet. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Ignoring prefix cache interaction | **Ignoring prefix cache interaction:** cached prefixes shrink prefill; size chunks for uncached reality. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Fairness starvation | **Fairness starvation:** endless decode priority starves long prefills; budgets must guarantee prefill progress. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Average-latency blindness:** means look fine while p99 streaming freezes; measure inter-token percentiles under mixed load.
- **Chunk too small:** scheduling overhead and delayed long-prompt TTFT; tune budget against both SLOs.
- **Homogeneous benchmarks:** tuning on chat-only load, then shipping document features onto the same fleet.
- **Ignoring prefix cache interaction:** cached prefixes shrink prefill; size chunks for uncached reality.
- **Fairness starvation:** endless decode priority starves long prefills; budgets must guarantee prefill progress.

Operationally, chunked prefill interacts with admission control: when many long prompts arrive together, the scheduler must decide whose chunks proceed and whose wait, which is a fairness and tiering decision disguised as a kernel parameter. Premium interactive tenants should see their decode protected first; batch document jobs absorb delay. Expose the relevant knobs — maximum prefill chunk, decode priority, per-tenant budgets — as policy the PM can reason about, and load-test the exact mix of prompt lengths production sends, including the pathological 95th-percentile document, before promising streaming quality in a contract.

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
| TPOT p99 under mixed load | Directly tied to prefill vs decode interference and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| long-prompt TTFT | Directly tied to chunking and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| chunk budget setting | Directly tied to latency protection and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| decode stall events | Directly tied to prefill vs decode interference and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| throughput cost of chunking | Directly tied to chunking and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Why do long prompts hurt other users?** A: Prefill is a large compute burst; run blocking, it stalls decode iterations for every concurrent sequence, spiking tail inter-token latency.
**Q: Chunked prefill versus separate pools?** A: Chunking shares capacity efficiently with a small throughput cost; separate pools isolate completely but waste utilisation — choose by mix stability and SLO strictness.
**Q: What do you measure to tune it?** A: p95/p99 inter-token latency and TTFT by workload class under realistic mixed load, plus throughput delta.
**Q: When is chunking unnecessary?** A: Homogeneous short-prompt workloads, or where prefix caching already removes most prefill.
**Q: Product implication for document features?** A: Progress UI and TTFT expectations can absorb slightly slower long-prompt starts in exchange for protecting interactive tiers.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for chunked prefill and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Prefill = compute burst; decode = steady stream. Blocking prefill freezes streams.
- Chunked prefill: token budget per step, decode protected, prefill interleaved.
- Cost: small throughput loss and slower long-prompt TTFT; gain: tail latency.
- Tune under mixed-load percentiles, not averages or homogeneous benchmarks.
- Alternatives: separate pools, disaggregated prefill/decode at scale.
- Split the bundle: Prefill vs decode interference; Chunking; Latency protection — own and measure each separately.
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
