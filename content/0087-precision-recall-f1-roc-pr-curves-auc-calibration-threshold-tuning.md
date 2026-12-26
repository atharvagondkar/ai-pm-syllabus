---
title: precision/recall/F1, ROC/PR curves, AUC, calibration, threshold tuning
group: TRACK B — AI Product Management (core to frontier)
order: 87
---
# precision/recall/F1, ROC/PR curves, AUC, calibration, threshold tuning

> B1. AI/ML foundations [P0/L2]

## Definition

For a binary classifier: precision = TP/(TP+FP) — of items flagged, how many were truly positive. Recall (sensitivity, true positive rate) = TP/(TP+FN) — of true positives, how many were flagged. F1 is their harmonic mean, 2PR/(P+R). The ROC curve plots true positive rate against false positive rate across thresholds; ROC-AUC is the probability a random positive scores above a random negative. The precision–recall curve plots precision against recall across thresholds; PR-AUC summarises it (average precision is a related weighted-mean summary, not identical) and is far more informative under class imbalance. Calibration means predicted probabilities match observed frequencies: among transactions scored 0.8, about 80% are truly fraud. Threshold tuning is choosing the operating point where costs of false positives and false negatives balance.

## Intuition

Precision is "when we act, how often are we right?"; recall is "how much of the problem do we catch?" Every threshold trades one against the other. AUC measures ranking quality across all thresholds, which is useful for comparing models but says nothing about whether any specific threshold is profitable or whether scores mean what they claim. A model can have AUC 0.95 and still lose money if the threshold blocks good customers, or if its "0.9" really means 0.3 and downstream expected-loss maths is wrong. PMs own the threshold because the threshold is where model meets money.

## How it works

Choose the threshold from costs. Let C_FP be the cost of a false positive (blocked good transaction: lost margin plus support contact) and C_FN the cost of a false negative (fraud loss). Acting on a case with fraud probability p is worthwhile when p × C_FN > (1−p) × C_FP, i.e. threshold p* ≈ C_FP/(C_FP + C_FN). If fraud loss averages ₹4,000 and blocking a good customer costs ₹200 in lost margin and friction, p* ≈ 200/4,200 ≈ 4.8% — flag aggressively. If the action is account closure (C_FP huge), the threshold rises accordingly. Capacity constraints add a second logic: if reviewers can handle 300 cases/day, rank by expected loss and take the top 300; the effective threshold floats with volume.

Calibration methods: Platt scaling (logistic regression on scores), isotonic regression (non-parametric, needs more data), temperature scaling for neural nets. Check with reliability diagrams and expected calibration error. Recalibrate after drift or model changes; tree ensembles and boosted models are often poorly calibrated raw.

Metric selection: balanced classes → ROC-AUC acceptable; rare positives (fraud 0.1%) → PR-AUC and precision@k, because ROC's false-positive rate denominator (huge true negatives) hides alert-quality collapse. F1 suits a single summary when FP and FN costs are comparable; use F-beta (beta>1 weights recall) when they are not. Always report metrics at the chosen operating threshold, with volumes, not just curve summaries.

## Diagram

```text
        [Model scores cases]
            |
            v
        [Threshold from FP/FN costs]
            |
            v
        [Precision / recall at threshold]
            |
            v
        < Calibration check >
            |
            v
        [Ship operating point + monitor]
```

## Worked example (hypothetical)

Hypothetical: 1,000,000 transactions/day, fraud rate 0.1% = 1,000 frauds. At threshold 0.5: TP=700, FP=2,300, FN=300. Precision = 700/3,000 = 23.3%; recall = 70%; F1 = 2×0.233×0.70/0.933 ≈ 0.35. Lower threshold to 0.2: TP=880, FP=9,120, FN=120. Precision = 8.8%, recall = 88%, F1 ≈ 0.16 — F1 falls, yet economics may improve: fraud caught rises by 180 × ₹4,000 = ₹720,000/day saved, against 6,820 extra false alarms. If false alarms only trigger step-up verification costing ₹30 each in friction/support, extra cost ≈ ₹204,600 — clearly worth it. If false alarms mean hard declines costing ₹200 each, extra cost ≈ ₹1,364,000 — not worth it. Same model, same curves; the right threshold is an economics question. Accuracy, meanwhile, is 99.74% vs 99.08% — a useless discriminator here.

## Comparisons & trade-offs

| Metric | Question it answers | Watch out |
|---|---|---|
| Precision | When we flag, are we right? | Ignores missed positives |
| Recall | How much do we catch? | Ignores alert volume/cost |
| F1 / F-beta | Single balance summary | Hides cost asymmetry unless beta set |
| ROC-AUC | Ranking quality overall | Flattering under imbalance |
| PR-AUC | Ranking quality for rare class | Baseline = prevalence; compare accordingly |
| Calibration (ECE) | Do scores mean what they say? | Can be perfect with poor ranking, and vice versa |
| Precision@k | Quality within review capacity | Depends on k; state it |

## Failure modes & traps

- Reporting AUC to stakeholders as if it were accuracy or business impact.
- Defaulting to threshold 0.5 because it is the library default.
- Using ROC-AUC for rare-event problems and missing precision collapse.
- Uncalibrated scores fed into expected-loss or pricing formulas.
- Tuning threshold on test data, or on immature labels.
- One global threshold when costs differ by segment (high-value customers, different products) — segment thresholds or expected-loss ranking instead.

## Interview follow-ups

**Q: Precision or recall for fraud?** A: Depends on the action and costs. Hard decline: precision matters, false declines burn revenue and trust. Step-up verification or review queue: recall matters more, with precision@capacity as the constraint. I would price FP and FN and set the threshold from p* = C_FP/(C_FP+C_FN).

**Q: Why PR-AUC over ROC-AUC here?** A: With 0.1% positives, ROC's false-positive rate stays tiny even when alerts are mostly wrong. PR-AUC exposes alert quality; its no-skill baseline equals prevalence (0.001), which keeps everyone honest.

**Q: Model AUC improved but losses rose. How?** A: Threshold or calibration changed, volume mix shifted, fraudsters adapted, or the improvement concentrated in score regions we do not act on. AUC is threshold-free; money is made at an operating point.

**Q: How do you check calibration?** A: Reliability diagram by score decile, expected calibration error, and Brier score decomposition; recalibrate with Platt/isotonic on recent mature data, then monitor by segment.

## Cheat sheet

- Precision = TP/(TP+FP); recall = TP/(TP+FN); F1 = harmonic mean.
- Threshold from costs: p* ≈ C_FP/(C_FP + C_FN); capacity → rank by expected loss.
- Rare positives → PR-AUC + precision@k; ROC-AUC flatters.
- Calibration: predicted 0.8 should mean ~80% observed; fix with Platt/isotonic.
- Report operating-point metrics with volumes, not AUC alone.
