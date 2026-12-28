---
title: Classification Metrics — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 87
---

# Classification Metrics — Overview & Map

Precision/recall/F1, ROC/PR curves and AUC, calibration, and threshold tuning are split into four dedicated deep dives, because each answers a different question: flag quality/coverage, ranking quality, probability honesty, and decision economics. This hub synthesises them into one evaluation discipline: a classifier has a family of trade-offs, and the PM chooses which one the business lives with, at what threshold and cost.

## Definition and intuition

A binary classifier assigns each example a score $s(x) \in [0, 1]$, interpreted — sometimes correctly, sometimes not — as the probability of the positive class. A threshold $\tau$ converts scores into decisions: predict positive when $s(x) \geq \tau$. Everything in this topic flows from separating those two objects. The score expresses ranking and belief; the threshold expresses policy. Confusing them is the root of most metric arguments in product reviews: a data scientist reports AUC, a risk manager asks how many good customers will be declined, and both are right about different things.

The intuition is a net cast for rare fish. Precision asks: of the fish in the net, how many are the ones we wanted? Recall asks: of all the wanted fish in the lake, how many did we catch? Widening the net (lowering $\tau$) catches more wanted fish and more junk; narrowing it does the reverse. Curves trace that trade-off over every possible net size. Calibration asks a different question: when the model says "30% chance of fraud", does fraud actually happen about 30% of the time? Threshold tuning then converts the trade-off into money, capacity and user experience: how many alerts can analysts review, what does a missed fraud cost versus a false decline, and where should the operating point sit?

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Precision, Recall & F1 | [Precision, Recall & F1](0087a-precision-recall-f1.html) | Counts, prevalence, F-beta vs costs |
| ROC/PR Curves & AUC | [ROC/PR Curves & AUC](0087b-roc-pr-curves-and-auc.html) | Ranking, operating region, AP |
| Calibration | [Calibration](0087c-calibration.html) | Reliability, ECE, Platt/isotonic/temperature |
| Threshold Tuning & Cost Curves | [Threshold Tuning & Cost Curves](0087d-threshold-tuning-and-cost-curves.html) | Cost/capacity/band policies |

## Formal theory: counts, curves and calibration

**The confusion matrix.** At a fixed threshold, predictions split into true positives (TP), false positives (FP), true negatives (TN) and false negatives (FN). From these counts:

$$ \text{Precision} = \frac{TP}{TP + FP}, \qquad \text{Recall} = \text{TPR} = \frac{TP}{TP + FN}, \qquad \text{FPR} = \frac{FP}{FP + TN} $$

Precision is the trustworthiness of a flag; recall (true positive rate) is coverage of the positive class; the false positive rate is the share of negatives wrongly flagged. The F1 score is their harmonic mean, $F_1 = \frac{2 \cdot P \cdot R}{P + R}$, and $F_\beta$ generalises it to weight recall $\beta$ times precision.

**Prevalence dependence.** Precision depends on prevalence $\pi$ even when the model's TPR and FPR are fixed. By Bayes' rule,

$$ \text{Precision} = \frac{\pi \cdot \text{TPR}}{\pi \cdot \text{TPR} + (1 - \pi) \cdot \text{FPR}} $$

This single equation explains why a fraud model validated on an enriched sample with 10% fraud disappoints in production at 0.1% prevalence, and why precision numbers cannot be compared across products with different base rates.

**ROC and PR curves.** Sweeping $\tau$ from 1 to 0 traces the ROC curve (TPR against FPR) and the precision–recall curve. ROC AUC has a clean probabilistic meaning: $\text{AUC} = P(s(x^+) > s(x^-))$, the probability that a random positive outranks a random negative. It is threshold-free and prevalence-independent, which makes it good for comparing ranking quality and dangerous as a launch criterion. The PR curve's area, summarised as Average Precision (AP), focuses on the positive class and its baseline is the prevalence $\pi$ itself — an AP of 0.3 is excellent when $\pi = 0.01$ and poor when $\pi = 0.5$. For rare-event problems, PR behaviour in the operating region usually matters more than global ROC AUC, because two models with identical AUC can differ sharply at the low FPR where the product must live.

