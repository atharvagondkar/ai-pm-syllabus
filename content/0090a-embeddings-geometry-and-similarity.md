---
title: Embeddings: Geometry & Similarity — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 90.1
---

# Embeddings: Geometry & Similarity — Complete Deep Dive

An embedding maps discrete things — words, documents, users, products, transactions — to vectors in continuous space where geometric closeness encodes semantic or behavioural similarity. Embeddings power semantic search, recommendation, deduplication, clustering, classification features and RAG retrieval. This first embeddings lesson covers geometry: dimensions, cosine vs Euclidean vs dot product, normalisation, anisotropy and hubness, dimensionality trade-offs, and evaluation of neighbour quality. The companion lesson covers how embeddings are learned. Deep-dive retrieval engineering returns in lesson 0131; here build the mental model that prevents category errors — treating cosine similarity as probability, comparing vectors across models, or assuming nearest neighbours are relevant without evaluation.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Imagine a map where meaning is location: 'king' near 'queen', fraud-ring merchants clustered, support tickets about refunds neighbouring each other. Directions encode attributes (gender, sentiment, topic), distances encode dissimilarity. But the map is learned, warped and model-specific: coordinates meaningless individually, only relative geometry matters, and maps from different models cannot be overlaid. Similarity is not relevance, truth or causality — near neighbours share whatever the training objective rewarded, including biases and superficial cues. Evaluation against human relevance judgments converts geometry into evidence.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Item / text to Vector in R^d to Distance / cosine to Neighbours &amp; retrieval" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Item / text</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Vector in R^d</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Distance /</tspan><tspan x="395" dy="16">cosine</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Neighbours &amp;</tspan><tspan x="550" dy="16">retrieval</tspan></text>
</svg>

*Figure 1: The working flow for embedding geometry and similarity — Item / text → Vector in R^d → Distance / cosine → Neighbours & retrieval. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\cos(u,v)=\frac{u^\top v}{\|u\|\|v\|}\in[-1,1]$$

Cosine similarity: angle between vectors, magnitude-invariant. Standard for text embeddings where length should not dominate. Normalised vectors: cosine = dot product.

$$\|u-v\|^2=\|u\|^2+\|v\|^2-2u^\top v$$

Euclidean vs dot relationship: for unit-normalised vectors, squared Euclidean $=2-2\\cos$, so rankings identical. Unnormalised, magnitude (popularity, frequency) influences dot/Euclidean differently — choose deliberately.

$$u = E[x]\in\mathbb{R}^d, \qquad d \in \{64,\dots,4096\}$$

Dimensionality: more dimensions, more capacity and storage/compute cost. Matryoshka embeddings train nested prefixes usable at lower $d$ for cost/quality trade-off (lesson 0131).

$$\text{Recall@}k=\frac{|\text{retrieved}_k\cap\text{relevant}|}{|\text{relevant}|}$$

Neighbour evaluation against judged relevant sets; also precision@k, NDCG, MTEB-style benchmark suites. Intrinsic geometry checks never substitute downstream evaluation.

$$\bar{u}=\frac{1}{n}\sum_i u_i, \qquad \text{anisotropy: embeddings occupy narrow cone}$$

Anisotropy: random pairs have high cosine (e.g. 0.7) because vectors cluster in cone; absolute similarity thresholds meaningless, relative ranking still works. Centering/whitening sometimes helps.

### Derivation / step-by-step reasoning

1. Choose similarity from semantics: direction-only (cosine) vs magnitude-aware (dot: popularity/confidence encoded in norm, as in recommender factorisation).
2. Normalise for ANN index efficiency and cosine equivalence; verify model card's intended metric — wrong metric silently degrades retrieval.
3. Dimension/cost arithmetic: storage $=N\\times d\\times$bytes; ANN latency/recall trade-off via HNSW/IVF parameters; quantisation (int8/binary) compresses with recall cost.
4. Evaluate: judged query set, recall@k/NDCG by segment/language; neighbour inspection qualitative; downstream task lift decisive.
5. Version embeddings like models: re-embedding corpus on model change, dual-index migration, similarity threshold recalibration — vectors across versions incomparable.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### What geometry encodes — and doesn't

Training objective defines similarity: co-occurrence (word2vec), contrastive pairs (CLIP, sentence encoders), matrix factorisation (collaborative), masked prediction (contextual). Neighbours share objective-relevant structure, not universal meaning.

