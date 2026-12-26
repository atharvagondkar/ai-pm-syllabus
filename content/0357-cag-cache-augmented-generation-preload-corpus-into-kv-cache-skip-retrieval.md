---
title: CAG (Cache Augmented Generation): preload corpus into KV cache, skip retrieval
group: Latest — Dec 2026 update
order: 357
---

# CAG (Cache Augmented Generation): preload corpus into KV cache, skip retrieval

CAG (Cache Augmented Generation) preloads a bounded corpus into a long-context model's context and caches the resulting key–value (KV) state, then answers questions against that cached state without per-query retrieval. Instead of chunking, embedding and searching for each question, the model has already "read" the whole corpus; queries reuse the precomputed KV cache, so the expensive corpus-processing happens once and each answer is a comparatively cheap continuation. It inverts RAG's trade-off: pay memory and preload cost, skip retrieval errors.

**Version check (December 2026).** CAG from Chan et al., Don't Do RAG (arXiv 2412.15605, WWW 2025 companion): tested 21k-85k token corpora on Llama 3.1 8B, winning most settings but falling below sparse RAG at the largest size. Authors scope it to small knowledge bases and propose cache-plus-retrieval hybrids.

Retrieval is no longer one technique with a vector database attached. By late 2026 the design space spans hybrid lexical-plus-dense search, graph and schema-constrained reasoning, cache-preloaded corpora, personal memory, table and API augmentation, and agentic search that plans its own retrieval — each fixing a different failure of naive chunk-and-embed RAG and each importing a different operational burden. The PM skill is matching the knowledge architecture to the question type, freshness, permission model and cost envelope, then proving the match with retrieval and answer evals rather than demos.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="CAG (Cache Augmented Generation): preload corpus into KV cache, skip retrieval flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Preload corpus</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Compute KV</tspan><tspan x="240" dy="15">cache</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Answer from</tspan><tspan x="395" dy="15">cache</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Reset / refresh</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: CAG preloads a small stable corpus into the KV cache and answers without retrieval — within strict size limits. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

RAG is an open-book exam where you must find the right page under time pressure — sometimes you open the wrong page. CAG is memorising the textbook before the exam: if the book is small enough and does not change, recall is instant and nothing is missed. The constraints are obvious once stated: the textbook must fit in memory, everyone taking the exam shares the same book, and reprinting it for every correction is expensive. CAG is excellent exactly where those constraints hold — small, stable, shared corpora — and poor where they do not.

Separate four questions that demos blur together: is the right evidence in the corpus, can the retriever find it, does the generator use it faithfully, and is the user allowed to see it? Each has a different fix and a different metric. Architectures in this family differ in where they spend computation — at indexing time, at query time, or in a cache — and in what structure they impose on knowledge before the model ever sees it.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### KV cache preloading

Corpus processed once, key-value cache stored and reused per query; question tokens appended and truncated between queries.

### No retrieval errors

Whole corpus in context eliminates recall failures and chunk-boundary losses for small corpora.

### Size ceiling

Quality degrades as corpus grows toward context limits; evidence supports tens of thousands of tokens, not enterprise corpora.

### Freshness and invalidation

Corpus changes require cache recomputation; versioning and TTL discipline decide correctness.

### Permissioning problem

One cache for all users leaks across permission boundaries; per-tenant caches multiply memory cost.

### Hybrid future

Preload stable foundation context, retrieve for edge cases and fresh data — the paper's own proposed direction.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
\text{CAG viable iff } \text{corpus tokens} \ll \text{effective context} \;\wedge\; \text{churn low} \;\wedge\; \text{permissions uniform}
$$

All three conditions must hold. Memory cost scales with cache size and tenant count; quality falls with corpus size; churn forces recomputation. CAG is a niche optimisation with sharp boundaries.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Operate the cache like a published edition: corpus version, preload timestamp, invalidation triggers and rollback to the previous edition when a bad corpus ships. Monitor answer quality against corpus age to detect staleness before users report it, and alert when corpus size approaches the effective window limit so growth is a planned migration, not a silent degradation. Track cache memory cost per query served to confirm amortisation assumptions still hold as volume changes. For hybrid designs, log which questions were answered from cache versus retrieval, and audit boundary cases where the wrong source was chosen.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a product-support assistant over a 180-page manual set, roughly 140k tokens, updated monthly, same for all users, 60,000 queries/month. RAG baseline: 83% correct, retrieval misses the dominant error. CAG: corpus preloaded into KV cache, hypothetical correctness 91%, latency p95 down from 2.4s to 1.1s, no embedding/index infrastructure. Preload cost is trivial monthly; cache memory is the main infrastructure line. The same approach is rejected for the company's HR corpus: 2M tokens, daily updates, per-country and per-role permissions — cache variants and invalidation would erase every advantage. One company, two corpora, opposite answers, decided by size × stability × sharing.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: 45k-token product FAQ, stable monthly, uniform permissions, 20k queries daily. CAG removes retrieval latency and recall errors; cache memory is one shared artefact. Contrast a 5M-token permissioned enterprise corpus updated hourly: every condition fails. Same technique, opposite verdicts — boundary conditions are the lesson.

## 5. Code and artefacts

