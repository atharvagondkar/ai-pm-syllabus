---
title: Validation, Overfitting & Bias–Variance — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 84
---

# Validation, Overfitting & Bias–Variance — Overview & Map

Honest evaluation and generalisation diagnosis, split into split design/cross-validation and overfitting/bias–variance remedies. Together they decide whether any model number can be believed and which investment — data, features, capacity, regularisation — fixes disappointment.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Train/Validation/Test & CV | [Train/Validation/Test & CV](0084a-train-validation-test-and-cross-validation.html) | Deployment-mimicking splits, selection bias |
| Overfitting & Bias–Variance | [Overfitting & Bias–Variance](0084b-overfitting-underfitting-bias-variance.html) | Learning curves, regularisation, ensembles |

## How to choose and sequence

Audit splits before algorithms; diagnose bias vs variance with train/validation curves before funding remedies.

## Sources

- Hastie et al., Elements of Statistical Learning, ch. 7: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- scikit-learn cross-validation guide: [https://scikit-learn.org/stable/modules/cross_validation.html](https://scikit-learn.org/stable/modules/cross_validation.html)
