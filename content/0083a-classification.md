---
title: Classification — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 83.1
---

# Classification — Complete Deep Dive

Classification assigns inputs to categories: fraud or legitimate, approve or decline, churn or stay, intent A/B/C. It is the most deployed ML task in business and the most mis-evaluated, because a classifier is really two systems — a scorer estimating probabilities and a decision rule converting scores to actions — and teams routinely judge the first while shipping the second. This lesson derives logistic regression and cross-entropy, Bayes-optimal decisions, multi-class and multi-label variants, calibration, and the metric family (confusion matrix, precision/recall, ROC/PR) at the depth needed to run a model review. Companion lessons split metrics and confusion matrices further; here the focus is the task itself: framing, losses, thresholds and failure modes.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Picture a sorting office with a confidence dial. The model does not know; it estimates $P(y\\mid x)$ and the business decides how much confidence an action requires. Declining a good customer and approving a fraudster are different errors with different prices, so the threshold is an economic choice. Multi-class classification is sorting into many bins; multi-label is tagging with several labels at once; ordinal classification respects order (low/medium/high risk). Framing errors — treating ordinal as nominal, multi-label as multi-class, or scoring when you needed ranking — cost more than algorithm choice.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Features x to Score p(y|x) to Threshold by cost to Action &amp; feedback" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Features x</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Score p(y|x)</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Threshold by</tspan><tspan x="395" dy="16">cost</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Action &amp;</tspan><tspan x="550" dy="16">feedback</tspan></text>
</svg>

*Figure 1: The working flow for classification — Features x → Score p(y|x) → Threshold by cost → Action & feedback. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$P(y=1\mid x)=\sigma(w^\top x+b)=\frac{1}{1+e^{-(w^\top x+b)}}$$

Logistic regression: linear score through sigmoid. Log-odds are linear: $\log\frac{p}{1-p}=w^\top x+b$, so coefficients are interpretable as log-odds changes — why regulators like it.

$$\mathcal{L}=-\frac{1}{n}\sum_i\left[y_i\log p_i+(1-y_i)\log(1-p_i)\right]$$

Cross-entropy / log loss: maximum likelihood under Bernoulli model. Gradient is beautifully simple: $\nabla_w\mathcal{L}=\frac{1}{n}\sum_i(p_i-y_i)x_i$ — error times input.

$$a^*(x)=\arg\min_a \sum_y P(y\mid x)\,C(a,y)$$

Bayes-optimal decision: choose action minimising expected cost under posterior probabilities. Classification accuracy is the special case where all errors cost equally — rarely true in business.

$$P(y=k\mid x)=\frac{e^{z_k}}{\sum_j e^{z_j}}, \qquad \mathcal{L}=-\log P(y_{\text{true}}\mid x)$$

Softmax multi-class generalisation. Temperature scaling $z_k/T$ calibrates confidence without changing argmax — a cheap post-hoc calibration tool.

$$\text{Precision}=\frac{TP}{TP+FP},\quad \text{Recall}=\frac{TP}{TP+FN},\quad F_1=\frac{2PR}{P+R}$$

Precision/recall trade off via threshold; $F_1$ harmonic mean punishes imbalance between them. Choose metrics from error costs, not habit.

### Derivation / step-by-step reasoning

1. Assume $y\\sim\\text{Bernoulli}(p(x))$ with log-odds linear in $x$; likelihood product over examples; negative log gives cross-entropy.
2. Differentiate: $\\partial\\mathcal{L}/\\partial z = p-y$ where $z=w^\\top x+b$; chain rule gives gradient $(p-y)x$. Convex objective — global optimum, no local minima (unlike deep nets).
3. Decision theory: expected cost of acting $=(1-p)C_{FP}$; of not acting $=pC_{FN}$; act when $p>C_{FP}/(C_{FP}+C_{FN})$. Threshold derived, not defaulted.
4. Softmax derivation mirrors logistic with categorical likelihood; cross-entropy gradient $p_k-\\mathbf{1}[y=k]$.
5. Calibration follows from proper scoring: cross-entropy minimised in expectation by true probabilities, so well-specified, well-trained models tend toward calibration — verify, don't assume.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Binary, multi-class, multi-label, ordinal

Binary: one probability. Multi-class: softmax over exclusive classes. Multi-label: independent sigmoids per tag (document can be both 'billing' and 'urgent'). Ordinal: cumulative thresholds respecting order. Framing determines loss, metrics and UI.

**Product implication.** Write label taxonomy with exclusivity rules and examples; taxonomy disputes discovered after labelling cost 10x more.

**Watch out.** Forcing multi-label reality into single-label training; model learns arbitrary tie-breaking, evaluation punishes correct secondary labels.

