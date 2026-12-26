---
title: embeddings deep-dive (dimensions, similarity metrics, Matryoshka awareness)
group: TRACK B — AI Product Management (core to frontier)
order: 131
---
# Embeddings deep-dive: dimensions, similarity metrics, Matryoshka awareness

## Definition

An embedding is a dense vector of numbers representing text (or image, audio) such that semantic similarity corresponds to geometric closeness. Dimensions are the vector's length — common sizes range from 384 to 3,072 — trading representational capacity against storage, index size, and search speed. Similarity metrics (cosine, dot product, Euclidean) define closeness, and must match how the model was trained. Matryoshka representation learning trains embeddings so that prefixes of the vector (first 256 of 1,536 dimensions, say) remain useful embeddings themselves, enabling truncation to smaller sizes with graceful quality loss.

## Intuition

An embedding is a set of coordinates on a map of meaning: "refund" sits near "reimbursement", far from "recipe". More dimensions mean a more detailed map — more nuance captured, more storage per location. Matryoshka embeddings are like a map that stays legible when you zoom out: coarse geography first, fine detail in later coordinates, so you can store the coarse version cheaply and fetch detail only when needed.

## How it works

Embedding models are trained contrastively: related pairs (query and relevant passage, paraphrases) are pulled together, unrelated pairs pushed apart. The resulting space encodes topic, intent, and style in entangled ways — dimensions are not individually interpretable. Normalisation matters: if vectors are unit-normalised, cosine similarity equals dot product, and Euclidean distance ranks identically; mixing metrics or forgetting normalisation silently corrupts rankings.

```
cosine(a,b) = (a . b) / (|a| |b|)        range -1..1, angle only
dot(a,b)    = a . b                       magnitude matters (if trained that way)
storage     = N vectors x dims x bytes    10M x 1536 x 4B = ~61 GB (float32)
            quantised int8 -> ~15 GB; binary -> ~2 GB, with recall trade-offs
```

Dimension choice is an economics decision. Doubling dimensions doubles storage and index memory and slows search, for quality gains that flatten quickly beyond a model's sweet spot. Matryoshka truncation lets you store 256-dim prefixes for first-pass retrieval and rerank with full vectors, or fit edge devices. Quantisation (float32 to int8 or binary) similarly trades recall for memory; combined with reranking, losses can be recovered.

Operational rules: query and document embeddings must come from the same model and version; changing models means re-embedding the corpus; asymmetric models expect different prefixes for queries versus passages ("query:" / "passage:") and ignoring them costs measurable recall. Multilingual models share one space across languages, enabling cross-lingual retrieval, usually with some per-language quality cost versus monolingual specialists.

## Diagram

```text
        [Text embedded to vector]
            |
            v
        [Dims + metric chosen]
            |
            v
        [Matryoshka prefix option]
            |
            v
        [ANN index search]
            |
            v
        [Recall vs storage/latency]
```

## Worked example

Hypothetical: a corpus of 8 million support articles and tickets. At 1,536 dims float32, vectors alone need about 49 GB; index overhead pushes memory higher and hosting cost follows. Switching to Matryoshka truncation at 512 dims with int8 quantisation cuts storage to roughly 4 GB. Recall@10 on the labelled set moves from 92.1% to 90.4%; adding a cross-encoder reranker over the top 50 recovers to 93.0% — better than the original — while search latency falls. Hypothetical numbers; the pattern, cheaper first pass plus precise rerank, is the standard architecture.

Embedding choice also interacts with language and domain. A model strong on English web text may embed Hindi, Tamil, or Singlish queries poorly, and financial or medical jargon may collapse distinctions that matter ("chargeback" versus "refund"). Evaluate per language and per domain slice before committing, because re-embedding a large corpus later is a migration project, not a config change. Fine-tuning embeddings on your own query-passage pairs can sharpen domain distinctions substantially, at the cost of owning a model lifecycle: training data, versioning, and re-indexing on every update.

## Comparisons & trade-offs

| Choice | Gain | Cost | Watch out |
|---|---|---|---|
| More dimensions | Nuance, recall | Storage, latency | Diminishing returns |
| Matryoshka truncation | Flexible size/quality | Small recall loss | Model must be trained for it |
| Int8/binary quantisation | 4–32x smaller index | Recall loss | Rerank to recover |
| Multilingual model | Cross-lingual search | Per-language quality | Test each language slice |
| Domain-tuned embeddings | Better on your jargon | Training/maintenance | Overfit, versioning |

## Failure modes & traps

- Mixing embedding models or versions in one index; vectors become incomparable.
- Wrong similarity metric for the model's training, or unnormalised vectors with cosine assumptions.
- Ignoring required query/passage prefixes on asymmetric models.
- Choosing maximum dimensions by default and paying storage for no measured gain.
- Embedding long documents whole, diluting the relevant passage in an averaged vector.
- No re-embedding plan or budget when the provider deprecates the model.

## Interview follow-ups

**Q1. What does dimensionality buy?** Representational capacity with diminishing returns, paid in storage and latency; I choose by recall@k per gigabyte on my corpus.

**Q2. Cosine versus dot product?** Equivalent ranking for unit-normalised vectors; otherwise use the metric the model was trained with.

**Q3. What is Matryoshka embedding?** Training so vector prefixes are valid smaller embeddings, enabling truncation for cheap first-pass search with graceful loss.

**Q4. How do you cut index cost?** Truncation, int8/binary quantisation, and reranking to recover recall; measure the trade on labelled queries.

**Q5. What breaks when you switch embedding models?** Everything indexed: full re-embedding, index rebuild, and re-validation of thresholds tuned to old similarity distributions.

## Cheat sheet

- Same model+version for queries and documents; re-embed on change.
- Storage = N × dims × bytes; 10M×1536×4B ≈ 61 GB before index overhead.
- Cosine = dot product when unit-normalised.
- Matryoshka: prefixes stay useful; truncate for cheap first pass.
- Quantise + rerank beats raw size for cost/recall.
