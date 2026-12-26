---
title: Speculative decoding: draft models, acceptance rates, when it stops helping
group: Latest — Dec 2026 update
order: 391
---
# Speculative decoding: draft models, acceptance rates, when it stops helping

> L11. Inference economics & vLLM for PMs (2026)

## Definition
Speculative decoding accelerates token generation by having a small, fast draft model propose several tokens ahead, which the large target model then verifies in a single parallel pass. Accepted tokens are kept; the first rejected position is resampled from the target model's distribution. Done correctly, the output distribution is mathematically identical to running the target model alone — it is a latency optimisation, not a quality trade-off — with speedups governed by how often the draft guesses right.

## Intuition
A junior drafter writes the next five words of a report; the senior editor checks them all in one glance, approving the correct prefix and fixing the first error. If the junior is usually right, the report moves several words per senior glance instead of one. If the junior guesses poorly, the senior's time is wasted and writing slows down.

## Diagram

```text
draft model proposes n tokens --> big model verifies in parallel
        |  accepted prefix kept; first rejection resampled
        v
speedup only while acceptance rate stays high
```

## How it works / Formal theory
Decode is sequential and bandwidth-bound: each target-model step reads all weights to produce one token. Verification of k drafted tokens costs roughly one target step (parallel across positions), so expected tokens per target step depends on acceptance rate α per drafted token:

```
expected tokens per verification ≈ (1 − α^(k+1)) / (1 − α)     # for draft length k
α=0.8, k=5 → ~3.7 tokens/step;  α=0.5, k=5 → ~2.0;  α=0.3 → ~1.4
net speedup also subtracts draft-model compute and scheduling overhead
```

Draft sources vary: a small standalone model from the same family, a distilled draft, or draft heads attached to the target model (Medusa/EAGLE-style). Acceptance is workload-dependent: predictable text (code boilerplate, structured formats, summarising provided documents) accepts well; open-ended creative or highly specific content accepts poorly. Batch size is the other axis: at low concurrency the GPU has spare capacity and speculation converts it into per-user speed; at high batch sizes the GPU is already saturated, draft compute competes with real work, and speculation can reduce total throughput. Hence the PM framing: speculative decoding is a latency product for interactive tiers, not a throughput product for batch fleets. Metrics to require: acceptance rate by workload slice, tokens/sec/user improvement at production batch sizes, and cost per task delta — a speedup that requires extra GPU capacity at peak may raise cost while improving latency, which can still be the right trade for a premium tier if priced.

## Worked example
Hypothetical: an interactive coding assistant runs a 70B-class target model at modest concurrency. A 1B draft model achieves α = 0.75 on code completion with k = 5, yielding roughly 3.4 tokens per verification step; after draft overhead, user-visible generation speed rises from 38 to 92 tokens/sec. The same setup on the batch documentation-generation fleet at batch 96 shows throughput falling 12%, because draft computation displaces saturated decode work. Decision: enable speculation on the interactive pool, disable on the batch pool, and market the interactive tier partly on responsiveness. Acceptance is monitored by language; a new language with α = 0.45 gets a shorter draft length to limit wasted verification.

## Comparisons & trade-offs
| Technique | Speeds up | Quality effect | Best conditions |
|---|---|---|---|
| Speculative decoding | Per-user latency | None if verification is exact | Low/moderate batch, predictable text |
| Larger batching | Total throughput | None | Batch/offline, cost-sensitive |
| Quantisation | Throughput + capacity | Small, must eval | Memory-bound fleets |
| Smaller target model | Latency + cost | Real quality drop | Tasks where quality headroom exists |
| Draft heads (Medusa/EAGLE) | Latency, no separate draft model | None if exact | When draft model alignment is poor |

## Failure modes & traps
- **Benchmarking at batch 1:** spectacular speedups that vanish or reverse at production concurrency.
- **Acceptance-rate blindness:** enabling speculation on unpredictable workloads where α is low and overhead dominates.
- **Approximate verification:** accepting draft tokens without exact correction silently changes output quality; insist on exactness or eval the delta.
- **Draft/target mismatch:** different tokenisers or training mixes depress acceptance; alignment is a selection criterion.
- **Cost accounting errors:** latency win bought with capacity that raises cost per task at peak, unpriced in the tier.

Draft-model maintenance is a recurring cost: when the target model upgrades, the draft must be re-aligned or acceptance collapses, so speculative decoding couples your release cadence to draft availability. Budget for acceptance regression tests in the model-upgrade gate. Energy and thermal effects also count at fleet scale — extra draft compute is extra power per token — which matters where power, not GPUs, is the binding datacentre constraint. The decision stays empirical: measured latency gain per slice against measured capacity and power cost.

## Interview follow-ups
**Q: When does speculative decoding stop helping?** A: High batch saturation, low acceptance workloads, or draft overhead approaching verification savings; measure tokens/sec/user and throughput at production batch sizes.
**Q: Does it change output quality?** A: With exact verification, no — the distribution matches the target model; approximate variants need quality evals like any model change.
**Q: What acceptance rate do you need?** A: Roughly α above 0.6 with k around 4–6 for worthwhile gains after overhead; below that, shorten drafts or disable per slice.
**Q: Latency or cost feature?** A: Primarily latency for interactive tiers; at saturation it can hurt throughput and cost, so enable per pool, not globally.
**Q: How do you choose a draft model?** A: Same tokeniser/family, high acceptance on your workload slices, small enough that draft steps stay cheap; validate on production-like text.

## Cheat sheet
- Draft proposes k tokens; target verifies in one pass; exact verification = same distribution.
- Expected tokens/step ≈ (1−α^(k+1))/(1−α); α=0.8,k=5 → ~3.7.
- Helps interactive low-batch latency; can hurt saturated throughput.
- Acceptance varies by workload — measure by slice, tune k per slice.
- Price the latency win if it consumes peak capacity.
