---
title: when RAG is wrong (small static knowledge → context stuffing
group: TRACK B — AI Product Management (core to frontier)
order: 141
---
# When RAG is wrong: small static knowledge and context stuffing

## Definition

RAG is the wrong tool when the knowledge is small, static, and fits comfortably in context — a product manual of 40 pages, a fixed policy set, a single codebase module — where placing the full text (context stuffing) in every request, ideally with prompt caching, beats building retrieval infrastructure. It is also wrong when the need is behaviour change (fine-tuning), live data (tools/APIs), or exact computation (code/SQL), which neighbouring topics cover. The PM skill is matching mechanism to knowledge shape instead of defaulting to the fashionable architecture.

## Intuition

You do not build a library catalogue and hire a librarian for the twelve books on your desk. You keep them open in front of you. Retrieval infrastructure — chunking, embeddings, vector indexes, sync pipelines — is a librarian: worth it for a warehouse, overhead for a desk. Modern long-context models with caching have moved many corpora from warehouse to desk.

## How it works

The decision variables: corpus size in tokens, change frequency, query volume, permission complexity, and citation needs. If the corpus is under roughly 50–100K tokens, changes rarely, and has uniform permissions, stuffing it into context (cached prefix) gives the model complete information, eliminates retrieval misses entirely, and simplifies the system to prompt plus cache. Cost per query is input tokens times price, discounted heavily on cache hits; compare against RAG's embedding, indexing, retrieval, and maintenance costs plus its failure modes.

```
stuffing cost/query  ~ corpus_tokens x p_in x (1 - cache_discount) + output cost
RAG cost/query       ~ retrieved_tokens x p_in + retrieval infra + ingestion upkeep
choose stuffing when: corpus small/static, permissions uniform, cache hit rate high
choose RAG when: corpus large/changing, per-user permissions, many sources
```

Limits appear quickly. Context rot degrades recall as stuffed size grows toward hundreds of thousands of tokens, especially with similar, conflicting material. Per-user permission differences break stuffing — you cannot stuff documents some users must not see. Frequent updates invalidate caches and require version discipline. Latency grows with prefill size on cache misses. And citation precision is weaker when the model reads everything versus a few labelled passages.

Hybrid patterns exist: stuff the stable core (policy, glossary, product spec) as a cached prefix, retrieve the variable tail (tickets, records, recent changes). This often beats either pure approach and should be the default consideration.

## Diagram

```text
        [Knowledge small + static?]
            |
            v
        [Fits context safely?]
            |
            v
        [Stuff context, skip RAG]
            |
            v
        < Else retrieve (RAG) >
            |
            v
        [Re-check as corpus grows]
```

## Worked example

Hypothetical: a device-support assistant over a 60-page manual, about 45K tokens, updated quarterly, same content for all users. A RAG build would take weeks and introduce retrieval misses on cross-referencing questions ("does the warranty in section 9 cover the accessory in section 3?"). Stuffing the manual as a cached prefix: hypothetical input cost per query falls to a few tenths of a cent at high cache-hit rates, answer accuracy on the golden set is 91% versus 84% for a quick RAG prototype, and there is no index to keep fresh. When the manual grows to 400 pages across 30 product variants with regional differences, the calculus flips to retrieval with metadata filtering. Hypothetical numbers; corpus shape decides.

The boundary moves over time in both directions. Models gain context and caching gets cheaper, pulling larger corpora into stuffing range; corpora grow and diversify, pushing toward retrieval. Revisit the decision on a schedule with current numbers: corpus tokens, change rate, query volume, cache hit rate, answer accuracy, and cost per success for the incumbent approach. Teams that treat the choice as permanent architecture rather than a revisable trade-off end up either maintaining retrieval infrastructure for a pamphlet or stuffing a library into every request at ruinous cost.

## Comparisons & trade-offs

| Dimension | Context stuffing | RAG retrieval |
|---|---|---|
| Corpus fit | Small, static, uniform access | Large, changing, permissioned |
| Failure modes | Rot, distraction, cache staleness | Retrieval misses, stale index |
| Build/ops cost | Minimal | Connectors, index, sync, evals |
| Cost per query | Higher tokens, cache-discounted | Lower tokens, infra overhead |
| Cross-references | Excellent (sees everything) | Weak if passages not co-retrieved |
| Citations | Coarser | Passage-level, precise |

## Failure modes & traps

- Building RAG infrastructure for a 30-page static document.
- Stuffing a growing corpus until rot and cost quietly destroy quality and margin.
- Stuffing permissioned content where users have differing access.
- Forgetting cache invalidation when the stuffed document updates.
- Comparing stuffing cost without cache discounts, or RAG cost without upkeep.
- No exit plan: the corpus will grow; design the migration trigger in advance.

## Interview follow-ups

**Q1. When is RAG overkill?** Small, static, uniformly-accessible knowledge that fits context with caching — stuffing is simpler, cheaper, and more accurate there.

**Q2. What flips the decision to RAG?** Corpus growth, frequent change, per-user permissions, many sources, or citation precision needs.

**Q3. How do you compare costs honestly?** Stuffing with cache-hit rates versus RAG tokens plus infrastructure and ingestion upkeep, per successful answer.

**Q4. What is the hybrid pattern?** Cached stuffed core for stable knowledge, retrieval for the variable tail.

**Q5. How do you guard against rot when stuffing?** Cap stuffed size, structure with headings, place key material prominently, and eval recall at real corpus size.

## Cheat sheet

- Small + static + uniform access → stuff context, cache the prefix.
- Large + changing + permissioned → RAG.
- Hybrid: stuffed core, retrieved tail.
- Compare cost per success including upkeep and cache effects.
- Set the migration trigger before the corpus outgrows stuffing.
