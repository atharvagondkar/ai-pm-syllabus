---
title: Decision Trees — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 89.3
---

# Decision Trees — Complete Deep Dive

> B1. AI/ML foundations [P0/L2] — the model underneath random forests, XGBoost and LightGBM. Master the single tree and the ensembles stop being magic.

## 1. Definition

A **decision tree** is a supervised model that predicts by asking a sequence of yes/no questions about features — *"Is amount > ₹50,000?"*, *"Is the device new?"* — and following the answers down to a **leaf**, which stores the prediction. Internal nodes are tests, branches are outcomes, leaves are predictions. For classification a leaf predicts a class (and, usefully, a class proportion you can treat as a crude probability); for regression a leaf predicts a number, usually the mean of the training targets that landed there.

The dominant modern algorithm is **CART** (Classification and Regression Trees), from Breiman, Friedman, Olshen and Stone's 1984 book of that name. CART always makes **binary** splits (one feature, one threshold, two children), chooses each split greedily to maximise purity gain, grows a large tree, and then **prunes** it back using cost-complexity. Scikit-learn's `DecisionTreeClassifier` and `DecisionTreeRegressor` are optimised CART implementations; XGBoost, LightGBM and CatBoost are ensembles of CART-like trees. The older ID3 and C4.5 algorithms (Quinlan) allowed multi-way splits on categorical features and used entropy/information gain; they matter mainly as interview vocabulary and as the origin of the entropy criterion.

Three properties explain why trees dominate tabular business ML. First, they model **interactions and non-linearity automatically**: "high amount *and* new device *and* foreign IP" is just a path, no manual feature crossing required. Second, they are **scale-invariant**: a split at amount > 50,000 does not care whether amount is in rupees or lakhs, so no normalisation, and monotone transforms of a feature change nothing. Third, a shallow tree is **human-readable** — it is literally a flowchart a risk manager can audit line by line. The price is variance: a single deep tree is unstable, its probabilities are crude, and its decision boundary is a staircase of axis-aligned cuts.

## 2. Intuition: recursive partitioning

Think of the feature space as a rectangle and each split as drawing one straight, axis-aligned line across a region, cutting it into two smaller rectangles. Recurse inside each rectangle. The final leaves tile the space with boxes, and every point in a box gets the same prediction — a **piecewise-constant** function. Learning is therefore a search problem: at each node, try candidate splits (every feature, every sensible threshold), score each by how much it purifies the children, keep the best, and repeat.

Two consequences follow immediately. A tree can approximate almost any boundary given enough depth, but a diagonal boundary ("amount + 2 × velocity > X") needs many staircase steps, where logistic regression needs one line. And because the search is **greedy** — best split now, never revisited — CART does not find the globally optimal tree (that problem is NP-hard in general); it finds a good tree fast. Greediness also means an early split that looks weak alone but enables a powerful second split (the classic XOR pattern) can be missed entirely.

## 3. The CART algorithm, step by step

1. **Start** with all training rows at the root. If a stopping rule fires (pure node, too few rows, max depth reached), make it a leaf.
2. **Enumerate candidate splits.** For a numeric feature with sorted unique values $v_1 < v_2 < \dots < v_m$, candidate thresholds are midpoints $(v_i + v_{i+1})/2$. For a categorical feature, CART considers subsets of categories (in practice often handled by encoding; see §9).
3. **Score each split** by weighted child impurity (§4) and keep the split with the largest impurity decrease, subject to constraints such as minimum leaf size.
4. **Recurse** on each child independently.
5. **Prune** the grown tree back with cost-complexity pruning, choosing the size by cross-validation (§7).
6. **Predict** by walking a new row from root to leaf and returning the leaf's class proportion or mean.

Training cost is roughly $O(d \cdot n \log n)$ per level for $d$ features and $n$ rows if features are pre-sorted; prediction is $O(\text{depth})$, which is why trees serve in microseconds and fit in a few kilobytes when shallow.

## 4. Impurity: Gini, entropy, information gain

A node is **pure** if all its rows share one class. Impurity measures how mixed it is. Let $p_k$ be the proportion of class $k$ in a node with $K$ classes.

**Gini impurity** — the probability that two rows drawn at random from the node (with replacement) have different labels:

$$G = 1 - \sum_{k=1}^{K} p_k^2$$

For binary problems with positive rate $p$: $G = 2p(1-p)$, which is 0 at $p \in \{0,1\}$ and maximal at 0.5 when $p = 0.5$.

**Entropy** — from information theory, measured in bits when using $\log_2$:

$$H = -\sum_{k=1}^{K} p_k \log_2 p_k$$

Entropy is 0 for a pure node and 1 bit for a 50/50 binary node. (Convention: $0 \log 0 = 0$.)

A split $s$ sends fraction $w_L = n_L/n$ of rows left and $w_R = n_R/n$ right. Its quality is the **weighted child impurity**; the improvement over the parent is the **impurity decrease**, called **information gain** when the impurity is entropy:

$$\Delta I(s) = I(\text{parent}) - \left( w_L \, I(\text{left}) + w_R \, I(\text{right}) \right)$$

CART picks the split maximising $\Delta I$. Gini and entropy almost always agree on the chosen split; Gini is slightly cheaper (no logarithms) and is scikit-learn's default. Entropy penalises impure children a little more strongly. In interviews, saying "they rarely differ in practice; I default to Gini and tune depth and leaf size, which matter far more" is the senior answer. Two refinements worth naming: **gain ratio** (C4.5) divides information gain by the entropy of the split itself to penalise splits that fragment data into many tiny pieces — relevant for high-cardinality categoricals — and scikit-learn's `class_weight` / sample weights, which reweight $p_k$ so a rare fraud class counts more in every impurity calculation.

## 5. Worked split calculation (real numbers)

A payments team has 100 labelled transactions: 30 fraud, 70 legitimate. Root positive rate $p = 0.30$.

- Gini: $G = 1 - 0.30^2 - 0.70^2 = 1 - 0.09 - 0.49 = 0.42$.
- Entropy: $H = -0.30\log_2 0.30 - 0.70\log_2 0.70 = 0.521 + 0.360 = 0.881$ bits.

**Candidate split A: amount > ₹50,000.** Left (high amount): 40 rows, 24 fraud, 16 legitimate, so $p_L = 0.60$. Right: 60 rows, 6 fraud, 54 legitimate, $p_R = 0.10$.

- $G_L = 1 - 0.36 - 0.16 = 0.48$; $\quad G_R = 1 - 0.01 - 0.81 = 0.18$.
- Weighted Gini $= 0.4 \times 0.48 + 0.6 \times 0.18 = 0.192 + 0.108 = 0.300$.
- **Gini gain** $= 0.42 - 0.30 = 0.120$.
- Entropy check: $H_L = 0.971$, $H_R = 0.469$; weighted $= 0.4(0.971) + 0.6(0.469) = 0.670$; **information gain** $= 0.881 - 0.670 = 0.212$ bits.

**Candidate split B: device is new.** Left: 50 rows, 20 fraud ($p_L = 0.40$, $G_L = 0.48$). Right: 50 rows, 10 fraud ($p_R = 0.20$, $G_R = 0.32$). Weighted Gini $= 0.5(0.48) + 0.5(0.32) = 0.400$; Gini gain $= 0.020$.

Split A wins by a factor of six on gain, so CART splits the root on amount. Note what the numbers teach: the left child ($p = 0.60$, Gini 0.48) is *more* impure than the parent (0.42) — that is fine, because the right child became much purer and carries more weight. Impurity decrease is about the weighted average, not each child. Recursion continues: the high-amount node might next split on new-device, isolating a small leaf that is 90% fraud — exactly the segment a fraud-ops team wants to block or step up with extra authentication.

