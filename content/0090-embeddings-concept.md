---
title: Embeddings — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 90
---

# Embeddings — Overview & Map

Embeddings map things to vectors where geometry encodes similarity. Split into geometry/similarity/evaluation and how embeddings are learned (word2vec, factorisation, contrastive, dual encoders). Retrieval engineering deep dive continues in lesson 0131. This hub is the synthesis layer: what an embedding is, why its geometry can be trusted only under conditions you must check, how training objectives create different notions of "similar", and what an AI PM should ask before shipping semantic search, recommendations, deduplication, clustering, or retrieval-augmented generation (RAG) on vectors. Most production embedding failures are definition failures — nobody agreed what relatedness meant — disguised as model failures.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Embeddings: Geometry & Similarity | [Embeddings: Geometry & Similarity](0090a-embeddings-geometry-and-similarity.html) | Cosine/dot, anisotropy, dimension/cost, recall@k |
| Learning Embeddings | [Learning Embeddings](0090b-learning-embeddings.html) | SGNS/PMI, MF, InfoNCE, hard negatives |

## Definition and intuition

An embedding is a function $f$ mapping an item $x$ — word, sentence, document, product, user, transaction, merchant, image — to a dense vector $f(x) \in \mathbb{R}^d$, with $d$ typically 64 to 3,072. "Dense" matters: unlike one-hot encoding, where every item is orthogonal to every other, every coordinate carries information, so distance and direction become meaningful. Items the training objective treated as related end up close; unrelated items end up far apart.

That clause carries the product lesson: there is no universal similarity. An embedding trained to predict neighbouring words encodes topical relatedness, so "card declined" sits near "insufficient funds". One trained on co-purchase behaviour encodes complementarity, so a phone sits near its case — related, not similar. One trained on fraud labels may place two transactions close because they share a device pattern, despite different amounts and merchants. When a stakeholder says "just embed it and search", ask first: similar *for what decision*, judged by whom, at what cost when neighbours are wrong? A wrong neighbour in ticket routing costs a misrouted ticket; in KYC document matching it can merge two different customers. Same mathematics, different product risk.

The classic intuition is that relationships become directions: in early word embeddings, "king" minus "man" roughly equals "queen" minus "woman". Treat analogies as a demonstration, not a guarantee — they work when a relationship is frequent and roughly linear in the data, and they also encode corpus stereotypes. The durable intuition is weaker: *context determines position*. Items in similar contexts, or labelled as positive pairs, are pulled together; everything else is pushed apart or ignored.

Benchmarks such as MTEB give a prior; your merchants, tickets, and user phrasing are the territory that decides.

Embeddings convert symbolic problems into geometry: retrieval, clustering, deduplication, anomaly detection, and features for downstream models. One representation serving many surfaces is also the risk — change the model and every surface changes at once.

## Formal theory: similarity, normalisation, objectives

For vectors $u$ and $v$, the three similarity measures are:

$$u \cdot v = \sum_{i=1}^{d} u_i v_i, \qquad \cos(u, v) = \frac{u \cdot v}{\lVert u \rVert \, \lVert v \rVert}, \qquad \lVert u - v \rVert_2 = \sqrt{\sum_{i=1}^{d} (u_i - v_i)^2}$$

Cosine measures angle only; the dot product also rewards magnitude, desirable when magnitude encodes confidence or popularity, harmful when it encodes document length. If both vectors are L2-normalised to unit length, $\lVert u - v \rVert_2^2 = 2 - 2\cos(u, v)$, so cosine, dot, and Euclidean rankings coincide — why production systems normalise at indexing time and search by fast dot product. It also means raw cosine scores are not comparable across models or upgrades: the score distribution is a property of the space.

Three objective families shape the space. *Distributional* methods such as word2vec's skip-gram with negative sampling (SGNS) distinguish real context pairs from noise; Levy and Goldberg showed SGNS implicitly factorises a shifted pointwise mutual information matrix, $\text{PMI}(w, c) = \log \frac{P(w, c)}{P(w) P(c)}$, so geometry reflects co-occurrence statistics. *Factorisation* methods learn user and item vectors whose dot product predicts observed interactions, minimising squared error plus regularisation. *Contrastive* methods such as InfoNCE pull positive pairs together and push negatives apart:

$$\mathcal{L} = -\log \frac{\exp(\text{sim}(q, k^+) / \tau)}{\sum_{j} \exp(\text{sim}(q, k_j) / \tau)}$$

Here $q$ is a query, $k^+$ its positive match, $k_j$ ranges over candidates including negatives, and temperature $\tau$ controls how sharply hard negatives are penalised; lower $\tau$ focuses learning on confusable negatives but can destabilise training. Sentence-BERT applied this with a dual (siamese) encoder: query and document are encoded separately and compared by cosine. That is what makes retrieval scalable — documents are embedded once offline, only the query at request time — but query and document never attend to each other. A cross-encoder reads the pair jointly, is more accurate, and is far too slow for a whole corpus. Hence the standard architecture: retrieve broadly with embeddings, rerank narrowly with a cross-encoder.

Two pathologies: *anisotropy* (vectors occupy a narrow cone, so random pairs already score high and thresholds do not transfer) and *hubness* (a few vectors neighbour disproportionately many queries — the generic help article returned for everything). Both argue for judged evaluation over raw scores.

Recall@k is the fraction of judged-relevant items in the top $k$; precision@k is the fraction of the top $k$ that are relevant; nDCG also rewards higher ranks. Recall@k at the downstream $k$ — say five chunks into an LLM prompt — bounds end-to-end quality: a generator cannot cite a document never retrieved.

## Worked example (hypothetical): sizing and valuing an index

All numbers are hypothetical. A fintech support corpus has 200,000 articles and resolved-ticket summaries, embedded at $d = 768$ with 32-bit floats. Raw storage is $200{,}000 \times 768 \times 4 = 614{,}400{,}000$ bytes, about 614 MB before index overhead. Sixteen-bit floats halve that to roughly 307 MB, usually with negligible recall loss; product quantisation to 64 bytes per vector shrinks it to $200{,}000 \times 64 = 12.8$ MB, at a recall cost that must be measured. At 2,000,000 items, float32 needs about 6.1 GB, moving the conversation from one in-memory node to sharding or quantisation — a latency-and-cost decision exposed by one multiplication.

Suppose 500 judged queries show recall@5 of 0.82 for the current model and 0.88 for a candidate: $0.88 \times 500 = 440$ versus $0.82 \times 500 = 410$ queries with a retrievable answer, a gain of 30 per 500. At a hypothetical 100,000 searches monthly, if half the newly retrieved answers deflect a ticket costing a hypothetical 400 rupees, gross value is $100{,}000 \times 0.06 \times 0.5 \times 400 = 1{,}200{,}000$ rupees monthly — only if retrieval actually converts to deflection, which an A/B test must validate. Arithmetic sizes the prize and exposes assumptions; experiments test them.

## Comparisons

| Approach | "Similar" means | Strength | Weakness | Typical use |
| --- | --- | --- | --- | --- |
| Static words (word2vec, GloVe) | Similar contexts | Cheap, fast | No context or word order | Features, legacy NLP |
| Dual-encoder embeddings | Trained positive pairs | Scalable offline indexing | No query–document interaction | Semantic search, RAG |
| Cross-encoder reranker | Joint relevance | Best pair accuracy | Too slow corpus-wide | Rerank top 50–200 |
| Factorisation | Co-interaction | Captures taste/complementarity | Cold start | Recommendations |
| Multimodal (CLIP-style) | Cross-modal pairs | Search across modalities | Alignment gaps | Image/document search |
| BM25 / hybrid | Exact term overlap | IDs, rare terms exact | No paraphrase handling | Hybrid with dense |

"Embeddings versus keyword search" is usually the wrong framing. Exact identifiers — transaction ID, IFSC code, SKU — are where dense retrieval is weakest and BM25 exact; paraphrased language is the reverse. Hybrid retrieval with score fusion is the serious default.

## Failure modes

