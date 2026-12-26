---
title: Learning Embeddings — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 90.2
---

# Learning Embeddings — Complete Deep Dive

Embeddings are learned by optimising an objective that pulls related things together and pushes unrelated apart: word2vec predicts context, matrix factorisation reconstructs interactions, contrastive learning matches views, sentence encoders align paraphrases, LLM embeddings distill contextual representations. Understanding the objective predicts the geometry's strengths, biases and failure modes — and the data needed to train or fine-tune embeddings for your domain. This lesson derives skip-gram/negative sampling, matrix factorisation, InfoNCE contrastive loss, hard-negative mining, fine-tuning vs off-the-shelf selection, and embedding lifecycle governance. Companion lesson 0090a covered geometry; lesson 0098 traces word-to-contextual evolution.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Tell me your neighbours and I'll tell you your meaning — distributional hypothesis. Learning algorithms operationalise 'neighbours': words in same context, items bought by same users, paraphrase pairs, image-caption pairs. Negative examples define contrast: random negatives teach coarse separation, hard negatives (near but wrong) teach fine distinctions that retrieval actually needs. Fine-tuning embeddings on domain pairs (query–relevant document, ticket–resolution) often beats larger generic models. The PM lever is pair data: what counts as related in your product, mined from logs, judgments and workflows.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Pairs / context to Contrastive or predictive loss to Vector space forms to Downstream tasks" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Pairs / context</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Contrastive or</tspan><tspan x="240" dy="16">predictive loss</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Vector space</tspan><tspan x="395" dy="16">forms</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Downstream tasks</tspan></text>
</svg>

*Figure 1: The working flow for learning embeddings — Pairs / context → Contrastive or predictive loss → Vector space forms → Downstream tasks. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\mathcal{L}_{\text{SGNS}}=-\log\sigma(u_w^\top v_c)-\sum_{k=1}^{K}\log\sigma(-u_w^\top v_{n_k})$$

Skip-gram negative sampling: pull word–context pairs together, push random negatives apart. Equivalent to factorising shifted PMI matrix — geometry encodes co-occurrence statistics.

$$\min_{U,V}\sum_{(i,j)\in\Omega}(r_{ij}-u_i^\top v_j)^2+\lambda(\|U\|^2+\|V\|^2)$$

Matrix factorisation for recommenders: user/item embeddings reconstruct observed ratings/interactions; implicit-feedback variants weight confidence. Cold items/users have no vector — content hybrid needed.

$$\mathcal{L}_{\text{InfoNCE}}=-\log\frac{\exp(\mathrm{sim}(z,z^+)/\tau)}{\sum_j\exp(\mathrm{sim}(z,z_j)/\tau)}$$

Contrastive loss with temperature $\\tau$: positive pair vs in-batch negatives. Small $\\tau$ sharpens focus on hard negatives; batch size/negative quality drive representation quality.

$$P(\text{relevant}\mid q,d)=\sigma(u_q^\top v_d + b)$$

Dual-encoder retrieval training: query/document towers, dot-product scoring, binary/cross-entropy or contrastive loss with mined hard negatives from BM25/previous model.

$$\text{Triplet: } \max(0,\ d(a,p)-d(a,n)+m)$$

Triplet loss with margin $m$: anchor closer to positive than negative by margin. Face recognition, metric learning; mining strategy (semi-hard) determines success.

### Derivation / step-by-step reasoning

1. SGNS derivation: logistic classification of real vs noise pairs; optimum $u_w^\\top v_c=\\text{PMI}(w,c)-\\log K$ — embeddings factorise pointwise mutual information.
2. MF alternating least squares: fix items solve users (ridge regression), fix users solve items; SGD variant for implicit feedback (ALS-WR).
3. InfoNCE as mutual-information lower bound / N-way classification; gradient weights negatives by softmax probability — hard negatives dominate automatically.
4. Hard-negative mining loop: retrieve with current model/BM25, label non-relevant top results as negatives, retrain — iterative sharpening, watch false negatives.
5. Fine-tuning: start pretrained encoder, train on domain pairs with low LR, validate on judged set, guard catastrophic forgetting of general semantics.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Objective defines similarity

Co-occurrence, interaction, paraphrase, caption, click — each yields different neighbours. Selecting/training embeddings starts from product definition of relatedness.

