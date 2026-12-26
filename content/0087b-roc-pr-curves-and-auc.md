---
title: ROC / PR Curves & AUC — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 87.2
---

# ROC / PR Curves & AUC — Complete Deep Dive

ROC and precision–recall curves summarise a scorer across all thresholds; AUC compresses each curve to one number. ROC-AUC has a beautiful probabilistic meaning — probability a random positive outranks a random negative — and a dangerous blind spot: under rare positives it flatters models whose precision is unusable. PR-AUC (average precision) focuses on the positive class and exposes that weakness, at the cost of prevalence dependence. Expert practice reports both, inspects curves in the operating region that matters (low FPR for fraud, high recall for screening), and never lets a threshold-free metric substitute for threshold-and-cost decisions. This lesson derives AUC via Mann–Whitney, partial AUC, curve interpolation traps, and model comparison with confidence intervals.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Two overlapping score distributions: positives shifted right. Threshold sweep trades TPR against FPR (ROC) or precision against recall (PR). Area under ROC measures separation/ranking quality independent of prevalence and threshold — elegant, and exactly why it can mislead operations: ranking can be excellent while top-of-queue precision is poor when positives are rare. PR curve's baseline is prevalence, not 0.5, so PR-AUC values look 'low' for rare events even for good models. Read curves where you will operate: fraud cares FPR below 1%, screening cares recall above 90%; global AUC averages over regions you'll never visit.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Score distributions to Sweep threshold to Curve &amp; area to Operating region" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Score</tspan><tspan x="85" dy="16">distributions</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Sweep threshold</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Curve &amp; area</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Operating region</tspan></text>
</svg>

*Figure 1: The working flow for ROC/PR curves and AUC — Score distributions → Sweep threshold → Curve & area → Operating region. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\text{ROC: } (\text{FPR}(t), \text{TPR}(t)) \text{ as } t \text{ sweeps } \infty\to-\infty$$

Each threshold gives point; curve from (0,0) to (1,1). Diagonal = random ranking. Curve shape reveals operating trade-offs, not just area.

$$\text{AUC}=P(s^+>s^-)+\tfrac{1}{2}P(s^+=s^-)$$

Mann–Whitney interpretation: probability random positive scores above random negative, ties half. AUC 0.8 = 80% pairwise ranking correctness. Invariant to monotone score transforms — calibration invisible to AUC.

$$\text{AP}=\sum_n (R_n-R_{n-1})P_n$$

Average precision: step-wise area under PR curve, precision weighted by recall increments. Preferred over trapezoidal PR-AUC which interpolates optimistically between points.

$$\text{PR baseline}=\pi \ (\text{prevalence}), \qquad \text{ROC baseline}=0.5$$

Random ranker PR-AUC equals prevalence. AP 0.20 at prevalence 0.01 is 20x baseline — strong. Compare AP only at same prevalence/population.

$$\text{Partial AUC}=\int_0^{\text{FPR}_{\max}}\text{TPR}\,d\text{FPR}$$

Partial AUC restricts to operationally relevant FPR range (e.g. ≤1% fraud). Models crossing curves: global AUC winner may lose in operating region.

### Derivation / step-by-step reasoning

1. AUC as integral $\\int \\text{TPR}\\,d\\text{FPR}$; empirical estimator counts concordant positive-negative pairs — Mann–Whitney U normalised.
2. Gini coefficient in credit scoring: $\\text{Gini}=2\\text{AUC}-1$, rescaling random=0, perfect=1. Same information, industry dialect.
3. PR curve derivation from threshold sweep; precision non-monotone finite-sample; AP step interpolation avoids Davis–Goadrich trapezoidal optimism.
4. Uncertainty: DeLong test / bootstrap for AUC differences on same test set (paired); unpaired CIs overstate difference uncertainty.
5. Curve crossing: if ROC curves cross, neither dominates; choice depends operating region — partial AUC / cost curve decides.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### ROC-AUC strengths and blindness

Prevalence/threshold invariant ranking measure, comparable across populations with same class-conditional distributions. Blind to calibration, precision at operating point, and top-k quality. FPR denominator huge under rarity: FPR 1% sounds small, FP volume enormous.