### Scores vs decisions

Scorer quality: ranking (AUC), calibration, log loss. Decision quality: cost-weighted outcomes at operating threshold with capacity constraints. A better scorer can yield worse decisions if threshold/capacity mishandled.

**Product implication.** Review scorer and decision separately, with different owners: DS owns score, PM/ops own threshold economics.

**Watch out.** Shipping argmax/0.5 default because 'model decided'. Model estimated; you decided by omission.

### Class imbalance and base rates

Rare positives cap precision and break accuracy. Class weights, focal loss, resampling and threshold tuning help ranking/recall but distort calibration — recalibrate after. Always compute base-rate arithmetic for stakeholders.

**Product implication.** Staff review queues from FP rate × volume; present precision at operating point, not AUC alone.

**Watch out.** Balancing training set to 50/50 then reporting probabilities as real-world risks.

### Calibration and reliability

Reliability diagrams bucket predicted vs observed rates. Platt scaling, isotonic regression, temperature scaling fix monotone miscalibration on held-out data. Segment calibration matters: overall calibrated can hide subgroup miscalibration.

**Product implication.** Require calibration by segment when scores drive pricing, limits or expected-value decisions.

**Watch out.** Using ranking-optimised scores (e.g. boosted trees raw) as probabilities in money formulas.

### Explainability and reason codes

Linear models give coefficient explanations; trees need SHAP/permutation; adverse-action contexts need specific, accurate reason codes. Post-hoc explanations can be unfaithful — test fidelity.

**Product implication.** Decide explanation requirement before model family; retrofitting reason codes onto black boxes is legally risky.

**Watch out.** Plausible-but-wrong explanations that satisfy UI and fail audit.

### Open-set and abstention

Real inputs include classes never seen: new fraud type, new intent. Confidence thresholds, out-of-distribution detection and 'unknown → human' routing are classification features, not afterthoughts.

**Product implication.** Design abstention path and measure coverage vs accuracy trade-off explicitly.

**Watch out.** Forcing every input into known classes with high confidence; silent failure on novelty.

## 4. Worked numerical example

Credit pre-screen: 10,000 applicants, default base rate 5% (500). Model at threshold 0.2: TP=400 defaults caught, FN=100 missed, FP=900 good applicants declined, TN=8,600. Loss per missed default USD 4,000; profit per good approval USD 300.

1. Precision $=400/1300=30.8\\%$; recall $=400/500=80\\%$; accuracy $=9000/10000=90\\%$; specificity $=8600/9500=90.5\\%$.
2. Economics vs approve-all: approve-all loss $=500\\times4000=\\text{USD }2{,}000{,}000$, profit $9500\\times300=2{,}850{,}000$, net $850{,}000$.
3. Model policy: approved good $8600\\times300=2{,}580{,}000$; missed-default loss $100\\times4000=400{,}000$; net $2{,}180{,}000$. Improvement USD 1.33M per 10k applicants.
4. Optimal threshold from costs: decline if $p\\times4000>(1-p)\\times300$, i.e. $p>300/4300=7.0\\%$. Threshold 0.2 is too conservative — lowering toward 0.07 should raise net, verify on validation ROC/cost curve.

**Interpretation.** Classification value is computed in money at the operating threshold, with base rates explicit. AUC improvements that don't move the cost curve at feasible thresholds are academic.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.calibration import CalibratedClassifierCV
from sklearn.metrics import (roc_auc_score, average_precision_score,
                             log_loss, confusion_matrix, brier_score_loss)

for name, m in [("logreg", LogisticRegression(max_iter=1000, class_weight="balanced")),
                ("gbm", HistGradientBoostingClassifier())]:
    m.fit(X_train, y_train)
    p = m.predict_proba(X_test)[:, 1]
    print(name, "AUC", round(roc_auc_score(y_test,p),4),
          "PR-AUC", round(average_precision_score(y_test,p),4),
          "logloss", round(log_loss(y_test,p),4),
          "Brier", round(brier_score_loss(y_test,p),4))
    print("  confusion@cost-threshold:", confusion_matrix(y_test, p>=0.07).ravel())
