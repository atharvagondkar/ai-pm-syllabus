---
title: Continuous batching: iteration-level scheduling and the latency/throughput dial
group: Latest — Dec 2026 update
order: 388
---

# Continuous batching: iteration-level scheduling and the latency/throughput dial

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Continuous batching (iteration-level scheduling) is the serving technique where requests join and leave the running batch at every token-generation step, rather than waiting for a fixed batch to finish entirely. As soon as one sequence emits its final token, a waiting request takes its slot in the next iteration. Combined with large batch sizes, it keeps the GPU saturated with useful work and is a primary reason modern serving engines achieve high throughput.

## 2. Intuition
Static batching is a bus that leaves only when every passenger has reached their stop — short-trip riders wait for the longest journey. Continuous batching is a bus where passengers board and alight at every stop: seats never travel empty, but a fuller bus also stops more often, slightly slowing each individual trip.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Iteration-level scheduling | Requests join and leave the batch every decode step; no waiting for the longest sequence. | See failure table in section 9 |
| Latency-throughput dial | Larger batches raise throughput and per-token latency; the scheduler setting is a product decision. | See failure table in section 9 |
| Preemption & fairness | When KV memory runs out, requests pause/recompute; priority classes protect premium traffic. | See failure table in section 9 |

### 3.1 Iteration-level scheduling
Requests join and leave the batch every decode step; no waiting for the longest sequence. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Latency-throughput dial
Larger batches raise throughput and per-token latency; the scheduler setting is a product decision. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Preemption & fairness
When KV memory runs out, requests pause/recompute; priority classes protect premium traffic. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Continuous batching: iteration-level scheduling and the latency/throughput dial diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Iteration-level</tspan><tspan x="95" dy="15">scheduling</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Latency-throughput</tspan><tspan x="290" dy="15">dial</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Preemption &amp;</tspan><tspan x="485" dy="15">fairness</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
LLM decode is memory-bandwidth-bound: generating one token requires reading all model weights, whether for 1 sequence or 64. Batching amortises that read across sequences, so throughput rises steeply with batch size until compute or KV-cache capacity binds. The cost is per-token latency: each iteration takes longer with more sequences, so time per output token (TPOT) degrades as batch grows. The scheduler's dial:

```
throughput ≈ batch_size ÷ iteration_time(batch_size)     # tokens/sec, rises then flattens
TPOT       ≈ iteration_time(batch_size)                   # per-user speed, worsens with batch
latency SLO + arrival rate → max sustainable batch → cost per token
```

Prefill (prompt processing) is compute-heavy and can stall decode iterations if scheduled naively; chunked prefill addresses that separately. Scheduling policies add fairness and priority: first-come-first-served is simple but lets long generations monopolise slots; priority tiers let paid or interactive traffic preempt batch/offline work, enabling product tiers — premium users get small-batch low latency, free or background jobs fill remaining capacity at high batch. The PM owns this dial through SLOs: define p95 TPOT/TTFT per tier, let engineering tune max batch and scheduler settings to meet them at minimum cost, and revisit when traffic mix shifts. Queueing matters at saturation: when arrivals exceed service rate, waiting time explodes non-linearly, so capacity planning targets utilisation with headroom rather than 100%.

## 6. Deep mechanism: what experts actually manage
Continuous batching schedules at decode-iteration granularity: finished sequences leave immediately, waiting requests join at the next step, and prefill work is interleaved under a token budget. This removes the head-of-line blocking of static batching, where one 2,000-token generation holds a slot hostage. The governing trade-off is batch size versus per-token latency: decode is memory-bandwidth-bound, so larger batches amortise weight loading across more sequences, raising tokens/second while each user sees slower token streaming. PMs set this dial per product surface — interactive chat favours latency, batch document processing favours throughput — and should demand both curves from engineering, not a single benchmark number.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
\text{Throughput}\approx\frac{\text{batch tokens}}{\text{step time}},\qquad TPOT\uparrow\ \text{as batch}\uparrow\ \text{past bandwidth saturation}
$$