**Product implication.** Report ROC-AUC with PR-AUC/AP, precision@capacity and calibration; never alone for rare events.

**Watch out.** Celebrating AUC 0.95 fraud model whose alert precision is 2% and queue unstaffable.

### PR-AUC / average precision

Focuses positive class; sensitive to early ranking; baseline prevalence. Prevalence-dependent, so cross-population comparison invalid without adjustment. Interpolation method matters — state AP vs trapezoidal.

**Product implication.** Use AP for imbalanced model selection; state prevalence beside every AP number.

**Watch out.** Comparing AP across markets with different fraud rates as if model quality differed.

### Operating region and partial AUC

Fraud: FPR ≤0.1–1%. Screening: recall ≥90%. Credit: approval-rate region. Global AUC weights irrelevant regions equally. Partial AUC / precision@recall-target focuses comparison.

**Product implication.** Define operating region from capacity/costs before comparing models.

**Watch out.** Choosing global-AUC winner that loses at feasible FPR; curves cross.

### Score distribution diagnostics

Plot class-conditional score histograms; overlap region is irreducible confusion. Bimodality, spikes at boundaries, segment-specific shifts reveal bugs and subpopulations curves hide.

**Product implication.** Inspect distributions by segment; AUC segment gaps locate harm.

**Watch out.** Aggregate AUC hiding segment where ranking is random.

### Comparing models honestly

Paired bootstrap/DeLong on same test set; multiple seeds for stochastic training; nested validation if tuning. AUC differences <0.005 often noise at typical test sizes.

**Product implication.** Demand CI on difference, not separate CIs eyeballed for overlap.

**Watch out.** Shipping churn-inducing model swap for +0.001 AUC within noise.

### AUC and business value gap

Ranking improvement value depends where: top-decile lift for targeting, tail for screening. Lift/gains charts, cost curves and decision-curve analysis translate ranking to value.

**Product implication.** Translate AUC delta to money via cost curve at operating threshold before prioritising.

**Watch out.** Roadmap ordered by AUC points instead of expected value.

## 4. Worked numerical example

Scores: positives $[0.9,0.7,0.4]$, negatives $[0.8,0.3,0.2,0.1]$. Prevalence in production 0.1%, model TPR 80% at FPR 1%.

1. Pairwise AUC: pairs $3\\times4=12$. Pos 0.9 beats 4 negatives; 0.7 beats 3 (loses 0.8); 0.4 beats 3. Concordant $10/12=0.833$ AUC. Gini $=2(0.833)-1=0.667$.
2. Production precision at TPR/FPR point: $\\frac{0.8\\times0.001}{0.8\\times0.001+0.01\\times0.999}=\\frac{0.0008}{0.01079}=7.4\\%$. Respectable ranking, 13 alerts per true case.
3. Halving FPR to 0.5% at same TPR: precision $=0.0008/(0.0008+0.004995)=13.8\\%$ — near double. Operating-region improvement worth more than global AUC point.
4. AP baseline at prevalence 0.001 is 0.001; model AP 0.15 would be 150x baseline yet look 'low' to ROC-trained intuition. Contextualise always.

**Interpretation.** AUC measures ranking; operations live at thresholds with prevalence. Report curve, operating region, precision@capacity and AP with prevalence — four numbers, no illusions.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
from sklearn.metrics import (roc_auc_score, average_precision_score,
                             roc_curve, precision_recall_curve)
