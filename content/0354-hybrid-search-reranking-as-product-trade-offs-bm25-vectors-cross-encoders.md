---
title: Hybrid search & reranking as product trade-offs: BM25 + vectors + cross-encoders
group: Latest — Dec 2026 update
order: 354
---

# Hybrid search & reranking as product trade-offs: BM25 + vectors + cross-encoders

Hybrid search combines lexical retrieval (BM25 keyword matching) with semantic retrieval (vector embeddings), typically fused and then reordered by a cross-encoder reranker. Each component covers the others' blindness: BM25 excels at exact terms, identifiers, names and rare words; vectors capture meaning across paraphrase; cross-encoders, which read query and document together, judge relevance far more precisely than either first-stage method — at a per-pair compute cost that restricts them to reordering a shortlist.

Retrieval is no longer one technique with a vector database attached. By late 2026 the design space spans hybrid lexical-plus-dense search, graph and schema-constrained reasoning, cache-preloaded corpora, personal memory, table and API augmentation, and agentic search that plans its own retrieval — each fixing a different failure of naive chunk-and-embed RAG and each importing a different operational burden. The PM skill is matching the knowledge architecture to the question type, freshness, permission model and cost envelope, then proving the match with retrieval and answer evals rather than demos.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Hybrid search &amp; reranking as product trade-offs: BM25 + vectors + cross-encoders flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">BM25 lexical</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Dense vectors</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Fuse + rerank</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Generate cited</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Hybrid search combines BM25 exactness with dense semantics; cross-encoder reranking trades latency for precision. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Keyword search is a bloodhound for exact scent: give it a part number and it finds that part number. Vector search is a colleague who understands you mean "refund policy" when you ask "how do I get my money back". The reranker is the careful editor who reads the twenty candidate passages against your actual question and puts the genuinely answering one first. Products fail when one sense is asked to do all three jobs: pure vectors miss the error code, pure keywords miss the paraphrase, and no reranker leaves the best passage buried at position nine where the generator ignores it.

Separate four questions that demos blur together: is the right evidence in the corpus, can the retriever find it, does the generator use it faithfully, and is the user allowed to see it? Each has a different fix and a different metric. Architectures in this family differ in where they spend computation — at indexing time, at query time, or in a cache — and in what structure they impose on knowledge before the model ever sees it.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### BM25 lexical retrieval

Term-frequency ranking excelling at exact names, codes, numbers and rare terms. Weak on paraphrase and synonymy.

### Dense vector retrieval

Embedding similarity capturing meaning across wording. Weak on exact identifiers and negation; sensitive to embedding model and chunking.

### Fusion

Reciprocal rank fusion or weighted score combination merging ranked lists without score calibration headaches.

### Cross-encoder reranking

Joint query-document scoring for top candidates: higher precision, higher latency and cost. Apply to shortlists, route by difficulty.

### Contextual chunks

Prepending document context to chunks before embedding and BM25 indexing; Anthropic reported large retrieval-failure reductions with contextual retrieval plus reranking.

### Metadata filtering

Permissions, date, source and type filters applied inside search, not after ranking, to protect recall and compliance.

## 3. How it works, formally

First stage retrieves candidates from both indexes in parallel — say top 50 lexical and top 50 vector — and fuses rankings, commonly by reciprocal rank fusion, which rewards documents ranked highly by either method without needing comparable scores. The reranker then scores each candidate pair (query, passage) with a cross-encoder and returns the top k for generation. Tuning knobs: candidate pool size, fusion weights, rerank depth, and score thresholds for "no good match".

```
RRF score(doc) = sum over rankers 1 / (60 + rank_in_ranker)
nDCG@k   measures ranking quality with position discount
recall@k measures whether relevant docs survive to the shortlist
rerank cost approx candidates x cross-encoder cost per pair
latency budget: retrieval (parallel) + rerank + generation <= p95 target
```

