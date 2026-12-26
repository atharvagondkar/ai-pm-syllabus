---
title: Hybrid search & reranking as product trade-offs: BM25 + vectors + cross-encoders
group: Latest — Dec 2026 update
order: 354
---
# Hybrid search & reranking as product trade-offs: BM25 + vectors + cross-encoders

## Definition

Hybrid search combines lexical retrieval (BM25 keyword matching) with semantic retrieval (vector embeddings), typically fused and then reordered by a cross-encoder reranker. Each component covers the others' blindness: BM25 excels at exact terms, identifiers, names and rare words; vectors capture meaning across paraphrase; cross-encoders, which read query and document together, judge relevance far more precisely than either first-stage method — at a per-pair compute cost that restricts them to reordering a shortlist.

## Intuition

Keyword search is a bloodhound for exact scent: give it a part number and it finds that part number. Vector search is a colleague who understands you mean "refund policy" when you ask "how do I get my money back". The reranker is the careful editor who reads the twenty candidate passages against your actual question and puts the genuinely answering one first. Products fail when one sense is asked to do all three jobs: pure vectors miss the error code, pure keywords miss the paraphrase, and no reranker leaves the best passage buried at position nine where the generator ignores it.

## Diagram

```text
query --> BM25 (exact terms) --+
      --> vectors (meaning) ---+--> merge --> cross-encoder rerank
                                                    |
                                              top-k to model
```

## How it works / Formal theory

First stage retrieves candidates from both indexes in parallel — say top 50 lexical and top 50 vector — and fuses rankings, commonly by reciprocal rank fusion, which rewards documents ranked highly by either method without needing comparable scores. The reranker then scores each candidate pair (query, passage) with a cross-encoder and returns the top k for generation. Tuning knobs: candidate pool size, fusion weights, rerank depth, and score thresholds for "no good match".

```
RRF score(doc) = sum over rankers 1 / (60 + rank_in_ranker)
nDCG@k   measures ranking quality with position discount
recall@k measures whether relevant docs survive to the shortlist
rerank cost approx candidates x cross-encoder cost per pair
latency budget: retrieval (parallel) + rerank + generation <= p95 target
```

PM trade-offs are quantitative: reranking 50 candidates might add 150–400ms and a fraction of a cent, lifting answer correctness by several points; reranking 200 adds more of both for diminishing returns. Domain matters — code, legal citations, product SKUs and error codes are lexical-heavy; conversational support questions are semantic-heavy — so fusion weights should be tuned per corpus on labelled queries, not copied from a blog. Measure end-to-end answer quality, not just retrieval metrics, because the generator's use of context is part of the system.

## Worked example

Hypothetical: a technical-support assistant over manuals and tickets. Vector-only: recall@10 78%, answers correct 71%, and exact error-code queries fail embarrassingly (the code "E-4471" embeds near other codes). BM25-only: recall@10 74%, paraphrased questions fail. Hybrid with RRF: recall@10 89%, correctness 79%. Adding a cross-encoder reranking top 50 to top 5: correctness 86%, p95 latency rises from 1.9s to 2.3s, cost per answer up $0.004. The team ships hybrid+rerank for support, but keeps a cheaper vector-only path for a low-stakes in-app tips feature where 71% correctness and 1.2s latency beat 86% at higher cost — same components, different product maths.

## Comparisons & trade-offs

| Method | Strength | Weakness | Cost/latency | Role |
|---|---|---|---|---|
| BM25 | Exact terms, IDs, rare words | No paraphrase understanding | Very low | First-stage recall |
| Vector search | Semantic similarity | Misses exact strings, numbers | Low | First-stage recall |
| Hybrid + RRF | Both recalls combined | Fusion tuning needed | Low | Default first stage |
| Cross-encoder rerank | Precise relevance judgement | Per-pair compute | Medium | Shortlist ordering |
| LLM rerank | Reasoning about relevance | Slow, expensive, variable | High | Small shortlists, high value |

## Failure modes & traps

- **Vector-only for identifiers:** part numbers, error codes and names retrieved approximately — wrongly.
- **Reranking a bad shortlist:** if recall@50 misses the document, no reranker can resurrect it.
- **Untuned fusion weights:** lexical/semantic balance copied from another domain.
- **Latency blindness:** rerank depth chosen for quality demos, p95 budget blown in production.
- **Retrieval metrics only:** nDCG improves while answer correctness stagnates because generation ignores context.

## Interview follow-ups

**Q: Why hybrid rather than vectors alone?** A: Exact-term, identifier and rare-word queries are where vectors fail; BM25 covers them cheaply, and fusion keeps semantic recall too.

**Q: What does the reranker buy, at what price?** A: Precise query–passage relevance on a shortlist, lifting correctness several points, for added latency and per-pair compute — size the shortlist to the budget.

**Q: How do you tune fusion?** A: Labelled query set from real usage, grid-search weights and pool sizes against recall and end-to-end answer quality, per corpus.

**Q: When skip reranking?** A: Latency-critical or low-stakes surfaces, tiny corpora, or when evals show first-stage ranking already places answers where the generator uses them.

**Q: BM25 still relevant in the embedding era?** A: Yes — exactness, interpretability, cost and no index-embedding drift; hybrid is the production default for a reason.

## Operating notes

Maintain a labelled query set drawn from real usage, refreshed as products and vocabulary change, and re-tune fusion weights and rerank depth against it after corpus or model changes. Slice metrics by query type — identifier lookups, paraphrased questions, comparisons — because blended nDCG hides the exact failures hybrid search exists to fix. Monitor reranker score distributions in production; a shift signals corpus or query drift before answer quality visibly falls. Budget latency explicitly across retrieval, rerank and generation, and degrade rerank depth gracefully under load rather than timing out whole answers.

## Cheat sheet

- BM25 = exact terms/IDs; vectors = meaning; cross-encoder = precise relevance on shortlist.
- Fuse with reciprocal rank fusion; tune weights per corpus on labelled queries.
- Recall first: rerankers cannot fix a shortlist that missed the document.
- Price rerank depth in milliseconds and cents against correctness lift.
- Judge end-to-end answer quality, not retrieval metrics alone.
