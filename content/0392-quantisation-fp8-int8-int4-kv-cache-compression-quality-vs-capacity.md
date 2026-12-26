---
title: Quantisation (FP8/INT8/INT4) & KV-cache compression: quality vs capacity
group: Latest — Dec 2026 update
order: 392
---

# Quantisation (FP8/INT8/INT4) & KV-cache compression: quality vs capacity

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Quantisation reduces the numeric precision of model weights (and optionally activations and KV cache) — from FP16/BF16 to FP8, INT8, or INT4 — shrinking memory footprint and often increasing throughput, at some risk to output quality. KV-cache compression applies the same idea to cached attention state, trading precision for more concurrent sequences or longer contexts per GPU. For PMs, quantisation is a capacity and pricing lever that must pass quality evals per level, per workload slice.

## 2. Intuition
Storing a photo as a smaller file: at some point nobody can see the difference, beyond it faces blur. Quantisation levels are compression settings for models. The PM question is where your users start seeing the blur — which differs for casual chat versus code, maths, or multilingual tasks.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Weight quantisation | FP8/INT8/INT4 weights: smaller memory, faster bandwidth-bound decode, quality risk by task. | See failure table in section 9 |
| KV-cache quantisation | FP8/INT8 KV halves/quarters cache memory, buying concurrency or context length. | See failure table in section 9 |
| Quality validation | Perplexity is not product quality; eval on task slices, especially reasoning, code, multilingual. | See failure table in section 9 |

### 3.1 Weight quantisation
FP8/INT8/INT4 weights: smaller memory, faster bandwidth-bound decode, quality risk by task. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 KV-cache quantisation
FP8/INT8 KV halves/quarters cache memory, buying concurrency or context length. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Quality validation
Perplexity is not product quality; eval on task slices, especially reasoning, code, multilingual. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Quantisation (FP8/INT8/INT4) &amp; KV-cache compression: quality vs capacity diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Weight quantisation</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">KV-cache</tspan><tspan x="290" dy="15">quantisation</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Quality validation</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Weight memory scales directly with bits per parameter:

```
weights memory = parameters × bits/8
70B model: FP16 ≈ 140GB · FP8 ≈ 70GB · INT4 ≈ 35GB
freed memory → larger KV pool → more concurrency / longer context
```

Methods differ in sophistication: simple round-to-nearest, calibration-based approaches (GPTQ/AWQ class) that use sample data to protect important weights, and FP8 formats with hardware support on recent GPUs that often retain quality well. Quality impact is empirical, not theoretical: perplexity deltas understate task impact, so eval on golden sets sliced by task difficulty, language, and reasoning depth — quantisation damage concentrates in exactly the hard slices (multi-step maths, rare languages, precise code) that averages hide. KV-cache quantisation (e.g. FP8 KV) roughly halves cache memory, doubling token capacity, with quality effects that grow with context length and must be tested at production lengths. Product packaging follows: full precision for premium/accuracy-critical tiers, quantised for free/high-volume tiers, with the quality delta measured and disclosed internally. Also count operational effects: some quantised formats need specific kernels/hardware, model-loading and compatibility vary, and a quantised variant is a new model version requiring the full eval gate, version attribution, and rollback path.

## 6. Deep mechanism: what experts actually manage
Quantisation trades numeric precision for memory and bandwidth. Weights at FP8 roughly halve memory versus FP16 with usually small quality loss; INT4 quarters it with task-dependent degradation, worst on reasoning-heavy and low-resource-language slices. KV-cache quantisation separately buys concurrency/context. Because decode is bandwidth-bound, smaller weights also speed token generation until compute or overhead dominates. The PM discipline is slice-level quality gating: aggregate benchmarks hide the slice that breaks, and that slice is often a paying segment. Also account for kernel/hardware support — a quantisation format your GPUs accelerate poorly can be slower than FP16 despite smaller size.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
M_{weights}=P\times \frac{b}{8}\ \text{bytes},\quad P=\text{parameters},\ b=\text{bits/weight}
$$

