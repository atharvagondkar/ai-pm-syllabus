---
title: Search fundamentals
group: TRACK B — AI Product Management (core to frontier)
order: 130
---
# Search fundamentals: keyword/BM25, semantic/vector search, hybrid search

## Definition

Search fundamentals are the retrieval methods that find relevant items from a corpus for a query. Keyword search matches terms, scored classically by BM25, which weights term frequency, inverse document frequency, and document length. Semantic or vector search embeds query and documents into vectors and ranks by similarity, matching meaning rather than exact words. Hybrid search combines both rankings — commonly via reciprocal rank fusion or weighted score blending — because each method fails where the other succeeds. In RAG products, retrieval quality caps answer quality: the model cannot cite what search never found.

## Intuition

Keyword search is a librarian who finds books containing your exact words — unbeatable for names, codes, and quoted phrases, helpless when you describe the idea in different words. Semantic search is a librarian who understands topics — finds the book about "keeping staff happy" when you asked about "retention", but may miss the exact regulation number you needed. Hybrid hires both and merges their lists.

## How it works

BM25 scoring, per query term t in document d:

```
score = sum over t of IDF(t) x [ tf(t,d) x (k1+1) ] / [ tf(t,d) + k1 x (1 - b + b x |d|/avgdl) ]
IDF(t) = log( (N - df(t) + 0.5) / (df(t) + 0.5) + 1 )
typical k1 ~ 1.2-2.0 (term-frequency saturation), b ~ 0.75 (length normalisation)
```

Rare terms (a product code, a surname) get high IDF and dominate — exactly right for exact-match needs. Inverted indexes make this fast at scale. Weaknesses: synonyms, misspellings, morphology, and vocabulary mismatch between asker and author.

Vector search embeds text with a model trained so related meanings sit near each other; ranking uses cosine similarity or dot product, served by approximate nearest-neighbour indexes (HNSW, IVF) trading a little recall for large speed gains. Strengths: paraphrase, concepts, cross-lingual matching. Weaknesses: exact identifiers, numbers, negation ("not eligible" vs "eligible" embed closely), and rare entities the embedding model never learned.

Hybrid fusion merges ranked lists without needing comparable scores:

```
reciprocal rank fusion: score(d) = sum over lists of 1 / (k + rank_in_list(d)), k ~ 60
```

Then a reranker — often a cross-encoder reading query and passage together — reorders the top 20–100 candidates precisely but expensively. Metadata filters (date, source, permissions, language) apply before or during retrieval, not as an afterthought. Evaluation uses recall@k (is the needed passage in the top k?), MRR, and nDCG on labelled query sets, sliced by query type: exact-identifier queries behave nothing like conceptual ones.

## Diagram

```text
        [Query understood]
            |
            v
        [BM25 keyword ranking]
            |
            v
        [Vector semantic ranking]
            |
            v
        [RRF fusion + reranker]
            |
            v
        [Top-k passages returned]
```

## Worked example

Hypothetical: an enterprise assistant over policy documents. Query: "What is the limit under clause 7.3.2?" Vector search returns semantically similar limit clauses, missing the exact one in 40% of such queries; BM25 nails the clause number. Query: "Can I expense a taxi after late shifts?" BM25 misses the policy titled "ground transport reimbursement"; vector search finds it. Hybrid with RRF plus reranking lifts recall@5 from 71% (vector only) and 68% (BM25 only) to 89% on a 500-query labelled set, and answer accuracy follows retrieval up. Hypothetical numbers, but the complementarity is structural, not incidental.

Query understanding sits in front of both methods: spell correction, synonym expansion, entity recognition, and intent classification (navigational, informational, transactional) shape what gets searched and how results rank. Zero-result and low-click queries are a goldmine for product work, revealing vocabulary gaps between users and corpus, missing content, and broken filters. Search logs, handled with appropriate privacy care, should feed synonym dictionaries, content creation, and evaluation sets on a regular cadence rather than being inspected only after complaints arrive.

## Comparisons & trade-offs

| Method | Strength | Weakness | Best for |
|---|---|---|---|
| BM25 keyword | Exact terms, IDs, names; cheap, explainable | Synonyms, paraphrase | Codes, clauses, SKUs, names |
| Vector semantic | Meaning, paraphrase, cross-lingual | IDs, numbers, negation | Conceptual questions |
| Hybrid + rerank | Covers both failure classes | More infrastructure, latency | Production RAG default |
| Metadata filtering | Precision, permissions, freshness | Needs clean metadata | Enterprise corpora |

## Failure modes & traps

- Vector-only retrieval in a corpus full of codes, clause numbers, and product names.
- Evaluating retrieval with only conceptual queries, hiding exact-match failures.
- No metadata filters, so stale or unauthorised documents rank into context.
- Reranking everything (slow, costly) or nothing (imprecise top-k).
- Embedding model changed without re-indexing, mixing incompatible vector spaces.
- Tuning fusion weights on a tiny query set and overfitting to it.

## Interview follow-ups

**Q1. BM25 versus vector search?** BM25 matches exact terms with IDF weighting; vectors match meaning. Each fails where the other succeeds, so production systems hybridise.

**Q2. How does hybrid fusion work?** Reciprocal rank fusion merges ranked lists by position, avoiding score-scale mismatch, then a cross-encoder reranks the top candidates.

**Q3. How do you evaluate retrieval?** Recall@k, MRR, nDCG on labelled queries, sliced by exact versus conceptual query types.

**Q4. Where do permissions and freshness fit?** As metadata filters inside retrieval, so ineligible documents never reach the model.

**Q5. When is keyword search alone enough?** Small corpora, exact-terminology domains, or as a baseline that semantic layers must beat to justify cost.

## Cheat sheet

- BM25: TF saturation + IDF + length normalisation; k1≈1.2–2, b≈0.75.
- Vectors: meaning match; weak on IDs, numbers, negation.
- Hybrid default: BM25 + vector, RRF (k≈60), rerank top candidates.
- Filter by metadata/permissions inside retrieval.
- Evaluate recall@k by query type, not just overall.