**Product implication.** Ask 'similar in what sense, trained on what pairs?' before deploying embeddings.

**Watch out.** Assuming semantic similarity implies factual equivalence; near-duplicate wording with opposite meaning ('eligible'/'not eligible') neighbours.

### Cosine, dot, Euclidean choice

Cosine ignores norm; dot rewards norm (popularity, confidence); Euclidean penalises norm difference. Model trained with one metric evaluated with another loses quality mysteriously.

**Product implication.** Follow model documentation; test metric variants on judged set if unsure.

**Watch out.** Similarity thresholds copied across models/metrics; absolute cosine cutoffs without calibration.

### Anisotropy, hubness, dimensionality

High-dim spaces: distances concentrate, some points become hubs (neighbours of everything), anisotropy inflates baseline cosine. Remedies: centering, whitening, normalisation, hubness-aware re-ranking, dimension choice.

**Product implication.** Inspect random-pair similarity distribution and neighbour frequency before trusting thresholds.

**Watch out.** Interpreting cosine 0.85 as '85% similar' universally; in anisotropic space random pairs score 0.8.

### Static vs contextual embeddings

Static: one vector per word/item type (word2vec, item IDs). Contextual: vector per occurrence in context (BERT, LLM encoders) — polysemy handled, cost higher, pooling choice matters (mean/CLS/last-token).

**Product implication.** Documents/users usually pooled contextual; catalogue items static/hybrid.

**Watch out.** Averaging token embeddings naively for long documents; truncation silently drops tail content.

### Multimodal and cross-modal spaces

CLIP-style joint image-text space enables cross-modal retrieval; alignment quality varies by domain/language; modality gap persists (image/text vectors occupy separate regions).

**Product implication.** Evaluate cross-modal recall on your domain, not benchmark headlines.

**Watch out.** Assuming joint space means interchangeable vectors for all downstream tasks.

### Embedding evaluation

Intrinsic: analogy, neighbour inspection. Extrinsic: retrieval NDCG/recall, clustering quality, downstream classifier lift. Benchmarks (MTEB) guide shortlist; your judged set decides.

**Product implication.** Build small judged query set early; it is reusable across model versions.

**Watch out.** Selecting embedding model by leaderboard without domain/language evaluation.

## 4. Worked numerical example

Vectors u=(1,2,2), v=(2,1,2). Corpus 10M documents, d=768, float32. Random-pair mean cosine 0.72, relevant-pair mean 0.85.

1. Dot $u^\\top v=2+2+4=8$; norms $\\|u\\|=3$, $\\|v\\|=3$; cosine $=8/9=0.889$. Euclidean distance $\\sqrt{(1)^2+(1)^2+0}=1.414$. Check: $2-2\\cos$ for normalised $=0.222$, sqrt $=0.471$; unnormalised distance differs — metric choice matters.
2. Storage: $10^7\\times768\\times4$ bytes $=30.7$ GB raw vectors; int8 quantisation → 7.7 GB, binary → 0.96 GB with recall trade-off. ANN index overhead additional.
3. Anisotropy: random cosine 0.72 vs relevant 0.85 — threshold 0.8 separates means but distributions overlap; absolute threshold fragile across domains. Rank-based retrieval + re-ranking safer than fixed cutoff.
4. Dimension cut 768→256 (Matryoshka prefix): storage 10.2 GB; measure recall@10 drop on judged set; often small loss, large cost saving.

**Interpretation.** Embedding decisions are geometry + cost + evaluation. Similarity numbers without distribution context and judged relevance are numerology.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
import numpy as np
def cosine(u, v):
    return float(u @ v / (np.linalg.norm(u) * np.linalg.norm(v)))
