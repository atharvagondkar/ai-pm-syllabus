---
title: Linear Regression — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 89.1
---

# Linear Regression — Complete Deep Dive

Linear regression is the workhorse model every AI product manager must understand deeply, not as a trivia definition but as a decision tool. It predicts a continuous number — revenue, latency, churn risk score before thresholding, time to resolve a ticket, fraud loss amount, demand tomorrow — from one or more input features. It is also the foundation on which logistic regression, regularized models, generalized linear models, neural network output layers, causal adjustment, A/B test covariate adjustment, and much of modern machine learning diagnostics are built. If you cannot explain what a coefficient means, when it lies, why regularization helps, and how to judge whether the model is good enough to ship, you will misread almost every model review that follows.

This lesson takes you from intuition to derivation to product judgment. By the end you should be able to derive the ordinary least squares solution, state the Gauss–Markov assumptions and what breaks when each fails, implement the model in scikit-learn, choose between Ridge, Lasso, and Elastic Net, interpret metrics without being fooled by them, and defend a shipping decision in an interview or a launch review.

## 1. Intuition: the best straight-line summary

Imagine plotting advertising spend against sign-ups for many weeks. The points form a cloud trending upward. Linear regression draws the single straight line through that cloud that comes closest to all points overall, where closeness is measured by squared vertical distance. Vertical matters because we are predicting the outcome from the inputs: the error we care about is how far our predicted outcome is from the actual outcome, not the perpendicular distance to the line.

Three ideas hide inside that picture. First, the model is a conditional mean model: it estimates the average outcome for given inputs, not the outcome for any specific individual. Second, each coefficient is a slope: the expected change in the outcome when that feature increases by one unit while every other feature in the model is held fixed. Third, the residual — actual minus predicted — is everything the model did not explain: noise, missing features, nonlinearity, and measurement error bundled together. Good regression work is largely the art of interrogating residuals.

<svg viewBox="0 0 640 360" width="100%" height="auto" role="img" aria-label="Scatter plot of five points with a fitted regression line and dashed residual lines" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
  <line x1="70" y1="320" x2="590" y2="320" stroke="currentColor" stroke-width="1.5"/>
  <line x1="70" y1="320" x2="70" y2="30" stroke="currentColor" stroke-width="1.5"/>
  <text x="330" y="350" text-anchor="middle" fill="currentColor" font-size="14">Feature x</text>
  <text x="24" y="175" text-anchor="middle" fill="currentColor" font-size="14" transform="rotate(-90 24 175)">Outcome y</text>
  <line x1="70" y1="248" x2="590" y2="56" stroke="currentColor" stroke-width="2.5"/>
  <g stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" opacity="0.65">
    <line x1="157" y1="240" x2="157" y2="216"/>
    <line x1="243" y1="160" x2="243" y2="184"/>
    <line x1="330" y1="120" x2="330" y2="152"/>
    <line x1="417" y1="160" x2="417" y2="120"/>
    <line x1="503" y1="80" x2="503" y2="88"/>
  </g>
  <g fill="currentColor">
    <circle cx="157" cy="240" r="6"/>
    <circle cx="243" cy="160" r="6"/>
    <circle cx="330" cy="120" r="6"/>
    <circle cx="417" cy="160" r="6"/>
    <circle cx="503" cy="80" r="6"/>
  </g>
  <text x="455" y="55" fill="currentColor" font-size="14">Fitted line</text>
  <text x="345" y="105" fill="currentColor" font-size="13">Residual</text>
  <g fill="currentColor" font-size="12" text-anchor="middle">
    <text x="157" y="340">1</text><text x="243" y="340">2</text><text x="330" y="340">3</text><text x="417" y="340">4</text><text x="503" y="340">5</text>
  </g>
</svg>

*Figure 1: Five observations, the least-squares line, and dashed vertical residuals. Squaring those residuals and minimizing their sum defines the fit.*

## 2. Formal definition

For a single feature, the model for observation $i$ is:

$$y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$$

