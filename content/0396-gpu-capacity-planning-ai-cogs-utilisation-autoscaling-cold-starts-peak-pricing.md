---
title: GPU capacity planning & AI COGS: utilisation, autoscaling, cold starts, peak pricing
group: Latest — Dec 2026 update
order: 396
---

# GPU capacity planning & AI COGS: utilisation, autoscaling, cold starts, peak pricing

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
GPU capacity planning matches inference fleet size to forecast demand at target utilisation, latency SLOs, and margin — deciding reserved versus on-demand/spot capacity, autoscaling behaviour, cold-start mitigation, and product-level demand shaping such as rate limits, queues, tiered latency, and peak pricing. AI COGS is dominated by this fleet, so capacity decisions are pricing and product decisions, not back-office plumbing.

## 2. Intuition
A power grid must meet peak demand on the hottest day yet runs half-idle on mild nights; electricity economics punish both shortages and idle plant. GPU fleets are the same: provision for peak and margins bleed at trough; provision for average and users queue at peak.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Utilisation economics | GPU cost is fixed per hour; cost per token is decided by achieved utilisation at SLO. | See failure table in section 9 |
| Autoscaling & cold starts | Model loading takes minutes; scale-to-zero saves money and costs latency; warm pools trade both. | See failure table in section 9 |
| Peak pricing & capacity risk | Reserved vs spot/on-demand, regional GPU scarcity, and passing peak costs into product pricing. | See failure table in section 9 |

### 3.1 Utilisation economics
GPU cost is fixed per hour; cost per token is decided by achieved utilisation at SLO. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Autoscaling & cold starts
Model loading takes minutes; scale-to-zero saves money and costs latency; warm pools trade both. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Peak pricing & capacity risk
Reserved vs spot/on-demand, regional GPU scarcity, and passing peak costs into product pricing. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="GPU capacity planning &amp; AI COGS: utilisation, autoscaling, cold starts, peak pricing diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Utilisation</tspan><tspan x="95" dy="15">economics</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Autoscaling &amp; cold</tspan><tspan x="290" dy="15">starts</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Peak pricing &amp;</tspan><tspan x="485" dy="15">capacity risk</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Forecast demand in the unit that consumes capacity: tokens/sec by model and workload class, with diurnal/weekly seasonality, growth trend, launch spikes, and customer concentration. Convert to GPUs via measured throughput per GPU at the latency SLO (batch size your TPOT/TTFT targets allow), then apply target utilisation with headroom for queueing:

```
GPUs needed = peak tokens/sec ÷ (tokens/sec/GPU at SLO × target utilisation)
utilisation 50% vs 80% → unit cost ratio 1.6×   # idle capacity is COGS
queue delay grows ~ 1/(1 − utilisation)          # 90% util ≈ 10× delay factor vs 50%
```

Capacity instruments: reserved/committed capacity (cheapest per hour, inflexible), on-demand (flexible, premium), spot/preemptible (cheapest, can vanish — suited to batch/offline), and API overflow (infinite elasticity at per-token prices, ideal for spikes and as insurance). Autoscaling realities: GPU instance provisioning plus model loading takes minutes to tens of minutes (weights are tens to hundreds of GB), so reactive scaling lags sudden spikes; predictive scaling on known patterns, warm pools, and fast model-loading techniques mitigate cold starts, whose user-facing form is TTFT measured in minutes for the first requests. Demand shaping is the PM's lever set: per-user/tenant rate limits, token budgets, queueing with honest wait UX for batch tiers, latency tiers (premium gets protected capacity), peak pricing or credits, and graceful degradation to smaller models under load. Margin by cohort closes the loop: heavy users at flat prices can invert unit economics, so capacity planning and pricing design are one conversation.

## 6. Deep mechanism: what experts actually manage
GPU capacity planning converts demand forecasts into fleet size under latency SLOs, with utilisation as the economic fulcrum: a GPU at 30% utilisation triples unit cost versus 90%, but running at 90% destroys queueing latency. Plan with demand distributions (peak-to-mean ratio, burst correlation across customers), headroom policy, and scaling dynamics — cold starts for large models take minutes, so autoscaling reacts to sustained shifts, not spikes; warm capacity is insurance you price. Procurement mixes reserved capacity for baseline, on-demand/spot for peaks, with regional availability risk. Product levers belong in the plan: queueing with honest wait UX, tiered latency, batch windows, and peak pricing that shifts deferrable work.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
\text{GPUs needed}=\frac{\text{peak tokens/sec}}{\text{tokens/sec per GPU at SLO}\times \text{target utilisation}}
$$

