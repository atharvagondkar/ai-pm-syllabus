---
title: Unsupervised & Self-Supervised Learning — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 82.2
---

# Unsupervised & Self-Supervised Learning — Complete Deep Dive

Unsupervised learning finds structure without labels: clusters, components, anomalies, densities. Self-supervised learning manufactures labels from the data itself — predict the masked word, the next token, the rotated image, the other view of the same photo — and in doing so created modern foundation models. For a PM, these methods matter wherever labels are expensive, delayed or undefined: segmenting users, detecting novel fraud, compressing documents into embeddings, pretraining on your own corpus. Their shared trap is evaluation: with no ground truth, 'the clusters look nice' is not evidence. This lesson derives the core objectives (k-means, PCA, mixture models, contrastive and masked prediction), works the numbers, and shows how to validate structure by downstream value rather than aesthetics.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Supervised learning is studying with an answer key; unsupervised learning is being handed a library and asked to organise it. Many organisations are defensible — by topic, author, era — so the objective function *is* the definition of structure. Self-supervised learning adds a clever exam: hide part of the data and predict it. To predict a masked word you must learn grammar, facts and reasoning patterns; to match two views of one image you must learn invariance. The representation learned for the pretext task transfers to real tasks. PM translation: unsupervised methods propose hypotheses about structure; only downstream decisions validate them.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Unlabelled data to Find structure to Represent / cluster to Validate downstream" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Unlabelled data</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Find structure</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Represent /</tspan><tspan x="395" dy="16">cluster</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Validate</tspan><tspan x="550" dy="16">downstream</tspan></text>
</svg>

*Figure 1: The working flow for unsupervised and self-supervised learning — Unlabelled data → Find structure → Represent / cluster → Validate downstream. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\min_{\{\mu_k\},\,c_i} \sum_{i=1}^{n} \|x_i - \mu_{c_i}\|^2$$

k-means objective: assign each point to a cluster centre $\mu_k$, minimise within-cluster squared distance. Alternating assignment and mean-update decreases the objective monotonically but can land in local optima — hence multiple restarts (k-means++ seeding).

$$\max_{w:\|w\|=1} \mathrm{Var}(Xw) = w^\top \Sigma w \;\Rightarrow\; \Sigma w = \lambda w$$

PCA: the direction of maximum variance is the top eigenvector of covariance $\Sigma$; eigenvalue $\lambda$ is variance explained. Derivation via Lagrange multipliers. PCA is optimal linear compression in squared-error sense — and blind to class relevance.

$$p(x) = \sum_{k=1}^{K} \pi_k \, \mathcal{N}(x \mid \mu_k, \Sigma_k), \qquad \sum_k \pi_k = 1$$

Gaussian mixture: soft clustering with probabilities. EM alternates responsibilities (E-step) and parameter updates (M-step), increasing likelihood each iteration. Soft assignments suit overlapping segments better than hard k-means labels.

$$\mathcal{L}_{\text{InfoNCE}} = -\log \frac{\exp(\mathrm{sim}(z_i, z_i^+)/\tau)}{\sum_j \exp(\mathrm{sim}(z_i, z_j)/\tau)}$$

Contrastive learning: pull positive pairs together, push negatives apart, temperature $\tau$ controls sharpness. This objective built modern image/text embeddings (SimCLR, CLIP).

$$\mathcal{L}_{\text{masked}} = -\sum_{t \in \mathcal{M}} \log p_\theta(x_t \mid x_{\setminus \mathcal{M}})$$

Masked prediction (BERT-style): reconstruct hidden tokens from context. Next-token prediction is the causal cousin. Both turn unlabelled corpora into supervision at scale.

### Derivation / step-by-step reasoning

1. k-means: fix centres, optimal assignment is nearest centre; fix assignments, optimal centre is the mean (set gradient of squared distance to zero). Alternate until convergence.
2. PCA: maximise $w^\\top\\Sigma w$ subject to $\\|w\\|=1$; Lagrange condition gives eigenvector equation; sort by eigenvalue for components.
3. Mixtures: likelihood is intractable to maximise directly due to latent assignments; EM lower-bounds it and monotonically improves it.
4. Contrastive: InfoNCE lower-bounds mutual information between views; minimising it maximises shared information while discarding view-specific noise.
5. Evaluation derivation: no labels means no accuracy; validate by stability (bootstrap clusters), held-out likelihood, or downstream task lift — in increasing order of persuasiveness.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Clustering (k-means, hierarchical, DBSCAN)

K-means assumes spherical, similar-sized clusters and needs $K$ chosen; hierarchical clustering shows nested structure; DBSCAN finds density shapes and labels noise as outliers. Scaling features changes clusters entirely — distance is a modelling choice, not a fact.

