---
title: Embeddings — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 90
---

# Embeddings — Overview & Map

Embeddings map things to vectors where geometry encodes similarity. Split into geometry/similarity/evaluation and how embeddings are learned (word2vec, factorisation, contrastive, dual encoders). Retrieval engineering deep dive continues in lesson 0131.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Embeddings: Geometry & Similarity | [Embeddings: Geometry & Similarity](0090a-embeddings-geometry-and-similarity.html) | Cosine/dot, anisotropy, dimension/cost, recall@k |
| Learning Embeddings | [Learning Embeddings](0090b-learning-embeddings.html) | SGNS/PMI, MF, InfoNCE, hard negatives |

## How to choose and sequence

Define relatedness first, choose objective/metric accordingly, evaluate neighbours on judged sets, version embeddings with index migration plan.

## Sources

- Mikolov et al., Word2Vec (2013): [https://arxiv.org/abs/1301.3781](https://arxiv.org/abs/1301.3781)
- Reimers & Gurevych, Sentence-BERT (2019): [https://arxiv.org/abs/1908.10084](https://arxiv.org/abs/1908.10084)
