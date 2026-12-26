---
title: classification, regression, ranking, clustering, forecasting, recommendation, anomaly detection
group: TRACK B — AI Product Management (core to frontier)
order: 83
---
# classification, regression, ranking, clustering, forecasting, recommendation, anomaly detection

> B1. AI/ML foundations [P0/L2]

## Definition

These are the canonical ML task types. Classification assigns a discrete label (fraud/not, intent category). Regression predicts a continuous number (expected loss, delivery time). Ranking orders items by relevance or value (search results, review queues). Clustering groups similar unlabelled items. Forecasting predicts a future time-series value (transaction volume, cash demand). Recommendation selects items for a user from a large catalogue, usually retrieval plus ranking. Anomaly detection flags rare items that deviate from normal patterns (unusual transactions, system failures). Choosing the right task framing is often worth more than model tuning: the same business problem framed differently yields different data needs, metrics and failure modes.

## Intuition

Ask what decision the output drives. If the decision is yes/no with asymmetric costs, it is classification plus threshold tuning. If humans will work a queue top-down, ranking quality at the top matters more than overall accuracy. If you need a number to plan capacity, it is forecasting, and the cost of over- vs under-prediction decides which quantile to predict. If nobody knows the categories yet, clustering is exploration. Framing errors are expensive: teams build a classifier when they needed a ranking, then wonder why the operations queue is full of low-value alerts.

## How it works

Classification metrics: precision, recall, F1, ROC-AUC, PR-AUC; output should usually be a calibrated probability, with the threshold chosen from costs. Regression metrics: MAE, RMSE (penalises large errors), MAPE; predict quantiles when costs are asymmetric. Ranking metrics: precision@k, recall@k, NDCG (discounts lower positions), MRR; training can be pointwise, pairwise or listwise. Clustering: k-means, hierarchical, DBSCAN; judged by downstream usefulness and stability, not silhouette score alone. Forecasting: trend/seasonality models (exponential smoothing, Prophet-style decompositions), gradient boosting with lag features, or deep models; always compare against a naive seasonal baseline and report prediction intervals. Recommendation: candidate generation (collaborative filtering, embeddings, rules) narrowing millions to hundreds, then a ranking model scoring for predicted engagement/value, then business rules (diversity, freshness, policy). Anomaly detection: statistical thresholds, isolation forests, autoencoder reconstruction error; the operating metric is alert precision at a review capacity the team can actually staff.

## Diagram

```text
[Task type chosen]
  +-- [Classify / regress / rank]
  +-- [Cluster / forecast]
  +-- [Recommend / detect anomaly]
  +-- [Metric fits task + cost]
```

## Worked example (hypothetical)

Hypothetical: a payments ops team reviews flagged transactions; capacity 300 reviews/day, fraud base rate 0.1% of 2,000,000 daily transactions = 2,000 frauds/day. Framing A, classification at a fixed threshold: flags 5,000/day at 30% precision — the queue overflows and reviewers cherry-pick. Framing B, ranking by fraud probability × amount (expected loss): top 300 reviewed, hypothetical precision@300 = 68%, catching 204 frauds including the largest. Framing C, anomaly detection alone: flags weird-but-legitimate behaviour (a customer buying a flight) at 5% precision — alert fatigue. The PM's insight: the scarce resource is reviewer attention, so the product is a ranking with expected-loss ordering, classification probability as an input, and anomaly signals as features. Same data, three framings, wildly different value.

## Comparisons & trade-offs

| Task | Output | Headline metric | Classic product use |
|---|---|---|---|
| Classification | Label / probability | PR-AUC, precision/recall | Fraud, churn, intent |
| Regression | Number | MAE / RMSE | Loss estimation, ETA |
| Ranking | Ordered list | NDCG, precision@k | Search, queues, feeds |
| Clustering | Groups | Downstream lift | Segmentation hypotheses |
| Forecasting | Future values + interval | MAPE vs naive baseline | Capacity, cash, staffing |
| Recommendation | Personalised shortlist | CTR, conversion, diversity | Commerce, content |
| Anomaly detection | Rarity score | Precision at review capacity | Monitoring, AML alerts |

## Failure modes & traps

- Optimising accuracy on imbalanced problems: predicting "not fraud" for everything is 99.9% accurate and useless.
- Forecasting without a naive baseline; fancy models often lose to "same as last week".
- Clustering on whatever data is handy, then naming clusters into existence ("power users") without behavioural validation.
- Recommendation systems optimising clicks into filter bubbles and clickbait; include diversity and long-term value metrics.
- Anomaly alerts with no capacity planning: 10,000 alerts/day for a 5-person team means the real system is random sampling.

## Interview follow-ups

**Q: How do you decide the framing for a new ML feature?** A: Start from the decision and the scarce resource: binary action → classification with cost-based threshold; human queue → ranking by expected value; planning number → forecasting with intervals; unknown structure → clustering as exploration. Then check labels exist for that framing.

**Q: Classification vs ranking for a fraud queue?** A: Ranking, because reviewer capacity is fixed and value concentrates at the top. I still need calibrated probabilities to compute expected loss (probability × amount) for ordering and for auto-block thresholds.

**Q: How do you evaluate a forecast?** A: Backtest on rolling windows, compare MAPE/MAE against seasonal-naive, check interval coverage (do 80% intervals contain truth ~80% of the time?), and measure the business cost of over- vs under-forecasting separately.

**Q: When is anomaly detection the wrong tool?** A: When labelled examples of the bad thing exist — then supervised classification/ranking will beat generic weirdness — and when "anomalous" mostly means "valuable customer behaving unusually", generating insulting false alarms.

## Cheat sheet

- Frame by decision + scarce resource, not by fashionable algorithm.
- Imbalanced classification: PR-AUC and precision/recall, never raw accuracy.
- Queues need ranking by expected value; capacity sets k.
- Forecasts need naive baselines and prediction intervals.
- Recommendation = retrieval → ranking → business rules.