# Calibrate the winner on held-out data before using p in money formulas.
```

- Report ranking (AUC/PR-AUC), probability quality (log loss/Brier) and decision outcome (confusion at cost threshold) together.
- class_weight='balanced' aids recall but shifts probabilities; recalibrate before thresholding by costs.
- Slice every metric by segment (channel, region, new vs existing) — aggregate hides harm.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Variant | Output | Loss | Metric focus | Example |
|---|---|---|---|---|
| Binary | $p(y=1\mid x)$ | Cross-entropy | PR, calibration, cost curve | Fraud |
| Multi-class | Softmax distribution | Categorical CE | Per-class P/R, confusion | Intent routing |
| Multi-label | Sigmoid per label | BCE per label | Per-label PR, Hamming | Document tags |
| Ordinal | Cumulative probabilities | Ordinal losses | MAE over grades, weighted kappa | Risk grades |
| Open-set | Label + abstain | CE + OOD score | Coverage vs accuracy | New fraud type |

Frame the variant correctly first; algorithm second. Within binary classification, logistic regression remains the baseline to beat — calibrated, explainable, fast — and gradient boosting the usual accuracy challenger on tabular data.

### Diagnostics checklist

Before trusting any result on classification, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Threshold defaulting.** 0.5/argmax shipped without cost analysis; precision/recall balance accidental.

**Accuracy on imbalance.** 99% accurate, 0% useful. Use PR metrics and cost curves.

**Label definition drift.** 'Fraud' definition changes with policy; model chases moving target. Version labels.

**Feedback-loop blindness.** Declined applicants never generate outcomes (reject inference problem); model can't learn its false declines. Use bureau data, exploration, reject-inference methods carefully.

**Segment miscalibration.** Overall calibration hides subgroup error; pricing/limits then systematically wrong for that group.

## 8. PM decisions, metrics and launch judgment

- Own taxonomy, label spec, threshold economics and abstention policy.
- Require baseline (rules + logistic) and cost-curve comparison for any complex model.
- Staff operations for FP volume; measure decision outcomes, not just scores.
- Pre-commit segment guardrails and fairness checks appropriate to domain/regulation.
- Plan reject-inference/feedback handling: how will false negatives/declines ever be observed?

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present classification as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Derive optimal threshold.**

Act when $pC_{FN}>(1-p)C_{FP}$, so $p^*=C_{FP}/(C_{FP}+C_{FN})$. With capacity constraints, threshold set by queue size and ranking quality instead.

**Q2. AUC 0.95 but precision 10%. Possible?**

Yes under low base rate: ranking excellent, yet flagged set mostly false positives because negatives vastly outnumber positives. Compute with prevalence.

**Q3. Logistic vs gradient boosting for credit?**

Logistic: calibrated, explainable, regulator-friendly. GBM: interactions, higher AUC, needs calibration + reason codes. Quantify money value of AUC gain vs explainability/ops cost.

**Q4. Multi-label vs multi-class framing test?**

Can two labels be simultaneously true? If yes, multi-label sigmoids; forcing softmax creates artificial competition.

**Q5. How handle classes unseen in training?**

Abstention/OOD detection, human routing, monitoring of low-confidence share, rapid labelling pipeline for new class.

## 10. Practice problems with solutions

**Problem 1.** TP=50,FP=50,FN=25. Precision/recall/F1?

**Solution.** P=50%, R=66.7%, F1=2(.5)(.667)/1.167=57.1%.

**Problem 2.** C_FP=20, C_FN=180. Threshold?

**Solution.** $p^*=20/200=10\%$.

**Problem 3.** Base rate 0.1%, TPR 90%, FPR 1%, N=100,000. Precision?

**Solution.** TP=90, FP≈999, precision≈8.3%.

**Problem 4.** Temperature T>1 effect on softmax?

**Solution.** Softens distribution toward uniform; argmax unchanged; fixes overconfidence.

**Problem 5.** Why is cross-entropy a proper scoring rule?

**Solution.** Expected loss minimised by reporting true probabilities; incentivises honest calibration.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Logistic | $p=\sigma(w^\top x+b)$; log-odds linear |
| Loss | Cross-entropy; grad $(p-y)x$ |
| Threshold | $p^*=C_{FP}/(C_{FP}+C_{FN})$ |
| Metrics | PR under imbalance; calibration for money |
| Variants | Binary/multi-class/multi-label/ordinal/open-set |
| Golden rule | Score ≠ decision; own both |

## 12. Mastery check

You have mastered classification when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Hastie et al., Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- scikit-learn classification guide: [https://scikit-learn.org/stable/supervised_learning.html](https://scikit-learn.org/stable/supervised_learning.html)
- Niculescu-Mizil & Caruana, Predicting Good Probabilities (2005): [https://www.cs.cornell.edu/~caruana/niculescu.scldbst.crc.rev4.pdf](https://www.cs.cornell.edu/~caruana/niculescu.scldbst.crc.rev4.pdf)
- Guo et al., On Calibration of Modern Neural Networks (2017): [https://arxiv.org/abs/1706.04599](https://arxiv.org/abs/1706.04599)
