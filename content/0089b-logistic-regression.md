---
title: Logistic Regression — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 89.2
---

# Logistic Regression — Complete Deep Dive

> B1. AI/ML foundations [P0/L2] — the probability model behind credit scorecards, fraud scores, churn risk, conversion propensity, and a surprising amount of production AI. Master this and you can reason about almost every classifier that ships.

## 1. What it is, and why a PM should care

Logistic regression is a **binary classification model that predicts a probability**. Given features $x = (x_1, \dots, x_d)$ for one case — a transaction, a loan applicant, a user session — it computes a linear score $z = w \cdot x + b$ and squashes it through the sigmoid function into a number between 0 and 1:

$$p(y=1 \mid x) = \sigma(z) = \frac{1}{1 + e^{-z}}, \qquad z = w_1 x_1 + \cdots + w_d x_d + b$$

Despite the name, it is not used to regress a continuous value; it regresses the **log-odds** of a binary outcome. That one design choice gives it four properties product teams keep coming back to:

1. **Probabilities, not just labels.** A score of 0.23 can feed expected-loss maths, pricing, ranking by expected value, and capacity planning. A hard yes/no cannot.
2. **Interpretability.** Each coefficient has an exact meaning in odds terms (Section 3), which is why regulators, risk teams, and credit scorecards still love it. Reason codes ("declined mainly due to high utilisation") fall out naturally.
3. **Stability and cheapness.** Training is convex (one global optimum, Section 4), serving is a dot product — microseconds, tiny model, easy to deploy at the edge, in SQL, or inside a rules engine.
4. **A strong, honest baseline.** On tabular data with roughly additive effects, small data, or well-engineered features, it is often within a few points of gradient boosting — and when boosting wins by a lot, that gap itself is diagnostic information about interactions you have not engineered.

The PM framing: logistic regression is rarely the accuracy champion on messy tabular data, but it is frequently the **governance, explainability, calibration, and latency champion**. Knowing exactly when that trade is worth it — and how to set its threshold from money, not habit — is the skill this lesson builds.

## 2. The sigmoid, derived

### 2.1 From linear log-odds to the sigmoid

Start from a modelling assumption rather than a curve someone liked. We want $p \in (0,1)$, but a linear function $w \cdot x + b$ ranges over all real numbers. So we need a link function that maps $(0,1)$ to $(-\infty, \infty)$ and declare *that* to be linear. The natural choice is the log-odds (logit):

$$\log \frac{p}{1-p} = z = w \cdot x + b$$

Solve for $p$. Exponentiate both sides: $\frac{p}{1-p} = e^{z}$, so $p = e^{z}(1-p)$, hence $p(1 + e^{z}) = e^{z}$ and

$$p = \frac{e^{z}}{1 + e^{z}} = \frac{1}{1 + e^{-z}} = \sigma(z)$$

That is the sigmoid. It is not an arbitrary squash; it is exactly the inverse of the log-odds transform. Choosing logistic regression *means* choosing "log-odds are linear in the features" as your structural assumption. Every strength and failure mode in this lesson traces back to that sentence.

### 2.2 Shape and key values

| $z$ | $-4$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $4$ |
|---|---|---|---|---|---|---|---|
| $\sigma(z)$ | 0.018 | 0.119 | 0.269 | 0.500 | 0.731 | 0.881 | 0.982 |

Three facts to internalise. First, $\sigma(0) = 0.5$: a score of zero is a coin flip, and the intercept $b$ is the log-odds when all features are zero (or at their reference values). Second, symmetry: $\sigma(-z) = 1 - \sigma(z)$. Third, saturation: beyond $|z| \approx 4$, large score changes barely move the probability. Saturation is why logistic regression is robust to extreme feature values in probability space — and why gradients vanish for very confident examples during training.

### 2.3 The derivative you will reuse everywhere

$$\frac{d\sigma(z)}{dz} = \frac{e^{-z}}{(1+e^{-z})^2} = \sigma(z)\bigl(1 - \sigma(z)\bigr) = p(1-p)$$

This elegant form — derivative equals $p(1-p)$, maximum $0.25$ at $p = 0.5$ — is what makes the gradient of log loss collapse into the beautifully simple $(p - y)x$ in Section 4. It also explains learning dynamics: examples the model is unsure about ($p \approx 0.5$) move weights most per unit of error; examples it already gets confidently right barely move anything.