<figure style="margin:1.5rem 0;text-align:center">
<svg viewBox="0 0 720 340" width="100%" style="max-width:720px;height:auto;display:block;margin:0 auto" role="img" aria-label="Decision tree diagram: root splits on amount over 50000 rupees, then on new device, ending in fraud-risk leaves">
  <defs>
    <marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"></path>
    </marker>
  </defs>
  <g fill="none" stroke="currentColor" stroke-width="1.5">
    <rect x="250" y="10" width="220" height="52" rx="10"></rect>
    <rect x="70" y="130" width="220" height="52" rx="10"></rect>
    <rect x="430" y="130" width="220" height="52" rx="10"></rect>
    <rect x="10" y="255" width="160" height="62" rx="10"></rect>
    <rect x="200" y="255" width="160" height="62" rx="10"></rect>
    <rect x="470" y="255" width="190" height="62" rx="10"></rect>
    <line x1="320" y1="62" x2="200" y2="124" marker-end="url(#arr)"></line>
    <line x1="400" y1="62" x2="520" y2="124" marker-end="url(#arr)"></line>
    <line x1="140" y1="182" x2="100" y2="249" marker-end="url(#arr)"></line>
    <line x1="220" y1="182" x2="270" y2="249" marker-end="url(#arr)"></line>
    <line x1="540" y1="182" x2="555" y2="249" marker-end="url(#arr)"></line>
  </g>
  <g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle">
    <text x="360" y="32">amount &gt; ₹50,000?</text>
    <text x="360" y="52" font-size="12">n=100 · 30% fraud · Gini 0.42</text>
    <text x="180" y="152">device is new?</text>
    <text x="180" y="172" font-size="12">n=40 · 60% fraud</text>
    <text x="540" y="152">velocity high?</text>
    <text x="540" y="172" font-size="12">n=60 · 10% fraud</text>
    <text x="235" y="100" font-size="13">yes</text>
    <text x="485" y="100" font-size="13">no</text>
    <text x="105" y="222" font-size="13">yes</text>
    <text x="260" y="222" font-size="13">no</text>
    <text x="90" y="282">BLOCK / review</text>
    <text x="90" y="302" font-size="12">leaf: ~90% fraud</text>
    <text x="280" y="282">step-up auth</text>
    <text x="280" y="302" font-size="12">leaf: ~35% fraud</text>
    <text x="565" y="282">allow</text>
    <text x="565" y="302" font-size="12">leaf: ~5% fraud</text>
  </g>
</svg>
<figcaption style="font-size:0.9em;opacity:0.8">Figure 1 — A depth-2 CART tree for the worked example. Each internal node is one feature test; each leaf stores the fraud rate of training rows reaching it, which doubles as a (crude) risk score and maps directly to a product action.</figcaption>
</figure>

## 6. Regression trees: variance reduction

For a numeric target, impurity is **variance** (equivalently, mean squared error around the node mean). With node mean $\bar{y}$, impurity is $\frac{1}{n}\sum_i (y_i - \bar{y})^2$, and CART chooses the split maximising **variance reduction**:

$$\Delta = \text{Var}(\text{parent}) - \left( w_L \text{Var}(\text{left}) + w_R \text{Var}(\text{right}) \right)$$

The leaf predicts the mean of its training targets — the value minimising squared error. (Use the median and absolute-error criterion if outliers dominate, at higher compute cost.)

**Worked example.** Predict delivery time (minutes) for 10 orders: $y = [12, 14, 13, 15,\ 32, 36, 34, 38, 30, 40]$. Parent mean $\bar{y} = 26.4$, parent variance $= 118.44$ (SSE $= 1184.4$). Split on "distance > 8 km": left (near) $[12,14,13,15]$, mean $13.5$, variance $1.25$; right (far) $[32,36,34,38,30,40]$, mean $35.0$, variance $11.67$. Weighted child variance $= 0.4(1.25) + 0.6(11.67) = 0.50 + 7.00 = 7.50$. Variance reduction $= 118.44 - 7.50 = 110.94$, a 94% drop; SSE falls from 1184.4 to 75.0. One split explains almost everything — the signature of a feature that truly drives the target.

Two structural limits follow. A regression tree **cannot extrapolate**: a leaf mean is bounded by training targets, so if amounts or prices drift beyond the training range, predictions saturate at the edge leaf instead of extending a trend — a classic silent failure in forecasting and pricing. And predictions are **step functions**: two nearly identical rows on opposite sides of a threshold get discontinuously different outputs, which users experience as arbitrary jumps ("why did my limit drop ₹20,000 overnight?").

## 7. Stopping rules and pruning

An unconstrained tree grows until every leaf is pure — memorising noise, including mislabelled rows. There are two philosophies for controlling size.