**Product implication.** Use clusters for hypothesis generation and operations (segment playbooks), then A/B test segment-specific treatment. A segment that changes no decision is decoration.

**Watch out.** Reifying clusters: naming them ('power users') and forgetting boundaries are artefacts of scaling and $K$. Report stability and overlap.

### Dimensionality reduction (PCA, UMAP, autoencoders)

PCA is linear, interpretable, variance-based. UMAP/t-SNE preserve local neighbourhoods for visualisation but distort global distances — gaps and cluster sizes in t-SNE plots are not quantitative. Autoencoders learn nonlinear compression; reconstruction error doubles as anomaly score.

**Product implication.** Use PCA for compression/denoising with variance-explained reporting; UMAP for exploration only, never as evidence of segment separation.

**Watch out.** Presenting t-SNE plots to executives as proof of segments. The plot will show clusters even in noise with wrong perplexity.

### Density and anomaly detection

Model normal behaviour (mixture, isolation forest, autoencoder) and flag low-likelihood points. Novel fraud, equipment failure and data-quality breaks live here because labelled examples of 'new bad' do not exist yet.

**Product implication.** Pair anomaly scores with investigation capacity and feedback labels; today's anomalies become tomorrow's supervised training set.

**Watch out.** Alert floods: anomaly rate is a threshold choice. Tune to analyst capacity and measure precision of investigations.

### Self-supervised pretraining

Masked/next-token/contrastive objectives on unlabelled data learn representations that transfer. This is why a model pretrained on public text plus your documents beats training from scratch on your small labelled set. Domain-adaptive pretraining on proprietary corpora is a real, if modest, moat ingredient.

**Product implication.** Ask vendors what data the representation was pretrained on and whether your domain distribution matches; mismatch predicts downstream disappointment.

**Watch out.** Assuming representations are neutral: they encode biases and spurious correlations of the pretraining corpus.

### Semi-supervised and weak supervision

Combine few labels with much unlabelled data: pseudo-labelling, consistency regularisation, label propagation; or many noisy labelling functions (rules, heuristics) combined probabilistically (Snorkel-style). Often the best ROI when expert labels cost USD 5–50 each.

**Product implication.** Price labels: if 2,000 gold labels plus weak supervision reach 95% of 50,000-label quality, spend the savings on evaluation.

**Watch out.** Pseudo-label confirmation bias: model teaches itself its own errors with growing confidence.

### Choosing K and validating structure

Elbow, silhouette, BIC, gap statistic — all heuristics. The decisive test is downstream: do clusters predict churn, respond differently to treatment, or compress operations? Stability under bootstrap/resampling separates structure from noise.

**Product implication.** Pre-register the downstream decision clusters must improve, and the metric, before clustering.

**Watch out.** Tuning $K$ until clusters match the org chart, then calling it discovery.

## 4. Worked numerical example

K-means by hand: points $(0,0),(0,2),(8,8),(10,8)$, $K=2$, initial centres $\mu_1=(0,0)$, $\mu_2=(10,8)$.

1. Assign: $(0,0)\\to\\mu_1$ (d=0), $(0,2)\\to\\mu_1$ (d=2 vs 11.7), $(8,8)\\to\\mu_2$ (d=2), $(10,8)\\to\\mu_2$ (d=0).
2. Update: $\mu_1=(0,1)$, $\mu_2=(9,8)$. Objective $=1+1+1+1=4$.
3. Reassign: no point switches; converged. Within-cluster SSE fell from initial $0+4+4+0=8$ to $4$.
4. PCA check: if covariance eigenvalues are $\\lambda_1=9, \\lambda_2=1$, PC1 explains $9/10=90\\%$ of variance; compressing 2D→1D keeps 90% of variance but may discard the discriminative direction entirely.

**Interpretation.** Both methods optimise exactly what their objective says — compactness, variance — which may or may not be business structure. State the objective in the product review and defend its alignment.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
from sklearn.cluster import KMeans
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import silhouette_score

Xs = StandardScaler().fit_transform(X)          # scaling IS a modelling choice
for k in range(2, 9):
    km = KMeans(n_clusters=k, n_init=10, random_state=42).fit(Xs)
    print(k, "inertia", round(km.inertia_,1),
          "silhouette", round(silhouette_score(Xs, km.labels_),3))
