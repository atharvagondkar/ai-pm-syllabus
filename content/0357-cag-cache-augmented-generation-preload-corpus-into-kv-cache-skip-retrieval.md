---
title: CAG (Cache Augmented Generation): preload corpus into KV cache, skip retrieval
group: Latest — Dec 2026 update
order: 357
---
# CAG (Cache Augmented Generation): preload corpus into KV cache, skip retrieval

## Definition

CAG (Cache Augmented Generation) preloads a bounded corpus into a long-context model's context and caches the resulting key–value (KV) state, then answers questions against that cached state without per-query retrieval. Instead of chunking, embedding and searching for each question, the model has already "read" the whole corpus; queries reuse the precomputed KV cache, so the expensive corpus-processing happens once and each answer is a comparatively cheap continuation. It inverts RAG's trade-off: pay memory and preload cost, skip retrieval errors.

## Intuition

RAG is an open-book exam where you must find the right page under time pressure — sometimes you open the wrong page. CAG is memorising the textbook before the exam: if the book is small enough and does not change, recall is instant and nothing is missed. The constraints are obvious once stated: the textbook must fit in memory, everyone taking the exam shares the same book, and reprinting it for every correction is expensive. CAG is excellent exactly where those constraints hold — small, stable, shared corpora — and poor where they do not.

## Diagram

```text
corpus (stable, fits) --> preload into KV cache (CAG)
query ------------------> attend over cached corpus, no retrieval
  trade: cache memory + staleness vs retrieval latency/misses
```

## How it works / Formal theory

Offline: concatenate the corpus (with structure markers), run it through the model, persist the KV cache. Online: append the question, generate using cached state. No retriever, no chunking artefacts, no recall@k failures; the model's attention ranges over the full corpus, which helps cross-document and global questions within the corpus size. Limits: context window bounds corpus size (with quality degradation as it fills), KV cache memory grows with corpus tokens and model size, per-user or per-permission corpora multiply caches, and any corpus update invalidates the cache, requiring re-preload.

```
cache memory approx corpus_tokens x layers x KV dimension x bytes
preload cost = one full forward pass over corpus tokens
per-query saving vs RAG = retrieval cost + retrieved-context processing
break-even queries = preload cost / per-query saving
viable iff: corpus fits window with headroom
  AND update rate low AND permission variants few
  AND query volume high enough to amortise preload
```

Freshness and permissions are the usual killers in enterprise settings: a corpus updated hourly, or filtered differently per user, forces constant re-preloading or a cache per ACL variant. Hybrid designs exist — CAG for the stable core (policies, manuals), RAG/API retrieval for volatile or personal data — and routing between them is a product decision. Citation behaviour also needs design: with no retrieved chunks, grounding evidence must come from the model's references to corpus sections, which requires structured corpus markup and verification.

## Worked example

Hypothetical: a product-support assistant over a 180-page manual set, roughly 140k tokens, updated monthly, same for all users, 60,000 queries/month. RAG baseline: 83% correct, retrieval misses the dominant error. CAG: corpus preloaded into KV cache, hypothetical correctness 91%, latency p95 down from 2.4s to 1.1s, no embedding/index infrastructure. Preload cost is trivial monthly; cache memory is the main infrastructure line. The same approach is rejected for the company's HR corpus: 2M tokens, daily updates, per-country and per-role permissions — cache variants and invalidation would erase every advantage. One company, two corpora, opposite answers, decided by size × stability × sharing.

## Comparisons & trade-offs

| Approach | Corpus size | Freshness | Permissions | Per-query cost | Retrieval errors |
|---|---|---|---|---|---|
| CAG | Fits context window | Re-preload on change | Cache per variant | Low after preload | None |
| Vector RAG | Very large | Incremental indexing | Filter at retrieval | Retrieval + context | Recall/ranking misses |
| Long-context per query | Fits window | Always current | Per-query assembly | High, full corpus each time | None |
| Hybrid CAG+RAG | Core cached, rest retrieved | Mixed | Mixed | Medium | Reduced |

## Failure modes & traps

- **Corpus creep:** corpus grows past effective window; quality degrades quietly at the margins.
- **Stale cache:** document updated, cache not invalidated; answers cite superseded policy.
- **Permission variants:** per-user filtering multiplies caches until memory costs explode.
- **Citation weakness:** fluent answers with section references the model invented.
- **Low query volume:** preload never amortises; RAG would have been cheaper.

## Interview follow-ups

**Q: When does CAG beat RAG?** A: Small, stable, shared corpus with high query volume — no retrieval misses, lower latency, simpler stack.

**Q: What breaks CAG in enterprise settings?** A: Corpus size beyond window, frequent updates forcing re-preload, and per-user permissions multiplying caches.

**Q: How do citations work without retrieval?** A: Structured corpus markup plus model references to sections, verified by sampling; weaker than chunk-level citation, so design for it explicitly.

**Q: CAG versus long-context per query?** A: Same corpus-in-context idea; CAG caches KV state to avoid reprocessing the corpus every query, trading memory for compute and latency.

**Q: Hybrid design?** A: Cache the stable shared core, retrieve volatile/personal data per query, route by question type.

## Operating notes

Operate the cache like a published edition: corpus version, preload timestamp, invalidation triggers and rollback to the previous edition when a bad corpus ships. Monitor answer quality against corpus age to detect staleness before users report it, and alert when corpus size approaches the effective window limit so growth is a planned migration, not a silent degradation. Track cache memory cost per query served to confirm amortisation assumptions still hold as volume changes. For hybrid designs, log which questions were answered from cache versus retrieval, and audit boundary cases where the wrong source was chosen.

## Cheat sheet

- CAG = preload corpus into KV cache, answer without per-query retrieval.
- Viable iff corpus fits, updates are rare, permissions are shared, volume amortises preload.
- Eliminates recall/ranking errors; introduces staleness and memory costs.
- Cache invalidation on corpus change is mandatory, not optional.
- Hybrid: cached stable core + retrieved volatile/personal layer.
