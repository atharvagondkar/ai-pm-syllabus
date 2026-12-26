---
title: Prefix caching (automatic prefix caching) & prompt design for cache hits
group: Latest — Dec 2026 update
order: 389
---

# Prefix caching (automatic prefix caching) & prompt design for cache hits

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Prefix caching (automatic prefix caching in vLLM) reuses the KV cache computed for a shared prompt prefix — system prompt, instructions, few-shot examples, a common document — across requests, instead of recomputing it every time. When a new request's opening tokens match a cached prefix, the engine skips prefill for those tokens, cutting time to first token and freeing compute. It rewards prompt designs with long, stable prefixes and punishes prompts that put volatile content first.

## 2. Intuition
Every request currently re-reads the same instruction manual before starting work. Prefix caching is leaving the manual open on the desk with the relevant pages already absorbed: the agent starts at the page where your specific question begins. Move the question to page one and the manual must be re-read every time.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Prefix reuse | Identical prompt prefixes reuse computed KV blocks via hashing; system prompts and tool definitions are the big win. | See failure table in section 9 |
| Prompt design for hits | Stable content first, volatile content last; timestamps/IDs early in the prompt destroy reuse. | See failure table in section 9 |
| Cache economics | Cached input tokens price far below fresh input on hosted APIs; self-hosted, hits free GPU compute. | See failure table in section 9 |

### 3.1 Prefix reuse
Identical prompt prefixes reuse computed KV blocks via hashing; system prompts and tool definitions are the big win. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Prompt design for hits
Stable content first, volatile content last; timestamps/IDs early in the prompt destroy reuse. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Cache economics
Cached input tokens price far below fresh input on hosted APIs; self-hosted, hits free GPU compute. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Prefix caching (automatic prefix caching) &amp; prompt design for cache hits diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Prefix reuse</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Prompt design for</tspan><tspan x="290" dy="15">hits</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Cache economics</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
The engine hashes blocks of tokens (PagedAttention blocks) and indexes computed KV blocks by their token sequence; a new request walks its prefix, reuses matching blocks, and prefills only the remainder. Savings scale with shared-prefix length and hit rate:

```
prefill tokens saved per request = matched prefix length
TTFT reduction ≈ saved prefill compute; cost saving ≈ saved input-token processing
cache-hit rate = matched prefix tokens / total input tokens   # the PM metric
```

Design rules follow directly: put static content first (system prompt, tool definitions, policy documents, few-shot examples), dynamic content last (user query, timestamps, per-user data); keep prefixes byte-identical — a changed date string or reordered tool list busts the cache; version prefixes deliberately so updates roll out knowingly. Multi-turn chat naturally reuses growing history prefixes. Agent workloads benefit hugely: long system prompts plus tool schemas, repeated every step, become nearly free after the first call. Risks: cache memory competes with active KV capacity, eviction under pressure lowers hit rates at peak exactly when savings matter most; and cross-tenant sharing raises privacy questions — cached blocks encode prompt content, so multi-tenant systems need cache isolation or salting per tenant for sensitive prefixes, accepting lower hit rates. Hosted APIs expose the same economics as cached-input pricing discounts; prompt design for cache hits is therefore portable skill, not a vLLM quirk. Measure hit rate by feature and alert on drops — a prompt edit that inserts a timestamp at the top can silently multiply prefill cost.

## 6. Deep mechanism: what experts actually manage
Automatic prefix caching hashes KV blocks by their token prefix; a new request whose prompt begins identically reuses those blocks instead of recomputing prefill. Hit rate is therefore a prompt-architecture outcome: shared system prompt, tool schemas and few-shot examples first; per-user context, retrieved documents and timestamps after the stable prefix. A single volatile token early (a timestamp, a request ID, personalised greeting) invalidates everything downstream. Measure hit rate and cached-token share per feature, and treat prompt reordering as a cost optimisation with eval guardrails, since moving content changes model behaviour as well as cache behaviour.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
\text{Saving}= \text{hit rate}\times \text{prefix tokens}\times (p_{fresh}-p_{cached})
$$