PM trade-offs are quantitative: reranking 50 candidates might add 150–400ms and a fraction of a cent, lifting answer correctness by several points; reranking 200 adds more of both for diminishing returns. Domain matters — code, legal citations, product SKUs and error codes are lexical-heavy; conversational support questions are semantic-heavy — so fusion weights should be tuned per corpus on labelled queries, not copied from a blog. Measure end-to-end answer quality, not just retrieval metrics, because the generator's use of context is part of the system.

The quantitative core can be written compactly:

$$
\text{RRF}(d) = \sum_{\text{rankers}} \frac{1}{k + \text{rank}(d)}, \qquad \text{BM25} \propto \sum_t \text{IDF}(t) \cdot \frac{tf(t,d)(k_1+1)}{tf(t,d) + k_1(1-b+b\cdot|d|/\text{avgdl})}
$$

Reciprocal rank fusion merges lexical and dense rankings robustly. BM25 rewards rare-term matches with length normalisation — exactly what dense models blur. Tune fusion weights and rerank depth on golden queries per corpus.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Maintain a labelled query set drawn from real usage, refreshed as products and vocabulary change, and re-tune fusion weights and rerank depth against it after corpus or model changes. Slice metrics by query type — identifier lookups, paraphrased questions, comparisons — because blended nDCG hides the exact failures hybrid search exists to fix. Monitor reranker score distributions in production; a shift signals corpus or query drift before answer quality visibly falls. Budget latency explicitly across retrieval, rerank and generation, and degrade rerank depth gracefully under load rather than timing out whole answers.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a technical-support assistant over manuals and tickets. Vector-only: recall@10 78%, answers correct 71%, and exact error-code queries fail embarrassingly (the code "E-4471" embeds near other codes). BM25-only: recall@10 74%, paraphrased questions fail. Hybrid with RRF: recall@10 89%, correctness 79%. Adding a cross-encoder reranking top 50 to top 5: correctness 86%, p95 latency rises from 1.9s to 2.3s, cost per answer up USD 0.004. The team ships hybrid+rerank for support, but keeps a cheaper vector-only path for a low-stakes in-app tips feature where 71% correctness and 1.2s latency beat 86% at higher cost — same components, different product maths.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: dense-only recall at 10 is 78%, BM25-only 71%, hybrid fusion 88%, plus cross-encoder reranking precision at 5 rises from 64% to 81% at 350ms added latency (teaching numbers). Routing reranking only to low-confidence queries keeps most gain at a third of latency cost. Product trade-off quantified per query class.

## 5. Code and artefacts

```python
def hybrid_retrieve(query, index, k=40):
    lexical = index.bm25(query, k=k)
    dense = index.vector(query, k=k)
    fused = reciprocal_rank_fusion([lexical, dense], k=60)
    shortlist = fused[:20]
    return cross_encoder_rerank(query, shortlist)[:6]
# Filters (ACL, date, source) applied inside both searches.
```

Filters inside search protect permissioning and recall. Log per-ranker contributions to diagnose whether lexical or dense failures dominate as corpus and queries drift.

## 6. Options, comparisons and trade-offs

| Method | Strength | Weakness | Cost/latency | Role |
|---|---|---|---|---|
| BM25 | Exact terms, IDs, rare words | No paraphrase understanding | Very low | First-stage recall |
| Vector search | Semantic similarity | Misses exact strings, numbers | Low | First-stage recall |
| Hybrid + RRF | Both recalls combined | Fusion tuning needed | Low | Default first stage |
| Cross-encoder rerank | Precise relevance judgement | Per-pair compute | Medium | Shortlist ordering |
| LLM rerank | Reasoning about relevance | Slow, expensive, variable | High | Small shortlists, high value |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Vector-only for identifiers:** part numbers, error codes and names retrieved approximately — wrongly.
- **Reranking a bad shortlist:** if recall@50 misses the document, no reranker can resurrect it.
- **Untuned fusion weights:** lexical/semantic balance copied from another domain.
- **Latency blindness:** rerank depth chosen for quality demos, p95 budget blown in production.
- **Retrieval metrics only:** nDCG improves while answer correctness stagnates because generation ignores context.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Require hybrid baselines before exotic architectures; tune fusion and rerank depth with golden queries and latency budgets. Embedding model changes are re-indexing projects with eval gates.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Recall at k by ranker and fused | Retrieval quality | Golden queries with evidence labels |
| Precision at 5 after reranking | Context quality | Latency cost reported beside it |
| Exact-term query success | Lexical coverage | Identifiers, codes, names slice |
| Rerank latency p95 | Trade-off control | Route by query difficulty |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: monitor retrieval recall, faithfulness, freshness lag and permission tests continuously; review unanswered-question clusters with content owners monthly; and re-run architecture ablations when corpus, embedding model or question mix changes materially. Knowledge products rot from the corpus inward, so freshness and gap analytics deserve the same meeting time as answer quality.

