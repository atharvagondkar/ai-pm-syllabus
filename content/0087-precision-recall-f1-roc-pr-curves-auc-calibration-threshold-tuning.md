---
title: Classification Metrics — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 87
---

# Classification Metrics — Overview & Map

Precision/recall/F1, ROC/PR curves and AUC, calibration, and threshold tuning are split into four dedicated deep dives, because each answers a different question: flag quality/coverage, ranking quality, probability honesty, and decision economics.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Precision, Recall & F1 | [Precision, Recall & F1](0087a-precision-recall-f1.html) | Counts, prevalence, F-beta vs costs |
| ROC/PR Curves & AUC | [ROC/PR Curves & AUC](0087b-roc-pr-curves-and-auc.html) | Ranking, operating region, AP |
| Calibration | [Calibration](0087c-calibration.html) | Reliability, ECE, Platt/isotonic/temperature |
| Threshold Tuning & Cost Curves | [Threshold Tuning & Cost Curves](0087d-threshold-tuning-and-cost-curves.html) | Cost/capacity/band policies |

## How to choose and sequence

Report curves plus operating point: precision/recall at threshold, AP with prevalence, calibration by segment, cost curve and capacity. No single metric certifies a classifier.

## Sources

- Hastie et al., Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- scikit-learn model evaluation: [https://scikit-learn.org/stable/modules/model_evaluation.html](https://scikit-learn.org/stable/modules/model_evaluation.html)