A 70B model: FP16 140GB, FP8 70GB, INT4 35GB before scales/overhead — the difference between multi-GPU and single-GPU serving.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a team serves a 70B model across 2×80GB GPUs in FP16, mostly to fit weights, leaving limited KV room and capping concurrency. FP8 weights (~70GB) fit one GPU with a healthy KV pool; eval shows task success 86.8% versus 87.1% FP16 overall, but maths-slice success falls 3 points. INT4 (~35GB) fits easily with huge KV headroom, yet overall success drops to 83.9% and code slice to −5 points. Decision: FP8 for the general tier (halving GPU count), keep FP16 routing for maths-heavy requests, reject INT4 for this product. Cost per successful task falls 44%; the maths routing rule is monitored because slice mix shifts could erode the saving.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical 70B deployment on 80GB GPUs: FP16 needs 2 GPUs minimum for weights alone; FP8 fits one GPU with about 10GB for KV (limited concurrency); INT4 fits with about 45GB KV headroom. Eval: FP8 task success -0.4 points overall, -1.1 on maths slice; INT4 -2.8 overall, -7.5 maths, -5.2 low-resource language. Decision: FP8 for general tier, INT4 only for high-volume classification-style tasks where its slice scores hold, FP16 retained for maths-heavy premium tier. Cost per task falls 44% blended with no slice breaching its floor.

## 9. Comparisons, trade-offs and failure modes
| Precision | Memory vs FP16 | Typical quality risk | Notes |
|---|---|---|---|
| FP16/BF16 | 1× | Baseline | Reference for evals |
| FP8 | 0.5× | Low on supporting hardware | Often near-lossless; check hard slices |
| INT8 | 0.5× | Low–moderate | Mature kernels; calibration helps |
| INT4 (GPTQ/AWQ) | 0.25× | Moderate; slice-concentrated | Big capacity win; eval rigorously |
| FP8 KV cache | Cache 0.5× | Grows with context length | Doubles token capacity; test long contexts |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Average-only eval | **Average-only eval:** overall delta looks tiny while maths/code/language slices degrade sharply. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Perplexity as proxy | **Perplexity as proxy:** small perplexity change, large task failure change on exact-answer workloads. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Silent variant swap | **Silent variant swap:** quantised model deployed as "the same model" without version attribution or eval gate. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Hardware/kernel mismatch | **Hardware/kernel mismatch:** format unsupported or slow on your GPU generation; benchmark on target hardware. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Tier dishonesty | **Tier dishonesty:** free tier quietly degraded beyond the measured delta as further compression creeps in. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Average-only eval:** overall delta looks tiny while maths/code/language slices degrade sharply.
- **Perplexity as proxy:** small perplexity change, large task failure change on exact-answer workloads.
- **Silent variant swap:** quantised model deployed as "the same model" without version attribution or eval gate.
- **Hardware/kernel mismatch:** format unsupported or slow on your GPU generation; benchmark on target hardware.
- **Tier dishonesty:** free tier quietly degraded beyond the measured delta as further compression creeps in.

Calibration data deserves PM attention: quantisation quality depends on representative calibration samples, so a model calibrated on generic text may degrade on your domain's vocabulary, formats, or languages. Supply domain-representative calibration data and include domain slices in the eval gate. Also plan the fleet consequence: quantised models change memory layout, so batch, context, and concurrency settings tuned for full precision need re-tuning, and capacity forecasts must be regenerated rather than scaled by the compression ratio. The saving is real only after the re-tuned fleet holds latency SLOs under production load.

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
| quality delta by slice and format | Directly tied to weight quantisation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| memory per replica | Directly tied to kv-cache quantisation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| concurrency headroom | Directly tied to quality validation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| TPOT by format | Directly tied to weight quantisation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost per task by tier | Directly tied to kv-cache quantisation and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: How do you decide a quantisation level?** A: Eval quality delta per level on sliced golden sets, translate memory saved into concurrency/cost per successful task, and ship the most compressed level whose hard-slice deltas stay within pre-set tolerance.
**Q: FP8 versus INT4?** A: FP8 roughly halves memory with low risk on modern hardware; INT4 quarters it with slice-concentrated risk — capacity need and quality bar decide.
**Q: What is KV-cache compression for?** A: More concurrent tokens per GPU — concurrency and context length — tested at production context lengths.
**Q: Can quantisation ever improve the product?** A: Indirectly yes: freed memory enables larger batch, longer context, or a bigger base model whose net quality beats the smaller full-precision option.
**Q: How do you package precision tiers?** A: Measured quality deltas mapped to price tiers, with routing for accuracy-critical tasks and monitoring of slice mix.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for quantisation (fp8/int8/int4) & kv-cache compression and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Memory = params × bits/8: 70B → 140GB FP16, 70GB FP8, 35GB INT4.
- Quality damage concentrates in hard slices; eval sliced, not averaged.
- Freed memory becomes KV capacity: concurrency and context.
- Quantised variant = new model version: gate, attribute, rollback.
- FP8 KV roughly doubles token capacity; test at real context lengths.
- Split the bundle: Weight quantisation; KV-cache quantisation; Quality validation — own and measure each separately.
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
