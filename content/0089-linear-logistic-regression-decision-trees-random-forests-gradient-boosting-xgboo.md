---
title: Classical ML Algorithms — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 89
---
# Classical ML Algorithms — Overview & Map

> B1. AI/ML foundations [P0/L2] — each algorithm now has its own dedicated deep-dive page. Start here for the map, then study each page to mastery.

Classical ML still runs much of production fintech: credit scoring, fraud detection, churn, pricing and risk models are overwhelmingly built from linear/logistic regression and tree ensembles on tabular data. This hub synthesises the family — what each algorithm assumes, how it is trained, where it wins, and how an AI PM should choose among them under accuracy, interpretability, latency and governance constraints.

## The map

| Algorithm | Dedicated page | One-line essence |
| --- | --- | --- |
| Linear regression | [Linear Regression](0089a-linear-regression.html) | Weighted sum fit by least squares |
| Logistic regression | [Logistic Regression](0089b-logistic-regression.html) | Sigmoid of a weighted sum; log-odds |
| Decision trees | [Decision Trees](0089c-decision-trees.html) | Recursive impurity-minimising splits |
| Random forests | [Random Forests](0089d-random-forests.html) | Bagged trees, variance reduction |
| Gradient boosting | [Gradient Boosting](0089e-gradient-boosting.html) | Sequential residual correction |
| XGBoost | [XGBoost](0089f-xgboost.html) | Second-order regularised boosting |
| LightGBM | [LightGBM](0089g-lightgbm.html) | Leaf-wise, GOSS + EFB efficiency |

## Definitions: two families

**Linear models** compute a weighted sum of features. Linear regression predicts a continuous outcome directly; logistic regression passes the sum through a sigmoid to produce a probability. Each coefficient has a direct interpretation: the change in prediction, or in log-odds, per unit change in that feature, holding others fixed. That interpretability is why regulators and risk teams still favour them for credit decisions.

**Tree-based models** recursively split the feature space with if–then rules, predicting a constant in each leaf. A single decision tree is readable but unstable. Random forests average many trees trained on bootstrap samples with randomised feature subsets, trading readability for robustness. Gradient boosting builds trees sequentially, each correcting the current ensemble's errors; XGBoost and LightGBM are highly optimised, regularised implementations that dominate tabular competitions and many production systems.

## Intuition: planes versus partitions

A linear model draws one global plane (or boundary) through the data: every feature contributes additively and monotonically, everywhere. If the true pattern is "risk rises with utilisation, more so for thin-file customers", a plain linear model cannot express that interaction unless you engineer the product term yourself.

A tree partitions space into rectangles: "utilisation above 80% AND income below ₹40,000 AND two recent enquiries" is a leaf with its own risk estimate. Interactions and thresholds come free, and feature scaling is irrelevant, but smooth trends are approximated by steps, extrapolation beyond observed ranges is impossible, and small data changes can reshape the tree.

Ensembles fix single-tree variance in two opposite ways. Random forests reduce variance by averaging many roughly independent, deep trees. Boosting reduces bias by adding many shallow trees that each fix residual errors, at the risk of overfitting if iterations, depth and learning rate are not controlled.

## Formal theory

### Linear and logistic regression

Linear regression predicts $\hat{y} = \beta_0 + \sum_{j=1}^{p} \beta_j x_j$ and is fit by least squares:

$$
\hat{\beta} = \arg\min_{\beta} \sum_{i=1}^{n} (y_i - x_i^\top \beta)^2 + \lambda \|\beta\|^2
$$

where the ridge term $\lambda \|\beta\|^2$ shrinks coefficients to control variance; LASSO replaces it with $\lambda \|\beta\|_1$ to force some coefficients to exactly zero, performing feature selection. Logistic regression models log-odds as linear,

$$
p(y=1 \mid x) = \sigma(\beta_0 + \beta^\top x), \qquad \sigma(z) = \frac{1}{1 + e^{-z}}
$$

and is fit by minimising cross-entropy. A coefficient $\beta_j = 0.4$ means a one-unit increase in $x_j$ multiplies the odds by $e^{0.4} \approx 1.49$, other features held fixed — the basis of scorecards and adverse-action reason codes.

### Trees, forests and boosting

A regression tree chooses splits minimising weighted within-node variance; a classification tree minimises impurity such as Gini, $G = 1 - \sum_k \hat{p}_k^2$, or entropy. Depth, minimum leaf size and pruning control complexity.