print("ROC-AUC", roc_auc_score(y_test, p))
print("AP     ", average_precision_score(y_test, p), "prevalence", y_test.mean())
fpr, tpr, thr = roc_curve(y_test, p)
# Operating region: best TPR at FPR <= 1%
import numpy as np
mask = fpr <= 0.01
print("TPR@FPR<=1%:", tpr[mask].max(), "at thr", thr[mask][np.argmax(tpr[mask])])
prec, rec, _ = precision_recall_curve(y_test, p)
# Paired bootstrap CI for AUC difference between two models on same test set.
```

- average_precision_score implements step-wise AP; avoid trapezoidal auc(rec, prec) optimism.
- Report TPR at operationally feasible FPR and precision at capacity alongside areas.
- Bootstrap paired differences for model comparison; same resamples for both models.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Metric | Baseline | Prevalence-sensitive | Answers |
|---|---|---|---|
| ROC-AUC | 0.5 | No (class-conditional) | Pairwise ranking quality |
| PR-AUC / AP | Prevalence π | Yes | Positive-class retrieval quality |
| Partial AUC | Region-dependent | No | Ranking in operating region |
| Precision@B | π | Yes | Queue purity at budget B |
| Gini | 0 | No | Credit dialect of AUC: 2AUC−1 |
| Cost curve | Current policy | Yes | Money value by threshold |

Select models by operating-region metrics and cost curves; use global AUC/AP as summaries with prevalence and CIs attached. Curve inspection beats area worship.

### Diagnostics checklist

Before trusting any result on ROC/PR curves and AUC, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**AUC-only reporting.** Rare-event precision catastrophe hidden. Pair with AP/precision@capacity.

**Cross-prevalence AP comparison.** Different baselines, invalid ranking of models/markets.

**Trapezoidal PR-AUC.** Optimistic interpolation. Use average precision.

**Ignoring curve crossing.** Global winner loses in operating region. Partial AUC/cost curve.

**Noise-level model swaps.** Paired CIs before declaring improvement.

## 8. PM decisions, metrics and launch judgment

- Define operating region from capacity/costs; compare models there.
- Require ROC+PR curves, AP with prevalence, precision@capacity, calibration.
- Demand paired uncertainty on model differences.
- Translate ranking gains to money via cost curve for prioritisation.
- Slice AUC/AP by segment; investigate random-ranking segments.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present ROC/PR curves and AUC as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. AUC probabilistic meaning?**

P(random positive outranks random negative), ties half. Monotone-transform invariant, calibration-blind.

**Q2. ROC vs PR for rare fraud?**

PR/AP exposes precision reality; ROC flatters via huge negative denominator. Report both, decide by precision@capacity/cost.

**Q3. Curves cross, AUCs equal. Choose?**

Operating region decides: partial AUC, TPR@feasible FPR, cost curve.

**Q4. AP 0.2 good or bad?**

Versus prevalence baseline: at π=0.01, 20x baseline strong; at π=0.3, below baseline useless.

**Q5. Gini 0.6 to AUC?**

AUC=(Gini+1)/2=0.8.

## 10. Practice problems with solutions

**Problem 1.** Pos scores [0.6,0.5], neg [0.55,0.4]: AUC?

**Solution.** Pairs: 0.6 beats2, 0.5 beats1 →3/4=0.75.

**Problem 2.** AUC 0.75 → Gini?

**Solution.** 0.5.

**Problem 3.** Prevalence 0.02, AP 0.10: lift over baseline?

**Solution.** 5x.

**Problem 4.** TPR 0.9 FPR 0.02 prevalence 0.01: precision?

**Solution.** 0.009/(0.009+0.0198)=31.25%.

**Problem 5.** Why AUC unchanged by Platt scaling?

**Solution.** Monotone transform preserves ranking/pairwise comparisons.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| ROC-AUC | P(pos outranks neg); baseline 0.5 |
| AP | Step PR area; baseline prevalence |
| Gini | 2AUC−1 |
| Partial AUC | Operating FPR region only |
| Comparison | Paired bootstrap/DeLong |
| Golden rule | Curves + operating point, not area alone |

## 12. Mastery check

You have mastered ROC/PR curves and AUC when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Fawcett, An Introduction to ROC Analysis (2006): [https://www.sciencedirect.com/science/article/abs/pii/S016786550500303X](https://www.sciencedirect.com/science/article/abs/pii/S016786550500303X)
- Davis & Goadrich, PR vs ROC Curves (2006): [https://dl.acm.org/doi/10.1145/1143844.1143874](https://dl.acm.org/doi/10.1145/1143844.1143874)
- Saito & Rehmsmeier, PR Plot vs ROC (2015): [https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0118432](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0118432)
- scikit-learn ROC/PR documentation: [https://scikit-learn.org/stable/modules/model_evaluation.html](https://scikit-learn.org/stable/modules/model_evaluation.html)