Decision checklist for this topic:

- Verify recall at k by ranker and fused — retrieval quality; enforce: golden queries with evidence labels.
- Verify precision at 5 after reranking — context quality; enforce: latency cost reported beside it.
- Verify exact-term query success — lexical coverage; enforce: identifiers, codes, names slice.
- Verify rerank latency p95 — trade-off control; enforce: route by query difficulty.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Dense-only vendor claims embeddings suffice. Test?**

Model answer: Exact-term, identifier, negation and rare-name slices on your corpus. Hybrid usually wins recall; measure fusion and rerank deltas with latency.

Follow-up to expect: When dense-only is fine? Paraphrase-heavy corpora with few exact identifiers, proven on slices.

**Q2. Reranker latency too high. Options?**

Model answer: Shortlist depth tuning, smaller reranker, route hard queries only, cache frequent queries, distil reranker signals into first stage.

Follow-up to expect: Guardrail? Precision at 5 must not fall below gate on risk slices.

### Rapid-fire follow-ups

**Q: Why hybrid rather than vectors alone?** A: Exact-term, identifier and rare-word queries are where vectors fail; BM25 covers them cheaply, and fusion keeps semantic recall too.

**Q: What does the reranker buy, at what price?** A: Precise query–passage relevance on a shortlist, lifting correctness several points, for added latency and per-pair compute — size the shortlist to the budget.

**Q: How do you tune fusion?** A: Labelled query set from real usage, grid-search weights and pool sizes against recall and end-to-end answer quality, per corpus.

**Q: When skip reranking?** A: Latency-critical or low-stakes surfaces, tiny corpora, or when evals show first-stage ranking already places answers where the generator uses them.

**Q: BM25 still relevant in the embedding era?** A: Yes — exactness, interpretability, cost and no index-embedding drift; hybrid is the production default for a reason.

## 10. Practice problems with solutions

**Problem 1.** Doc ranks 2nd lexical, 5th dense, k=60. RRF score?

Solution: $1/62+1/65\approx0.0315$. Compare across documents for fusion order.

**Problem 2.** Recall high, precision low. Lever?

Solution: Reranking, chunk quality, metadata filters; generation sees less noise.

**Problem 3.** Embedding model upgrade. Migration plan?

Solution: Re-index, dual-run evals, cutover with rollback; never mix embedding spaces.

## 11. Cheat sheet

- BM25 = exact terms/IDs; vectors = meaning; cross-encoder = precise relevance on shortlist.
- Fuse with reciprocal rank fusion; tune weights per corpus on labelled queries.
- Recall first: rerankers cannot fix a shortlist that missed the document.
- Price rerank depth in milliseconds and cents against correctness lift.
- Judge end-to-end answer quality, not retrieval metrics alone.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (BM25 lexical retrieval, Dense vector retrieval, Fusion, Cross-encoder reranking, Contextual chunks, Metadata filtering); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Robertson and Zaragoza, The Probabilistic Relevance Framework: BM25 and Beyond: [https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf)
- Karpukhin et al., Dense Passage Retrieval: [https://arxiv.org/abs/2004.04906](https://arxiv.org/abs/2004.04906)
- Anthropic, Contextual Retrieval: [https://www.anthropic.com/engineering/contextual-retrieval](https://www.anthropic.com/engineering/contextual-retrieval)
