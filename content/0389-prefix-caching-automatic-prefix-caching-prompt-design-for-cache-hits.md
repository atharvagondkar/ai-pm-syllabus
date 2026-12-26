---
title: Prefix caching (automatic prefix caching) & prompt design for cache hits
group: Latest — Dec 2026 update
order: 389
---
# Prefix caching (automatic prefix caching) & prompt design for cache hits

> L11. Inference economics & vLLM for PMs (2026)

## Definition
Prefix caching (automatic prefix caching in vLLM) reuses the KV cache computed for a shared prompt prefix — system prompt, instructions, few-shot examples, a common document — across requests, instead of recomputing it every time. When a new request's opening tokens match a cached prefix, the engine skips prefill for those tokens, cutting time to first token and freeing compute. It rewards prompt designs with long, stable prefixes and punishes prompts that put volatile content first.

## Intuition
Every request currently re-reads the same instruction manual before starting work. Prefix caching is leaving the manual open on the desk with the relevant pages already absorbed: the agent starts at the page where your specific question begins. Move the question to page one and the manual must be re-read every time.

## Diagram

```text
shared prompt prefix (system/tools/few-shot)
        |  computed once, KV blocks reused
        v
new request with same prefix --> skip prefill for cached part
```

## How it works / Formal theory
The engine hashes blocks of tokens (PagedAttention blocks) and indexes computed KV blocks by their token sequence; a new request walks its prefix, reuses matching blocks, and prefills only the remainder. Savings scale with shared-prefix length and hit rate:

```
prefill tokens saved per request = matched prefix length
TTFT reduction ≈ saved prefill compute; cost saving ≈ saved input-token processing
cache-hit rate = matched prefix tokens / total input tokens   # the PM metric
```

Design rules follow directly: put static content first (system prompt, tool definitions, policy documents, few-shot examples), dynamic content last (user query, timestamps, per-user data); keep prefixes byte-identical — a changed date string or reordered tool list busts the cache; version prefixes deliberately so updates roll out knowingly. Multi-turn chat naturally reuses growing history prefixes. Agent workloads benefit hugely: long system prompts plus tool schemas, repeated every step, become nearly free after the first call. Risks: cache memory competes with active KV capacity, eviction under pressure lowers hit rates at peak exactly when savings matter most; and cross-tenant sharing raises privacy questions — cached blocks encode prompt content, so multi-tenant systems need cache isolation or salting per tenant for sensitive prefixes, accepting lower hit rates. Hosted APIs expose the same economics as cached-input pricing discounts; prompt design for cache hits is therefore portable skill, not a vLLM quirk. Measure hit rate by feature and alert on drops — a prompt edit that inserts a timestamp at the top can silently multiply prefill cost.

## Worked example
Hypothetical: an agent sends a 3,000-token system prompt plus tool definitions on every step, averaging 8 steps per task and 200,000 tasks/month. Input tokens from the static prefix alone: 3,000 × 8 × 200,000 = 4.8B tokens/month. With prefix caching at a 92% hit rate on that prefix, prefill compute for roughly 4.4B tokens is avoided; TTFT on cached steps drops from ~900ms to ~180ms in this hypothetical. A prompt refactor that moves a per-request timestamp into the first line collapses hit rate to near zero — caught by a hit-rate alert before the cost report arrives, and fixed by moving the timestamp to the end.

## Comparisons & trade-offs
| Prompt structure | Cache behaviour | Consequence |
|---|---|---|
| Static prefix, dynamic suffix | High hit rate | Low TTFT and prefill cost |
| Timestamp/ID first | Cache busted every request | Full prefill every call |
| Per-user personalised prefix | Hits only within user | Moderate savings; isolation easier |
| Shared cross-tenant prefix | Maximum hits | Privacy review required; salting may apply |
| Frequently edited system prompt | Cold cache after each edit | Version rollouts; warm-up cost |

## Failure modes & traps
- **Volatile token early:** timestamps, request IDs, or user names near the top destroy matching for everything after.
- **Silent hit-rate collapse:** prompt edits or eviction under load; alert on hit rate by feature.
- **Cache memory starvation:** oversized prefix cache evicts active sequences' KV, hurting concurrency.
- **Cross-tenant leakage concerns:** shared cached blocks for sensitive content without isolation/salting review.
- **Stale prefix semantics:** cached KV is exact for identical tokens — staleness is not a correctness issue, but teams sometimes fear or misunderstand it; the real risk is forgetting a prefix change needs a version bump to take effect everywhere.

Cache economics also shape agent architecture: a stable, well-structured system prompt reused across thousands of sessions is an asset whose byte-level stability should be protected in code review, like a public API. Prompt changes should report expected cache impact alongside quality impact in the release note. For retrieval-heavy prompts, ordering retrieved documents deterministically and placing them after the static prefix preserves partial hits even when document sets differ, turning an all-or-nothing cache into graceful degradation.

## Interview follow-ups
**Q: How do you design prompts for cache hits?** A: Static content first and byte-identical, dynamic content last, deliberate versioning, and hit-rate monitoring by feature.
**Q: What metric proves caching works?** A: Cache-hit rate (matched/total input tokens) plus TTFT and prefill cost before/after, sliced by feature.
**Q: Privacy implications in multi-tenant serving?** A: Cached blocks encode content; isolate or salt per tenant for sensitive prefixes and accept the hit-rate cost.
**Q: Hit rate dropped after a prompt release. Likely cause?** A: Volatile content moved early, formatting changed, or tool order shuffled — diff the prefix bytes.
**Q: Does this matter on hosted APIs?** A: Yes: cached-input pricing makes the same prompt-design discipline directly reduce token bills.

## Cheat sheet
- Reuse KV for identical prefixes; prefill only the unmatched remainder.
- Static first, dynamic last, byte-identical prefixes; version deliberately.
- Cache-hit rate is the PM metric; alert on drops after prompt changes.
- Agent system prompts/tool schemas are the biggest win.
- Multi-tenant: isolate/salt sensitive prefixes; cache memory trades against concurrency.
