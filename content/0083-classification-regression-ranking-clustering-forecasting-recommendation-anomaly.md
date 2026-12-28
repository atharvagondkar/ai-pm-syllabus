---
title: ML Task Taxonomy — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 83
---

# ML Task Taxonomy — Overview & Map

Classification, regression, ranking, clustering, forecasting, recommendation and anomaly detection are distinct task framings with distinct losses, metrics and failure modes. Bundled topics are split into dedicated deep dives below; recommendation systems continue in lesson 0107a/b. This hub explains how to frame a product problem as the right task — often the highest-leverage decision an AI PM makes, because framing determines what data you collect, what loss you optimise, and how success is measured.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Classification | [Classification](0083a-classification.html) | Scores vs decisions, calibration, cost thresholds |
| Regression & Forecasting | [Regression & Forecasting](0083b-regression-and-forecasting.html) | Quantiles, seasonality, rolling-origin evaluation |
| Ranking | [Ranking](0083c-ranking.html) | NDCG, position bias, retrieval cascade |
| Clustering & Anomaly Detection | [Clustering & Anomaly Detection](0083d-clustering-and-anomaly-detection.html) | Segments, alerts, precision@budget |
| Recommender Systems I | [Recommender Systems I](0107a-recommender-systems-collaborative-content-hybrid.html) | Collaborative/content/hybrid foundations |
| Recommender Systems II | [Recommender Systems II](0107b-recommender-ranking-cold-start-evaluation.html) | Ranking, cold start, evaluation |

## Definitions: framing by decision output

**Classification** predicts a discrete category or its probability: fraud or legitimate, churn or stay, merchant category. The model output should usually be a calibrated probability $p(y=1 \mid x)$; the decision (block, review, allow) is a separate threshold chosen from costs.

**Regression** predicts a continuous quantity: expected spend, credit limit utilisation, delivery time. **Forecasting** is regression over time, predicting future values of a series where order, seasonality, trend and leakage rules are special — you may only use information available at forecast time.

**Ranking** orders items by relevance or value: search results, feed posts, leads for a sales team. Only relative order matters, especially near the top, so a model can be excellent at ranking while its scores are meaningless as probabilities.

**Clustering** groups similar entities without labels: customer segments, merchant types, document topics. **Anomaly detection** flags rare, deviating cases: unusual transactions, system failures, account takeover signals. Both are usually unsupervised or semi-supervised, and both are judged by usefulness under an operational budget.

**Recommendation** is personalised ranking under sparsity: for each user, order items they have not consumed by predicted preference, using collaborative signals (users like you), content features, or hybrids. It inherits ranking's metrics and adds cold start, feedback loops and diversity concerns.

## Intuition: same data, different questions

Consider one payments dataset. Ask "is this transaction fraud?" and you have classification. Ask "how much will this user spend next month?" and you have regression. Ask "which 10 offers should this user see first?" and you have ranking/recommendation. Ask "what natural spending segments exist?" and you have clustering. Ask "what will total transaction volume be on Diwali week?" and you have forecasting. Ask "which accounts behave unlike anything seen before?" and you have anomaly detection.

The data did not change; the question did. Each framing implies a different label, loss, metric, error cost and user experience. A PM who asks engineering for "an AI model for offers" without specifying framing has delegated the most important product decision by accident.

## Formal theory

### Losses encode what errors cost

Classification with cross-entropy for predicted probability $p$ and label $y \in \{0,1\}$:

$$
\mathcal{L}_{\text{CE}} = -\left[y \log p + (1-y)\log(1-p)\right]
$$

Regression with squared error $\mathcal{L} = (y - \hat{y})^2$ targets the conditional mean $\mathbb{E}[y \mid x]$; absolute error $|y - \hat{y}|$ targets the median and resists outliers; quantile (pinball) loss at level $\tau$:

$$
\mathcal{L}_{\tau}(y, \hat{y}) = \max\left(\tau (y - \hat{y}), (\tau - 1)(y - \hat{y})\right)
$$

targets the $\tau$-quantile, which is what capacity planning usually needs — a P90 forecast, not a mean.