Throughput rises sublinearly with batch while time-per-output-token degrades; the knee of the curve is the operating point.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a serving GPU at batch 8 delivers 900 output tokens/sec with TPOT 9ms; at batch 64 it delivers 3,400 tokens/sec with TPOT 19ms; at batch 128, 4,200 tokens/sec with TPOT 30ms. An interactive chat tier promising fluid streaming needs TPOT under ~25ms, so batch caps near 96 for that pool. A nightly summarisation job has no latency SLO and runs at batch 128+ on spare capacity, cutting its cost per token roughly 4× versus small-batch serving. Same hardware, two products, separated by a scheduling policy the PM specified.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical load test: batch 16 gives 1,450 tok/s at TPOT 28ms; batch 64 gives 3,900 tok/s at TPOT 47ms; batch 128 gives 5,100 tok/s at TPOT 78ms. Interactive tier SLO TPOT under 50ms caps batch near 64; overnight batch jobs run at 128. Cost per million tokens falls 2.7x from batch 16 to 64 but only 1.3x more to 128, while latency worsens 66%. Presenting this frontier, with the chosen point per tier, is the PM deliverable.

## 9. Comparisons, trade-offs and failure modes
| Batching regime | Throughput | Per-user latency | Use |
|---|---|---|---|
| No/small batch | Low; GPU mostly idle | Best TPOT | Premium interactive, low volume |
| Static batching | Medium; padding and straggler waste | Variable | Legacy serving |
| Continuous, large batch | High; near GPU saturation | Degraded TPOT, queueing at peaks | Cost-sensitive, batch/offline |
| Continuous + priority tiers | High overall | Protected for priority tier | Mixed free/paid or online/offline |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Throughput-maximal defaults | **Throughput-maximal defaults:** batch tuned for tokens/sec while p95 latency breaches the product promise. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Straggler monopolisation | **Straggler monopolisation:** a few very long generations occupy slots; need length-aware scheduling or step budgets. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Queueing cliff | **Queueing cliff:** running at ~100% utilisation makes wait times explode with small arrival spikes; keep headroom. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| One pool for all tiers | **One pool for all tiers:** free-tier floods degrade paid latency; priority scheduling or separate pools. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Benchmark mismatch | **Benchmark mismatch:** vendor throughput at batch 256 quoted for a product whose SLO caps batch at 32. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Throughput-maximal defaults:** batch tuned for tokens/sec while p95 latency breaches the product promise.
- **Straggler monopolisation:** a few very long generations occupy slots; need length-aware scheduling or step budgets.
- **Queueing cliff:** running at ~100% utilisation makes wait times explode with small arrival spikes; keep headroom.
- **One pool for all tiers:** free-tier floods degrade paid latency; priority scheduling or separate pools.
- **Benchmark mismatch:** vendor throughput at batch 256 quoted for a product whose SLO caps batch at 32.

Scheduling policy also encodes fairness between tenants: without per-tenant limits, one customer's batch flood fills the batch and degrades everyone's TPOT, a noisy-neighbour problem at token granularity. Token-bucket rate limits, weighted fair queueing, and per-tier batch pools are the standard defences. Long generations deserve explicit policy too — maximum output tokens per request by tier prevents a single runaway generation from occupying a slot for minutes. These are product rules with revenue consequences, so they belong in pricing and tier definitions, not buried in engine flags nobody reviews.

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
| tokens/sec by batch size | Directly tied to iteration-level scheduling and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| TPOT p50/p95 by tier | Directly tied to latency-throughput dial and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| queue wait time | Directly tied to preemption & fairness and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| preemption rate | Directly tied to iteration-level scheduling and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| GPU utilisation at SLO | Directly tied to latency-throughput dial and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Why does batching make tokens cheaper?** A: Decode reads all weights per step regardless of batch size; more sequences per step amortise that memory traffic, raising tokens/sec per GPU until compute or KV capacity binds.
**Q: What is the latency/throughput dial in product terms?** A: Bigger batches cut cost per token but slow each user's stream; tiers can price that difference explicitly.
**Q: Chat p95 latency degrades at peak. Options?** A: Cap batch for the interactive pool, add priority scheduling, shed or queue batch work, add capacity, or route overflow to API — chosen by margin and SLO.
**Q: How do you set max batch size?** A: From the latency SLO: largest batch whose p95 TPOT/TTFT still meets tier promises at expected arrival rates, verified under load test.
**Q: Static versus continuous batching?** A: Continuous refills slots every iteration, eliminating straggler idle time; it is table stakes in modern engines.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for continuous batching and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Decode is bandwidth-bound; batching amortises weight reads across sequences.
- Throughput rises with batch; TPOT worsens — the scheduler dial is a product decision.
- Priority tiers: premium latency protected, batch work fills spare capacity.
- Keep utilisation headroom; queueing delay explodes near saturation.
- Benchmark throughput at the batch size your latency SLO actually allows.
- Split the bundle: Iteration-level scheduling; Latency-throughput dial; Preemption & fairness — own and measure each separately.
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