Here $y_i$ is the outcome, $x_i$ is the feature, $\beta_0$ is the intercept (the predicted mean outcome when $x_i = 0$), $\beta_1$ is the slope, and $\varepsilon_i$ is the unobserved error term capturing everything else. The prediction is $\hat{y}_i = \hat{\beta}_0 + \hat{\beta}_1 x_i$, and the residual is $e_i = y_i - \hat{y}_i$. Note the distinction: errors are theoretical and unobserved; residuals are computed from data after fitting.

With $p$ features, the multiple regression model is:

$$y_i = \beta_0 + \beta_1 x_{i1} + \beta_2 x_{i2} + \cdots + \beta_p x_{ip} + \varepsilon_i$$

In matrix form, stacking all $n$ observations, with a column of ones in the design matrix $X$ for the intercept:

$$y = X\beta + \varepsilon, \qquad \hat{y} = X\hat{\beta}, \qquad e = y - \hat{y}$$

The word linear refers to linearity in the parameters $\beta$, not necessarily in the raw features. A model such as $\hat{y} = \beta_0 + \beta_1 x + \beta_2 x^2$ is still linear regression, because it is a linear combination of basis functions with unknown coefficients. This is why feature engineering — polynomials, splines, interactions, log transforms, one-hot encodings — extends linear regression so far without leaving the framework. A product manager who hears linear should not hear simplistic; they should ask which basis functions were used.

## 3. Ordinary least squares and the normal equations

Ordinary least squares, or OLS, chooses coefficients that minimize the sum of squared residuals:

$$\hat{\beta} = \arg\min_{\beta} \sum_{i=1}^{n} (y_i - x_i^{\top}\beta)^2 = \arg\min_{\beta} \|y - X\beta\|^2$$

Why squares? Three reasons. Squaring penalizes large errors disproportionately, which matches many business costs where a huge miss is worse than several small ones. It makes the objective smooth and differentiable, yielding a closed-form solution. And under Gaussian errors, minimizing squared error is exactly maximum likelihood estimation, connecting OLS to probabilistic inference.

Expand the objective as a quadratic form:

$$S(\beta) = (y - X\beta)^{\top}(y - X\beta) = y^{\top}y - 2\beta^{\top}X^{\top}y + \beta^{\top}X^{\top}X\beta$$

Take the gradient with respect to $\beta$ and set it to zero:

$$\nabla S(\beta) = -2X^{\top}y + 2X^{\top}X\beta = 0$$

This gives the normal equations:

$$X^{\top}X\hat{\beta} = X^{\top}y$$

If $X^{\top}X$ is invertible — meaning no feature is an exact linear combination of the others — the unique solution is:

$$\hat{\beta} = (X^{\top}X)^{-1}X^{\top}y$$

Geometrically, $\hat{y}$ is the orthogonal projection of $y$ onto the column space of $X$. The normal equations say exactly that the residual vector is orthogonal to every column of $X$: $X^{\top}e = 0$. That orthogonality is a powerful diagnostic and algebraic tool. It implies, when an intercept is included, that residuals sum to zero and that the average prediction equals the average outcome on training data.

For simple regression with one feature, the closed form reduces to formulas worth memorizing:

$$\hat{\beta}_1 = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n}(x_i - \bar{x})^2}, \qquad \hat{\beta}_0 = \bar{y} - \hat{\beta}_1\bar{x}$$

The slope is covariance divided by variance. The fitted line always passes through the point of means $(\bar{x}, \bar{y})$. In practice, software rarely inverts $X^{\top}X$ directly because that can be numerically unstable when features are correlated or badly scaled; QR decomposition or singular value decomposition is preferred. As a PM, the practical translation is: highly correlated features make coefficients unstable even when predictions look fine.

## 4. Gauss–Markov assumptions

The Gauss–Markov theorem states that under certain assumptions, OLS is BLUE: the Best Linear Unbiased Estimator, meaning among all linear unbiased estimators it has the smallest variance. The assumptions are:

1. **Linearity in parameters and correct specification:** the conditional mean of $y$ given $X$ is truly $X\beta$. If the true relationship is curved and you fit a straight line, coefficients are biased summaries and residuals will show structure.
2. **Exogeneity:** $E[\varepsilon \mid X] = 0$. Errors are uncorrelated with features. This is the assumption that fails with omitted variables, simultaneity, and measurement error — and it is why a regression coefficient is not automatically a causal effect.
3. **No perfect multicollinearity:** $X$ has full column rank. Exact duplicates or linear combinations make coefficients unidentified.
4. **Homoscedasticity:** $\mathrm{Var}(\varepsilon_i \mid X) = \sigma^2$, constant error variance. If variance grows with $x$ (heteroscedasticity), OLS remains unbiased but is no longer most efficient, and standard errors are wrong unless corrected.
5. **No autocorrelation:** errors are uncorrelated across observations. Time series and clustered data (users within accounts, transactions within merchants) commonly violate this.

Normality of errors is not required for Gauss–Markov, but it is required for exact small-sample $t$ and $F$ inference and for prediction intervals. With large samples, central limit arguments relax it.

What breaks in products? Fraud amounts are heteroscedastic: variance explodes for large transactions, so OLS chases whales. User-level data clustered by household breaks independence, so naive p-values overstate confidence. A/B test regressions that condition on post-treatment variables break exogeneity and can reverse the estimated treatment effect. Knowing which assumption a stakeholder is implicitly relying on is often the whole argument.

Under the assumptions, the sampling variance of the estimator is:

$$\mathrm{Var}(\hat{\beta} \mid X) = \sigma^2 (X^{\top}X)^{-1}, \qquad \hat{\sigma}^2 = \frac{\sum_{i=1}^{n} e_i^2}{n - p - 1}$$

Standard errors are square roots of the diagonal of that matrix. The $t$-statistic for a coefficient is $\hat{\beta}_j / \mathrm{SE}(\hat{\beta}_j)$. Confidence intervals, not point estimates alone, should drive decisions: a slope of $0.8$ with a standard error of $0.28$ is a very different bet from the same slope with a standard error of $0.8$.

## 5. Gradient descent: fitting without a closed form

When $p$ is huge, data streams, or the loss is modified, we fit iteratively. The gradient of the mean squared error loss $L(\beta) = \frac{1}{n}\|y - X\beta\|^2$ is:

$$\nabla L(\beta) = -\frac{2}{n}X^{\top}(y - X\beta)$$

Gradient descent updates coefficients opposite the gradient, scaled by a learning rate $\eta$:

$$\beta^{(t+1)} = \beta^{(t)} - \eta \nabla L(\beta^{(t)}) = \beta^{(t)} + \frac{2\eta}{n}X^{\top}(y - X\beta^{(t)})$$

Too large an $\eta$ diverges; too small crawls. Feature scaling matters enormously here: if one feature is income in rupees and another is a binary flag, the loss surface is a narrow valley and descent zigzags. Standardizing features to mean zero and unit variance, or using adaptive optimizers, fixes much of this. Stochastic gradient descent uses mini-batches to estimate the gradient, trading noise for speed and enabling online learning. This exact update, with a different loss and activation, is how neural networks train — linear regression is your first honest look at optimization.

## 6. Regularization: Ridge, Lasso, Elastic Net

OLS minimizes training error, but with many features it overfits: coefficients become large, cancelling each other, and generalize poorly. Regularization adds a penalty on coefficient size, accepting a little bias to reduce variance — often lowering test error.

**Ridge regression** penalizes squared coefficients (an $L_2$ penalty):

$$\hat{\beta}^{\text{ridge}} = \arg\min_{\beta} \|y - X\beta\|^2 + \lambda \sum_{j=1}^{p} \beta_j^2 = (X^{\top}X + \lambda I)^{-1}X^{\top}y$$

Adding $\lambda I$ guarantees invertibility and shrinks coefficients smoothly toward zero, especially along directions where data vary little. Ridge keeps all features, which suits dense signals where many features each contribute a little. The intercept is conventionally not penalized.

**Lasso** penalizes absolute values (an $L_1$ penalty):

$$\hat{\beta}^{\text{lasso}} = \arg\min_{\beta} \|y - X\beta\|^2 + \lambda \sum_{j=1}^{p} |\beta_j|$$

The geometry of the $L_1$ constraint — a diamond with corners on axes — makes solutions sparse: many coefficients become exactly zero. Lasso therefore performs feature selection, producing interpretable models. Its weakness: among a group of highly correlated features it tends to pick one arbitrarily and drop the rest, which can look unstable across retrains.

