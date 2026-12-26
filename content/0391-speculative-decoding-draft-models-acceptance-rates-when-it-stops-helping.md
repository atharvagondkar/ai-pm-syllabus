---
title: Speculative decoding: draft models, acceptance rates, when it stops helping
group: Latest — Dec 2026 update
order: 391
---

# Speculative decoding: draft models, acceptance rates, when it stops helping

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Speculative decoding accelerates token generation by having a small, fast draft model propose several tokens ahead, which the large target model then verifies in a single parallel pass. Accepted tokens are kept; the first rejected position is resampled from the target model's distribution. Done correctly, the output distribution is mathematically identical to running the target model alone — it is a latency optimisation, not a quality trade-off — with speedups governed by how often the draft guesses right.

## 2. Intuition
A junior drafter writes the next five words of a report; the senior editor checks them all in one glance, approving the correct prefix and fixing the first error. If the junior is usually right, the report moves several words per senior glance instead of one. If the junior guesses poorly, the senior's time is wasted and writing slows down.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Draft-verify loop | A cheap draft model proposes several tokens; the target model verifies in one parallel pass. | See failure table in section 9 |
| Acceptance rate | Fraction of drafted tokens accepted; the single number deciding whether speculation pays. | See failure table in section 9 |
| Losslessness & limits | Rejection sampling preserves the target distribution; gains vanish at high batch/throughput saturation. | See failure table in section 9 |

### 3.1 Draft-verify loop
A cheap draft model proposes several tokens; the target model verifies in one parallel pass. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Acceptance rate
Fraction of drafted tokens accepted; the single number deciding whether speculation pays. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Losslessness & limits
Rejection sampling preserves the target distribution; gains vanish at high batch/throughput saturation. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Speculative decoding: draft models, acceptance rates, when it stops helping diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Draft-verify loop</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Acceptance rate</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Losslessness &amp;</tspan><tspan x="485" dy="15">limits</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Decode is sequential and bandwidth-bound: each target-model step reads all weights to produce one token. Verification of k drafted tokens costs roughly one target step (parallel across positions), so expected tokens per target step depends on acceptance rate α per drafted token:

```
expected tokens per verification ≈ (1 − α^(k+1)) / (1 − α)     # for draft length k
α=0.8, k=5 → ~3.7 tokens/step;  α=0.5, k=5 → ~2.0;  α=0.3 → ~1.4
net speedup also subtracts draft-model compute and scheduling overhead
```

Draft sources vary: a small standalone model from the same family, a distilled draft, or draft heads attached to the target model (Medusa/EAGLE-style). Acceptance is workload-dependent: predictable text (code boilerplate, structured formats, summarising provided documents) accepts well; open-ended creative or highly specific content accepts poorly. Batch size is the other axis: at low concurrency the GPU has spare capacity and speculation converts it into per-user speed; at high batch sizes the GPU is already saturated, draft compute competes with real work, and speculation can reduce total throughput. Hence the PM framing: speculative decoding is a latency product for interactive tiers, not a throughput product for batch fleets. Metrics to require: acceptance rate by workload slice, tokens/sec/user improvement at production batch sizes, and cost per task delta — a speedup that requires extra GPU capacity at peak may raise cost while improving latency, which can still be the right trade for a premium tier if priced.

## 6. Deep mechanism: what experts actually manage
Speculative decoding exploits the asymmetry that verifying k drafted tokens costs little more than generating one, because verification is parallel. A small draft model (or EAGLE-style head, n-gram lookup, multi-token prediction) proposes tokens; the target model accepts a prefix and resamples the first rejection, preserving the exact output distribution under rejection sampling. Speedup depends on acceptance rate and draft cost: high acceptance on predictable text (code, structured output, formulaic replies) gives large wins; creative or domain-shifted text rejects often and can slow serving. At high batch sizes the GPU is already saturated and speculation's spare compute disappears — it is primarily a latency optimisation for under-utilised regimes.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
\text{Expected tokens/step}=\frac{1-\alpha^{k+1}}{1-\alpha},\quad \alpha=\text{acceptance rate},\ k=\text{draft length}
$$