Random forest prediction averages $B$ trees, $\hat{f}(x) = \frac{1}{B}\sum_{b=1}^{B} T_b(x)$. If individual trees have variance $\sigma^2$ and pairwise correlation $\rho$, the average has variance $\rho\sigma^2 + \frac{1-\rho}{B}\sigma^2$: averaging removes the uncorrelated part, and random feature subsets exist precisely to lower $\rho$.

Gradient boosting builds an additive model $F_M(x) = F_0(x) + \sum_{m=1}^{M} \nu \, h_m(x)$, where each tree $h_m$ fits the negative gradient of the loss (residuals, for squared error) and $\nu$ is a shrinkage learning rate. XGBoost uses a second-order approximation with explicit regularisation on leaf count and weights:

$$
\mathcal{L}^{(t)} \approx \sum_i \left[g_i f_t(x_i) + \tfrac{1}{2} h_i f_t(x_i)^2\right] + \gamma T + \tfrac{1}{2}\lambda \sum_{j=1}^{T} w_j^2
$$

where $g_i, h_i$ are gradient and Hessian, $T$ is the number of leaves and $w_j$ leaf weights. LightGBM grows trees leaf-wise (splitting the leaf with largest gain), and speeds training with gradient-based one-side sampling (GOSS) and exclusive feature bundling (EFB), suiting large datasets.

## Worked example (hypothetical): credit default model choice

*All numbers in this section are hypothetical and illustrative.*

A lender scores 200,000 applicants monthly; 4% default, average loss per default ₹60,000, margin per good loan ₹4,000. Approving everyone loses $200{,}000 \times 0.04 \times 60{,}000 = ₹480$ million to defaults while earning $192{,}000 \times 4{,}000 = ₹768$ million margin.

Three candidate models, evaluated on a time-based holdout at a threshold rejecting the riskiest 10% (20,000 applicants):

- **Logistic regression** catches 38% of defaults in the rejected decile: rejected defaults $= 0.38 \times 8{,}000 = 3{,}040$, avoiding $3{,}040 \times 60{,}000 = ₹182.4$ million loss. Rejected good applicants $= 20{,}000 - 3{,}040 = 16{,}960$, forfeiting $16{,}960 \times 4{,}000 = ₹67.84$ million margin. Net gain versus approve-all: $182.4 - 67.84 = ₹114.56$ million.
- **Random forest** catches 42%: avoided loss $= 3{,}360 \times 60{,}000 = ₹201.6$ million; forfeited margin $= 16{,}640 \times 4{,}000 = ₹66.56$ million; net ₹135.04 million.
- **LightGBM** catches 46%: avoided loss $= 3{,}680 \times 60{,}000 = ₹220.8$ million; forfeited margin $= 16{,}320 \times 4{,}000 = ₹65.28$ million; net ₹155.52 million.

LightGBM earns about ₹41 million monthly more than logistic regression in this illustration — but the PM decision is not automatic. If regulation or partner banks require reason codes and monotonic, auditable scorecards, logistic regression (or a constrained, explainable boosting setup with SHAP-based reasons validated for fidelity) may be mandatory. Calibration also matters: if predicted probabilities set pricing or provisions, check calibration curves, not just ranking lift. And the threshold itself is a policy choice — rejecting 10% was assumed; the profit-maximising cutoff depends on the margin-to-loss ratio, here $4{,}000 : 60{,}000$, implying approval is worthwhile while $p(\text{default}) < \frac{4{,}000}{4{,}000 + 60{,}000} \approx 6.25\%$, if probabilities are calibrated.

## Comparison

| Algorithm | Strengths | Weaknesses | Best fit |
| --- | --- | --- | --- |
| Linear regression | Interpretable, fast, extrapolates | Additive only, outlier-sensitive | Continuous outcomes, baselines |
| Logistic regression | Calibrated-ish probabilities, scorecards, reason codes | Linear boundary, needs feature engineering | Credit, churn, regulated classification |
| Decision tree | Readable rules, handles interactions | High variance, step predictions | Rules extraction, small problems |
| Random forest | Robust, little tuning, handles noise | Large, slower, weaker extrapolation, less interpretable | Tabular default when tuning time is scarce |
| Gradient boosting | High tabular accuracy | Tuning-sensitive, overfits without care | Accuracy-critical tabular tasks |
| XGBoost | Regularised, second-order, mature | Slower on very large data | Tabular accuracy with governance controls |
| LightGBM | Fast, leaf-wise, large data | Can overfit small data, depth control needed | Large-scale tabular, frequent retraining |