**Elastic Net** combines both:

$$\hat{\beta}^{\text{en}} = \arg\min_{\beta} \|y - X\beta\|^2 + \lambda\left[\alpha \sum_{j=1}^{p} |\beta_j| + (1-\alpha)\sum_{j=1}^{p} \beta_j^2\right]$$

With mixing parameter $\alpha$ between $0$ and $1$, Elastic Net keeps sparsity while grouping correlated features more gracefully than Lasso alone. In all three, $\lambda$ controls strength and must be chosen by cross-validation, never by training error, and features must be standardized first or the penalty punishes features merely for their units. Product translation: regularization is a deliberate decision about how much complexity the data can support; the chosen $\lambda$ and validation scheme belong in every model review.

## 7. Metrics: R-squared, adjusted R-squared, MSE, MAE

Define total sum of squares $\mathrm{SST} = \sum_i (y_i - \bar{y})^2$, explained sum of squares $\mathrm{SSR} = \sum_i (\hat{y}_i - \bar{y})^2$, and error sum of squares $\mathrm{SSE} = \sum_i e_i^2$. With an intercept, $\mathrm{SST} = \mathrm{SSR} + \mathrm{SSE}$.

$$R^2 = 1 - \frac{\mathrm{SSE}}{\mathrm{SST}}, \qquad \mathrm{MSE} = \frac{1}{n}\sum_{i=1}^{n} e_i^2, \qquad \mathrm{RMSE} = \sqrt{\mathrm{MSE}}, \qquad \mathrm{MAE} = \frac{1}{n}\sum_{i=1}^{n} |e_i|$$

$R^2$ is the proportion of outcome variance explained relative to predicting the mean. It is scale-free and intuitive, but it never decreases when features are added to training data, says nothing about bias or calibration, and can be high while absolute errors remain commercially useless. Adjusted $R^2$ penalizes feature count:

$$R^2_{\text{adj}} = 1 - (1 - R^2)\frac{n - 1}{n - p - 1}$$

MSE and RMSE punish large errors heavily; RMSE is in outcome units, so it reads as a typical error magnitude with extra weight on big misses. MAE treats all errors proportionally and is robust to outliers; its minimizer is the conditional median rather than the mean. Choosing between them is a business decision: if a single huge under-forecast causes a stock-out or a liquidity breach, RMSE-like thinking fits; if cost is linear in error, MAE fits. Always report a baseline (predicting the mean or last period), evaluate on held-out data, and segment metrics — an aggregate RMSE can hide catastrophic performance for high-value users, a new geography, or a protected segment.

## 8. Worked numerical example, step by step

Take five observations: $x = [1, 2, 3, 4, 5]$ and $y = [2, 4, 5, 4, 6]$.

**Step 1: means.** $\bar{x} = 15/5 = 3$ and $\bar{y} = 21/5 = 4.2$.

**Step 2: slope.** Deviations in $x$ are $[-2, -1, 0, 1, 2]$; deviations in $y$ are $[-2.2, -0.2, 0.8, -0.2, 1.8]$. Cross-products sum to $4.4 + 0.2 + 0 - 0.2 + 3.6 = 8.0$. Squared $x$ deviations sum to $4 + 1 + 0 + 1 + 4 = 10$. Therefore:

$$\hat{\beta}_1 = \frac{8.0}{10} = 0.8$$

**Step 3: intercept.** $\hat{\beta}_0 = 4.2 - 0.8 \times 3 = 4.2 - 2.4 = 1.8$. The fitted line is $\hat{y} = 1.8 + 0.8x$.

**Step 4: predictions and residuals.** Predictions are $[2.6, 3.4, 4.2, 5.0, 5.8]$. Residuals are $[-0.6, 0.6, 0.8, -1.0, 0.2]$, which sum to $0$, as orthogonality requires.

**Step 5: error metrics.** $\mathrm{SSE} = 0.36 + 0.36 + 0.64 + 1.00 + 0.04 = 2.4$. $\mathrm{MSE} = 2.4/5 = 0.48$. $\mathrm{RMSE} = \sqrt{0.48} \approx 0.693$. $\mathrm{MAE} = (0.6 + 0.6 + 0.8 + 1.0 + 0.2)/5 = 3.2/5 = 0.64$.