**Calibration.** A model is calibrated when $P(y = 1 \mid s(x) = p) = p$ for all $p$. Reliability diagrams plot predicted probability against observed frequency in bins; Expected Calibration Error summarises the gap, $\text{ECE} = \sum_b \frac{|B_b|}{n} \, |\text{acc}(B_b) - \text{conf}(B_b)|$. Recalibration methods — Platt scaling (a logistic map on scores), isotonic regression (a monotone step function) and temperature scaling (dividing logits by a learned $T$) — fix probability honesty without changing ranking, hence without changing AUC. Calibration is what licenses using scores as probabilities in expected-value decisions: pricing, provisioning, and threshold-by-cost arithmetic all silently assume it.

**Threshold as economics.** Given cost $C_{FP}$ for a false positive and $C_{FN}$ for a false negative, expected cost at threshold $\tau$ is $C(\tau) = C_{FP} \cdot FP(\tau) + C_{FN} \cdot FN(\tau)$, minimised where the marginal trade-off matches the cost ratio. With calibrated probabilities, the optimal rule for an individual case is to flag when $p \cdot C_{FN} > (1 - p) \cdot C_{FP}$, i.e. when $p > \frac{C_{FP}}{C_{FP} + C_{FN}}$.

## Worked example (hypothetical)

Consider a hypothetical card-fraud model scoring 1,000,000 transactions per day with fraud prevalence $\pi = 0.1\%$, so there are 1,000 frauds and 999,000 genuine transactions daily. At a chosen threshold the model achieves recall 80% and FPR 0.1%. Then $TP = 0.8 \times 1{,}000 = 800$, $FN = 200$, $FP = 0.001 \times 999{,}000 = 999$, and precision is $\frac{800}{800 + 999} \approx 44.5\%$. F1 is $\frac{2 \times 0.445 \times 0.8}{0.445 + 0.8} \approx 0.572$. Note how a "0.1% false positive rate" still produces more false alarms than true catches, purely because genuine transactions outnumber fraud a thousand to one — the prevalence equation in action.

Now attach hypothetical costs: a missed fraud costs \$120 on average, a false decline costs \$3 in lost margin and support. Daily expected cost is $200 \times \$120 + 999 \times \$3 = \$24{,}000 + \$2{,}997 = \$26{,}997$. Lower the threshold so recall rises to 90% but FPR rises to 0.3%: $TP = 900$, $FN = 100$, $FP = 2{,}997$, precision falls to $\frac{900}{900 + 2{,}997} \approx 23.1\%$, and cost becomes $100 \times \$120 + 2{,}997 \times \$3 = \$12{,}000 + \$8{,}991 = \$20{,}991$. The lower-precision operating point is cheaper by about \$6,000 per day, because missed fraud is forty times costlier than a false decline. The calibrated-probability rule agrees: flag when $p > \frac{3}{3 + 120} \approx 2.4\%$, a far lower bar than the intuitive 50%. If instead false declines cost \$30 — say, premium customers who churn — the optimal bar rises to $\frac{30}{150} = 20\%$ and the tighter threshold wins. Same model, same AUC, opposite policy: that is why threshold tuning belongs to product and risk, not to the modelling notebook.

## Comparison: which metric answers which question

| Metric | Question it answers | Threshold needed? | Prevalence-sensitive? | Watch out for |
| --- | --- | --- | --- | --- |
| Accuracy | Overall correctness | Yes | Heavily | Useless under class imbalance |
| Precision | Can we trust a flag? | Yes | Yes | Collapses as prevalence falls |
| Recall / TPR | How much do we catch? | Yes | No | Trivially 100% by flagging everything |
| F1 / F-beta | Single-number P–R balance | Yes | Yes | Hides the cost assumption |
| ROC AUC | Ranking quality overall | No | No | Ignores operating region and calibration |
| AP / PR AUC | Ranking quality for positives | No | Baseline = prevalence | Compare only at same prevalence |
| ECE / Brier | Are probabilities honest? | No | Partly | Good calibration with poor ranking is useless |
| Expected cost | What will policy cost us? | Yes | Yes | Needs credible $C_{FP}$ and $C_{FN}$ |

