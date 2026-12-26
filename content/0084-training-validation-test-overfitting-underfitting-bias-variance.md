---
title: training/validation/test, overfitting/underfitting, bias–variance
group: TRACK B — AI Product Management (core to frontier)
order: 84
---
# training/validation/test, overfitting/underfitting, bias–variance

> B1. AI/ML foundations [P0/L2]

## Definition

The training set is the data a model learns parameters from. The validation set (dev set) is held-out data used repeatedly during development to choose hyperparameters, model class, features and thresholds. The test set is held-out data touched only at the end — ideally once — to estimate performance on unseen data without selection bias. Overfitting is fitting noise and idiosyncrasies of the training data so training error keeps falling while error on new data rises. Underfitting is a model too simple (or too regularised, or trained too briefly) to capture the real pattern, so both training and validation error stay high. Bias is systematic error from wrong assumptions; variance is error from sensitivity to the particular training sample. The bias–variance decomposition formalises the trade-off between them.

## Intuition

A student who memorises past exam papers word-for-word (overfitting) fails on new questions; a student who only learns "the answer is usually B" (underfitting) fails everywhere. Training error is the practice-paper score, validation is the mock exam you use to choose your study strategy, and the test set is the real exam — if you keep peeking at the real exam to adjust, it stops measuring anything. Every modelling choice is a bet on generalisation: performance on data the model has never seen, drawn from a future that will differ somewhat from the past.

## How it works / Formal theory

For squared-error regression, expected prediction error at a point x decomposes exactly:

```
E[(y - f̂(x))²] = Bias² + Variance + σ² (noise)

Bias     = E[f̂(x)] - f(x)          (systematic deviation from truth f)
Variance = E[(f̂(x) - E[f̂(x)])²]   (spread across training samples)
σ²       = irreducible noise in y itself
```

Simple models (linear regression, shallow trees, strong regularisation) have high bias, low variance. Flexible models (deep trees, large neural nets, k-nearest neighbours with small k) have low bias, high variance. Total error is U-shaped in model complexity; the minimum is where marginal bias reduction equals marginal variance increase. More training data reduces variance without raising bias, which is why data often beats cleverness. Regularisation (L1/L2 penalties, dropout, early stopping, tree depth limits) deliberately adds a little bias to cut variance a lot.

Split discipline: random splits suit i.i.d. data; time-based splits are mandatory when predicting the future from the past (train on Jan–Sep, validate Oct, test Nov) or leakage inflates scores. Stratify splits for rare classes so each set contains positives. Cross-validation (k-fold) rotates the validation role to use small datasets efficiently. Nested cross-validation separates hyperparameter tuning from final estimation when data is scarce. Any preprocessing (scaling, imputation, feature selection, target encoding) must be fit on training folds only, or information leaks across the split.

Learning curves diagnose: high training and validation error → underfitting (add capacity/features); near-zero training, much higher validation → overfitting (more data, regularise, ensemble). A shared plateau may be irreducible noise — check label quality first.

## Diagram

```text
        [Split train/validation/test]
            |
            v
        [Fit on train only]
            |
            v
        [Tune on validation]
            |
            v
        [Check bias vs variance]
            |
            v
        [Final test once, untouched]
```

## Worked example (hypothetical)

Hypothetical: predicting transaction fraud probability, evaluated by squared error (Brier score) on validation. Three models:

| Model | Bias² | Variance | Noise σ² | Expected error |
|---|---|---|---|---|
| Logistic regression, 8 features | 0.040 | 0.004 | 0.010 | 0.054 |
| Gradient boosting, depth 4, regularised | 0.012 | 0.010 | 0.010 | 0.032 |
| Deep tree ensemble, depth 12, no regularisation | 0.003 | 0.045 | 0.010 | 0.058 |

Training errors tell the opposite story: 0.045, 0.020 and 0.001 respectively. The depth-12 model has memorised the training set — near-zero training error, worst generalisation. The PM decision: ship the depth-4 model, and invest next in more labelled data and better features, which shrink variance and bias together, rather than in a bigger model. If the team then tunes 200 hyperparameter combinations against the test set and reports the best, that test number is optimistically biased — the test set has silently become a validation set. Correct protocol: tune on validation, evaluate the chosen model once on test, report that number with its sample size.

Split sizing: 1,000,000 transactions at 0.1% fraud = 1,000 positives; a 70/15/15 split leaves 150 test positives, so recall's standard error ≈ √(0.8×0.2/150) ≈ 3.3 points. Sample size is a product decision.

## Comparisons & trade-offs

| Signal | Underfitting (high bias) | Overfitting (high variance) |
|---|---|---|
| Training error | High | Very low |
| Validation error | High, close to training | Much higher than training |
| Typical cause | Too simple, over-regularised | Too flexible, too little data, leakage |
| Fixes | More capacity/features, train longer | More data, regularise, simplify, ensemble |
| Product symptom | Model useless everywhere | Great offline demo, poor live results |

Validation vs test: validation is for choosing, test is for reporting. Reusing test for choices converts it into validation and destroys its evidentiary value; teams that need repeated final checks should hold a fresh, time-forward test slice.

## Failure modes & traps

- Leakage: features computed using future information, preprocessing fit on all data, duplicate users across splits — offline scores soar, live performance collapses.
- Random splits on time-ordered data, letting the model train on the future to predict the past.
- Tuning on the test set, or reporting the best of many validation runs without correcting for selection.
- Chasing training accuracy; near-zero training error on noisy real data is a warning sign, not a triumph.
- Tiny test sets for rare events, producing launch decisions on noise.
- Ignoring distribution shift: even a perfect split estimates performance on yesterday's population.

## Interview follow-ups

**Q: Explain bias–variance to a non-technical stakeholder.** A: Bias is being systematically wrong the same way every time; variance is being wrong differently depending on which examples you happened to learn from. Simple models risk the first, complex models the second, and some error is irreducible noise in the world. We choose complexity where total error on held-out data is lowest.

**Q: Validation AUC is 0.97 but live performance is poor. What do you check?** A: Leakage first (features unavailable or different at serving time), then split validity (time-based? same users both sides?), then distribution shift between training period and now, then label definition mismatch between offline and live measurement.

**Q: How much data do you need?** A: Enough that variance is acceptable and the test set can measure the metric at the precision the decision needs — for rare positives, count positives per split, not total rows. Learning curves (error vs training size) show whether more data will help or has plateaued.

**Q: When is overfitting acceptable?** A: Mild overfitting to a stable, representative training set can still generalise best if validation error is lowest — the goal is minimum validation/test error, not zero gap. Large modern networks also show "double descent", where error falls again past the interpolation point, which is why we measure rather than theorise.

**Q: Why not just use cross-validation and skip a test set?** A: Cross-validation is excellent for model selection on small data, but if the same folds drive many decisions, selection bias creeps in. A final untouched test set gives one honest number for launch decisions and stakeholder reporting.

## Cheat sheet

- Train = learn parameters; validation = choose; test = report once.
- E[(y - f̂(x))²] = Bias² + Variance + σ² (noise).
- High train + validation error → underfit; low train, high validation → overfit.
- More data cuts variance; regularisation trades a little bias for less variance.
- Time-ordered problems need time-based splits; fit preprocessing on train folds only.
- Count positives per split: measurement precision is set by the rare class.
