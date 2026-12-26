---
title: eval set + cost/latency log. [C1, C4, B7] 2. Production RAG assistant
group: TRACK C — AI Engineering (builder track: your technical stand-out)
order: 225
---
# eval set + cost/latency log. [C1, C4, B7] 2. Production RAG assistant

## Definition

This page covers two linked builder projects: first, building an eval set with a cost/latency log for an AI feature; second, a production retrieval-augmented generation (RAG) assistant over bank policy and product documents with hybrid search, reranking, citations, permission-aware retrieval, and an eval dashboard. An eval set is a fixed, labelled collection of representative inputs with expected outputs or scoring rubrics, used to measure quality before and after every change. A cost/latency log records, per request, tokens in and out, model used, time to first token, total latency, and computed cost, so quality can be traded against money and speed with evidence.

## Intuition

Shipping an LLM feature without an eval set is flying with the instruments taped over: every prompt tweak feels like an improvement because the last demo looked good. The eval set is the instrument panel, and the cost/latency log is the fuel gauge. For the RAG assistant, the intuition is that retrieval quality caps answer quality — a model cannot cite a policy clause it never retrieved — so most engineering effort belongs in ingestion, chunking, search, and permissions, not in prompt decoration.

## Diagram

```text
Docs -> chunk + embed -> retrieve top-k -> rerank -> LLM answer
  with citations; measure recall@k, faithfulness, cost, p95 latency
```

## How it works / Formal theory

Building the eval set: sample real or realistic queries across intents (policy lookup, product eligibility, procedure steps, edge cases, out-of-scope questions that should be refused), label expected behaviour, and split into a development set for iteration and a held-out set touched rarely. Score with a mix of deterministic checks (citation present, refusal when required), retrieval metrics, and rubric-based judging calibrated against human labels.

```
Recall@k        = relevant chunks in top k / total relevant chunks
MRR             = mean(1 / rank of first relevant chunk)
Faithfulness    = claims supported by retrieved text / total claims
Cost per query  = embedding + rerank + (prompt tokens x p_in + output x p_out)
p95 latency     = 95th percentile end-to-end time (report p50/p95/p99)
```

The RAG pipeline: parse documents preserving structure (headings, tables), chunk by section with overlap, embed chunks, and index both vectors and keywords (BM25) for hybrid search — keyword search catches exact terms like product codes and clause numbers that embeddings blur. Retrieve a generous candidate set (say top 50), rerank with a cross-encoder to top 5-8, filter by the requester's permissions before anything reaches the prompt, then generate with citations to chunk IDs. Permission-aware retrieval is non-negotiable in a bank: a teller must not receive answers grounded in restricted credit-policy documents, and the filter must apply at retrieval time, not as a post-hoc redaction of the answer. The dashboard tracks recall@k, faithfulness, answer relevance, refusal correctness, cost per query, and p95 latency per release.

## Worked example

Hypothetical: 300 eval questions over 12,000 policy chunks. Pure vector search gives recall@8 of 0.81; adding BM25 hybrid lifts it to 0.89, and reranking lifts faithfulness from 0.88 to 0.94 because the best clause rises into the context. Cost per query is an assumed $0.011, dominated by generation tokens; trimming context from 8 chunks to 5 after reranking cuts cost 28% with faithfulness unchanged within noise. p95 latency is 3.4 seconds, of which reranking is 0.4 — acceptable for an internal assistant, too slow for a customer chat surface, which would force a smaller reranker or fewer candidates. The log makes each of these trades a measured decision instead of an opinion.

## Comparisons & trade-offs

| Choice | Gain | Cost/risk |
|---|---|---|
| Vector-only search | Simple, semantic matching | Misses codes, names, exact clauses |
| Hybrid (BM25 + vector) | Better recall on exact terms | Two indexes to maintain, fusion tuning |
| Cross-encoder reranking | Big precision gain in top chunks | Added latency and per-query cost |
| Larger context window | Fewer missed clauses | Cost, latency, "lost in the middle" dilution |
| Fine-tuning on policy text | Fluent house style | Stale the day policy changes; no citations |
| Permission filter at retrieval | No leakage into prompt or logs | ACL metadata must be maintained per chunk |

## Failure modes & traps

- Eval questions written by the builders from the same documents they indexed — unrealistically clean phrasing, inflated scores.
- Judging answers without checking citations actually support the claims; fluent fabrication with real-looking references.
- Permission checks applied to the answer instead of retrieval, leaking restricted content through summaries and logs.
- Chunking that splits tables and numbered conditions away from their headings, destroying meaning.
- Stale index: policy updated in the source system, assistant still citing the superseded version; freshness SLAs and document versioning are product requirements.
- Reporting average latency while p99 users wait 15 seconds; always report percentiles.
- Optimising cost per query while refusal behaviour on out-of-scope questions quietly degrades.

## Interview follow-ups

**Q: How big should the eval set be?**
A: Large enough that a meaningful quality change exceeds noise — a few hundred labelled cases for a focused assistant, stratified by intent and difficulty, growing from production failures. State confidence intervals rather than pretending 50 cases settle a 2% difference.

**Q: Retrieval recall is high but answers are still wrong. Where do you look?**
A: Context assembly and generation: chunk order, dilution, conflicting document versions, and whether the model follows citation instructions. Faithfulness scoring separates retrieval failure from generation failure.

**Q: How do you prove the assistant will not leak restricted policy?**
A: Permission-filtered retrieval, adversarial eval cases where the answer exists only in restricted documents, and audit logs showing which chunks grounded each answer for each user role.

**Q: What belongs in the cost/latency log?**
A: Per request: model, tokens in/out, retrieval and rerank timings, time to first token, total latency, computed cost, and eval-relevant IDs — aggregated to cost per successful answer, not just per call.

## Cheat sheet

- Eval set: stratified, labelled, dev/held-out split; grow it from real failures.
- RAG quality ceiling = retrieval recall; hybrid search + reranking is the standard lift.
- Metrics: recall@k, MRR, faithfulness, refusal correctness, cost/query, p50/p95/p99 latency.
- Permissions filter at retrieval time; citations must be verified, not decorative.
- Freshness: document versioning and index-update SLA are part of the product.