**Step 6: R-squared.** $\mathrm{SST} = 4.84 + 0.04 + 0.64 + 0.04 + 3.24 = 8.8$. So $R^2 = 1 - 2.4/8.8 \approx 1 - 0.273 = 0.727$. The model explains about $72.7\%$ of variance in this tiny sample. Adjusted $R^2 = 1 - (1 - 0.727) \times 4/3 \approx 1 - 0.364 = 0.636$.

**Step 7: uncertainty.** $\hat{\sigma}^2 = 2.4/(5-2) = 0.8$. The standard error of the slope is $\sqrt{0.8/10} = \sqrt{0.08} \approx 0.283$. The $t$-statistic is $0.8/0.283 \approx 2.83$. With only five points, that is suggestive, not conclusive — a lesson in itself: impressive $R^2$ on tiny data deserves skepticism, and any shipping decision needs held-out evaluation.

**Step 8: prediction.** At $x = 6$, $\hat{y} = 1.8 + 4.8 = 6.6$. This is extrapolation beyond the observed range $1$ to $5$; the line may bend in reality, and honest communication flags that.

## 9. Code with scikit-learn

```python
import numpy as np
from sklearn.linear_model import LinearRegression, Ridge, Lasso, ElasticNet
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.metrics import mean_squared_error, mean_absolute_error, r2_score

X = np.array([[1], [2], [3], [4], [5]], dtype=float)
y = np.array([2, 4, 5, 4, 6], dtype=float)

model = LinearRegression()
model.fit(X, y)
print(model.intercept_, model.coef_)        # 1.8 [0.8]
pred = model.predict(X)
print(mean_squared_error(y, pred))          # 0.48
print(mean_absolute_error(y, pred))         # 0.64
print(r2_score(y, pred))                    # 0.7272...

# Regularized models: scale first, choose strength by cross-validation.
# With real data, split before fitting anything to avoid leakage.
# X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
ridge = make_pipeline(StandardScaler(), Ridge(alpha=1.0))
lasso = make_pipeline(StandardScaler(), Lasso(alpha=0.1))
enet = make_pipeline(StandardScaler(), ElasticNet(alpha=0.1, l1_ratio=0.5))
```

Note the pipeline discipline: the scaler is fit inside the pipeline so that during cross-validation it learns only from training folds. Fitting a scaler or imputer on the full dataset before splitting leaks information and inflates validation scores — one of the most common silent errors in product ML.

## 10. Comparisons that matter

| Approach | Strength | Weakness | Choose when |
|---|---|---|---|
| OLS | Unbiased under assumptions, interpretable, fast | Overfits with many or correlated features | Few features, inference matters |
| Ridge | Stable with collinearity, smooth shrinkage | Keeps all features, less interpretable | Dense signal, correlated features |
| Lasso | Sparse, feature selection, interpretable | Arbitrary among correlated features | Many irrelevant features |
| Elastic Net | Sparsity plus grouping | Two hyperparameters to tune | Correlated groups plus sparsity |
| Gradient boosting | Captures nonlinearity and interactions | Less interpretable, more tuning, latency | Accuracy dominates and data is plentiful |
| Logistic regression | Probabilities for binary outcomes | Still linear in log-odds | Classification, not continuous outcomes |

Linear regression versus a tree ensemble is not a morality contest. A linear model that is calibrated, explainable to regulators, cheap to serve, and within a few percent of a black box on the business metric often wins in fintech, pricing, and risk. Conversely, if interactions dominate — fraud patterns, recommendation ranking — insisting on linearity leaves money on the table. The PM skill is quantifying that trade-off on held-out data in business units.

## 11. Failure modes and diagnostics

**Outliers and leverage.** Because errors are squared, one extreme point can drag the line. Check residual plots, Cook's distance, and whether the outlier is data error or the most important customer segment. Robust losses such as Huber, or transforming the outcome, may help.

**Nonlinearity.** Residuals plotted against fitted values should look like unstructured noise. A U-shape means missing curvature; add polynomial or spline terms, or switch model families.