## How to choose and sequence

Report curves plus operating point: precision/recall at threshold, AP with prevalence, calibration by segment, cost curve and capacity. No single metric certifies a classifier. A sound evaluation sequence runs as follows. First, establish ranking quality with PR curves and AP against the prevalence baseline, plus ROC AUC for comparability. Second, check calibration overall and by segment — channel, geography, customer tier — because a model calibrated on average can be badly wrong for the segment where money concentrates. Third, choose the threshold from the cost curve and capacity constraint, not from F1 maximisation, and sanity-check the implied alert volume against operations staffing. Fourth, validate on a time-based holdout, since random splits leak future behaviour into training and flatter every metric above.

## Failure modes

- **Accuracy theatre:** reporting 99.9% accuracy on a 0.1%-prevalence problem. Defence: always state prevalence and the trivial-baseline performance beside any metric.
- **AUC as launch gate:** high AUC with terrible precision at the feasible FPR, or with miscalibrated scores feeding expected-value logic. Defence: partial AUC, precision at operating point, calibration plots.
- **Threshold copied from defaults:** shipping $\tau = 0.5$ because the library did. Defence: derive $\tau$ from $C_{FP}$, $C_{FN}$ and review capacity; revisit as costs move.
- **Enriched-sample validation:** evaluating on oversampled positives, then discovering production precision via customer complaints. Defence: evaluate at natural prevalence or reweight with the Bayes formula.
- **Segment blindness:** aggregate metrics hide a failing channel, region or demographic, creating both losses and fairness exposure. Defence: slice every headline metric; set per-slice floors.
- **Label delay and leakage:** fraud labels arrive via chargebacks weeks later, and features may encode the outcome. Defence: time-based splits, matured-label evaluation windows, leakage review.

## Interview follow-ups

**1. Why can precision collapse in production while AUC stays high?** Precision depends on prevalence; AUC does not. If production prevalence is far lower than in validation, the same TPR and FPR produce far more false positives per true positive, per the Bayes expression for precision.

**2. ROC or PR curve for fraud detection?** PR, primarily: with rare positives, ROC's FPR denominator is huge, so large absolute numbers of false alarms look like tiny FPR movements. PR exposes the alert-quality trade-off directly, and AP should be reported against the prevalence baseline.

**3. Does recalibration change AUC?** No — Platt, isotonic and temperature scaling are monotone transforms, so ranking and AUC are unchanged. They change whether scores can be trusted as probabilities, which matters for cost-based thresholds and provisioning.

**4. How do you pick a threshold with an analyst capacity of 500 reviews a day?** Rank by score, flag the top 500, and optimise precision@500 and recall@500; then check whether the marginal alert at rank 500 still has positive expected value. Capacity, not F1, sets the operating point.

## Cheat sheet

- Score = ranking and belief; threshold = policy. Evaluate both, separately.
- Precision $= TP/(TP+FP)$; recall $= TP/(TP+FN)$; F1 is their harmonic mean with an implicit cost assumption.
- Precision depends on prevalence: $\frac{\pi \cdot \text{TPR}}{\pi \cdot \text{TPR} + (1-\pi)\cdot\text{FPR}}$; always report $\pi$.
- ROC AUC $= P(s^+ > s^-)$: threshold-free ranking quality, silent on calibration and operating region.
- AP baseline equals prevalence; prefer PR analysis for rare positives.
- Calibration: $P(y=1 \mid s=p) = p$; check reliability/ECE by segment; fix with Platt, isotonic or temperature scaling.
- Optimal flag rule with calibrated $p$: flag when $p > C_{FP}/(C_{FP} + C_{FN})$; respect review capacity with precision@k.
- No single metric certifies a classifier: report curve, operating point, calibration, cost and capacity together.

## Sources

- Hastie et al., Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- scikit-learn model evaluation: [https://scikit-learn.org/stable/modules/model_evaluation.html](https://scikit-learn.org/stable/modules/model_evaluation.html)