u = np.array([1.,2,2]); v = np.array([2.,1,2])
print(round(cosine(u,v),3))                    # 0.889
# Normalise corpus once; dot product then equals cosine.
E = E / np.linalg.norm(E, axis=1, keepdims=True)
sims = E @ (q / np.linalg.norm(q))             # query similarities
topk = np.argsort(-sims)[:10]
# Production: ANN index (HNSW/IVF) instead of brute force;
# measure recall@k of ANN vs exact on judged queries.
# Inspect random-pair cosine distribution for anisotropy.
```

- Normalise consistently for query and corpus; mixing normalised/unnormalised breaks metric semantics.
- ANN recall@k vs exact search is engineering quality gate; embedding quality judged separately.
- Version index with model version; never mix vectors from different models in one index.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Metric | Magnitude role | Use when | Trap |
|---|---|---|---|
| Cosine | Ignored | Text/semantic similarity | Anisotropy inflates absolute values |
| Dot product | Rewarded | Recommenders, popularity-aware | Popular items dominate neighbours |
| Euclidean | Penalised difference | Clustering, spatial embeddings | Scale sensitivity, curse of dimensionality |
| Manhattan | L1 difference | Sparse/robust settings | Rarely trained objective |

Match metric to training objective and semantics, evaluate neighbours against judgments, and budget storage/latency from dimension arithmetic. Geometry is a tool; relevance evidence is the product.

### Diagnostics checklist

Before trusting any result on embedding geometry and similarity, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Cross-model vector comparison.** Vectors from different models/versions in one index. Re-embed and dual-index on migration.

**Absolute threshold copying.** Cosine cutoff from blog/other domain. Calibrate on your distributions/judgments.

**Negation blindness.** 'Not eligible' near 'eligible'. Hybrid lexical+embedding retrieval, re-ranking, tests for negation/numbers.

**Truncation silence.** Long documents clipped to model context; tail content unsearchable. Chunking strategy (lesson 0132).

**Hub domination.** Few generic items neighbour everything. Inspect neighbour frequency, dedup/re-rank.

## 8. PM decisions, metrics and launch judgment

- Build judged query/relevance set for embedding evaluation; reuse across versions.
- Budget storage/latency from N×d arithmetic; consider quantisation/Matryoshka.
- Plan model-version migration: re-embedding cost, dual index, threshold recalibration.
- Inspect neighbours qualitatively by segment/language before launch.
- Hybrid retrieval (lexical+embedding) where exact terms/negation/numbers matter.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present embedding geometry and similarity as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Cosine vs dot product?**

Cosine angle only; dot includes norms. Normalised vectors: identical ranking. Choose by whether magnitude carries meaning (popularity) and training objective.

**Q2. Why random pairs cosine 0.7?**

Anisotropy: embeddings occupy narrow cone. Absolute thresholds meaningless; use relative ranking, centering, calibrated cutoffs.

**Q3. Higher dimension always better?**

Capacity up, cost/latency/noise up, diminishing returns. Matryoshka/quantisation trade-offs evaluated by recall@k per rupee.

**Q4. Embeddings from two models comparable?**

No — different spaces/objectives. Re-embed corpus, migrate index, recalibrate thresholds.

**Q5. Evaluate embedding model for search?**

Judged queries: recall@k, NDCG, segment/language slices, neighbour inspection, downstream task success. Benchmarks shortlist only.

## 10. Practice problems with solutions

**Problem 1.** u=(3,4), v=(4,3): cosine?

**Solution.** Dot24, norms5,5 →24/25=0.96.

**Problem 2.** 1M vectors d=384 float32 storage?

**Solution.** 1e6×384×4=1.54 GB.

**Problem 3.** Unit vectors cosine 0.5: Euclidean distance?

**Solution.** sqrt(2−1)=1.

**Problem 4.** Random cosine mean 0.8, threshold 0.75 for dedup: problem?

**Solution.** Most random pairs pass; threshold below anisotropy baseline. Calibrate distribution.

**Problem 5.** Dot ranking favours popular items: fix if unwanted?

**Solution.** Cosine/normalise, popularity debiasing, re-ranking constraints.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Cosine | Angle, magnitude-invariant |
| Normalised | Dot = cosine; Euclid²=2−2cos |
| Storage | N×d×bytes; quantise/Matryoshka |
| Anisotropy | Random cosine high; thresholds calibrate |
| Evaluation | Judged recall@k/NDCG, neighbour inspection |
| Versioning | Never mix models in one index |

## 12. Mastery check

You have mastered embedding geometry and similarity when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Mikolov et al., Word2Vec (2013): [https://arxiv.org/abs/1301.3781](https://arxiv.org/abs/1301.3781)
- Reimers & Gurevych, Sentence-BERT (2019): [https://arxiv.org/abs/1908.10084](https://arxiv.org/abs/1908.10084)
- Muennighoff et al., MTEB Benchmark (2023): [https://arxiv.org/abs/2210.07316](https://arxiv.org/abs/2210.07316)
- Ethayarajh, How Contextual are Contextualized Representations? (2019): [https://arxiv.org/abs/1909.00512](https://arxiv.org/abs/1909.00512)