**Multicollinearity.** Variance inflation factors above roughly $5$ to $10$ warn that coefficients are unstable. Predictions may still be fine within the data distribution, but coefficient storytelling becomes fiction. Ridge or feature consolidation helps.

**Leakage.** A feature that encodes the outcome — refund status predicting churn label defined by refunds — produces spectacular validation scores and production collapse. Audit feature timestamps ruthlessly.

**Distribution shift and extrapolation.** A model trained on metro users may fail in rural expansion; a demand model trained pre-festival fails during it. Monitor input drift, residual drift by segment, and retrain triggers.

**Causal misreading.** A coefficient on marketing spend in an observational regression reflects targeting as well as effect. For causal claims you need randomization, a credible identification strategy, or at minimum explicit confounder control and sensitivity analysis.

**Heteroscedasticity and clustering.** Wrong standard errors produce false confidence. Use heteroscedasticity-robust or cluster-robust standard errors where appropriate, and weighted least squares when variance structure is known.

## 12. PM decisions and metrics

Frame the model as a decision: what action changes based on the prediction, what does an error cost in each direction, and what is the baseline policy? A demand forecast feeding inventory has asymmetric costs; a credit-loss estimate feeding provisions has regulatory constraints; a latency prediction feeding autoscaling has tail costs, so predicting the mean may be wrong and quantile regression may be the right tool.

Set success metrics before modeling: primary business metric, guardrail metrics (fairness across segments, calibration, latency, cost to serve), and the minimum improvement worth shipping. Demand held-out evaluation that mimics production: time-based splits for forecasting, group splits when users repeat, and no leakage. Ask for coefficient stability across folds, residual analysis by segment, and a rollback plan. Decide the retraining cadence and ownership. Finally, communicate uncertainty: a forecast of $6.6$ with a wide interval supports a different inventory bet than the same point forecast with a narrow one.

In interviews and launch reviews alike, the strongest PMs translate: RMSE improved from $0.90$ to $0.69$ becomes fewer stock-outs, lower buffer inventory, or a quantified revenue effect — with assumptions stated.

## 13. Interview questions with answers and follow-ups

**Q1. Derive the OLS estimator.** Answer: minimize $\|y - X\beta\|^2$, expand the quadratic, take the gradient $-2X^{\top}y + 2X^{\top}X\beta$, set to zero for the normal equations $X^{\top}X\hat{\beta} = X^{\top}y$, and invert if full rank. Follow-up: what if $X^{\top}X$ is singular? Coefficients are unidentified due to perfect collinearity; use Ridge, drop features, or a pseudoinverse, and do not interpret individual coefficients.

**Q2. Why squared loss instead of absolute loss?** Answer: smoothness, closed form, Gaussian maximum likelihood, heavy penalty on large errors. Follow-up: when is MAE better? With outliers or linear error costs; its optimum is the conditional median, fitted by quantile or iteratively reweighted methods.

**Q3. Ridge versus Lasso?** Answer: Ridge shrinks smoothly and keeps all features, handling collinearity; Lasso yields exact zeros and feature selection but picks arbitrarily among correlated features. Follow-up: how choose $\lambda$? Cross-validation on held-out folds, with scaling inside the pipeline; report sensitivity, not just the optimum.

**Q4. $R^2$ is $0.95$. Ship it?** Answer: not yet. Ask about leakage, held-out versus training $R^2$, baseline, absolute error in business units, segment performance, calibration, and shift. Follow-up: can $R^2$ be negative? Yes, on test data, if predictions are worse than predicting the mean.

**Q5. A coefficient flips sign when a feature is added. Why?** Answer: confounding or collinearity; the first model omitted a correlated variable, or the two features compete. Follow-up: which sign is right? It depends on the causal structure; for prediction, judge by held-out error; for explanation, draw the causal graph.

**Q6. How does linear regression relate to neural networks?** Answer: a single neuron with identity activation trained on MSE is linear regression; stacking layers with nonlinear activations generalizes it, trained by gradient descent. Follow-up: why scale features for gradient descent? To condition the loss surface so one learning rate works across directions.

**Q7. Your residuals fan out as fitted values grow. Response?** Answer: heteroscedasticity; consider log-transforming the outcome, weighted least squares, robust standard errors, and checking whether high-value segments need their own model. Follow-up: does it bias coefficients? Not under exogeneity, but efficiency and inference suffer.

