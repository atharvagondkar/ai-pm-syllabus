---
title: TTFT, TPOT & cost-per-task maths every AI PM should do live
group: Latest — Dec 2026 update
order: 395
---

# TTFT, TPOT & cost-per-task maths every AI PM should do live

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
TTFT (time to first token) and TPOT (time per output token) decompose LLM latency into the wait before generation starts and the speed of generation thereafter. Together with throughput, concurrency, and GPU price, they let a PM convert any serving setup into cost per task, cost per successful task, and gross margin — live, on a whiteboard, under questioning. This arithmetic is the core quantitative skill of AI product management.

## 2. Intuition
TTFT is how long the restaurant takes to bring the first dish; TPOT is the pace courses arrive after. Users forgive a short wait if food then flows; they abandon when nothing arrives or the flow stutters. Finance cares about a third number: how many tables each kitchen serves per hour, which sets cost per meal.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| TTFT | Time to first token: queue + prefill; the responsiveness users feel first. | See failure table in section 9 |
| TPOT | Time per output token: streaming smoothness and total generation time. | See failure table in section 9 |
| Cost per task | Tokens, retries, tool calls and runtime converted to money per completed user outcome. | See failure table in section 9 |

### 3.1 TTFT
Time to first token: queue + prefill; the responsiveness users feel first. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 TPOT
Time per output token: streaming smoothness and total generation time. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Cost per task
Tokens, retries, tool calls and runtime converted to money per completed user outcome. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="TTFT, TPOT &amp; cost-per-task maths every AI PM should do live diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">TTFT</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">TPOT</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Cost per task</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
End-to-end latency for a streamed response:

```
latency ≈ queue wait + TTFT + (output_tokens − 1) × TPOT
TTFT    ≈ queue + prefill time (grows with prompt length, shrinks with cache hits)
TPOT    ≈ decode step time (grows with batch size and model size)
throughput (tokens/sec/GPU) ≈ batch_size / TPOT at that batch
```

Cost conversion from GPU rental:

```
cost per 1M output tokens = GPU $/hour × 1e6 / (tokens/sec × 3600)
cost per task = (input_tokens×p_in + output_tokens×p_out)  [API]
              or GPU $/hour ÷ tasks/hour at target utilisation  [self-host]
cost per successful task = total spend / successful tasks
gross margin = (price − fully loaded cost per task) / price
```

Fluency means holding reference magnitudes: interactive streaming feels fluid around TPOT 20–50ms (20–50 tokens/sec/user); TTFT under ~1s feels responsive, beyond ~3s needs progress UI; a GPU at USD 2/hour delivering 3,000 output tokens/sec produces tokens at about USD 0.19 per million. Sensitivity analysis is the interview skill: 10× usage at fixed price, output length doubling (reasoning models), cache-hit rate falling, utilisation dropping from 60% to 30% (doubling self-host unit cost). Always state assumptions — token counts per task, success rate, utilisation, price — and show which assumption the decision is most sensitive to. Include the full cost stack where material: input tokens, tool calls, judge/eval overhead, human review, retries. Retries deserve emphasis: a 10% retry rate is a 10% cost multiplier hiding in reliability data.

## 6. Deep mechanism: what experts actually manage
These three numbers let a PM reason live in any architecture or vendor discussion. Total latency approximates TTFT plus TPOT times output tokens; cost per task sums input/output/cached token charges across all calls in the task, including retries and tool-loop iterations, divided by successful outcomes — not attempts. Fluency means estimating from token counts: a 400-token answer at TPOT 40ms streams for 16 seconds regardless of TTFT marketing. It also means spotting when reasoning tokens, verbose outputs or agent loops silently multiply cost, and negotiating on cost per successful task at a latency SLO rather than per-token list price.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
T_{total}\approx TTFT+TPOT\times N_{out},\qquad C_{success}=\frac{C_{attempts}}{P(success)}
$$