## How to choose

Start with logistic regression as the interpretable baseline for classification and linear regression for continuous outcomes. Move to gradient boosting (XGBoost/LightGBM) for tabular data when accuracy matters and you can afford tuning plus monitoring. Use random forests when you want strong out-of-box performance with less tuning sensitivity. Every choice is a trade-off among accuracy, interpretability, latency, calibration, and maintenance cost — each dedicated page derives the maths, works a numerical example, and gives interview answers.

Add three PM checks to that sequence. First, data shape: classical methods shine on tabular, structured features; raw text, image or sequence data usually needs learned representations first, after which a classical head may still win. Second, constraints: latency budgets, model size on device, retraining frequency, and explainability duties to regulators, partners and customers. Third, lifecycle: who monitors drift, recalibrates, and owns rollback when the champion model degrades? A simpler model the team can govern beats a marginally better model nobody can explain or maintain.

Always benchmark on a time-based split with business-metric evaluation at the operating threshold, and keep the simple baseline in production shadow so degradation of the complex model is detectable.

## Failure modes

- **Leakage.** Features unavailable at decision time (future repayment behaviour, post-approval data) inflate every algorithm's offline score equally and fail identically live.
- **Uncalibrated scores used as probabilities.** Boosted trees rank well but their raw outputs often need Platt or isotonic calibration before pricing, provisioning or threshold economics.
- **Overfitting by tuning.** Searching hundreds of hyperparameter combinations against one validation set quietly overfits it; use nested or time-based validation and a final untouched test.
- **Extrapolation blindness.** Trees cannot predict beyond observed target ranges — dangerous for growth, pricing and risk under regime change, where linear trends may be safer.
- **Instability and fairness.** Small data changes flip tree structures; proxy features can encode protected attributes in any family. Audit outcomes by segment, not just overall AUC.
- **Class imbalance mishandling.** Resampling or class weights change effective priors and break calibration; correct thresholds and probabilities afterwards.
- **Drift without monitoring.** Fraud adversaries and macro shifts move feature distributions; monitor input drift, score drift and realised outcomes by cohort.

## Interview follow-ups

**1. Why does logistic regression persist in credit when boosting is more accurate?**
Interpretability, monotonic scorecards, reason codes, stability and regulatory acceptance. The accuracy gap must be weighed against governance, audit and customer-explanation requirements — and quantified in money, as in the worked example.

**2. Random forest versus gradient boosting — bias or variance?**
Forests mainly cut variance by averaging decorrelated deep trees. Boosting mainly cuts bias by sequentially fitting residuals with shallow trees, controlled by learning rate, depth and early stopping.

**3. When do trees beat linear models, and vice versa?**
Trees win with interactions, thresholds, mixed feature types and unscaled tabular data. Linear models win with smooth additive effects, small data, extrapolation needs, and strict interpretability.

**4. XGBoost versus LightGBM in production?**
LightGBM is typically faster and strong on large data via leaf-wise growth, GOSS and EFB; XGBoost is mature and regularised, sometimes steadier on smaller data. Benchmark both on your data, latency and retraining cadence rather than choosing by reputation.

**5. Your boosting model's AUC rose but profit fell. What happened?**
Possibly calibration worsened, the threshold was not re-optimised, the gain concentrated outside the operating region, or segment mix shifted. Evaluate business value at the deployed threshold, by cohort, on time-based data.

## Cheat sheet

- Linear/logistic: weighted sums; coefficients interpretable; engineer interactions yourself.
- Trees: recursive partitions; interactions free; no extrapolation; unstable alone.
- Forest = average decorrelated trees (variance down). Boosting = sequential residual correction (bias down).
- XGBoost: second-order, regularised. LightGBM: leaf-wise, GOSS + EFB, fast at scale.
- Choose by data shape, interpretability duties, calibration needs, latency and governance — benchmarked in business units at the operating threshold.

## Sources

- [The Elements of Statistical Learning](https://hastie.su.domains/ElemStatLearn/)
- [An Introduction to Statistical Learning](https://www.statlearning.com/)
- [scikit-learn documentation](https://scikit-learn.org/stable/)
- Chen & Guestrin, XGBoost: [https://arxiv.org/abs/1603.02754](https://arxiv.org/abs/1603.02754)
- LightGBM documentation: [https://lightgbm.readthedocs.io/en/stable/](https://lightgbm.readthedocs.io/en/stable/)