**Product implication.** Write relatedness definition with positive/negative examples before model selection.

**Watch out.** Generic semantic embeddings for behavioural similarity task (fraud rings, churn cohorts) — wrong objective.

### Negative sampling and hard negatives

Random negatives too easy after initial training; hard negatives (lexically similar, retrieved but irrelevant) teach precision. False negatives (unlabelled relevant) poison training — filter with judgments/cross-encoders.

**Product implication.** Mine hard negatives from production retrieval failures; audit false-negative rate.

**Watch out.** Training only on random negatives; model fails exactly on confusable cases users hit.

### Off-the-shelf vs fine-tune vs train

Pretrained encoders strong general semantics; fine-tuning on domain pairs adapts vocabulary/relatedness; training from scratch needs massive pair data. Cost/quality/latency/licence/data-residency trade-offs.

**Product implication.** Baseline pretrained, measure judged-set gap, fine-tune if gap valuable; keep evaluation set untouched by training pairs.

**Watch out.** Fine-tuning on evaluation queries (leakage) then reporting inflated retrieval scores.

### Pair data as product asset

Query–click, ticket–resolution, product–co-purchase, document–citation pairs mined from logs with debiasing (position, popularity). Pair quality > quantity past point.

**Product implication.** Instrument logging to create future pair data: impressions, positions, outcomes.

**Watch out.** Click pairs without position debiasing teach popularity, not relevance.

### Bias and fairness in embeddings

Word embeddings encode gender/occupation stereotypes; user embeddings encode protected-attribute proxies. Downstream decisions inherit bias; debiasing methods partial.

**Product implication.** Audit neighbour/association bias relevant to use case; fairness evaluation downstream.

**Watch out.** Assuming embeddings neutral because unsupervised.

### Lifecycle and drift

Language, catalogue, behaviour drift; embedding model updates require re-embedding, index rebuild, threshold recalibration, regression evaluation. Dual-index migration avoids downtime.

**Product implication.** Version embeddings+index together; regression judged set gates updates.

**Watch out.** Silent vendor embedding model change shifting retrieval quality unnoticed.

## 4. Worked numerical example

Dual-encoder fine-tune: 50,000 query–document positive pairs, in-batch negatives batch 128, temperature 0.05. Similarities: positive cosine 0.80, hardest negative 0.75, typical negative 0.20.

1. Logits sim/τ: positive 16, hard negative 15, typical 4. Softmax denominator dominated by positive+hard negative: $e^{16}$ vs $e^{15}$ ratio e≈2.72; loss $\\approx-\\log(2.72/3.72)=0.313$. Gradient focuses on separating hard negative — desired.
2. Temperature 0.5 instead: logits 1.6, 1.5, 0.4; softmax softer, loss higher, gradient spread across easy negatives — less fine discrimination.
3. Batch 128 gives 127 in-batch negatives per query free; hard-negative mining adds retrieved-but-irrelevant documents batch may miss.
4. Evaluation: judged 500 queries recall@10 pretrained 0.62 → fine-tuned 0.74; check segment/language slices and general-query regression before shipping; re-embed corpus cost priced.