Saving scales with hit rate and stable-prefix length; both are design variables, not vendor gifts.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: an agent sends a 3,000-token system prompt plus tool definitions on every step, averaging 8 steps per task and 200,000 tasks/month. Input tokens from the static prefix alone: 3,000 × 8 × 200,000 = 4.8B tokens/month. With prefix caching at a 92% hit rate on that prefix, prefill compute for roughly 4.4B tokens is avoided; TTFT on cached steps drops from ~900ms to ~180ms in this hypothetical. A prompt refactor that moves a per-request timestamp into the first line collapses hit rate to near zero — caught by a hit-rate alert before the cost report arrives, and fixed by moving the timestamp to the end.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical agent: 6,200-token system+tools prefix, 1.1M requests/month. Before reordering, a timestamp at token 40 limits hits to 4%. Moving volatile fields after the prefix raises hit rate to 87%. Hosted pricing fresh USD 3.00/M input, cached USD 0.30/M: monthly saving = 1.1M x 6,200 x 0.83 x (2.70/M) / 1e6... precisely 1.1e6 x 6200 = 6.82B prefix tokens; 83-point hit gain = 5.66B tokens repriced, saving about USD 15,300/month. TTFT p50 also falls 38%. One prompt-layout change, verified by eval suite, paid for a platform engineer-quarter.

## 9. Comparisons, trade-offs and failure modes
| Prompt structure | Cache behaviour | Consequence |
|---|---|---|
| Static prefix, dynamic suffix | High hit rate | Low TTFT and prefill cost |
| Timestamp/ID first | Cache busted every request | Full prefill every call |
| Per-user personalised prefix | Hits only within user | Moderate savings; isolation easier |
| Shared cross-tenant prefix | Maximum hits | Privacy review required; salting may apply |
| Frequently edited system prompt | Cold cache after each edit | Version rollouts; warm-up cost |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Volatile token early | **Volatile token early:** timestamps, request IDs, or user names near the top destroy matching for everything after. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Silent hit-rate collapse | **Silent hit-rate collapse:** prompt edits or eviction under load; alert on hit rate by feature. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Cache memory starvation | **Cache memory starvation:** oversized prefix cache evicts active sequences' KV, hurting concurrency. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Cross-tenant leakage concerns | **Cross-tenant leakage concerns:** shared cached blocks for sensitive content without isolation/salting review. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Stale prefix semantics | **Stale prefix semantics:** cached KV is exact for identical tokens — staleness is not a correctness issue, but teams sometimes fear or misunderstand it; the real risk is forgetting a prefix change needs a version bump to take effect everywhere. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Volatile token early:** timestamps, request IDs, or user names near the top destroy matching for everything after.
- **Silent hit-rate collapse:** prompt edits or eviction under load; alert on hit rate by feature.
- **Cache memory starvation:** oversized prefix cache evicts active sequences' KV, hurting concurrency.
- **Cross-tenant leakage concerns:** shared cached blocks for sensitive content without isolation/salting review.
- **Stale prefix semantics:** cached KV is exact for identical tokens — staleness is not a correctness issue, but teams sometimes fear or misunderstand it; the real risk is forgetting a prefix change needs a version bump to take effect everywhere.

Cache economics also shape agent architecture: a stable, well-structured system prompt reused across thousands of sessions is an asset whose byte-level stability should be protected in code review, like a public API. Prompt changes should report expected cache impact alongside quality impact in the release note. For retrieval-heavy prompts, ordering retrieved documents deterministically and placing them after the static prefix preserves partial hits even when document sets differ, turning an all-or-nothing cache into graceful degradation.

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
| prefix cache hit rate | Directly tied to prefix reuse and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cached-token share | Directly tied to prompt design for hits and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| TTFT by hit/miss | Directly tied to cache economics and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| stable prefix length | Directly tied to prefix reuse and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost saving per feature | Directly tied to prompt design for hits and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: How do you design prompts for cache hits?** A: Static content first and byte-identical, dynamic content last, deliberate versioning, and hit-rate monitoring by feature.
**Q: What metric proves caching works?** A: Cache-hit rate (matched/total input tokens) plus TTFT and prefill cost before/after, sliced by feature.
**Q: Privacy implications in multi-tenant serving?** A: Cached blocks encode content; isolate or salt per tenant for sensitive prefixes and accept the hit-rate cost.
**Q: Hit rate dropped after a prompt release. Likely cause?** A: Volatile content moved early, formatting changed, or tool order shuffled — diff the prefix bytes.
**Q: Does this matter on hosted APIs?** A: Yes: cached-input pricing makes the same prompt-design discipline directly reduce token bills.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for prefix caching (automatic prefix caching) & prompt design for cache hits and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Reuse KV for identical prefixes; prefill only the unmatched remainder.
- Static first, dynamic last, byte-identical prefixes; version deliberately.
- Cache-hit rate is the PM metric; alert on drops after prompt changes.
- Agent system prompts/tool schemas are the biggest win.
- Multi-tenant: isolate/salt sensitive prefixes; cache memory trades against concurrency.
- Split the bundle: Prefix reuse; Prompt design for hits; Cache economics — own and measure each separately.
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
