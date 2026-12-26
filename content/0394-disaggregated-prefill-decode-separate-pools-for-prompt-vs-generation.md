---
title: Disaggregated prefill/decode: separate pools for prompt vs generation
group: Latest — Dec 2026 update
order: 394
---

# Disaggregated prefill/decode: separate pools for prompt vs generation

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Disaggregated prefill/decode serving splits the two phases of LLM inference onto separate GPU pools: prefill workers process prompts (compute-bound, parallel), then transfer the resulting KV cache to decode workers that generate tokens (memory-bandwidth-bound, sequential). Each pool can use hardware, batching, and scaling policies matched to its phase. It is an at-scale architecture: powerful for large fleets with heavy mixed workloads, unjustified complexity for small deployments.

## 2. Intuition
A restaurant separating prep kitchen from the pass: prep cooks chop in bulk with big machines, line cooks plate to order. When one station backs up, you staff that station, not the whole kitchen. Disaggregation lets operators scale prompt-processing and token-generation independently instead of compromising both on every machine.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Separate pools | Prefill-optimised nodes and decode-optimised nodes scaled independently. | See failure table in section 9 |
| KV transfer | Cache produced by prefill pool ships to decode pool; interconnect bandwidth becomes a design constraint. | See failure table in section 9 |
| When it pays | Large scale, heterogeneous prompt/output shapes, strict TTFT and TPOT SLOs simultaneously. | See failure table in section 9 |

### 3.1 Separate pools
Prefill-optimised nodes and decode-optimised nodes scaled independently. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 KV transfer
Cache produced by prefill pool ships to decode pool; interconnect bandwidth becomes a design constraint. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 When it pays
Large scale, heterogeneous prompt/output shapes, strict TTFT and TPOT SLOs simultaneously. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Disaggregated prefill/decode: separate pools for prompt vs generation diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Separate pools</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">KV transfer</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">When it pays</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Prefill and decode have opposing resource profiles. Prefill over a long prompt is a large matrix-multiply workload: high compute utilisation, benefits from compute-dense GPUs and large token batches. Decode reads all weights per token for a batch of sequences: bandwidth-bound, benefits from memory bandwidth and capacity for KV cache, with compute often underutilised. Colocating them forces interference — prefill bursts stall decode (the chunked-prefill problem) — and forces one hardware/batch compromise. Disaggregation removes interference and allows independent autoscaling: scale prefill pool for document-heavy traffic spikes, decode pool for many concurrent chat users. The cost is KV transfer: after prefill, the cache (prompt tokens × ~128KB/token for an 8B-class model; a 10K prompt ≈ 1.3GB) must move to a decode worker over fast interconnect, adding latency and requiring high-bandwidth networking (NVLink/InfiniBand-class) and careful scheduling so transfer overlaps and queues do not eat the gains:

```
gain = interference removed + independent scaling + hardware matching
cost = KV transfer time/bandwidth + scheduling complexity + failure modes
adopt when fleet scale × utilisation gain > operational complexity cost
```

Vendor and framework claims (in the Dynamo / llm-d class of systems) should be probed at your workload: prompt-length distribution, concurrency, SLOs, and interconnect. PM awareness level: recognise when scale justifies it — sustained large fleets, long prompts mixed with interactive decode, utilisation targets that colocation cannot hit — and what questions expose hand-waving: measured TTFT/TPOT percentiles under mixed load, KV transfer overhead at your prompt lengths, failure handling when a pool saturates, and cost per successful task versus a well-tuned colocated baseline with chunked prefill.

## 6. Deep mechanism: what experts actually manage
Disaggregated serving splits prefill and decode onto separate GPU pools because they stress hardware differently: prefill is compute-bound and parallel, decode is bandwidth-bound and sequential. Independent pools let each scale and batch optimally and prevent long prefills from stalling decode without chunking compromises. The cost is KV-cache transfer between pools — gigabytes per long-context request — demanding fast interconnects and careful scheduling, plus operational complexity of two fleets. It is a scale play: below substantial, sustained, mixed-shape traffic, chunked prefill on a unified pool usually wins on simplicity and utilisation. PMs should ask for the crossover analysis, not adopt disaggregation as a status symbol.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
B_{KV transfer}=M_{KV\ per\ token}\times \text{prompt tokens}\times \text{requests/sec}
$$

