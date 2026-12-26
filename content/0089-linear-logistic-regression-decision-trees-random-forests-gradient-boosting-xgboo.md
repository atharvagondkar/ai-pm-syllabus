---
title: Classical ML Algorithms — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 89
---
# Classical ML Algorithms — Overview & Map

> B1. AI/ML foundations [P0/L2] — each algorithm now has its own dedicated deep-dive page. Start here for the map, then study each page to mastery.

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

## How to choose

Start with logistic regression as the interpretable baseline for classification and linear regression for continuous outcomes. Move to gradient boosting (XGBoost/LightGBM) for tabular data when accuracy matters and you can afford tuning plus monitoring. Use random forests when you want strong out-of-box performance with less tuning sensitivity. Every choice is a trade-off among accuracy, interpretability, latency, calibration, and maintenance cost — each dedicated page derives the maths, works a numerical example, and gives interview answers.

## Sources

- [The Elements of Statistical Learning](https://hastie.su.domains/ElemStatLearn/)
- [An Introduction to Statistical Learning](https://www.statlearning.com/)
- [scikit-learn documentation](https://scikit-learn.org/stable/)