Size for peak demand at SLO-compliant throughput and a utilisation target that leaves queueing headroom; then price the idle trough.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a feature peaks at 180,000 output tokens/sec for 3 hours/day, averaging 55,000. Each GPU sustains 3,000 tokens/sec at the latency SLO. At 70% target utilisation, peak needs 180,000/(3,000×0.7) ≈ 86 GPUs; average load needs ~26. Provisioning 86 reserved GPUs around the clock gives mean utilisation near 21% — COGS per token roughly 3.3× the 70%-utilisation figure. Design instead: 40 reserved GPUs for base load, autoscaling on-demand to 70 for predictable peaks, API overflow beyond that, batch jobs scheduled into troughs, and a premium tier with protected capacity. Blended utilisation rises to ~58%, cost per successful task falls ~40% versus all-reserved, and peak p95 latency holds because overflow absorbs forecast error.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: peak 1.9M tok/min = 31,700 tok/s; per-GPU SLO throughput 3,800 tok/s; target utilisation 65% gives 31,700/(3,800x0.65) = 12.8, so 13 GPUs peak fleet. Mean demand 38% of peak gives mean utilisation about 25% if fleet is static — unit cost 2.6x the peak figure. Autoscaling baseline 6 reserved + burst to 13 on-demand cuts monthly cost 41% in simulation; cold-start mitigation keeps 2 warm spares during business hours. Finance sees the utilisation curve, not a single COGS number.

## 9. Comparisons, trade-offs and failure modes
| Capacity source | Unit cost | Elasticity | Risk |
|---|---|---|---|
| Reserved/committed | Lowest | None | Idle cost if forecast overshoots |
| On-demand GPU | Medium–high | Minutes–tens of minutes | Quota/availability at peak |
| Spot/preemptible | Low | Fast but revocable | Interruption; batch only |
| Hosted API overflow | Per-token premium | Instant, elastic | Margin at sustained volume; data policy |
| Demand shaping (limits/queues/pricing) | Negative cost | Immediate | User experience; churn if clumsy |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Average-based provisioning | **Average-based provisioning:** fleet sized for mean load collapses at daily peak; plan in tokens/sec at peak with headroom. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Utilisation bravado | **Utilisation bravado:** targeting 90%+ guarantees queueing delays; delay grows as 1/(1−utilisation). | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Cold-start surprise | **Cold-start surprise:** autoscaling exists on paper, model loading takes 12 minutes in practice; warm pools and predictive scaling. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Flat pricing, concentrated cost | **Flat pricing, concentrated cost:** top users consume multiples of their subscription in COGS; cohort margin analysis and fair-use tiers. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| No overflow plan | **No overflow plan:** a launch spike or viral moment queues users for hours instead of spilling to API capacity. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Average-based provisioning:** fleet sized for mean load collapses at daily peak; plan in tokens/sec at peak with headroom.
- **Utilisation bravado:** targeting 90%+ guarantees queueing delays; delay grows as 1/(1−utilisation).
- **Cold-start surprise:** autoscaling exists on paper, model loading takes 12 minutes in practice; warm pools and predictive scaling.
- **Flat pricing, concentrated cost:** top users consume multiples of their subscription in COGS; cohort margin analysis and fair-use tiers.
- **No overflow plan:** a launch spike or viral moment queues users for hours instead of spilling to API capacity.

Forecasting should be scenario-based rather than point-based: base, launch-spike, and viral cases with pre-agreed responses for each — which levers pull in which order, who approves peak pricing or tier degradation, and what customers are told. GPU supply constraints add procurement lead time to the plan; capacity requested during a shortage arrives after the shortage. The mature posture treats capacity as a portfolio reviewed monthly against demand, margin by cohort, and provider pricing changes, not an annual provisioning event.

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
| utilisation at SLO by hour | Directly tied to utilisation economics and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| peak-to-mean demand ratio | Directly tied to autoscaling & cold starts and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cold-start frequency/latency | Directly tied to peak pricing & capacity risk and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| reserved vs on-demand mix | Directly tied to utilisation economics and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| COGS per task at trough vs peak | Directly tied to autoscaling & cold starts and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: How do you plan GPU capacity for a launch?** A: Forecast tokens/sec by class with seasonality and spike scenarios, convert via throughput-at-SLO and target utilisation, layer reserved base + autoscale + API overflow, and pre-agree demand-shaping levers.
**Q: Utilisation is 30%. Fix?** A: Consolidate pools, schedule batch into troughs, shift mix toward reserved only for true base load, use spot/API for peaks, and check whether latency SLOs are forcing oversized headroom.
**Q: Cold starts hurt first-request latency. Options?** A: Warm pools, predictive scaling, faster weight loading, smaller models for cold path, and honest progress UX.
**Q: Peak pricing for AI features — when?** A: When peak capacity drives COGS and demand is shiftable (batch, generation jobs); protect interactive premium tiers instead of taxing them.
**Q: Which metric unifies capacity and pricing?** A: Cost per successful task by cohort at achieved utilisation, against price per task.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for gpu capacity planning & ai cogs and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Plan in peak tokens/sec; GPUs = peak ÷ (throughput-at-SLO × target utilisation).
- Queue delay ~1/(1−utilisation): 90% utilisation is a latency incident waiting.
- Reserved base + on-demand peaks + spot batch + API overflow.
- Cold starts are minutes-scale; warm pools and predictive scaling.
- Rate limits, queues, tiers, and peak pricing are capacity tools.
- Split the bundle: Utilisation economics; Autoscaling & cold starts; Peak pricing & capacity risk — own and measure each separately.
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