pca = PCA().fit(Xs)
print("variance explained:", pca.explained_variance_ratio_.round(3))
# Validate downstream: do clusters differ on a held-out outcome?
```

- StandardScaler before k-means: unscaled features with large units dominate distance. Document the scaling as a product decision.
- Silhouette and inertia guide $K$; downstream lift decides. Always check cluster stability across seeds and bootstraps.
- For embeddings, contrastive/masked pretraining replaces manual features — evaluate by retrieval/downstream tasks, not loss alone.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Method | Structure found | Key assumption | Validate by |
|---|---|---|---|
| K-means | Compact clusters | Spherical, similar size | Stability + downstream lift |
| GMM | Soft overlapping clusters | Gaussian components | Held-out likelihood, BIC |
| PCA | Variance directions | Linear, variance = signal | Variance explained, reconstruction |
| DBSCAN / isolation | Density / anomalies | Normal = dense/typical | Investigation precision |
| Contrastive / masked | Transferable representations | Views share semantics | Downstream task performance |

Choose by the decision the structure must support: segmentation for treatment, compression for cost, anomaly scores for investigation queues, representations for downstream models. Method-first selection produces beautiful artefacts nobody uses.

### Diagnostics checklist

Before trusting any result on unsupervised and self-supervised learning, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Cluster reification.** Treating algorithmic partitions as natural kinds; budgets and roadmaps then defend artefacts.

**Visualisation as evidence.** t-SNE/UMAP gaps quoted quantitatively. They are exploration aids with distorted geometry.

**Scaling blindness.** Clusters driven by whichever feature has biggest units. Scaling choices must be explicit and justified.

**Anomaly alert floods.** Threshold set by model default, not analyst capacity; queue drowns, real anomalies ignored.

**Representation bias import.** Pretrained embeddings encode corpus biases; downstream fairness must be measured, not assumed.

## 8. PM decisions, metrics and launch judgment

- Define the downstream decision and metric before unsupervised exploration; time-box exploration.
- Budget labelling for validation even when training is unlabelled — you still need ground truth to know it works.
- Report stability (bootstrap/seed) alongside any segment claim.
- Convert anomalies into labels via investigation feedback; close the loop to supervised models.
- For pretraining, audit corpus provenance, licensing and PII before training, not after.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present unsupervised and self-supervised learning as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. How do you choose K?**

Heuristics (elbow, silhouette, BIC) narrow candidates; downstream value and stability decide. If no $K$ changes a decision, clustering is not earning its keep.

**Q2. PCA vs feature selection?**

PCA creates new uncorrelated components maximising variance, losing interpretability; selection keeps original features. Choose PCA for compression/denoising, selection for explanation/regulation.

**Q3. Why does self-supervised learning work?**

Pretext tasks (mask, contrast, predict next) force learning of structure — syntax, semantics, invariances — that transfers. Scale of unlabelled data substitutes for labels.

**Q4. Clusters look great but churn prediction doesn't improve. Ship segments?**

No — structure without downstream consequence is decoration. Investigate whether features, scaling or $K$ are wrong, or whether segments need treatment-response validation via experiment.

**Q5. Unsupervised anomaly vs supervised fraud model?**

Supervised catches known patterns precisely; anomaly catches novel patterns noisily. Layer them: supervised for precision, anomaly for discovery, feedback converts discoveries into labels.

## 10. Practice problems with solutions

**Problem 1.** Points (0,0),(2,0),(9,0),(11,0), K=2, centres 0 and 11. One k-means iteration?

**Solution.** Assign 0,2→c1; 9,11→c2. New centres 1 and 10. SSE=1+1+1+1=4.

**Problem 2.** Eigenvalues 16,4,1,1. Variance explained by top 2 PCs?

**Solution.** (16+4)/22=90.9%.

**Problem 3.** Silhouette near 0 means?

**Solution.** Points are as close to neighbouring clusters as their own — weak/no structure at this $K$ or scaling.

**Problem 4.** Why can PCA hurt classification?

**Solution.** Low-variance directions can be the discriminative ones; variance is not relevance. Supervised reduction (LDA) or keeping components by downstream validation helps.

**Problem 5.** Pseudo-labelling risk and mitigation?

**Solution.** Confirmation bias. Mitigate with confidence thresholds, gold validation set never pseudo-labelled, and periodic human audit.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| K-means | Minimise within-cluster SSE; scale first |
| PCA | Top eigenvectors of covariance; variance explained |
| GMM/EM | Soft clusters; monotone likelihood |
| Contrastive | Pull positives, push negatives (InfoNCE) |
| Masked LM | Predict hidden tokens from context |
| Validation | Stability + downstream lift, not aesthetics |

## 12. Mastery check

You have mastered unsupervised and self-supervised learning when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Hastie et al., Elements of Statistical Learning, ch. 14: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- scikit-learn clustering guide: [https://scikit-learn.org/stable/modules/clustering.html](https://scikit-learn.org/stable/modules/clustering.html)
- Chen et al., SimCLR (2020): [https://arxiv.org/abs/2002.05709](https://arxiv.org/abs/2002.05709)
- Devlin et al., BERT (2019): [https://arxiv.org/abs/1810.04805](https://arxiv.org/abs/1810.04805)
