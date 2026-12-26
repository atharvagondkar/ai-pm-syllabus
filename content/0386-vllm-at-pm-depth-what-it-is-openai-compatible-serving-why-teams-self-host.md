---
title: vLLM at PM depth: what it is, OpenAI-compatible serving, why teams self-host
group: Latest — Dec 2026 update
order: 386
---

# vLLM at PM depth: what it is, OpenAI-compatible serving, why teams self-host

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
vLLM is an open-source, high-throughput serving engine for large language models: it loads model weights onto GPUs and answers inference requests with techniques — PagedAttention, continuous batching, prefix caching — that pack far more concurrent requests onto each GPU than naive serving. It exposes an OpenAI-compatible API, so applications built against hosted model APIs can point at a self-hosted vLLM endpoint with minimal code change. For PMs, vLLM appears in build-versus-buy decisions: self-hosting open-weight models versus paying per token to a provider.

## 2. Intuition
A hosted API is renting taxis: convenient, priced per trip. vLLM is running your own fleet: you buy or lease the cars (GPUs), hire the drivers (platform engineers), and win on cost only if the fleet stays busy. vLLM's contribution is making each car carry many more passengers at once without slowing the journey unacceptably.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Serving engine | vLLM schedules requests, manages KV cache and runs model forward passes on GPUs you control. | See failure table in section 9 |
| OpenAI-compatible API | Standard chat/completions surface lets apps swap hosted APIs and self-hosted vLLM with minimal code change. | See failure table in section 9 |
| Why self-host | Cost at scale, data control, custom models/quantisation, latency locality — paid for with operations burden. | See failure table in section 9 |

### 3.1 Serving engine
vLLM schedules requests, manages KV cache and runs model forward passes on GPUs you control. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 OpenAI-compatible API
Standard chat/completions surface lets apps swap hosted APIs and self-hosted vLLM with minimal code change. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Why self-host
Cost at scale, data control, custom models/quantisation, latency locality — paid for with operations burden. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="vLLM at PM depth: what it is, OpenAI-compatible serving, why teams self-host diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Serving engine</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">OpenAI-compatible</tspan><tspan x="290" dy="15">API</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Why self-host</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
The serving stack: requests arrive via the OpenAI-compatible endpoint; a scheduler batches them continuously; the engine runs prefill (processing the prompt) and decode (generating tokens) on GPU; KV cache memory is paged so many sequences share the device. PM-relevant outputs are throughput (tokens/second/GPU), latency (TTFT and per-token time), concurrency at a latency SLO, and the resulting cost per million tokens or per task:

```
cost per 1M output tokens = GPU $/hour ÷ (output tokens/sec × 3600) × 1,000,000
break-even utilisation    = self-host fixed cost ÷ (API price − self-host variable cost) per unit volume
```

Self-hosting wins when volume is high and steady (utilisation is everything — an idle GPU burns the same rent), when data residency or privacy forbids external APIs, when a fine-tuned or open-weight model is the product, or when latency control matters. APIs win at low or spiky volume, when frontier model quality is required, and when the team lacks GPU operations depth: driver/CUDA issues, model loading, autoscaling, and on-call are real costs. Model support matters: vLLM supports a wide range of open architectures, but day-one support for a new model release can lag; quantised variants trade quality for capacity. The PM decision framework: forecast volume and its shape (steady vs bursty), quality bar versus available open models, compliance constraints, team capability, and total cost at realistic utilisation (40–60% is honest for many products; 90% claims deserve scrutiny) — then pilot on real traffic shape before committing.

## 6. Deep mechanism: what experts actually manage
vLLM is an inference serving engine: it loads model weights onto GPUs, batches concurrent requests, manages KV-cache memory via PagedAttention, and exposes an OpenAI-compatible HTTP API. Teams self-host when token volume makes API pricing exceed GPU fleet cost, when data cannot leave their boundary, when they run fine-tuned/open-weight models, or when they need serving-level control (quantisation, prefix caching, speculative decoding). The PM trade is operational: capacity planning, GPU procurement, on-call, upgrade cadence and utilisation risk transfer from vendor to you. The correct comparison is fully loaded cost per successful task at your latency SLO, including idle capacity for peaks — not headline cost per token at 100% utilisation.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
\text{Break-even tokens/day}=\frac{\text{daily fleet cost}}{\text{API price/token}-\text{self-host marginal cost/token}}
$$