**Interpretation.** Embedding quality is pair data + negative mining + temperature/batch + honest judged evaluation. Architecture name matters less.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# Sentence-transformer style fine-tuning sketch (conceptual API)
from sentence_transformers import SentenceTransformer, InputExample, losses
from torch.utils.data import DataLoader
model = SentenceTransformer("base-encoder")  # pretrained baseline first
examples = [InputExample(texts=[q, d_pos]) for q, d_pos in pairs]
loader = DataLoader(examples, batch_size=128, shuffle=True)
loss = losses.MultipleNegativesRankingLoss(model)  # in-batch negatives, InfoNCE-like
model.fit(train_objectives=[(loader, loss)], epochs=2, warmup_steps=100)
# Evaluate on held-out judged queries: recall@10, NDCG, slices.
# Hard negatives: add InputExample(texts=[q, d_pos, d_hard_neg]) variant.
```

- Held-out judged queries never in training pairs; near-duplicate queries across split leak.
- In-batch negatives assume other positives irrelevant — false negatives in batch hurt; dedup/filter.
- Track embedding version, training pair provenance, evaluation regression suite together.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Method | Pairs | Similarity learned | Use |
|---|---|---|---|
| Word2vec/GloVe | Word–context | Distributional semantics | Static word features |
| Matrix factorisation | User–item interactions | Behavioural taste | Recommenders |
| Contrastive (SimCLR/CLIP) | Views / image–caption | Invariance / cross-modal | Vision, multimodal retrieval |
| Dual encoder | Query–document | Relevance | Semantic search, RAG |
| Triplet/metric | Anchor-pos-neg | Fine-grained identity | Face, dedup, verification |

Choose objective matching product relatedness, invest in pair data and hard negatives, baseline pretrained before fine-tuning, and govern versions. Embeddings are data products, not just models.

### Diagnostics checklist

Before trusting any result on learning embeddings, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Wrong objective similarity.** Semantic neighbours for behavioural task. Define relatedness first.

**Easy negatives only.** Fails on confusable cases. Hard-negative mining loop.

**False negatives poison.** Unlabelled relevant as negatives. Audit/filter mined negatives.

**Evaluation leakage.** Training pairs overlap judged queries. Split by query/intent, dedup.

**Bias import.** Stereotypes/proxies in vectors. Audit downstream impact.

## 8. PM decisions, metrics and launch judgment

- Define relatedness with examples; fund pair-data logging/mining.
- Baseline pretrained on judged set before fine-tune investment.
- Gate embedding updates with regression judged set + slices.
- Price re-embedding/index migration into model-change decisions.
- Audit bias relevant to downstream decision.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present learning embeddings as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Why hard negatives matter?**

Random negatives teach coarse separation; retrieval errors are near-miss confusables. Hard negatives focus gradient on decision boundary that matters.

**Q2. Temperature role in InfoNCE?**

Scales logits: low τ sharpens softmax, emphasises hardest negatives, risk instability/false-negative punishment. Tune on validation.

**Q3. Fine-tune vs bigger pretrained model?**

Domain relatedness gap often closed cheaper by fine-tuning on pairs; bigger model helps general semantics. Measure both on judged set per cost/latency.

**Q4. Matrix factorisation cold start?**

New user/item no interactions → no vector. Content features, popularity fallback, onboarding signals hybrid.

**Q5. SGNS geometry meaning?**

Factorises shifted PMI co-occurrence matrix; neighbours share contexts, hence distributional semantics.

## 10. Practice problems with solutions

**Problem 1.** Positive sim 0.9, negative 0.9, τ=0.1: loss contribution intuition?

**Solution.** Logits equal; softmax ~0.5 vs that negative; loss at least log2≈0.693 from pair — model cannot distinguish, hard case.

**Problem 2.** Batch 256 in-batch negatives per query?

**Solution.** 255.

**Problem 3.** PMI(w,c)=2, K=5 negatives: optimal dot approx?

**Solution.** 2−log5=2−1.61=0.39.

**Problem 4.** Fine-tune recall@10 0.62→0.74 on 500 judged queries: caution?

**Solution.** CI approx ±2–4 points; check slices, leakage, general regression before shipping.

**Problem 5.** Click pairs biased by position: mitigation?

**Solution.** Propensity weighting, position-aware training, judged pairs supplement.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| SGNS | Factorises PMI−logK |
| MF | Reconstruct interactions, cold-start gap |
| InfoNCE | Positive vs negatives, temperature sharpens |
| Hard negatives | Retrieved-but-irrelevant teach precision |
| Pair data | Relatedness definition made data |
| Lifecycle | Version + re-embed + regression gate |

## 12. Mastery check

You have mastered learning embeddings when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Mikolov et al., Distributed Representations of Words (2013): [https://arxiv.org/abs/1301.3781](https://arxiv.org/abs/1301.3781)
- Levy & Goldberg, Neural Word Embedding as PMI Factorisation (2014): [https://papers.nips.cc/paper/2014/hash/feab5aa9d31f4f845c211463a4f5a185-Abstract.html](https://papers.nips.cc/paper/2014/hash/feab5aa9d31f4f845c211463a4f5a185-Abstract.html)
- Chen et al., SimCLR (2020): [https://arxiv.org/abs/2002.05709](https://arxiv.org/abs/2002.05709)
- Karpukhin et al., Dense Passage Retrieval (2020): [https://arxiv.org/abs/2004.04906](https://arxiv.org/abs/2004.04906)