With alpha 0.8 and k=4, expected accepted tokens per target pass is about 3.36; draft overhead then decides net speedup.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: an interactive coding assistant runs a 70B-class target model at modest concurrency. A 1B draft model achieves α = 0.75 on code completion with k = 5, yielding roughly 3.4 tokens per verification step; after draft overhead, user-visible generation speed rises from 38 to 92 tokens/sec. The same setup on the batch documentation-generation fleet at batch 96 shows throughput falling 12%, because draft computation displaces saturated decode work. Decision: enable speculation on the interactive pool, disable on the batch pool, and market the interactive tier partly on responsiveness. Acceptance is monitored by language; a new language with α = 0.45 gets a shorter draft length to limit wasted verification.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: alpha measured 0.82 on support replies, 0.55 on open-ended brainstorming. Draft cost 12% of target pass. Support: tokens/step about 3.5, net latency speedup about 2.6x after overhead. Brainstorming: tokens/step about 2.0, net about 1.5x. At batch 96, measured speedup collapses to 1.05x because verification passes contend for bandwidth. Deployment rule: enable speculation for interactive low-batch tiers and predictable workloads; disable or shrink draft length under load — ideally automatically by batch occupancy.

## 9. Comparisons, trade-offs and failure modes
| Technique | Speeds up | Quality effect | Best conditions |
|---|---|---|---|
| Speculative decoding | Per-user latency | None if verification is exact | Low/moderate batch, predictable text |
| Larger batching | Total throughput | None | Batch/offline, cost-sensitive |
| Quantisation | Throughput + capacity | Small, must eval | Memory-bound fleets |
| Smaller target model | Latency + cost | Real quality drop | Tasks where quality headroom exists |
| Draft heads (Medusa/EAGLE) | Latency, no separate draft model | None if exact | When draft model alignment is poor |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Benchmarking at batch 1 | **Benchmarking at batch 1:** spectacular speedups that vanish or reverse at production concurrency. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Acceptance-rate blindness | **Acceptance-rate blindness:** enabling speculation on unpredictable workloads where α is low and overhead dominates. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Approximate verification | **Approximate verification:** accepting draft tokens without exact correction silently changes output quality; insist on exactness or eval the delta. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Draft/target mismatch | **Draft/target mismatch:** different tokenisers or training mixes depress acceptance; alignment is a selection criterion. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Cost accounting errors | **Cost accounting errors:** latency win bought with capacity that raises cost per task at peak, unpriced in the tier. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Benchmarking at batch 1:** spectacular speedups that vanish or reverse at production concurrency.
- **Acceptance-rate blindness:** enabling speculation on unpredictable workloads where α is low and overhead dominates.
- **Approximate verification:** accepting draft tokens without exact correction silently changes output quality; insist on exactness or eval the delta.
- **Draft/target mismatch:** different tokenisers or training mixes depress acceptance; alignment is a selection criterion.
- **Cost accounting errors:** latency win bought with capacity that raises cost per task at peak, unpriced in the tier.

Draft-model maintenance is a recurring cost: when the target model upgrades, the draft must be re-aligned or acceptance collapses, so speculative decoding couples your release cadence to draft availability. Budget for acceptance regression tests in the model-upgrade gate. Energy and thermal effects also count at fleet scale — extra draft compute is extra power per token — which matters where power, not GPUs, is the binding datacentre constraint. The decision stays empirical: measured latency gain per slice against measured capacity and power cost.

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
| acceptance rate by workload | Directly tied to draft-verify loop and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| net speedup by batch size | Directly tied to acceptance rate and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| draft overhead share | Directly tied to losslessness & limits and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| TPOT improvement | Directly tied to draft-verify loop and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| quality parity check (distribution preserved) | Directly tied to acceptance rate and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: When does speculative decoding stop helping?** A: High batch saturation, low acceptance workloads, or draft overhead approaching verification savings; measure tokens/sec/user and throughput at production batch sizes.
**Q: Does it change output quality?** A: With exact verification, no — the distribution matches the target model; approximate variants need quality evals like any model change.
**Q: What acceptance rate do you need?** A: Roughly α above 0.6 with k around 4–6 for worthwhile gains after overhead; below that, shorten drafts or disable per slice.
**Q: Latency or cost feature?** A: Primarily latency for interactive tiers; at saturation it can hurt throughput and cost, so enable per pool, not globally.
**Q: How do you choose a draft model?** A: Same tokeniser/family, high acceptance on your workload slices, small enough that draft steps stay cheap; validate on production-like text.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for speculative decoding and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Draft proposes k tokens; target verifies in one pass; exact verification = same distribution.
- Expected tokens/step ≈ (1−α^(k+1))/(1−α); α=0.8,k=5 → ~3.7.
- Helps interactive low-batch latency; can hurt saturated throughput.
- Acceptance varies by workload — measure by slice, tune k per slice.
- Price the latency win if it consumes peak capacity.
- Split the bundle: Draft-verify loop; Acceptance rate; Losslessness & limits — own and measure each separately.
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