Above break-even volume self-hosting wins on cost alone; below it, control/privacy must justify the premium explicitly.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a classification-heavy feature makes 90M output tokens/month. API price is a hypothetical USD 0.60 per 1M output tokens → USD 54,000/month at full API. A self-hosted setup: 4 GPUs at USD 2.20/hour each ≈ USD 6,400/month, sustaining the required throughput at 55% average utilisation with p95 latency inside SLO, plus an estimated 0.3 engineer for operations. Even loading operations cost, self-hosting saves substantially — because volume is high and steady. Contrast a second feature with 3M tokens/month in spiky bursts: API costs USD 1,800/month; a dedicated GPU would idle 85% of the time and cost more while adding on-call burden. Same technology, opposite decisions; volume shape decides.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: API price blended USD 1.80 per million tokens; self-host marginal cost USD 0.55/M at good utilisation; fleet fixed cost USD 1,900/day. Break-even = 1900 / (1.25 per M) = 1.52B tokens/day... that is unrealistic for most products, which is the point: at 220M tokens/day the API costs USD 396/day versus fleet USD 1,900 plus marginal — self-hosting is 5x more expensive and must be justified by data control or model customisation, not savings. Many self-host business cases die on this arithmetic; do it before the architecture review.

## 9. Comparisons, trade-offs and failure modes
| Dimension | Hosted API | Self-host vLLM |
|---|---|---|
| Cost shape | Per token, zero idle cost | Fixed GPU rent; wins at high steady utilisation |
| Model quality | Frontier proprietary models | Open-weight models; quality gap varies by task |
| Data control | Provider processes data | Full residency/privacy control |
| Operations | Provider's problem | Drivers, scaling, on-call are yours |
| Flexibility | Provider roadmap | Any supported model, fine-tunes, custom settings |
| Time to launch | Hours | Days–weeks with capacity procurement |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Utilisation fantasy | **Utilisation fantasy:** business case assumes 90% GPU utilisation; real traffic shape delivers 35% and the saving evaporates. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Quality gap denial | **Quality gap denial:** open model benchmarked on easy cases, deployed on hard ones; eval on production slices before switching. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Hidden ops cost | **Hidden ops cost:** on-call, upgrades, capacity procurement lead times excluded from the comparison. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Capacity cliff | **Capacity cliff:** self-hosted fleet cannot burst for a launch spike; hybrid API overflow is a design requirement. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Version lag | **Version lag:** new model architecture unsupported for weeks; roadmap dependency on an open-source release cycle. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Utilisation fantasy:** business case assumes 90% GPU utilisation; real traffic shape delivers 35% and the saving evaporates.
- **Quality gap denial:** open model benchmarked on easy cases, deployed on hard ones; eval on production slices before switching.
- **Hidden ops cost:** on-call, upgrades, capacity procurement lead times excluded from the comparison.
- **Capacity cliff:** self-hosted fleet cannot burst for a launch spike; hybrid API overflow is a design requirement.
- **Version lag:** new model architecture unsupported for weeks; roadmap dependency on an open-source release cycle.

Procurement and placement are part of the vLLM decision: GPU availability by region, committed-use discounts, and the latency consequences of where the fleet sits relative to users and data. A self-hosted fleet in the wrong region can lose on latency and residency what it wins on token cost. Exit thinking applies as well — weights, prompts, and eval assets remain portable, but operational runbooks and capacity commitments are the real switching costs, so keep the API boundary standard and the deployment reproducible.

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
| cost per million tokens fully loaded | Directly tied to serving engine and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| GPU utilisation | Directly tied to openai-compatible api and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| tokens/day vs break-even | Directly tied to why self-host and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| p95 latency vs API baseline | Directly tied to serving engine and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| on-call incidents per month | Directly tied to openai-compatible api and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: When should a team self-host with vLLM?** A: High steady volume, residency constraints, fine-tuned/open model strategy, or latency control — validated by cost per task at honest utilisation including operations.
**Q: How do you compare API versus self-host cost?** A: Cost per successful task at forecast volume shape, with utilisation sensitivity: show the break-even volume and what happens at half and double traffic.
**Q: What breaks first when self-hosting?** A: Capacity at peaks and operations depth: autoscaling lag, cold starts, driver issues; plan API overflow and on-call before launch.
**Q: Does OpenAI-compatible API mean zero switching cost?** A: Code changes are small; behaviour changes are not — tokenisation, quality, latency, and failure modes differ and need eval gates.
**Q: Which metric convinces finance?** A: Fully loaded cost per successful task by month with utilisation stated, versus the API invoice for the same volume.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for vllm at pm depth and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- vLLM: high-throughput open-source LLM serving, OpenAI-compatible endpoint.
- Economics hinge on GPU utilisation; steady volume favours self-host, spiky favours API.
- Cost per 1M tokens = GPU $/hour ÷ tokens-per-hour × 1M; include ops cost.
- Residency, fine-tunes, and latency control are non-cost reasons to self-host.
- Pilot on real traffic shape; keep API overflow for peaks.
- Split the bundle: Serving engine; OpenAI-compatible API; Why self-host — own and measure each separately.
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