Required transfer bandwidth scales with context length and request rate; check it against interconnect capacity with headroom.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a platform serves 40M requests/day mixing 30K-token document analysis with interactive chat. Colocated fleet: chat p99 inter-token latency spikes during document bursts despite chunked prefill, and GPU utilisation averages 48% because pools are provisioned for combined peaks. A disaggregated design with prefill:decode ratio tuned to traffic (roughly 1:3 in this hypothetical) lifts utilisation to 71%, holds chat p99 inter-token latency under 200ms, and cuts cost per task ~25% after KV-transfer overhead. The same design proposed for a startup at 50K requests/day is rejected: two pools, interconnect, and scheduling complexity to save a fraction of one GPU.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: mean prompt 6k tokens, KV 160KB/token gives about 0.96GB KV per request. At 40 requests/sec, transfer demand is about 38GB/s sustained — feasible on high-end interconnects within a rack, painful across racks. Benefit modelled: decode pool TPOT p95 improves 34%, prefill pool utilisation rises from 41% to 73% by right-sizing. Verdict at this scale: pilot for the long-context tier only; unified pool remains for short-prompt traffic where transfer overhead dominates. Scale thresholds written into the architecture doc with revisit triggers.

## 9. Comparisons, trade-offs and failure modes
| Architecture | Interference | Scaling | Complexity |
|---|---|---|---|
| Colocated, no chunking | High; decode stalls | Whole-fleet only | Lowest |
| Colocated + chunked prefill | Managed | Whole-fleet | Low–medium |
| Separate pools by workload | Isolated by product | Per-workload | Medium; utilisation loss |
| Disaggregated prefill/decode | Removed by design | Per-phase, hardware-matched | Highest; KV transfer + scheduling |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Premature disaggregation | **Premature disaggregation:** adopting fleet-scale architecture at startup scale; complexity cost dwarfs utilisation gains. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| KV transfer underestimation | **KV transfer underestimation:** long prompts mean gigabytes per request; interconnect becomes the bottleneck. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Pool imbalance | **Pool imbalance:** wrong prefill:decode ratio strands capacity in one pool while the other queues; ratio must follow traffic mix. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Vendor benchmark transfer | **Vendor benchmark transfer:** gains shown on their workload mix, not yours; demand mixed-load percentiles on your distributions. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Failure-mode multiplication | **Failure-mode multiplication:** two pools plus transfer layer, each with saturation behaviour to design and rehearse. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Premature disaggregation:** adopting fleet-scale architecture at startup scale; complexity cost dwarfs utilisation gains.
- **KV transfer underestimation:** long prompts mean gigabytes per request; interconnect becomes the bottleneck.
- **Pool imbalance:** wrong prefill:decode ratio strands capacity in one pool while the other queues; ratio must follow traffic mix.
- **Vendor benchmark transfer:** gains shown on their workload mix, not yours; demand mixed-load percentiles on your distributions.
- **Failure-mode multiplication:** two pools plus transfer layer, each with saturation behaviour to design and rehearse.

Scheduling across pools introduces a new queueing question: a request's latency is now prefill queue plus transfer plus decode queue, and each stage needs its own SLO and backpressure behaviour. When decode saturates, admitting more prefill only builds a KV traffic jam; admission control should throttle at the front door. Observability must follow the request across pools with a single trace, or the architecture that removed interference also removes diagnosability. These operational details are where disaggregation projects succeed or quietly revert to colocated serving.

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
| KV transfer bandwidth utilisation | Directly tied to separate pools and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| TTFT/TPOT by pool | Directly tied to kv transfer and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| pool utilisation balance | Directly tied to when it pays and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| transfer-induced failures | Directly tied to separate pools and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost per task vs unified pool | Directly tied to kv transfer and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Why split prefill and decode?** A: Opposite resource profiles — compute-bound versus bandwidth-bound — plus interference removal and independent scaling/hardware matching at fleet scale.
**Q: What does disaggregation cost?** A: KV-cache transfer bandwidth/latency, scheduling complexity, and more failure modes; it pays only when utilisation gains at scale exceed those.
**Q: Chunked prefill or disaggregation?** A: Chunking first — it solves most interference colocated; disaggregate when scale, prompt lengths, and utilisation targets outgrow it.
**Q: Questions for a vendor claiming 2× efficiency?** A: Workload mix, prompt lengths, TTFT/TPOT percentiles under mixed load, KV transfer overhead, pool-ratio sensitivity, and cost per successful task versus tuned colocated baseline.
**Q: How do you size the pools?** A: From traffic: prefill tokens/sec versus decode concurrency and TPOT SLO, with headroom and rebalancing as mix shifts.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for disaggregated prefill/decode and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Prefill: compute-bound. Decode: bandwidth-bound. Colocation forces compromise + interference.
- Disaggregation: separate pools, KV transfer between them, independent scaling.
- KV transfer size ≈ prompt tokens × ~128KB (8B-class); interconnect matters.
- Justified at large scale/mixed workloads; chunked prefill is the first step.
- Probe vendor claims with your mix and percentile SLOs, cost per successful task.
- Split the bundle: Separate pools; KV transfer; When it pays — own and measure each separately.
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