Ranking losses optimise order: pairwise losses penalise inverted pairs, listwise losses such as LambdaRank weight pairs by how much swapping them changes NDCG,

$$
\mathrm{DCG@k} = \sum_{i=1}^{k} \frac{2^{\mathrm{rel}_i} - 1}{\log_2(i+1)}, \qquad \mathrm{NDCG@k} = \frac{\mathrm{DCG@k}}{\mathrm{IDCG@k}}
$$

where $\mathrm{rel}_i$ is relevance at position $i$ and IDCG is the ideal ordering's DCG.

Clustering (k-means) minimises within-cluster squared distance $\sum_k \sum_{x_i \in C_k} \|x_i - \mu_k\|^2$. Anomaly detection often scores by negative log-likelihood or reconstruction error, $s(x) = -\log p_\theta(x)$, flagging the highest scores up to an alert budget. Recommendation commonly factorises a user–item matrix, $\hat{r}_{ui} = p_u^\top q_i + b_u + b_i$, learning user and item embeddings $p_u, q_i$ from observed interactions only — the missing entries are the prediction target, not zeros.

### Metrics must match the decision

Accuracy misleads under class imbalance; precision, recall, PR-AUC and calibration matter for fraud. Regression needs error in business units (MAE in rupees) plus interval coverage. Ranking needs NDCG@k or precision@k at the $k$ users actually see. Anomaly detection needs precision at the alert budget analysts can process. Forecasting needs rolling-origin evaluation: train on the past, test on the next window, roll forward — never random splits, which leak the future.

## Worked example (hypothetical): one fraud problem, three framings

*All numbers in this section are hypothetical and illustrative.*

A payments platform processes 1,000,000 transactions daily; 0.1% (1,000) are fraud, average fraud loss ₹2,000, so daily fraud exposure is $1{,}000 \times 2{,}000 = ₹2{,}000{,}000$. Blocking a legitimate transaction costs ₹50 in lost margin and support.

**As classification.** A model scores every transaction; at a chosen threshold it blocks 800 of 1,000 frauds (recall 80%) and 4,000 legitimate transactions. Net daily benefit versus blocking nothing: fraud prevented $800 \times 2{,}000 = ₹1{,}600{,}000$, minus false-block cost $4{,}000 \times 50 = ₹200{,}000$, equals ₹1,400,000. Precision is $800 / 4{,}800 \approx 16.7\%$ — low, yet economically excellent, which is why accuracy ($99.58\%$ here) is a useless headline.

**As ranking.** Analysts can review only 500 cases daily. Rank by expected loss, $p(\text{fraud}) \times \text{amount}$, not probability alone: a 10% chance on ₹50,000 (expected ₹5,000) outranks a 90% chance on ₹100 (expected ₹90). If the top 500 contain 350 frauds averaging ₹3,000, review prevents $350 \times 3{,}000 = ₹1{,}050{,}000$ before analyst cost — precision@500 is 70%, the metric that matches capacity.

**As anomaly detection.** For a new fraud pattern with no labels, anomaly scores flag the 500 strangest transactions; suppose 60 are the new fraud type. Precision@budget is only 12%, but these labels seed tomorrow's supervised model. The framing trades precision for discovery.

Same platform, three framings, three metrics, three staffing implications. Choosing among them — or sequencing anomaly discovery → supervised classification → ranked review queue — is the PM's job.

## Comparison

| Task | Output | Typical loss | Headline metric | Signature failure |
| --- | --- | --- | --- | --- |
| Classification | Probability / category | Cross-entropy | PR-AUC, calibration, cost at threshold | Threshold set without costs |
| Regression | Continuous value | Squared / absolute / quantile | MAE, quantile coverage | Mean forecast for capacity decisions |
| Forecasting | Future series + intervals | Quantile / sMAPE-style | Rolling-origin error, coverage | Random-split leakage |
| Ranking | Ordered list | Pairwise / listwise | NDCG@k, precision@k | Optimising beyond visible $k$ |
| Clustering | Groups | Within-cluster distance | Downstream lift, stability | Pretty, useless segments |
| Anomaly detection | Rarity score / alerts | Likelihood / reconstruction | Precision@alert budget | Alert volume beyond team capacity |
| Recommendation | Personalised ordered items | BPR / cross-entropy on interactions | NDCG, recall@k, online lift | Feedback loops, cold start |