**Pre-pruning (stopping rules)** halts growth early: `max_depth`, `min_samples_split` (don't split a node with fewer rows), `min_samples_leaf` (each child must hold at least this many rows), `min_impurity_decrease` (split only if gain exceeds a threshold), and `max_leaf_nodes`. Simple and fast, but myopic: a split with tiny immediate gain may enable a huge gain one level down, and pre-pruning kills it.

**Post-pruning** grows a full tree, then cuts it back. CART's method is **cost-complexity pruning** (weakest-link pruning). For a tree $T$ with $|T|$ leaves and training error $R(T)$ (impurity-weighted, or misclassification cost), define

$$R_\alpha(T) = R(T) + \alpha \, |T|$$

where $\alpha \ge 0$ is a price per leaf. As $\alpha$ increases from 0, the optimal subtree shrinks in a nested sequence — each step collapses the branch whose removal increases error least per leaf saved. You then pick $\alpha$ (equivalently, tree size) by cross-validation, often with the **1-SE rule**: choose the smallest tree whose CV error is within one standard error of the minimum, favouring simplicity. Scikit-learn exposes this as `ccp_alpha`, with `cost_complexity_pruning_path` returning the candidate alphas. This is the principled answer to "how deep should the tree be?": let held-out data decide, and prefer the simplest tree that is statistically indistinguishable from the best.

## 8. Key hyperparameters and how to set them

| Hyperparameter | Effect | Practical guidance |
|---|---|---|
| `max_depth` | Caps path length / interaction order | 3–5 for an explainable policy tree; 6–10 inside ensembles; `None` only with pruning |
| `min_samples_leaf` | Smooths leaf estimates; main variance knob | 1 memorises; try 5–50, larger for noisy labels or probability use. Leaf rate from 20 rows has ±~11pp standard error at p=0.5 |
| `min_samples_split` | Prevents splitting tiny nodes | Usually redundant given `min_samples_leaf`; set ≈ 2× leaf minimum |
| `max_features` | Random feature subset per split | The random-forest decorrelation knob; `sqrt` for classification |
| `ccp_alpha` | Cost-complexity price per leaf | Select by CV path; 0 = unpruned |
| `criterion` | Gini vs entropy vs log-loss | Rarely matters; Gini default |
| `class_weight` | Reweights impurity for imbalance | `balanced` or cost-based weights when a missed fraud costs 50× a false alarm |
| `splitter` | Best vs random threshold | Random thresholds = ExtraTrees; faster, sometimes better on noisy data |

Tune with cross-validation on a metric that matches the product decision (PR-AUC or cost-weighted loss for fraud, not raw accuracy), and respect time: for fraud and credit, validate on a later time window than training, because random splits leak future behaviour into the past.

## 9. Categorical features and missing values

**Categoricals.** CART conceptually considers all subsets of categories — $2^{k-1}-1$ splits for $k$ categories, feasible only for small $k$ (for binary targets, sorting categories by positive rate and trying $k-1$ splits is provably optimal). In practice: low cardinality → one-hot encoding (each split isolates one category; trees handle this fine, though isolating a *group* of categories takes several splits); high cardinality (merchant ID, device fingerprint) → target/mean encoding computed out-of-fold to avoid leakage, or use CatBoost/LightGBM native categorical handling. Never feed arbitrary integer codes (Mumbai=1, Delhi=2, Pune=3) as numeric — the tree will split on meaningless orderings like "city ≤ 2".

**Missing values.** Classic CART uses **surrogate splits**: at each node, learn backup features that mimic the primary split, and route a row with a missing value using the best available surrogate. Scikit-learn historically required imputation (median/mode, plus a missingness indicator — missingness is often itself predictive, e.g. no bureau record). Modern boosters (XGBoost, LightGBM) learn a default direction per split: rows missing the feature go whichever way reduces loss more, which effectively treats "missing" as informative. As a PM, ask which regime you are in, because a pipeline that silently imputes at serving time differently from training is a top source of train/serve skew.

## 10. Bias–variance behaviour

A depth-1 tree (a **stump**) has high bias, low variance: one question cannot capture interactions. A fully grown tree has near-zero training bias and very high variance: change a few rows and thresholds, structure and leaf values all shift — bootstrap the data and you get visibly different trees. Depth and `min_samples_leaf` slide along this trade-off; pruning picks the sweet spot on held-out data.

This instability is precisely why ensembles exist. **Random forests** average many deep, decorrelated trees (bootstrap rows + random feature subsets) to cancel variance while keeping low bias. **Gradient boosting** adds many shallow trees sequentially, each fitting residuals, with shrinkage — reducing bias step by step while controlling variance via depth, learning rate and early stopping. A single tree is rarely the production answer for accuracy; it is the production answer when the *rules themselves* are the product: eligibility policy, pricing tiers, triage routing, a model a regulator or partner bank must approve line by line. Distilling a boosted model into a shallow tree (train the tree on the booster's predictions) is a legitimate middle path, with fidelity measured and reported.

Also note probability quality: leaf proportions from small leaves are noisy and pushed toward 0/1, so raw tree probabilities are poorly calibrated. If the score feeds expected-loss or pricing maths, calibrate (Platt scaling or isotonic regression on held-out data) and enforce a healthy `min_samples_leaf`.

## 11. Code (scikit-learn)

```python
from sklearn.tree import DecisionTreeClassifier, export_text
from sklearn.model_selection import cross_val_score, StratifiedKFold

# X: features (numeric / one-hot), y: 1 = fraud
clf = DecisionTreeClassifier(
    criterion="gini",          # or "entropy"
    max_depth=4,               # explainable policy tree
    min_samples_leaf=50,       # stable leaf rates
    class_weight={0: 1, 1: 20},# missed fraud >> false alarm cost
    ccp_alpha=0.0,             # set from pruning path + CV in practice
    random_state=42,
)
scores = cross_val_score(clf, X, y, cv=StratifiedKFold(5),
                         scoring="average_precision")  # PR-AUC for imbalance
clf.fit(X, y)
print("CV PR-AUC:", scores.mean().round(3))
print(export_text(clf, feature_names=list(X.columns), max_depth=3))
print("Leaf fraud rates:", clf.predict_proba(X[:5])[:, 1].round(3))

# Cost-complexity pruning path: pick alpha by CV, prefer 1-SE smallest tree
path = clf.cost_complexity_pruning_path(X, y)
for alpha in path.ccp_alphas[::max(1, len(path.ccp_alphas)//5)]:
    m = DecisionTreeClassifier(min_samples_leaf=50, ccp_alpha=alpha,
                               random_state=42)
    s = cross_val_score(m, X, y, cv=5, scoring="average_precision")
    print(f"alpha={alpha:.5f}  PR-AUC={s.mean():.3f} +- {s.std():.3f}")
```

`export_text` output is the artefact you take to risk, compliance and partner reviews — if the printed rules embarrass you, the model is not ready regardless of AUC.

## 12. Comparisons and trade-offs

| Model | Boundary / form | Strengths | Weaknesses | Choose when |
|---|---|---|---|---|
| Decision tree (CART) | Axis-aligned boxes, piecewise constant | Readable rules, no scaling, interactions free, fast | High variance, crude probabilities, no extrapolation | Policy extraction, triage, explainability-mandated decisions |
| ID3 / C4.5 | Multi-way categorical splits | Historical; gain ratio handles cardinality | Superseded by CART in libraries | Interview vocabulary |
| Logistic regression | One linear boundary, sigmoid | Calibrated, stable, coefficients = log-odds, extrapolates | Misses interactions unless engineered | Credit scorecards, small data, monotonicity demands |
| Random forest | Average of deep decorrelated trees | Robust, low tuning, good probabilities after calibration | Bulky, opaque, slower serving | Noisy tabular data, strong baseline |
| XGBoost / LightGBM | Sequential shallow trees on residuals | Best tabular accuracy, native missing handling | Tuning + calibration burden, opaque | Most production tabular ML |

## 13. Failure modes and traps

- **Memorising with `min_samples_leaf=1`** and reporting training accuracy. Always judge on held-out, ideally time-split, data.
- **Leakage features** the tree exploits instantly (e.g. "chargeback filed" predicting fraud): a suspiciously perfect first split is a leakage alarm, not a triumph. Check feature availability at decision time.
- **Unstable structure presented as insight.** "The model says amount matters most" from one tree is fragile; use permutation importance or SHAP over an ensemble, and check stability across seeds/folds.
- **Threshold brittleness at the boundary**: users just either side of ₹50,000 get opposite treatment, and adversaries learn the threshold and transact at ₹49,999. Fraudsters probe rules; plan threshold rotation, randomised review sampling below the line, and monitoring of bunching just under cutoffs.
- **No extrapolation** in regression: targets drifting outside the training range saturate silently (§6).
- **Class imbalance ignored**: with 0.1% fraud, a tree can score 99.9% accuracy by predicting "legitimate" everywhere. Use class weights, PR-AUC, and cost-based thresholds.
- **Integer-coded categoricals** and high-cardinality one-hots blowing up depth (§9).
- **Calibration assumed**: leaf rate 0.9 from 10 rows is not a 90% probability you can price on.
- **Fairness by proxy**: a split on PIN code or device price can encode protected attributes. Audit leaf outcomes by segment; readability makes this audit possible — use it.

## 14. PM use: where trees earn their place

- **Fraud and risk policy**: shallow trees become review/block/step-up-auth rules with an owner, an SLA and a measurable false-positive cost. Frame the threshold choice in money: expected loss avoided vs good users frictioned.
- **Credit and eligibility**: an explainable tree (or distilled tree) gives adverse-action reason codes directly from the path — "declined: utilisation high → recent missed payment" — satisfying regulators and users.
- **Segmentation for product decisions**: a depth-3 tree on churn finds the actionable segment ("new users, no second transaction in 7 days, support ticket open") better than a coefficient table; each leaf is a cohort you can target and size.
- **Baseline and sanity challenger**: a tuned tree is the baseline any fancier model must beat, and the fallback when the ensemble misbehaves in production.
- **Feature and data debugging**: first splits reveal leakage, broken joins and label errors faster than any dashboard.
- **Pricing/ops tiers**: regression trees produce defensible tiers (delivery fee by distance × weight band) that ops can explain to partners.

The PM questions to ask your data scientist: What depth and leaf size, chosen how (CV curve shown)? Time-based validation? Calibrated, and on what window? What happens just below the top threshold, and how will we detect gaming? Which segments does each leaf hit, and is any leaf a protected-attribute proxy? What is the rollback if the tree's rules interact badly with a launch?

## 15. Interview questions with model answers

**Q1. Gini vs entropy — which and why?** Both measure node impurity; Gini $1-\sum p_k^2$, entropy $-\sum p_k \log_2 p_k$. They select the same split in the overwhelming majority of cases. Gini is cheaper and the scikit-learn default; entropy (information gain) has an information-theoretic reading and underlies gain ratio in C4.5. Depth, leaf size and validation design matter far more than this choice.

**Q2. How do you stop a tree overfitting?** Pre-pruning (max depth, min samples per leaf, min impurity decrease) and/or post-pruning via cost-complexity $R_\alpha(T)=R(T)+\alpha|T|$ with $\alpha$ chosen by cross-validation, applying the 1-SE rule for the simplest adequate tree. Validate on time-split data for fraud/credit, and monitor the train/validation gap.

**Q3. Why is a single tree high-variance, and how do forests/boosting fix it differently?** Greedy split choices are sensitive to small data changes, so structure and leaf values swing. Random forests average many deep trees trained on bootstrap samples with random feature subsets — variance cancellation. Boosting sums many shallow trees fitted sequentially to residuals with shrinkage — bias reduction with variance controlled by depth, learning rate and early stopping.

**Q4. Your tree's leaf says 90% fraud. Can product price on that?** Not directly. Leaf proportions are noisy (especially small leaves) and typically uncalibrated. Require a minimum leaf size, then calibrate on held-out data (Platt/isotonic) and check a reliability curve before the number feeds expected-loss maths.

**Q5. When would you ship a single tree over XGBoost?** When the rules are the product: regulator/partner-approved policy, adverse-action reason codes, triage routing, or a distilled approximation with measured fidelity. Also as baseline/challenger and fallback. Otherwise boosting usually wins on tabular accuracy — but compare on the operating metric (precision at review capacity, cost-weighted loss), not AUC alone.

**Q6. How does CART handle missing values and categoricals?** Classic CART: surrogate splits for missing values; subset splits for categoricals. In practice, one-hot low-cardinality, out-of-fold target encoding or native handling (CatBoost/LightGBM) for high cardinality, and learned default directions for missingness in XGBoost/LightGBM. Never integer-code nominal categories as numeric.

**Q7. A regression tree predicts house prices; prices rise 20% next year. What happens?** Predictions saturate at the highest training leaf means — trees cannot extrapolate beyond observed targets. Mitigate with target transforms (predict ratio to an index), periodic retraining, or a linear component; monitor prediction distribution vs actuals for drift.

## 16. Practice problems (with solutions)

**P1.** A node has 50 positives and 50 negatives. A split gives left 40 pos / 10 neg, right 10 pos / 40 neg. Compute Gini gain.
*Solution.* Parent $G = 0.5$. Each child: $p = 0.8$ or $0.2$, $G = 1 - 0.64 - 0.04 = 0.32$. Weighted $= 0.32$. Gain $= 0.5 - 0.32 = 0.18$.

**P2.** Same node, entropy gain?
*Solution.* Parent $H = 1$ bit. Child $H = -0.8\log_2 0.8 - 0.2\log_2 0.2 = 0.258 + 0.464 = 0.722$ bits. Information gain $= 1 - 0.722 = 0.278$ bits.

**P3.** A tree has training error $R(T) = 0.10$ with 20 leaves; a pruned version has $R = 0.12$ with 8 leaves. For which $\alpha$ is the pruned tree preferred under cost-complexity?
*Solution.* Prefer pruned when $0.12 + 8\alpha < 0.10 + 20\alpha$, i.e. $0.02 < 12\alpha$, i.e. $\alpha > 0.00167$. Each leaf must "pay" at least ~0.17pp of error to justify existing.

**P4.** Regression: $y = [2,4,6,8]$, split into $[2,4]$ and $[6,8]$. Variance reduction?
*Solution.* Parent mean 5, variance $(9+1+1+9)/4 = 5$. Children means 3 and 7, each variance $1$. Weighted $= 1$. Reduction $= 4$ (80% of variance explained by one split).

**P5.** Your fraud tree (depth 12, `min_samples_leaf=1`) has train PR-AUC 0.99, validation 0.41. Diagnosis and fix?
*Solution.* Classic high-variance memorisation. Constrain depth (3–6) and raise `min_samples_leaf` (tens to hundreds at fraud scale), apply cost-complexity pruning chosen by CV, verify time-based validation and check for leakage features, then consider a forest/boosting ensemble with the tree kept as explainable challenger.

## 17. Cheat sheet

- CART: binary splits, greedy impurity decrease, grow then cost-complexity prune.
- Gini $= 1-\sum p_k^2$ (binary max 0.5); entropy $= -\sum p_k\log_2 p_k$ (binary max 1 bit); gain = parent − weighted children.
- Regression impurity = variance; leaf = mean; no extrapolation, step-function outputs.
- Pruning: minimise $R(T) + \alpha|T|$; choose $\alpha$ by CV; 1-SE rule for simplicity.
- Biggest knobs: `max_depth`, `min_samples_leaf`; criterion choice barely matters.
- No scaling needed; monotone transforms irrelevant; interactions automatic.
- Leaf proportions ≠ calibrated probabilities — calibrate before pricing on them.
- Single tree = readable policy; forest = variance cut; boosting = sequential bias cut.
- Watch: leakage splits, threshold gaming/bunching, proxy discrimination, train/serve missing-value skew.

## 18. Sources

- Breiman, Friedman, Olshen & Stone, *Classification and Regression Trees* (1984) — the CART book. Overview: https://en.wikipedia.org/wiki/Decision_tree_learning
- Hastie, Tibshirani & Friedman, *The Elements of Statistical Learning*, Chapter 9 (tree-based methods), free PDF: https://hastie.su.domains/ElemStatLearn/
- Scikit-learn user guide, "Decision Trees" (criteria, pruning, complexity, tips): https://scikit-learn.org/stable/modules/tree.html
- Scikit-learn API, `DecisionTreeClassifier` (incl. `ccp_alpha`): https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html
- Quinlan, C4.5 background (entropy, gain ratio): https://en.wikipedia.org/wiki/C4.5_algorithm