<figure style="margin:1.5rem 0">
<svg viewBox="0 0 600 250" width="100%" height="auto" role="img" aria-label="Left: sigmoid curve mapping score z to probability. Right: linear decision boundary separating two classes." style="display:block;max-width:640px;margin:0 auto;color:inherit">
<style>
.lr-axis{stroke:currentColor;stroke-width:1;opacity:.55}
.lr-grid{stroke:currentColor;stroke-width:.6;opacity:.22;stroke-dasharray:3 4}
.lr-label{fill:currentColor;font:12px system-ui,sans-serif}
.lr-small{fill:currentColor;font:10.5px system-ui,sans-serif;opacity:.8}
.lr-curve{fill:none;stroke:#2563eb;stroke-width:2.6}
.lr-boundary{stroke:#7c3aed;stroke-width:2.4}
@media (prefers-color-scheme:dark){.lr-curve{stroke:#60a5fa}.lr-boundary{stroke:#a78bfa}}
</style>
<!-- Left panel: sigmoid -->
<text x="60" y="18" class="lr-label">p = σ(z) — sigmoid</text>
<line x1="60" y1="210" x2="270" y2="210" class="lr-axis"/>
<line x1="60" y1="30" x2="60" y2="210" class="lr-axis"/>
<line x1="60" y1="120" x2="270" y2="120" class="lr-grid"/>
<line x1="165" y1="30" x2="165" y2="210" class="lr-grid"/>
<path d="M70,207 C105,203 125,190 140,168 C152,150 158,135 165,120 C172,105 178,90 190,72 C205,50 228,37 260,33" class="lr-curve"/>
<circle cx="165" cy="120" r="4" fill="#dc2626"/>
<text x="172" y="114" class="lr-small">z=0, p=0.5</text>
<text x="62" y="226" class="lr-small">z = −4</text>
<text x="158" y="226" class="lr-small">0</text>
<text x="248" y="226" class="lr-small">+4</text>
<text x="34" y="124" class="lr-small">0.5</text>
<text x="40" y="38" class="lr-small">1</text>
<text x="40" y="213" class="lr-small">0</text>
<!-- Right panel: decision boundary -->
<text x="340" y="18" class="lr-label">Decision boundary: w·x + b = 0</text>
<line x1="340" y1="210" x2="570" y2="210" class="lr-axis"/>
<line x1="340" y1="30" x2="340" y2="210" class="lr-axis"/>
<line x1="365" y1="205" x2="545" y2="45" class="lr-boundary"/>
<g fill="#2563eb">
<circle cx="380" cy="70" r="5"/><circle cx="405" cy="55" r="5"/><circle cx="420" cy="90" r="5"/>
<circle cx="390" cy="110" r="5"/><circle cx="445" cy="60" r="5"/><circle cx="415" cy="130" r="5"/>
</g>
<g fill="#dc2626">
<circle cx="500" cy="180" r="5"/><circle cx="530" cy="150" r="5"/><circle cx="475" cy="195" r="5"/>
<circle cx="545" cy="185" r="5"/><circle cx="510" cy="125" r="5"/><circle cx="465" cy="160" r="5"/>
</g>
<text x="368" y="48" class="lr-small">p &lt; 0.5</text>
<text x="492" y="222" class="lr-small">p &gt; 0.5</text>
<text x="540" y="226" class="lr-small">x₁</text>
<text x="346" y="42" class="lr-small">x₂</text>
</svg>
<figcaption style="text-align:center;font-size:.9em;opacity:.85">Left: the sigmoid maps any real score to a probability; the steepest point is z = 0. Right: in feature space the p = 0.5 contour is a straight line (hyperplane in higher dimensions); probability grows with signed distance from it.</figcaption>
</figure>

## 3. Odds, log-odds, and reading coefficients like a risk manager

**Odds** are the ratio of happening to not happening: $\text{odds} = p/(1-p)$. A probability of 0.8 is odds of $0.8/0.2 = 4$, read "4 to 1 in favour". A probability of 0.01 is odds of about 0.0101, roughly "1 to 99 against". Odds multiply where probabilities add awkwardly, which is why the model is linear in **log-odds**: additive coefficient changes become multiplicative odds changes.

Because $\log \frac{p}{1-p} = b + w_1 x_1 + \cdots + w_d x_d$, increasing $x_j$ by one unit, holding the rest fixed, adds $w_j$ to the log-odds and therefore **multiplies the odds by $e^{w_j}$** — the odds ratio for that feature:

- $w_j = 0.69 \approx \log 2$: odds double per unit increase ($e^{0.69} \approx 1.99$).
- $w_j = 0.7$: odds multiply by $e^{0.7} \approx 2.01$.
- $w_j = -0.5$: odds multiply by $e^{-0.5} \approx 0.61$, a 39% reduction in odds.
- $w_j = 0$: no effect, whatever the feature does.

Worked reading: suppose a default model has coefficient $0.9$ on "missed payments in last 6 months" (count) and $-0.04$ on "months of credit history". One extra missed payment multiplies default odds by $e^{0.9} \approx 2.46$. Twelve extra months of history multiply odds by $e^{-0.48} \approx 0.62$. To convert back, if a customer's baseline probability is 4% (odds $0.0417$), one extra missed payment gives odds $0.0417 \times 2.46 \approx 0.1025$, i.e. probability $0.1025/1.1025 \approx 9.3\%$.

Two interpretation traps matter in product and risk reviews. First, **odds ratios are not risk (probability) ratios**. Doubling the odds of a 40% event (odds 0.667 → 1.333) moves probability to 57%, not 80%. For rare events the two nearly coincide; for common outcomes they diverge badly, and quoting odds ratios as "twice as likely" overstates effects. Second, coefficients are **conditional** ("holding other features fixed") and unit-dependent: a coefficient on income measured in rupees looks tiny, in lakhs it looks large, with identical predictions. Always ask "per what unit, holding what fixed?" before comparing coefficient sizes. Standardising features (subtract mean, divide by standard deviation) makes magnitudes comparable and, as Section 6 shows, is essential for regularisation to behave sensibly.

Credit scorecards are logistic regression in a trench coat: coefficients are rescaled into points (for example, points doubling the odds every 20 points — "PDO", points to double odds), summed into a score, and mapped back to a probability of default. If you can read coefficients, you can audit a scorecard.

## 4. Training: maximum likelihood and the log-loss gradient

### 4.1 Likelihood of the data

Each label is Bernoulli: $y_i \in \{0,1\}$ with $P(y_i = 1 \mid x_i) = p_i = \sigma(w \cdot x_i + b)$. The probability of observing label $y_i$ is $p_i^{y_i} (1-p_i)^{1-y_i}$ — check: if $y_i = 1$ this is $p_i$; if $y_i = 0$ it is $1-p_i$. Assuming independent cases, the likelihood of the whole training set is the product, and the log-likelihood is the sum:

$$\ell(w,b) = \sum_{i=1}^{n} \left[ y_i \log p_i + (1-y_i) \log (1-p_i) \right]$$

**Maximum likelihood estimation (MLE)** chooses $w, b$ maximising $\ell$. Negating and averaging gives the loss every ML library calls **log loss** (equivalently binary cross-entropy):

$$L(w,b) = -\frac{1}{n} \sum_{i=1}^{n} \left[ y_i \log p_i + (1-y_i) \log (1-p_i) \right]$$

Log loss punishes confident wrongness savagely: predicting $p = 0.99$ for an event that does not happen costs $-\log(0.01) \approx 4.6$, versus $0.69$ for a hedged $p = 0.5$. That asymmetry is a feature — it forces the model to be honest about uncertainty, which is exactly what you want when probabilities feed money calculations. (In production, clip probabilities away from exactly 0 and 1 before scoring log loss, or one bad case produces infinity.)

### 4.2 Gradient derivation

For one example, write $z = w \cdot x + b$, $p = \sigma(z)$, and per-example loss $\ell_i = -\left[y \log p + (1-y)\log(1-p)\right]$. Differentiate with respect to $z$ using $\frac{dp}{dz} = p(1-p)$:

$$\frac{d\ell_i}{dz} = -\left[ \frac{y}{p} - \frac{1-y}{1-p} \right] p(1-p) = -\left[ y(1-p) - (1-y)p \right] = p - y$$

The sigmoid derivative cancels the denominators exactly — this is the deep reason the sigmoid/log-loss pairing is canonical (it is the canonical link for the Bernoulli exponential family). Then by the chain rule, since $\partial z / \partial w_j = x_j$:

$$\frac{\partial L}{\partial w} = \frac{1}{n} \sum_{i=1}^{n} (p_i - y_i)\, x_i = \frac{1}{n} X^{\top}(p - y), \qquad \frac{\partial L}{\partial b} = \frac{1}{n}\sum_{i=1}^{n}(p_i - y_i)$$

Read it in words: **gradient = average of (prediction error) × (features)**. If the model over-predicts ($p > y$) on cases with large $x_j$, $w_j$ is pushed down; under-prediction pushes it up. At the optimum, the gradient is zero, which implies $\sum_i p_i = \sum_i y_i$ (average predicted probability equals observed base rate — a built-in calibration-in-the-large on training data) and $\sum_i p_i x_{ij} = \sum_i y_i x_{ij}$ for every feature. Concrete check: one example with $z = 0.5$ gives $p = 0.622$; if $y = 1$, the error factor is $p - y = -0.378$, so gradient descent *increases* weights on that example's positive features, proportionally to $0.378\, x_j$.

### 4.3 Convexity, and why there is no closed-form solution

The Hessian (matrix of second derivatives) is

$$H = \frac{1}{n} X^{\top} D X, \qquad D = \text{diag}\bigl(p_i(1-p_i)\bigr)$$

Since $p_i(1-p_i) \ge 0$, $H$ is positive semidefinite: log loss is **convex** in $(w, b)$. There are no local minima to get stuck in; any competent optimiser finds the global optimum, and results are reproducible across runs and seeds — a governance property deep learning cannot offer. However, setting the gradient to zero gives equations involving $\sigma(w \cdot x_i)$ inside sums, which cannot be solved algebraically for $w$. So we optimise numerically: Newton–Raphson / IRLS (iteratively reweighted least squares — each step is a weighted linear regression, which is how classical statistics fits it), or gradient-based methods such as L-BFGS (scikit-learn's default solver), saga, or plain SGD for very large data.

One pathology: **perfect separation**. If some hyperplane separates the classes exactly, likelihood keeps improving as $\|w\| \to \infty$ (probabilities → 0/1), so no finite MLE exists and coefficients blow up. Regularisation (next sections) is the standard cure, and exploding coefficients on separable data are a classic interview and debugging tell.

## 5. The decision boundary

A probability becomes a decision via a threshold $t$: act if $p \ge t$. Since $\sigma$ is monotonic, $p \ge t$ is equivalent to $z \ge \log\frac{t}{1-t}$, i.e.

$$w \cdot x + b \;\ge\; \log\frac{t}{1-t}$$

For the default $t = 0.5$ the boundary is the hyperplane $w \cdot x + b = 0$ (right panel of the diagram). Changing the threshold **slides the hyperplane parallel to itself** — it does not rotate it. The ranking of cases never changes with threshold; only how many you act on. This is why AUC (ranking quality) is threshold-free and why threshold choice is a separate, economic decision (Section 10).

The boundary is linear *in the features you give it*, which is both the limitation and the escape hatch. Feed it engineered features — squares, ratios, bins, interaction terms like $\text{amount} \times \text{country risk}$, splines, one-hot categories — and the boundary becomes curved in the original space while the model stays linear, interpretable, and convex in the expanded space. Much of classical credit and fraud modelling is exactly this craft: weight-of-evidence binning plus logistic regression. The cost is human feature-engineering time and the risk of missing interactions nobody thought to add — the gap gradient boosting exploits automatically.

Geometry worth knowing: $w$ is perpendicular to the boundary, and $|z|/\|w\|$ is the signed distance from the boundary. Confidence grows with distance, but unlike an SVM, logistic regression cares about *all* points through the likelihood, not only those near the boundary.

## 6. Regularisation: L2, L1, elastic net, and the C knob

Unregularised logistic regression overfits when features are many, correlated, or separable: coefficients get large, variance explodes, probabilities become extreme and poorly calibrated out of sample. Regularisation adds a penalty on coefficient size to the loss:

$$L_{\text{reg}} = L(w,b) + \lambda \sum_j w_j^2 \quad \text{(L2 / ridge)}, \qquad L_{\text{reg}} = L(w,b) + \lambda \sum_j |w_j| \quad \text{(L1 / lasso)}$$

- **L2** shrinks all coefficients smoothly toward zero, handles correlated features by sharing weight among them, keeps the problem smooth and strictly convex. Default choice; scikit-learn's default penalty.
- **L1** shrinks some coefficients to *exactly* zero, performing feature selection — valuable when you need a short, explainable feature list for a scorecard or a regulator, at some accuracy cost. Needs solvers that support it (liblinear, saga).
- **Elastic net** mixes both: selection plus stability under correlation.

The gradient with L2 becomes $\frac{1}{n}X^{\top}(p-y) + 2\lambda w$ — each step also decays weights toward zero. In scikit-learn the strength is parameterised inversely as `C`: smaller `C` means stronger regularisation (roughly $C \propto 1/\lambda$, scaled by sample size conventions). Tune `C` on validation log loss or the business metric, not training accuracy.

Three practical rules. **Scale features first**: penalising a coefficient on income-in-rupees versus age-in-years with the same $\lambda$ is meaningless unless features are standardised; the intercept is conventionally not penalised. **Regularisation biases probabilities toward the base rate** — usually good for calibration, but recheck calibration after tuning. **Class weighting** (`class_weight='balanced'` or custom weights) reweights the loss toward the minority class; it shifts the intercept and ranking slightly, but it distorts probabilities away from true frequencies, so if you use it, recalibrate before treating outputs as probabilities. Prefer threshold adjustment over class weighting when the goal is only to act more aggressively — it achieves the operating point without lying to the probability.

## 7. Multiclass: softmax regression and one-vs-rest

For $K > 2$ classes (intent routing, product category, risk grade), the generalisation is **multinomial logistic regression** with the softmax function. Each class $k$ gets its own weight vector $w_k$, producing scores $z_k = w_k \cdot x + b_k$, converted to probabilities that sum to one:

$$p(y = k \mid x) = \frac{e^{z_k}}{\sum_{j=1}^{K} e^{z_j}}$$

Softmax is the sigmoid's sibling: with $K = 2$ it reduces to logistic regression. Training minimises multiclass cross-entropy, $-\log p(y_i \mid x_i)$, and the gradient has the same elegant form per class: $\partial L / \partial w_k = \frac{1}{n}\sum_i (p_{ik} - \mathbb{1}[y_i = k])\, x_i$ — prediction minus truth, times features. Decision boundaries between pairs of classes are hyperplanes; the winning region for each class is a convex polygon (polyhedron).

The alternative, **one-vs-rest (OvR)**, trains $K$ separate binary logistic regressions ("is it class $k$ or not?") and picks the highest score. OvR is simpler, parallelisable, and lets each class use different features, but the $K$ probabilities need not sum to one and are not jointly calibrated. Prefer true multinomial (softmax) when classes are mutually exclusive and probabilities matter; OvR remains common for multi-label problems, where several labels can be true at once and softmax is wrong by construction. Watch identifiability: adding a constant vector to all $w_k$ changes nothing, so regularisation (or fixing one class as reference, as in classical statistics) is needed for unique coefficients — predictions are unaffected either way.

## 8. Calibration: making "0.8" mean 80%

A model is **calibrated** if, among cases scored near $p$, about a fraction $p$ actually turn out positive. Ranking (AUC) and calibration are independent virtues: multiply all scores by a monotonic transform and ranking is unchanged while calibration is destroyed. Calibration is what licenses expected-value arithmetic — expected fraud loss $= p \times \text{amount}$, expected margin, provision calculations. Logistic regression is often *reasonably* calibrated when well specified, because MLE's first-order conditions match average prediction to base rate, but regularisation, class weighting, sample selection (training on approved loans only), and drift all break it in practice. Always check with a **reliability diagram** (bin predictions, plot mean prediction vs observed frequency per bin) and a numeric summary such as expected calibration error (ECE).

Two standard fixes, both fitted on held-out data the base model did not train on:

- **Platt scaling**: fit a one-feature logistic regression mapping the model's score (or logit) to the outcome: $p_{\text{cal}} = \sigma(a \cdot s + c)$. Two parameters, works with modest calibration sets (hundreds of positives), assumes the miscalibration is a smooth S-shaped distortion. Originally invented for SVMs; now generic.
- **Isotonic regression**: fit any non-decreasing stepwise function from score to observed frequency (pool-adjacent-violators algorithm). Far more flexible — can fix non-sigmoid distortions — but needs substantially more calibration data (thousands of positives) and can overfit small samples into lumpy steps. It also cannot extrapolate beyond the calibration score range.

Temperature scaling ($p = \sigma(z/T)$) is Platt's one-parameter cousin, popular for neural networks. In scikit-learn, `CalibratedClassifierCV` wraps any estimator with cross-validated Platt (`method='sigmoid'`) or isotonic calibration so calibration data is not leaked from training. Product rules: recalibrate after every model change and on a schedule under drift; calibrate on data resembling production (recent, same population, same label definition); and never calibrate on the training set — training scores are optimistically extreme, so the calibrator learns the wrong correction.

## 9. Metrics: AUC, PR-AUC, Brier, log loss — what each one actually measures

- **ROC-AUC**: probability that a random positive scores above a random negative. Threshold-free ranking quality; 0.5 is chance, 1.0 is perfect separation. Insensitive to prevalence and calibration. Misleadingly rosy under heavy imbalance, because the false-positive rate's denominator (all negatives) is enormous.
- **PR-AUC / average precision**: area under the precision–recall curve; baseline equals prevalence (a fraud model at 1% prevalence starts at 0.01, not 0.5). Far more sensitive to alert quality in rare-event problems. Report it alongside precision at your operating recall, or precision@k for a fixed review queue.
- **Log loss**: the training objective; measures probability quality with heavy punishment for confident errors. The right metric when probabilities feed decisions directly.
- **Brier score**: mean squared error of probabilities, $\frac{1}{n}\sum_i (p_i - y_i)^2$. Bounded in $[0,1]$, gentler than log loss, decomposes into reliability (calibration) minus resolution (discrimination) plus irreducible uncertainty. Baseline: always predicting prevalence $\bar{y}$ gives Brier $\bar{y}(1-\bar{y})$ — at 1% prevalence that is 0.0099, so a "small" Brier must be judged against that floor, not against zero. Worked micro-example: predictions $(0.9, 0.8, 0.2, 0.1)$ with outcomes $(1, 0, 0, 0)$ give Brier $(0.01 + 0.64 + 0.04 + 0.01)/4 = 0.175$ and log loss $\approx 0.51$; the single confident miss ($0.8$ on a negative) dominates both.

Selection guidance: optimise log loss (or Brier) when probabilities are consumed as probabilities; track PR-AUC for rare positives; use ROC-AUC for vendor/model comparisons on balanced-ish tasks; and **always** report the confusion-matrix economics at the chosen threshold — volumes, precision, recall, and money — because that is what the business experiences. A model change that lifts AUC by 0.005 but worsens calibration can lose money the moment scores enter pricing.

## 10. Threshold economics: a worked example with real arithmetic

The threshold is a business decision wearing a technical costume. Let $C_{FP}$ be the cost of acting on a negative (blocking a good transaction: lost margin plus support friction) and $C_{FN}$ the cost of missing a positive (fraud loss). For a case with calibrated probability $p$:

- Expected cost of acting: $(1-p)\, C_{FP}$ (you pay only if it was actually good).
- Expected cost of not acting: $p\, C_{FN}$ (you pay only if it was actually fraud).

Act when $p\, C_{FN} > (1-p)\, C_{FP}$, i.e. when

$$p > p^{*} = \frac{C_{FP}}{C_{FP} + C_{FN}}$$

**Numbers.** Suppose $C_{FN} = 4{,}000$ rupees average fraud loss and $C_{FP} = 200$ rupees lost margin and friction per blocked good transaction. Then $p^{*} = 200 / 4{,}200 \approx 4.8\%$. Sanity check at $p = 10\%$: not acting risks $0.10 \times 4{,}000 = 400$ rupees in expectation; acting risks $0.90 \times 200 = 180$ rupees. Act. At $p = 2\%$: $80$ versus $196$ rupees. Do not act. The 0.5 default threshold would be wildly conservative here — it implicitly assumes false positives and false negatives cost the same, which is almost never true in fraud, credit, churn offers, or medical screening.

**Volume check on a hypothetical validation set.** 100,000 transactions, 1% fraud (1,000 fraud, 99,000 legitimate). Three candidate thresholds for a calibrated model:

| Threshold | TP | FP | FN | Alerts | Precision | Recall | F1 | Total cost (rupees) |
|---|---|---|---|---|---|---|---|---|
| 0.05 | 880 | 4,950 | 120 | 5,830 | 15.1% | 88.0% | 0.258 | $120 \times 4{,}000 + 4{,}950 \times 200 = 1{,}470{,}000$ |
| 0.20 | 650 | 990 | 350 | 1,640 | 39.6% | 65.0% | 0.492 | $350 \times 4{,}000 + 990 \times 200 = 1{,}598{,}000$ |
| 0.50 | 400 | 198 | 600 | 598 | 66.9% | 40.0% | 0.501 | $600 \times 4{,}000 + 198 \times 200 = 2{,}439{,}600$ |

Verify the precision column: $880/5{,}830 = 15.1\%$, $650/1{,}640 = 39.6\%$, $400/598 = 66.9\%$. Baselines: no model (approve everything) costs $1{,}000 \times 4{,}000 = 4{,}000{,}000$ rupees; block everything costs $99{,}000 \times 200 = 19{,}800{,}000$ rupees. Lessons a PM must be able to state out loud:

1. **Highest F1 (0.501 at threshold 0.50) is the most expensive option** — nearly a million rupees worse than threshold 0.05. F1 encodes an implicit, usually wrong, cost ratio.
2. The cheapest threshold (0.05) sits right at the theoretical $p^{*} \approx 4.8\%$, as it should for a calibrated model.
3. **Capacity can override cost optimality.** Threshold 0.05 generates 5,830 alerts per 100,000 transactions. If reviewers handle 2,000, you cannot operate there; you rank by expected loss ($p \times \text{amount}$) and take the top 2,000, letting the effective threshold float — or you automate the low-end action (step-up authentication instead of a hard block, which lowers $C_{FP}$ and makes aggressive thresholds cheaper).
4. Refine the cost model when reality demands it: add review cost per alert, make $C_{FN}$ proportional to transaction amount, make $C_{FP}$ depend on customer value, and re-derive. The formula generalises; the discipline — threshold from costs and capacity, never from 0.5 habit — does not change.

## 11. Code: a production-shaped scikit-learn pipeline

```python
import numpy as np
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.calibration import CalibratedClassifierCV
from sklearn.metrics import roc_auc_score, average_precision_score, log_loss, brier_score_loss

# X_train, y_train, X_valid, y_valid: features and 0/1 labels, time-based split
base = Pipeline([
    ("scale", StandardScaler()),                      # essential for regularisation
    ("lr", LogisticRegression(C=1.0, penalty="l2",    # C = inverse regularisation strength
                              solver="lbfgs", max_iter=1000)),
])
base.fit(X_train, y_train)

# Calibrate on held-out folds (Platt = "sigmoid"; use "isotonic" with lots of data)
model = CalibratedClassifierCV(base, method="sigmoid", cv=5)
model.fit(X_train, y_train)

p = model.predict_proba(X_valid)[:, 1]
print("ROC-AUC ", roc_auc_score(y_valid, p))
print("PR-AUC  ", average_precision_score(y_valid, p))   # baseline = prevalence
print("Log loss", log_loss(y_valid, p))
print("Brier   ", brier_score_loss(y_valid, p))

# Coefficients as odds ratios (from the uncalibrated base model)
coef = base.named_steps["lr"].coef_[0]
odds_ratios = np.exp(coef)        # per 1-SD increase, since features were scaled

# Threshold from costs, not from 0.5
C_FP, C_FN = 200, 4000
p_star = C_FP / (C_FP + C_FN)     # 0.0476
act = p >= p_star

# Empirical cost curve over candidate thresholds (validate the theory)
for t in [0.02, 0.05, 0.10, 0.20, 0.50]:
    flagged = p >= t
    fp = int(np.sum(flagged & (y_valid == 0)))
    fn = int(np.sum(~flagged & (y_valid == 1)))
    print(t, "alerts", int(flagged.sum()), "cost", fp * C_FP + fn * C_FN)
```

Notes that separate production code from notebook code: the scaler lives *inside* the pipeline so serving applies identical transforms; calibration is cross-validated so it never sees its own training scores; metrics cover ranking (AUC, PR-AUC) and probability quality (log loss, Brier) separately; and the threshold is derived from explicit cost constants that a PM and a risk partner can debate and version.

## 12. Comparisons: vs linear regression, vs SVM

| Dimension | Linear regression | Logistic regression | Support vector machine |
|---|---|---|---|
| Output | Unbounded real number | Probability in $(0,1)$ | Signed margin distance |
| Loss | Squared error | Log loss (cross-entropy) | Hinge loss |
| Decision boundary | Threshold the line ad hoc | Hyperplane; threshold slides it | Max-margin hyperplane |
| Uses which points? | All, outliers heavily | All, via likelihood | Only support vectors near boundary |
| Probabilities | Invalid outside $[0,1]$, poorly calibrated | Native, often well calibrated | None natively; needs Platt scaling |
| Outlier sensitivity | High (squared loss) | Moderate (log loss, saturating) | Low for far-away points |
| Interpretability | Coefficients in outcome units | Coefficients as log-odds / odds ratios | Weights exist (linear SVM) but no odds meaning |
| Best at | Continuous targets | Probability decisions, scorecards, baselines | Small-data, high-dimensional separation (text) |

**Vs linear regression for classification:** fitting a line to 0/1 labels by least squares (the "linear probability model") can predict probabilities below 0 or above 1, assumes constant error variance that binary data violates, and lets far-away points drag the boundary. Logistic regression fixes all three by modelling log-odds and weighting by $p(1-p)$. (Econometricians still use linear probability models for causal effect estimates — a different job.)

**Vs SVM:** an SVM maximises the margin and ignores correctly classified points far from the boundary, which can generalise beautifully in high dimensions with little data. But its raw output is a distance, not a probability; bolting on Platt scaling gives probabilities whose quality depends on the calibration set. Logistic regression uses all data, yields probabilities directly, and its coefficients carry odds semantics for explanations. With a linear kernel the two often perform similarly; choose logistic when probabilities, calibration, or reason codes matter, SVM when pure separation on small high-dimensional data is the whole game. Both need feature scaling; both are linear until you add kernels (SVM) or engineered features (logistic).

## 13. Failure modes and traps

- **Non-linear truth, linear features.** If risk is U-shaped in age or depends on an interaction nobody engineered, the model is blind to it. Diagnose with binned residual plots; fix with splines, bins, interactions — or a tree model.
- **Perfect separation / rare categories.** A category that appears five times, all fraud, sends its coefficient toward infinity. Regularise, pool rare categories, or target-encode with fold discipline.
- **Leakage features.** A feature recorded after the outcome (chargeback flag, collections notes) gives fantasy validation scores and a useless production model. Timestamp every feature against decision time.
- **Selection bias (reject inference).** Training a credit model only on approved applicants teaches it about approved applicants. Scores for the rejected population are extrapolation; acknowledge it, use bureau data or reject-inference techniques, and monitor approval-rate shifts.
- **Class weighting then trusting probabilities.** Reweighting shifts predicted probabilities away from real frequencies. Recalibrate, or move the threshold instead.
- **Unscaled features with regularisation.** The penalty then punishes units, not importance. Always scale (or use penalty factors deliberately).
- **Correlated features and sign flips.** Two highly correlated features can split weight arbitrarily, even flipping one sign. Predictions may be fine while explanations become nonsense — dangerous for reason codes. L2, feature grouping, or dropping duplicates helps.
- **Calibration drift.** Base rates move (seasonality, macro shocks, a new acquisition channel). Ranking survives; probabilities and fixed thresholds quietly rot. Monitor calibration and score distribution, recalibrate on schedule.
- **Threshold by F1 or by 0.5.** As Section 10 showed, both can be the most expensive choice on the table. Threshold from costs and capacity.
- **Treating odds ratios as probability ratios** in stakeholder decks, overstating effects for common outcomes.
- **Label delay and definition drift.** Fraud labels mature over weeks; training on immature labels teaches "not yet caught" as "good". Respect label windows in training data cuts.

## 14. PM metrics and decisions

What you own as the PM of a logistic-regression-powered feature:

- **The decision and its costs.** Define the action (block, review, step-up, offer, price), $C_{FP}$ and $C_{FN}$ with Finance/Risk, and the capacity constraint. These set the threshold; engineering does not get to default to 0.5.
- **The metric stack.** Offline: PR-AUC and log loss for model selection, calibration error for probability trust, precision/recall/volume/cost at the operating threshold for the business case. Online: approval or conversion rate, fraud loss in basis points, review queue volume and overturn rate, customer friction (support contacts, abandonment after step-up), and net money saved versus the champion.
- **Champion–challenger discipline.** Keep logistic regression as challenger even when boosting is champion: it is the drift canary, the regulator-friendly fallback, and the sanity check when the complex model behaves strangely.
- **Explainability contract.** Agree reason-code logic (top positive coefficient contributions, mapped to plain language), monotonicity constraints where common sense or regulation demands them (more missed payments must not lower risk), and fairness monitoring across protected groups — a linear model makes disparate-impact auditing easier, not unnecessary.
- **Monitoring and retraining triggers.** Score distribution shift, calibration drift, feature missingness, label-rate change; define in advance what triggers recalibration (cheap, frequent) versus refitting (rarer) versus re-engineering features.
- **Rollout.** Shadow mode first (score without acting, compare would-be decisions), then a small traffic slice with guardrail metrics, then ramp. Because serving is a dot product, rollback is trivial — use that safety.

## 15. Interview questions, answers, and follow-ups

**Q1. Why not just use linear regression for binary classification?**
A: Predictions escape $[0,1]$, squared loss over-weights outliers and far-away points, and error variance is not constant for binary outcomes. Logistic regression models log-odds as linear, bounds probabilities via the sigmoid, and its log loss rewards honest uncertainty.
*Follow-up: when is the linear probability model still used?* Causal inference, where the coefficient is an average treatment effect in probability points and robustness matters more than prediction bounds.

**Q2. Derive the gradient of log loss.**
A: Per example, $\ell = -[y\log p + (1-y)\log(1-p)]$ with $p = \sigma(z)$. Using $dp/dz = p(1-p)$, $d\ell/dz = p - y$; chain rule gives $\partial L/\partial w = \frac{1}{n}X^{\top}(p-y)$. Error times features.
*Follow-up: why is the loss convex?* Hessian $\frac{1}{n}X^{\top}DX$ with $D = \text{diag}(p_i(1-p_i)) \succeq 0$.

**Q3. A coefficient is 0.7. What do you tell a stakeholder?**
A: Holding other features fixed, a one-unit increase multiplies the odds of the outcome by $e^{0.7} \approx 2.0$. Not "twice the probability" — convert through odds if they need probability impact at a stated baseline.
*Follow-up: what if the feature is standardised?* The statement becomes per one-standard-deviation increase.

**Q4. Your fraud model has AUC 0.95 but loses money. How?**
A: Threshold and/or calibration. At 0.5 you may catch little fraud; uncalibrated scores corrupt expected-loss decisions; alert volume may exceed review capacity so alerts expire unactioned. Fix by deriving the threshold from $C_{FP}/(C_{FP}+C_{FN})$, recalibrating, and ranking the queue by expected loss.
*Follow-up: which metric would have warned you?* Precision and cost at the operating threshold, PR-AUC, and calibration error — not ROC-AUC.

**Q5. L1 or L2 regularisation for a credit scorecard?**
A: L1 (or elastic net) if a short feature list is required for explainability and data collection cost; L2 if correlated bureau features should share weight stably. Either way scale features, tune strength on validation log loss, and check monotonicity and reason-code stability.
*Follow-up: what does scikit-learn's C do?* Inverse strength — smaller C, stronger penalty.

**Q6. Platt scaling or isotonic regression?**
A: Platt with limited calibration data or when distortion looks sigmoid-shaped; isotonic with thousands of positives and arbitrary monotonic distortion. Both on held-out data; isotonic overfits small samples and cannot extrapolate.
*Follow-up: why not calibrate on training data?* Training scores are overfit and too extreme; the calibrator learns the wrong correction.

**Q7. When do you ship logistic regression over gradient boosting?**
A: When explainability/regulation requires coefficients and reason codes, data is small, effects are roughly additive, latency or serving simplicity dominates, or the AUC gap is small relative to governance cost. Often ship boosting as champion with logistic as challenger and fallback.
*Follow-up: how do you close the gap?* Interaction terms, binned/weight-of-evidence features, splines — feature engineering buys back much of the non-linearity.

**Q8. Training accuracy is perfect and coefficients are enormous. What happened?**
A: Perfect (or near) separation: likelihood improves as $\|w\| \to \infty$, so no finite MLE. Add regularisation, pool rare categories, check for leakage — separation in real business data is usually leakage wearing a disguise.
*Follow-up: does it hurt ranking?* Ranking may be fine; probabilities and coefficient interpretation are not.

## 16. Practice problems with solutions

**P1.** A model outputs $z = -1.2$ for a transaction. What is $p$, and what are the odds?
*Solution:* $p = 1/(1+e^{1.2}) = 1/(1+3.32) \approx 0.231$. Odds $= e^{-1.2} \approx 0.301$, i.e. about 0.3 to 1 in favour (roughly 1 to 3.3 against). Check: $0.231/0.769 \approx 0.30$. ✓

**P2.** A churn model's coefficient on "support tickets last month" is $0.45$. A customer's baseline churn probability is 10%. Estimate churn probability with two extra tickets, other features fixed.
*Solution:* Baseline odds $= 0.10/0.90 \approx 0.111$. Two tickets multiply odds by $e^{0.9} \approx 2.46$, giving odds $\approx 0.273$, probability $0.273/1.273 \approx 21.5\%$. Note it is not $10\% \times 2.46 = 24.6\%$ — odds multiply, probabilities do not.

**P3.** Blocking a good order costs 150 rupees; a missed fraud costs 6,000 rupees. Optimal threshold? Should you block a case scored $p = 0.03$?
*Solution:* $p^{*} = 150/6{,}150 \approx 2.44\%$. Since $3\% > 2.44\%$, block (or step up). Expected costs confirm: acting risks $0.97 \times 150 = 145.5$ rupees; not acting risks $0.03 \times 6{,}000 = 180$ rupees.

**P4.** Predictions $(0.9, 0.6, 0.4, 0.1)$, outcomes $(1, 1, 0, 0)$. Compute log loss and Brier score.
*Solution:* Log loss $= -\frac{1}{4}[\log 0.9 + \log 0.6 + \log 0.6 + \log 0.9] = -\frac{1}{4}[2(-0.105) + 2(-0.511)] \approx 0.308$. Brier $= \frac{1}{4}[0.01 + 0.16 + 0.16 + 0.01] = 0.085$.

**P5.** A three-class softmax model produces scores $z = (2, 1, 0)$. Class probabilities? What changes if all scores increase by 5?
*Solution:* $e^{2} \approx 7.39$, $e^{1} \approx 2.72$, $e^{0} = 1$; sum $\approx 11.11$; probabilities $\approx (0.665, 0.245, 0.090)$. Adding 5 to every score multiplies numerator and denominator by $e^{5}$: probabilities unchanged — the identifiability issue regularisation resolves.

**P6.** Your validation set shows threshold 0.5 gives precision 70%, recall 40%; threshold 0.1 gives precision 25%, recall 85%. Fraud prevalence 1%, $C_{FN} = 20 \times C_{FP}$. Which threshold, roughly?
*Solution:* $p^{*} = 1/(1+20) \approx 4.8\%$, so operate near 0.05 — even below 0.1. Per 100,000 cases (1,000 fraud): at 0.5, TP $=400$, FP $= 400/0.7 - 400 \approx 171$, cost $\approx 600 \times 20 + 171 = 12{,}171$ units. At 0.1, TP $=850$, FP $= 850/0.25 - 850 = 2{,}550$, cost $= 150 \times 20 + 2{,}550 = 5{,}550$ units. The low-precision threshold is less than half the cost — if alert capacity (3,400) allows.

## 17. Cheat sheet

- Model: $p = \sigma(w \cdot x + b)$, $\sigma(z) = 1/(1+e^{-z})$; equivalently $\log\frac{p}{1-p} = w \cdot x + b$.
- Coefficient $w_j$: one-unit increase multiplies odds by $e^{w_j}$, other features fixed. $0.69 \approx$ doubling.
- Loss: log loss $= -\frac{1}{n}\sum [y\log p + (1-y)\log(1-p)]$; gradient $\frac{1}{n}X^{\top}(p-y)$; convex; no closed form.
- Boundary: hyperplane $w \cdot x + b = \log\frac{t}{1-t}$; threshold slides it, ranking unchanged.
- Regularisation: L2 shrink, L1 select, elastic net both; scale features; sklearn `C` is inverse strength.
- Multiclass: softmax $p_k = e^{z_k}/\sum_j e^{z_j}$; gradient $p_k - \mathbb{1}[y=k]$; OvR for multi-label.
- Calibration: Platt (small data, sigmoid distortion), isotonic (big data, flexible); always held-out.
- Metrics: ROC-AUC ranking, PR-AUC rare positives (baseline = prevalence), log loss/Brier probability quality.
- Threshold: $p^{*} = C_{FP}/(C_{FP}+C_{FN})$; then check alert volume against capacity. Never default to 0.5 or F1.
- Traps: leakage, separation, selection bias, class-weighting without recalibration, calibration drift.

## 18. Mastery checklist

You have mastered this lesson when you can, without notes:

- [ ] Derive the sigmoid from linear log-odds, and $dp/dz = p(1-p)$.
- [ ] Convert fluently between probability, odds, and log-odds, and read any coefficient as an odds ratio with units and conditioning stated.
- [ ] Derive log loss from Bernoulli likelihood and its gradient $(p-y)x$; explain convexity and perfect separation.
- [ ] Sketch the decision boundary, explain what changing the threshold does geometrically, and add features to curve the boundary deliberately.
- [ ] Choose and tune L1/L2/elastic net, explain `C`, scaling, and class weighting side effects.
- [ ] Write softmax, its gradient, and when OvR beats multinomial (and vice versa).
- [ ] Diagnose calibration with a reliability diagram and choose Platt vs isotonic with data-size reasoning.
- [ ] Pick between ROC-AUC, PR-AUC, log loss, and Brier for a stated product decision, with baselines.
- [ ] Derive $p^{*}$ from costs, reproduce the Section 10 table arithmetic, and handle the capacity-constrained case.
- [ ] Ship the scikit-learn pipeline with in-pipeline scaling, cross-validated calibration, and a cost-derived threshold — and defend logistic regression vs boosting to a risk committee.

## Sources

- scikit-learn, "Logistic regression" (user guide): https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression
- scikit-learn, `LogisticRegression` API reference: https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html
- scikit-learn, "Probability calibration" (Platt scaling, isotonic regression, `CalibratedClassifierCV`): https://scikit-learn.org/stable/modules/calibration.html
- Hastie, Tibshirani & Friedman, *The Elements of Statistical Learning*, Ch. 4 (linear methods for classification, logistic regression, LDA): https://hastie.su.domains/ElemStatLearn/
- James, Witten, Hastie & Tibshirani, *An Introduction to Statistical Learning*, Ch. 4 (logistic regression, multiclass): https://www.statlearning.com/