## 14. Practice problems with solutions

**Problem 1.** Using the worked example, predict at $x = 0$ and interpret. Solution: $\hat{y} = 1.8$. It is the estimated mean outcome at $x = 0$, but $0$ lies outside the observed range, so treat it as a mathematical anchor, not necessarily a meaningful baseline.

**Problem 2.** A model has $\mathrm{SSE} = 40$, $\mathrm{SST} = 100$, $n = 21$, $p = 4$. Compute $R^2$ and adjusted $R^2$. Solution: $R^2 = 1 - 40/100 = 0.60$. Adjusted: $1 - 0.40 \times 20/16 = 1 - 0.50 = 0.50$. The gap warns that features are consuming degrees of freedom.

**Problem 3.** Errors are $[2, -2, 2, -2]$. Compute MSE and MAE and comment. Solution: MSE $= (4+4+4+4)/4 = 4$, RMSE $= 2$, MAE $= 2$. When all errors have equal magnitude, RMSE equals MAE; RMSE exceeds MAE exactly when error sizes vary, with big errors dominating.

**Problem 4.** Two features are exact duplicates. What happens to OLS and Ridge? Solution: $X^{\top}X$ is singular, OLS coefficients are unidentified (infinitely many splits between the duplicates give identical predictions), while Ridge adds $\lambda I$, restoring invertibility and splitting weight between them.

**Problem 5.** A PM reports training $R^2 = 0.99$ with $500$ features and $600$ rows. Your response? Solution: near-certain overfitting; demand cross-validated metrics, a simpler baseline, regularization, and a leakage audit before any launch discussion.

## 15. Cheat sheet

| Concept | Formula or rule |
|---|---|
| Model | $\hat{y} = \beta_0 + \beta_1 x_1 + \cdots + \beta_p x_p$ |
| OLS objective | $\min_{\beta} \lVert y - X\beta \rVert^2$ |
| Normal equations | $X^{\top}X\hat{\beta} = X^{\top}y$ |
| Simple slope | $\hat{\beta}_1 = \sum (x_i-\bar{x})(y_i-\bar{y}) / \sum (x_i-\bar{x})^2$ |
| Ridge | $\lVert y-X\beta \rVert^2 + \lambda\sum \beta_j^2$ |
| Lasso | $\lVert y-X\beta \rVert^2 + \lambda\sum \lvert \beta_j \rvert$ |
| $R^2$ | $1 - \mathrm{SSE}/\mathrm{SST}$ |
| Adjusted $R^2$ | $1 - (1-R^2)(n-1)/(n-p-1)$ |
| RMSE / MAE | $\sqrt{\mathrm{MSE}}$ / mean absolute residual |
| Gradient update | $\beta \leftarrow \beta + \frac{2\eta}{n}X^{\top}(y-X\beta)$ |
| Golden rules | Scale before penalizing; validate out-of-sample; plot residuals; never read causality off a coefficient alone |

## 16. Mastery check

You have mastered this lesson when you can, without notes: derive the normal equations; compute slope, intercept, predictions, SSE, MSE, MAE, $R^2$, and adjusted $R^2$ for a five-point dataset by hand; state each Gauss–Markov assumption with a product example of its violation; explain Ridge, Lasso, and Elastic Net geometry and when each wins; write leakage-safe scikit-learn code with scaling inside a pipeline; diagnose nonlinearity, heteroscedasticity, collinearity, and leakage from residual evidence; and translate an RMSE improvement into a business decision with guardrails, uncertainty, and a rollback plan. If any item feels shaky, redo the worked example with new numbers and re-derive rather than re-reading — regression is learned by computing.

## Sources

- Hastie, Tibshirani, and Friedman, *The Elements of Statistical Learning*: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- James, Witten, Hastie, and Tibshirani, *An Introduction to Statistical Learning*: [https://www.statlearning.com/](https://www.statlearning.com/)
- scikit-learn documentation, LinearRegression: [https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)
- scikit-learn documentation, Ridge: [https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html)
- scikit-learn documentation, Lasso: [https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Lasso.html](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Lasso.html)
