---
title: embeddings concept
group: TRACK B — AI Product Management (core to frontier)
order: 90
---
# embeddings concept

> B1. AI/ML foundations [P0/L2]

## Definition

An embedding is a dense vector of numbers (typically 128–3072 dimensions) representing an item — word, sentence, document, product, user, image — such that geometric closeness in vector space corresponds to semantic or behavioural similarity. Embeddings are learned: a model is trained so items that appear in similar contexts, or are labelled similar, end up near each other. Similarity is usually cosine similarity, cos(θ) = (a·b)/(‖a‖‖b‖), ranging −1 to 1. Embeddings turn unstructured stuff into coordinates, enabling search, recommendation, clustering, classification and retrieval for LLMs (RAG) with the same machinery.

## Intuition

Imagine a map where meaning is location: "refund" sits near "chargeback" and "money back", far from "mortgage". Nobody hand-places these points; training nudges them until neighbours make sense. The classic word2vec result — vector("king") − vector("man") + vector("woman") ≈ vector("queen") — shows directions in the space encode relationships. For a PM, embeddings are the reason semantic search finds "my card was charged twice" when the help article says "duplicate transaction": keyword search fails, geometry succeeds.

## How it works

Production pipeline: choose an embedding model (general-purpose API models, open models like BGE/E5 families, or domain fine-tuned); embed documents offline and store vectors in a vector index (FAISS, pgvector, Pinecone, OpenSearch k-NN) using approximate nearest neighbour (ANN) algorithms such as HNSW for millisecond search over millions of vectors; embed the query at runtime; retrieve top-k by cosine similarity; optionally rerank with a cross-encoder for precision. Chunking strategy for long documents, metadata filters (language, permissions, freshness), and hybrid search (BM25 keywords + vectors) usually matter as much as model choice.

Key parameters: dimensionality (higher captures nuance, costs storage/compute; 768–1536 is common), normalisation, distance metric, index recall vs latency trade-off, and refresh cadence when source content changes. Evaluation: retrieval recall@k and MRR on a labelled query set, plus downstream metrics (answer groundedness in RAG, click-through in recommendations). Embedding models carry biases from training data and can leak memorised text; permission-aware retrieval is essential in enterprise settings — the index must respect who may see what.

Embeddings also serve as features: user/product embeddings feed ranking models; item embeddings power "similar items"; clustering embeddings reveals themes in support tickets or reviews.

## Diagram

```text
        [Item: text/product/user]
            |
            v
        [Embedding model encodes]
            |
            v
        [Dense vector (dims)]
            |
            v
        [Cosine similarity search]
            |
            v
        [Nearest neighbours = similar]
```

## Worked example (hypothetical)

Hypothetical: a fintech help centre, 4,000 articles, keyword search success (user clicks an article and does not contact support within 24h) at 38%. The PM ships hybrid search: BM25 + embeddings (1024-dim), reranker on top 50. Offline evaluation on 800 labelled queries: recall@5 rises from 0.61 to 0.84. Live: search success 38% → 52%, support contacts from search sessions down 18%, hypothetical saving 9,000 tickets/month × ₹220 handling cost ≈ ₹19.8 lakh/month, against embedding/index costs under ₹1 lakh/month. Failure analysis shows remaining misses are mostly account-specific questions ("where is my refund?") that need personal data, not better retrieval — routing those to an authenticated status tool is the next roadmap item, not a bigger embedding model.

## Comparisons & trade-offs

| Approach | Strength | Weakness |
|---|---|---|
| Keyword (BM25) | Exact terms, IDs, names; cheap | Vocabulary mismatch, no semantics |
| Embeddings (dense) | Semantic match, multilingual transfer | Fuzzy on exact strings/numbers; model dependency |
| Hybrid + reranker | Best of both; precision at top | More moving parts, latency |
| Fine-tuned embeddings | Domain vocabulary fit | Training data + maintenance cost |
| LLM as retriever/judge | Reasoning over candidates | Slow, expensive at corpus scale |

## Failure modes & traps

- Embedding everything without chunking/metadata design; retrieving the right document's wrong section.
- No permission filtering: retrieval surfaces documents the user must not see — a security incident, not a bug.
- Stale index: content updated, vectors not refreshed; answers cite last quarter's policy.
- Evaluating retrieval by vibes instead of a labelled query set with recall@k.
- Cosine similarity thresholds copied from a blog; calibrate thresholds on your data and model.
- Switching embedding models without re-embedding the corpus — vectors from different models are incomparable.

## Interview follow-ups

**Q: Explain embeddings to a stakeholder.** A: Each piece of text becomes coordinates on a meaning-map; similar meanings land nearby. Search becomes "find nearest neighbours to the question", which handles paraphrases keywords miss. We measure it with labelled queries and downstream deflection, not by admiring the map.

**Q: Keyword vs semantic vs hybrid search?** A: Hybrid almost always in production: BM25 nails exact terms, product names and error codes; embeddings handle paraphrase and intent; a reranker orders the merged candidates. Pure semantic search embarrasses itself on IDs and numbers.

**Q: How do you evaluate an embedding change?** A: Offline recall@k/MRR on a frozen labelled set, then A/B on downstream outcome (deflection, CTR, answer quality), watching latency and cost per query. Re-embedding the corpus is part of the migration cost.

**Q: What breaks at 100× corpus size?** A: ANN index recall/latency trade-offs, storage cost (vectors × dimensions × bytes), freshness pipeline throughput, and permission-filter performance. Sharding and quantisation (e.g. int8/binary vectors) enter the conversation.

Choosing embedding dimensionality and index settings is a measurable trade: larger vectors and higher HNSW connectivity raise recall and cost together. Quantisation (float32 to int8 or binary) can cut memory fourfold or more with small recall loss, often worth it at corpus scale. Re-embedding cadence matters too: when content or the embedding model changes, plan backfills and dual-index cutovers rather than mixing vector generations. Treat the index as a database with migrations, backups and freshness SLAs, not as a by-product of a notebook.

## Cheat sheet

- Embedding = learned coordinates; closeness = similarity; cosine is the usual metric.
- Pipeline: chunk → embed → ANN index (HNSW) → retrieve top-k → rerank.
- Hybrid BM25 + vectors beats either alone in most products.
- Permission-aware retrieval and index freshness are launch requirements.
- Evaluate recall@k offline, business outcome online.