Latency and unit cost in two lines. A cheaper model with lower success rate can cost more per success once retries count.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: price an AI support-resolution feature. Per task: 4,000 input tokens, 600 output tokens, success rate 85%. API prices (hypothetical): USD 1.50/1M input, USD 6/1M output. Cost per task = 4,000×1.5e-6 + 600×6e-6 = USD 0.006 + USD 0.0036 ≈ USD 0.0096. Cost per successful task ≈ USD 0.0113. At a price of USD 0.10 per resolution, gross margin on inference alone is ~89% — healthy. Stress it: reasoning mode triples output tokens to 1,800 and success rises to 90%: cost per success becomes (0.006 + 0.0108)/0.90 ≈ USD 0.0187, still fine. The dangerous sensitivity is elsewhere: if average input balloons to 40K tokens via full-document context, input cost alone is USD 0.06/task and margin collapses — hence retrieval and prefix caching are margin features, and the PM who did this maths live catches it in design review.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical live maths: TTFT 0.9s, TPOT 35ms, output 350 tokens gives total about 13.2s — too slow for chat, fine for async report. Cost: input 8k tokens at USD 3/M = USD 0.024, output 350 at USD 15/M = USD 0.0053, total USD 0.029/attempt. Success rate 82% gives USD 0.036/success. Rival model half token price but success 61% and mean 1.6 attempts: attempt cost USD 0.015, per success USD 0.039 — the 'cheaper' model is dearer. This calculation, done aloud with stated assumptions, is the interview and vendor-meeting skill.

## 9. Comparisons, trade-offs and failure modes
| Lever | Latency effect | Cost effect | Watch out |
|---|---|---|---|
| Smaller/faster model | TTFT and TPOT improve | Falls | Quality delta on hard slices |
| Larger batch | TPOT worsens | Cost/token falls | Tail latency, queueing |
| Prefix caching | TTFT falls on hits | Input cost falls | Hit-rate discipline |
| Shorter outputs | End-to-end falls | Output cost falls | Completeness/quality |
| Streaming UI | Perceived latency falls | Neutral | Does not fix slow TTFT |
| Speculative decoding | TPOT improves at low batch | May rise at saturation | Acceptance rate by workload |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Mean latency | **Mean latency:** p95 TTFT/TPOT by slice is what users feel; averages hide document-length and peak-hour tails. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Token-count amnesia | **Token-count amnesia:** pricing from output tokens while input context dominates the bill. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Utilisation-free self-host maths | **Utilisation-free self-host maths:** cost per token at 100% utilisation quoted for a fleet running at 40%. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Success-free costing | **Success-free costing:** cheap tasks that fail are not cheap; divide by successes. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Retry invisibility | **Retry invisibility:** reliability retries multiplying spend outside the pricing model. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Mean latency:** p95 TTFT/TPOT by slice is what users feel; averages hide document-length and peak-hour tails.
- **Token-count amnesia:** pricing from output tokens while input context dominates the bill.
- **Utilisation-free self-host maths:** cost per token at 100% utilisation quoted for a fleet running at 40%.
- **Success-free costing:** cheap tasks that fail are not cheap; divide by successes.
- **Retry invisibility:** reliability retries multiplying spend outside the pricing model.

Whiteboard fluency also means converting between units without hesitation: tokens per second to tasks per hour, GPU hours to monthly COGS, latency percentiles to user experience. Practise with your own product's numbers until the conversions are reflexes, and keep a one-page reference of current unit prices, token counts per task, and success rates. In interviews and design reviews, the candidate who states assumptions, does the arithmetic visibly, and identifies the binding sensitivity is demonstrating exactly the judgement the role requires.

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
| TTFT p50/p95 | Directly tied to ttft and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| TPOT p50/p95 | Directly tied to tpot and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| output token distribution | Directly tied to cost per task and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost per successful task | Directly tied to ttft and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| retry/attempt multiplier | Directly tied to tpot and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Price this AI feature and defend margin at 10× usage.** A: State tokens/task, success rate, unit prices, cost per successful task, margin; then show sensitivities — input length, output length, utilisation, cache hits — and which guardrails (budgets, tiering, routing) protect margin at scale.
**Q: TTFT is 4s, TPOT is great. Problem?** A: Yes for interactive use: long silent wait drives abandonment; fix with caching, shorter prompts, faster prefill, or progress/streaming UX.
**Q: How fast must streaming be?** A: TPOT roughly 20–50ms feels fluid; beyond ~100ms/token reading outpaces generation and users perceive lag.
**Q: Self-host or API on cost?** A: Convert both to cost per successful task at forecast utilisation and volume shape; break-even volume decides.
**Q: Output tokens doubled after enabling reasoning. Response?** A: Recompute cost per success with the quality gain; budget reasoning by task value and route easy tasks to fast paths.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for ttft, tpot & cost-per-task maths every ai pm should do live and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Latency ≈ queue + TTFT + (output−1)×TPOT. Report percentiles by slice.
- Cost/1M tokens = GPU $/hour ×1e6 ÷ (tokens/sec ×3600).
- Cost per successful task = spend ÷ successes; include retries and review.
- Reference: TPOT 20–50ms fluid; TTFT <1s responsive; input length is the margin killer.
- Always show assumptions and the sensitivity that matters most.
- Split the bundle: TTFT; TPOT; Cost per task — own and measure each separately.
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
