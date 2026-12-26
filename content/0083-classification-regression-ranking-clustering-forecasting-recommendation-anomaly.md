---
title: ML Task Taxonomy — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 83
---

# ML Task Taxonomy — Overview & Map

Classification, regression, ranking, clustering, forecasting, recommendation and anomaly detection are distinct task framings with distinct losses, metrics and failure modes. Bundled topics are split into dedicated deep dives below; recommendation systems continue in lesson 0107a/b.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Classification | [Classification](0083a-classification.html) | Scores vs decisions, calibration, cost thresholds |
| Regression & Forecasting | [Regression & Forecasting](0083b-regression-and-forecasting.html) | Quantiles, seasonality, rolling-origin evaluation |
| Ranking | [Ranking](0083c-ranking.html) | NDCG, position bias, retrieval cascade |
| Clustering & Anomaly Detection | [Clustering & Anomaly Detection](0083d-clustering-and-anomaly-detection.html) | Segments, alerts, precision@budget |
| Recommender Systems I | [Recommender Systems I](0107a-recommender-systems-collaborative-content-hybrid.html) | Collaborative/content/hybrid foundations |
| Recommender Systems II | [Recommender Systems II](0107b-recommender-ranking-cold-start-evaluation.html) | Ranking, cold start, evaluation |

## How to choose and sequence

Frame task from decision output: category, quantity/path, order, groups/alerts, personalised items. Framing errors cost more than algorithm choice; each page derives losses/metrics and worked economics.

## Sources

- Hastie et al., Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- scikit-learn user guide: [https://scikit-learn.org/stable/user_guide.html](https://scikit-learn.org/stable/user_guide.html)