- **Undefined relatedness:** impressive cherry-picked neighbours, then production reveals stakeholders meant different things by "similar". Fix: written definition plus judged query set before model choice.
- **Threshold fragility:** a 0.8 cosine deduplication cut-off breaks after anisotropy or a model upgrade shifts scores, merging distinct customers or missing duplicates. Fix: calibrate per version on labelled pairs; monitor score distributions.
- **Version skew:** index vectors from model v1, queries embedded with v2 — spaces are unrelated even at equal dimension, so results degrade mysteriously. Fix: version embeddings; re-embed on upgrade with shadow indexes and rollback.
- **Hard-negative blindness:** easy negatives only, so "card blocked" and "card unblocked" — near-identical text, opposite meaning — sit together. Negations, amounts, and dates are classic fintech traps. Fix: mine hard negatives; include such cases in evaluation.
- **Benchmark transfer failure:** a top benchmark model underperforms on your jargon, language mix, or short queries. Fix: judged in-domain evaluation; fine-tune if the gap justifies it.
- **Bias and privacy:** spaces encode corpus stereotypes, and vectors of sensitive text can leak source information. Fix: audit neighbours; treat stored vectors of personal data as personal data.
- **Cost surprise:** dimension × corpus × refresh rate becomes an unbudgeted bill. Fix: sizing arithmetic, including re-embedding, before commitment.

## How to choose and sequence

Define relatedness first, choose objective/metric accordingly, evaluate neighbours on judged sets, version embeddings with index migration plan. In practice: (1) name the decision neighbours drive and the cost of a wrong one; (2) assemble 200–1,000 judged queries from real traffic before selecting a model; (3) baseline a strong off-the-shelf model plus BM25 hybrid, measuring recall@k at your downstream $k$; (4) justify fine-tuning, hard negatives, or dimension changes by a measured gap; (5) plan migration — re-embedding, threshold recalibration, rollback — before the first model ships.

## Interview follow-ups

**1. Why normalise before dot-product search?** Unit vectors make dot product equal cosine and match Euclidean ranking, giving angle-based comparison via the fastest operation, without document-length magnitude dominating. Keep magnitude only if it deliberately encodes signal such as popularity.

**2. Search demos well but users complain — first checks?** Whether relatedness was defined and judged. Build a judged set from failed real queries, measure recall@k, inspect wrong neighbours for negation, exact-ID queries needing BM25, and hub documents, and check index/query version skew before changing models.

**3. Why not use only the accurate cross-encoder?** It runs once per query–document pair — infeasible over millions of documents, fine over 50–200 retrieved candidates. Dual encoders precompute document vectors offline; combine both stages.

**4. How choose dimension?** Trade expressiveness against storage, latency, and re-embedding cost. Measure recall@k at candidate dimensions, including truncated/quantised variants, on judged queries; pick the smallest within noise of the best, priced by corpus arithmetic.

**5. What breaks on a model upgrade?** The index must be re-embedded, thresholds recalibrated, downstream vector consumers revalidated, caches invalidated. Vectors from different models are incomparable even at equal dimension — it is a migration with shadow evaluation, not a config change.

## Cheat sheet

- Embedding: item $\rightarrow$ dense vector in $\mathbb{R}^d$; geometry encodes the objective's relatedness.
- Cosine = angle; dot = angle × magnitude; normalisation makes cosine/dot/Euclidean rankings equivalent.
- Objectives: SGNS ≈ factorised PMI; factorisation = co-interaction; InfoNCE contrastive with temperature $\tau$ and hard negatives.
- Dual encoder retrieves, cross-encoder reranks, BM25 hybrid covers exact terms and IDs.
- Judge on real queries; recall@k at downstream $k$ bounds quality.
- Watch anisotropy, hubness, negation blindness, threshold drift; calibrate per version.
- Storage $=$ items $\times d \times$ bytes; price quantisation and re-embedding upfront.
- Version embeddings like data: re-embed, recalibrate, shadow-test, keep rollback.

## Sources

- Mikolov et al., Word2Vec (2013): [https://arxiv.org/abs/1301.3781](https://arxiv.org/abs/1301.3781)
- Reimers & Gurevych, Sentence-BERT (2019): [https://arxiv.org/abs/1908.10084](https://arxiv.org/abs/1908.10084)
- Levy & Goldberg, Neural Word Embedding as Implicit Matrix Factorization (2014): [https://arxiv.org/abs/1406.1837](https://arxiv.org/abs/1406.1837)
- Karpukhin et al., Dense Passage Retrieval (2020): [https://arxiv.org/abs/2004.04906](https://arxiv.org/abs/2004.04906)