```python
cache = model.preload(corpus_text)        # compute KV once, version it
def answer(question):
    out = model.generate(question, kv_cache=cache)
    cache.truncate_to_corpus()            # reset question tokens
    return out
# Refresh: recompute cache on corpus version change; monitor quality
# as corpus grows toward effective-context limits.
```

Cache versioning tied to corpus version, truncation between queries and quality monitoring by corpus size. Per-tenant caches need memory budgeting and isolation tests before any multi-tenant claim.

## 6. Options, comparisons and trade-offs

| Approach | Corpus size | Freshness | Permissions | Per-query cost | Retrieval errors |
|---|---|---|---|---|---|
| CAG | Fits context window | Re-preload on change | Cache per variant | Low after preload | None |
| Vector RAG | Very large | Incremental indexing | Filter at retrieval | Retrieval + context | Recall/ranking misses |
| Long-context per query | Fits window | Always current | Per-query assembly | High, full corpus each time | None |
| Hybrid CAG+RAG | Core cached, rest retrieved | Mixed | Mixed | Medium | Reduced |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Corpus creep:** corpus grows past effective window; quality degrades quietly at the margins.
- **Stale cache:** document updated, cache not invalidated; answers cite superseded policy.
- **Permission variants:** per-user filtering multiplies caches until memory costs explode.
- **Citation weakness:** fluent answers with section references the model invented.
- **Low query volume:** preload never amortises; RAG would have been cheaper.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Approve CAG for small stable uniform corpora with measured quality against hybrid RAG; reject it as a general retrieval replacement. Hybrid preload-plus-retrieval is the scalable pattern.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Answer quality vs corpus size | Size ceiling | Test at growth projections, not today |
| Cache refresh lag after corpus change | Freshness | Version mismatch incidents |
| Memory cost per tenant cache | Economics | Multi-tenant feasibility |
| Latency and cost vs hybrid RAG | Niche value | Equal-quality comparison |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: monitor retrieval recall, faithfulness, freshness lag and permission tests continuously; review unanswered-question clusters with content owners monthly; and re-run architecture ablations when corpus, embedding model or question mix changes materially. Knowledge products rot from the corpus inward, so freshness and gap analytics deserve the same meeting time as answer quality.

Decision checklist for this topic:

- Verify answer quality vs corpus size — size ceiling; enforce: test at growth projections, not today.
- Verify cache refresh lag after corpus change — freshness; enforce: version mismatch incidents.
- Verify memory cost per tenant cache — economics; enforce: multi-tenant feasibility.
- Verify latency and cost vs hybrid rag — niche value; enforce: equal-quality comparison.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. CAG or RAG for our knowledge base?**

Model answer: Corpus size, churn and permissioning decide: small stable uniform favours CAG or context stuffing; large, fresh or permissioned demands retrieval. Hybrid preload plus retrieval covers the middle.

Follow-up to expect: Evidence standard? Quality at projected corpus size, not demo size.

**Q2. Why does CAG degrade at larger corpora?**

Model answer: Attention dilution and lost-in-the-middle effects; inclusion in context is not usage. Retrieval focuses evidence; preloading everything taxes reasoning.

Follow-up to expect: Mitigation? Structure corpus, cache foundation only, retrieve specifics.

### Rapid-fire follow-ups

**Q: When does CAG beat RAG?** A: Small, stable, shared corpus with high query volume — no retrieval misses, lower latency, simpler stack.

**Q: What breaks CAG in enterprise settings?** A: Corpus size beyond window, frequent updates forcing re-preload, and per-user permissions multiplying caches.

**Q: How do citations work without retrieval?** A: Structured corpus markup plus model references to sections, verified by sampling; weaker than chunk-level citation, so design for it explicitly.

**Q: CAG versus long-context per query?** A: Same corpus-in-context idea; CAG caches KV state to avoid reprocessing the corpus every query, trading memory for compute and latency.

**Q: Hybrid design?** A: Cache the stable shared core, retrieve volatile/personal data per query, route by question type.

## 10. Practice problems with solutions

**Problem 1.** Corpus 30k tokens, monthly updates, public docs. Candidate?

Solution: CAG or context stuffing; benchmark against hybrid on golden queries.

**Problem 2.** Corpus 3M tokens, ACLs per department. Candidate?

Solution: Permission-aware hybrid RAG; CAG conditions all fail.

**Problem 3.** Cache serves yesterday's policy after update. Control?

Solution: Corpus-version-bound cache invalidation and freshness checks.

## 11. Cheat sheet

- CAG = preload corpus into KV cache, answer without per-query retrieval.
- Viable iff corpus fits, updates are rare, permissions are shared, volume amortises preload.
- Eliminates recall/ranking errors; introduces staleness and memory costs.
- Cache invalidation on corpus change is mandatory, not optional.
- Hybrid: cached stable core + retrieved volatile/personal layer.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (KV cache preloading, No retrieval errors, Size ceiling, Freshness and invalidation, Permissioning problem, Hybrid future); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Chan et al., Don't Do RAG: When Cache-Augmented Generation Is All You Need: [https://arxiv.org/abs/2412.15605](https://arxiv.org/abs/2412.15605)
- Liu et al., Lost in the Middle: [https://arxiv.org/abs/2307.03172](https://arxiv.org/abs/2307.03172)
- Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks: [https://arxiv.org/abs/2005.11401](https://arxiv.org/abs/2005.11401)