## How to choose and sequence

Frame task from decision output: category, quantity/path, order, groups/alerts, personalised items. Framing errors cost more than algorithm choice; each page derives losses/metrics and worked economics.

Work backwards from the decision. Who acts on the output, how many items can they act on, what does each error type cost, and how quickly is feedback observed? If a human reviews a fixed queue, it is ranking under a budget. If an automatic action triggers, it is classification with a cost-derived threshold. If planning needs a range, forecast quantiles. If nobody can state the decision, clustering or anomaly detection may be exploration — label it as such, with a downstream test planned.

Sequence framings as the product matures: anomaly detection discovers new patterns, labels accumulate, supervised classification automates the known cases, ranking allocates scarce human attention, and recommendation personalises what each user sees. Revisit framing when costs, capacity or behaviour change; a threshold or queue size set for last year's volumes silently becomes wrong.

## Failure modes

- **Framing mismatch.** Treating a ranking problem as classification (predicting click probability, ignoring position bias and top-$k$), or a capacity problem as mean regression.
- **Metric gaming.** Accuracy under imbalance, AUC without calibration when thresholds drive money, NDCG at $k=100$ when users see 5.
- **Leakage.** Features recorded after the outcome; random splits in forecasting; target encoding computed on full data.
- **Feedback loops.** Recommendations narrow exposure, generating data that confirms the model; fraud blocks prevent labels for blocked segments.
- **Cold start and sparsity.** New users/items have no history; popularity fallbacks and content features must be designed, not improvised.
- **Unstable structure.** Clusters that reshuffle weekly break downstream campaigns and reporting built on segment identity.
- **Alert fatigue.** Anomaly systems tuned for recall overwhelm analysts, who then ignore alerts — effective recall falls to near zero.
- **Distribution shift.** Seasonality, festivals, policy changes and adversaries move $P(x,y)$; every framing needs drift monitoring tied to its metric.

## Interview follow-ups

**1. Classification or ranking for a review queue?**
Ranking by expected value under the queue budget. Classification scores are inputs; the decision is which $k$ cases humans see, so precision@k and expected loss prevented are the metrics.

**2. Why forecast quantiles instead of the mean?**
Capacity and risk decisions are asymmetric: understaffing costs more than overstaffing, or vice versa. A P90 forecast with checked coverage supports that trade-off; a mean hides it.

**3. How do you evaluate clustering or anomaly detection without labels?**
Downstream lift and precision at the operational budget, plus stability over time. Internal geometry metrics are diagnostics, not evidence of business value.

**4. What makes recommendation harder than generic ranking?**
Extreme sparsity, cold start, position and popularity bias in logged interactions, and feedback loops where the system shapes its own training data. Offline metrics must be paired with online experiments.

**5. When is anomaly detection the wrong framing?**
When labelled examples of the target event exist in quantity — supervised classification will be far more precise. Anomaly detection earns its place for novel, rare, or unlabelled failure modes.

## Cheat sheet

- Frame from the decision: category → classification; quantity → regression; future path → forecasting; order → ranking; groups → clustering; rarity → anomaly; personalised order → recommendation.
- Loss and metric must encode error costs and capacity, not convenience.
- Scores are not decisions: thresholds, queue sizes and alert budgets are product choices.
- Evaluate as deployed: time-based splits, visible $k$, real alert budget, calibrated probabilities.
- Sequence: discover (anomaly/clustering) → automate (classification) → allocate attention (ranking) → personalise (recommendation).

## Sources

- Hastie et al., Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- scikit-learn user guide: [https://scikit-learn.org/stable/user_guide.html](https://scikit-learn.org/stable/user_guide.html)
- Hyndman & Athanasopoulos, Forecasting: Principles and Practice: [https://otexts.com/fpp3/](https://otexts.com/fpp3/)
