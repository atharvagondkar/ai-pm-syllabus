---
title: linear/logistic regression, decision trees, random forests, gradient boosting (XGBoost/LightGBM
group: TRACK B — AI Product Management (core to frontier)
order: 89
---
# linear/logistic regression, decision trees, random forests, gradient boosting (XGBoost/LightGBM

> B1. AI/ML foundations [P0/L2]

## Definition

Linear regression predicts a continuous outcome as a weighted sum of features: ŷ = w·x + b, fit by minimising squared error. Logistic regression applies the sigmoid function to that sum to predict a probability: p = 1/(1+e^(−(w·x+b))), fit by minimising log loss. A decision tree recursively splits data on feature thresholds to minimise impurity (Gini/entropy) or variance, producing piecewise-constant predictions. A random forest averages many trees trained on bootstrap samples with random feature subsets, cutting variance. Gradient boosting (XGBoost, LightGBM, CatBoost) builds trees sequentially, each correcting the residual errors of the ensemble so far, with shrinkage (learning rate) and regularisation; it is the default champion on tabular business data.

## Intuition

Linear/logistic models draw one straight boundary: interpretable, stable, but blind to interactions unless you engineer them ("amount × country-risk"). A single tree is a flowchart: expressive, captures interactions, but high-variance — small data changes reshape it. Random forests stabilise flowcharts by voting. Gradient boosting is iterative error-correction: each new tree focuses on what the ensemble still gets wrong, which is powerful and also why it can overfit noise if depth, learning rate and rounds are not controlled with validation-based early stopping.

## How it works

Logistic regression coefficients are log-odds: a coefficient of 0.7 means odds multiply by e^0.7 ≈ 2.0 per unit feature increase — the language of credit scorecards, where regulators and risk teams demand explainability and monotonicity. Regularisation: L2 (ridge) shrinks coefficients, L1 (lasso) zeroes some out for feature selection. Linear models need scaled features and handled outliers; they extrapolate linearly, which can be dangerous or desirable.

Trees need no scaling, handle mixed types and missing values (XGBoost/LightGBM natively), and capture non-linearities automatically. Key hyperparameters: max depth (3–8 typical for boosting), learning rate (0.01–0.1), number of rounds with early stopping, subsample/colsample fractions, min child weight, L1/L2 penalties. LightGBM grows leaf-wise and is fast on large data; XGBoost level-wise with strong regularisation options; CatBoost handles categorical features elegantly. Random forests suit noisy data and need little tuning, but are larger/slower to serve and usually a few points behind tuned boosting.

Explainability: coefficients for linear models; SHAP values and partial-dependence plots for trees; reason codes for adverse-action notices in credit (top factors pushing risk up). Calibration: logistic regression is often better calibrated when well specified, but still check calibration; boosted trees usually need Platt/isotonic recalibration before probabilities feed expected-loss maths.

## Diagram

```text
[Tabular prediction task]
  +-- [Linear/logistic: interpretable]
  +-- [Trees / random forest]
  +-- [Gradient boosting (XGB/LGBM)]
  +-- [Validate, calibrate, explain]
```

## Worked example (hypothetical)

Hypothetical: credit default prediction, 400,000 loans, 60 features, default rate 4%. Validation results: logistic regression AUC 0.78, PR-AUC 0.31; random forest AUC 0.81, PR-AUC 0.36; LightGBM (depth 6, lr 0.05, early stopping at 640 rounds) AUC 0.835, PR-AUC 0.41. At the operating cutoff (approve if PD < 9%), LightGBM approves 71% with expected default among approved 3.1%, versus logistic 68% approval at 3.4%. Hypothetical value: 3% more approvals on 100,000 monthly applications = 3,000 loans × ₹6,000 margin = ₹1.8 crore/month gross, before losses. The PM still keeps logistic as challenger: it is the explainability fallback for regulators, a sanity check on drift, and cheap to serve. Model choice is performance × explainability × serving cost × governance, not AUC alone.

## Comparisons & trade-offs

| Model | Strengths | Weaknesses | Choose when |
|---|---|---|---|
| Linear/logistic | Interpretable, calibrated, stable, tiny | Misses interactions/non-linearity | Scorecards, small data, regulation |
| Decision tree | Readable rules | High variance, crude probabilities | Simple policy extraction |
| Random forest | Robust, low tuning | Bulky, behind boosting on accuracy | Noisy data, quick baseline |
| XGBoost/LightGBM | Best tabular accuracy, fast | Needs tuning + calibration; less transparent | Most tabular production ML |
| Neural net (tabular) | Embeddings for high cardinality | Data-hungry, tuning-heavy | Huge data, rich categoricals |

## Failure modes & traps

- Boosting without early stopping/validation: training AUC climbs while live performance rots.
- Feeding uncalibrated boosted scores into pricing or expected-loss formulas.
- One-hot encoding merchant IDs with 500k categories into a linear model; use target encoding with fold discipline or embeddings.
- Ignoring monotonicity: a credit model where higher income raises predicted default will fail risk review and common sense.
- Comparing models on AUC only when the operating region (low FPR) is what matters — compare partial AUC or precision at the threshold.
- Serving a 2GB forest with 200ms latency budget; model size is a product constraint.

## Interview follow-ups

**Q: Why does gradient boosting beat neural nets on tabular data?** A: Tabular features are heterogeneous with sharp thresholds and interactions trees exploit naturally; datasets are often modest; boosting's inductive bias fits this structure. Neural nets win where representation learning matters — text, image, audio — or with very large data and high-cardinality embeddings.

**Q: When would you ship logistic regression over LightGBM?** A: When explainability/regulation demands coefficients and reason codes, data is small, relationships are roughly linear, or serving/governance simplicity outweighs a small AUC gap. Often ship both: boosting as champion, logistic as challenger and fallback.

**Q: How do you prevent boosting overfit?** A: Validation-based early stopping, modest depth, learning-rate shrinkage, subsampling rows/columns, L1/L2 penalties, minimum leaf size, and time-based validation splits. Watch the train/validation gap.

**Q: How do you explain a boosted model's decline decision?** A: SHAP-based reason codes: top features pushing PD up, mapped to human language ("high utilisation, recent missed payments"), validated for stability and fairness. If reasons cannot be made faithful, that is a model-choice input, not a copywriting problem.

## Cheat sheet

- Logistic: p = sigmoid(w·x); coefficients = log-odds; naturally calibrated.
- Forest = averaged independent trees (variance cut); boosting = sequential error correction.
- LightGBM/XGBoost defaults: depth 4–8, lr 0.03–0.1, early stopping on validation.
- Recalibrate tree ensembles before using probabilities as money inputs.
- Choose on performance × explainability × latency × governance.
