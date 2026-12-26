---
title: Quantisation (FP8/INT8/INT4) & KV-cache compression: quality vs capacity
group: Latest — Dec 2026 update
order: 392
---
# Quantisation (FP8/INT8/INT4) & KV-cache compression: quality vs capacity

> L11. Inference economics & vLLM for PMs (2026)

## Definition
Quantisation reduces the numeric precision of model weights (and optionally activations and KV cache) — from FP16/BF16 to FP8, INT8, or INT4 — shrinking memory footprint and often increasing throughput, at some risk to output quality. KV-cache compression applies the same idea to cached attention state, trading precision for more concurrent sequences or longer contexts per GPU. For PMs, quantisation is a capacity and pricing lever that must pass quality evals per level, per workload slice.

## Intuition
Storing a photo as a smaller file: at some point nobody can see the difference, beyond it faces blur. Quantisation levels are compression settings for models. The PM question is where your users start seeing the blur — which differs for casual chat versus code, maths, or multilingual tasks.

## Diagram

```text
FP16/BF16 weights --> FP8 / INT8 / INT4 (+ KV-cache compression)
  smaller + faster  <-->  quality loss must be eval'd per task
```

## How it works / Formal theory
Weight memory scales directly with bits per parameter:

```
weights memory = parameters × bits/8
70B model: FP16 ≈ 140GB · FP8 ≈ 70GB · INT4 ≈ 35GB
freed memory → larger KV pool → more concurrency / longer context
```

Methods differ in sophistication: simple round-to-nearest, calibration-based approaches (GPTQ/AWQ class) that use sample data to protect important weights, and FP8 formats with hardware support on recent GPUs that often retain quality well. Quality impact is empirical, not theoretical: perplexity deltas understate task impact, so eval on golden sets sliced by task difficulty, language, and reasoning depth — quantisation damage concentrates in exactly the hard slices (multi-step maths, rare languages, precise code) that averages hide. KV-cache quantisation (e.g. FP8 KV) roughly halves cache memory, doubling token capacity, with quality effects that grow with context length and must be tested at production lengths. Product packaging follows: full precision for premium/accuracy-critical tiers, quantised for free/high-volume tiers, with the quality delta measured and disclosed internally. Also count operational effects: some quantised formats need specific kernels/hardware, model-loading and compatibility vary, and a quantised variant is a new model version requiring the full eval gate, version attribution, and rollback path.

## Worked example
Hypothetical: a team serves a 70B model across 2×80GB GPUs in FP16, mostly to fit weights, leaving limited KV room and capping concurrency. FP8 weights (~70GB) fit one GPU with a healthy KV pool; eval shows task success 86.8% versus 87.1% FP16 overall, but maths-slice success falls 3 points. INT4 (~35GB) fits easily with huge KV headroom, yet overall success drops to 83.9% and code slice to −5 points. Decision: FP8 for the general tier (halving GPU count), keep FP16 routing for maths-heavy requests, reject INT4 for this product. Cost per successful task falls 44%; the maths routing rule is monitored because slice mix shifts could erode the saving.

## Comparisons & trade-offs
| Precision | Memory vs FP16 | Typical quality risk | Notes |
|---|---|---|---|
| FP16/BF16 | 1× | Baseline | Reference for evals |
| FP8 | 0.5× | Low on supporting hardware | Often near-lossless; check hard slices |
| INT8 | 0.5× | Low–moderate | Mature kernels; calibration helps |
| INT4 (GPTQ/AWQ) | 0.25× | Moderate; slice-concentrated | Big capacity win; eval rigorously |
| FP8 KV cache | Cache 0.5× | Grows with context length | Doubles token capacity; test long contexts |

## Failure modes & traps
- **Average-only eval:** overall delta looks tiny while maths/code/language slices degrade sharply.
- **Perplexity as proxy:** small perplexity change, large task failure change on exact-answer workloads.
- **Silent variant swap:** quantised model deployed as "the same model" without version attribution or eval gate.
- **Hardware/kernel mismatch:** format unsupported or slow on your GPU generation; benchmark on target hardware.
- **Tier dishonesty:** free tier quietly degraded beyond the measured delta as further compression creeps in.

Calibration data deserves PM attention: quantisation quality depends on representative calibration samples, so a model calibrated on generic text may degrade on your domain's vocabulary, formats, or languages. Supply domain-representative calibration data and include domain slices in the eval gate. Also plan the fleet consequence: quantised models change memory layout, so batch, context, and concurrency settings tuned for full precision need re-tuning, and capacity forecasts must be regenerated rather than scaled by the compression ratio. The saving is real only after the re-tuned fleet holds latency SLOs under production load.

## Interview follow-ups
**Q: How do you decide a quantisation level?** A: Eval quality delta per level on sliced golden sets, translate memory saved into concurrency/cost per successful task, and ship the most compressed level whose hard-slice deltas stay within pre-set tolerance.
**Q: FP8 versus INT4?** A: FP8 roughly halves memory with low risk on modern hardware; INT4 quarters it with slice-concentrated risk — capacity need and quality bar decide.
**Q: What is KV-cache compression for?** A: More concurrent tokens per GPU — concurrency and context length — tested at production context lengths.
**Q: Can quantisation ever improve the product?** A: Indirectly yes: freed memory enables larger batch, longer context, or a bigger base model whose net quality beats the smaller full-precision option.
**Q: How do you package precision tiers?** A: Measured quality deltas mapped to price tiers, with routing for accuracy-critical tasks and monitoring of slice mix.

## Cheat sheet
- Memory = params × bits/8: 70B → 140GB FP16, 70GB FP8, 35GB INT4.
- Quality damage concentrates in hard slices; eval sliced, not averaged.
- Freed memory becomes KV capacity: concurrency and context.
- Quantised variant = new model version: gate, attribute, rollback.
- FP8 KV roughly doubles token capacity; test at real context lengths.
