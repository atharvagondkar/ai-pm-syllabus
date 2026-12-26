---
title: Supervised Learning — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 82.1
---

# Supervised Learning — Complete Deep Dive

Supervised learning is learning a mapping from inputs to known outputs: given examples $(x_i, y_i)$, fit $f$ so $f(x)$ predicts $y$ for new $x$. Classification predicts categories, regression predicts numbers, ranking predicts order — but the contract is identical: labels define the task, loss defines 'good', and held-out data defines whether you actually learned anything. Almost every money-making ML system in fintech — fraud, credit, churn, propensity, document extraction with known fields — is supervised. Its superpower is measurability; its Achilles heel is that you get exactly what your labels measure, including their biases, delays and blind spots. This lesson derives the objective, the generalisation problem, and the product discipline around labels, splits and thresholds.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Imagine teaching with an answer key. The model studies worked examples, is tested on unseen questions, and must generalise rather than memorise. Two failure extremes: memorising the textbook (overfitting) and learning only 'the answer is usually C' (underfitting). Everything in supervised learning — regularisation, validation, early stopping, feature design — is machinery for landing between them. The PM translation: your label definition is your product definition. 'Fraud' meaning confirmed chargebacks within 90 days is a different product from 'fraud' meaning analyst suspicion, and no algorithm can rescue a misdefined $y$.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Labelled examples to Fit f(x) to y to Validate honestly to Decide with threshold" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Labelled</tspan><tspan x="85" dy="16">examples</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Fit f(x) to y</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Validate</tspan><tspan x="395" dy="16">honestly</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Decide with</tspan><tspan x="550" dy="16">threshold</tspan></text>
</svg>

*Figure 1: The working flow for supervised learning — Labelled examples → Fit f(x) to y → Validate honestly → Decide with threshold. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\mathcal{D} = \{(x_i, y_i)\}_{i=1}^{n}, \qquad \hat{f} = \arg\min_{f \in \mathcal{F}} \frac{1}{n}\sum_i \mathcal{L}(f(x_i), y_i) + \lambda\Omega(f)$$

Empirical risk minimisation: minimise average loss on training data plus a complexity penalty. $\mathcal{F}$ is the model family (linear, trees, networks); choosing it is choosing what patterns are learnable at all.

$$R(f) = \mathbb{E}_{(x,y)\sim P}[\mathcal{L}(f(x), y)], \qquad \hat{R}(f) = \frac{1}{n}\sum_i \mathcal{L}(f(x_i),y_i)$$

True risk $R$ is expected loss under the real distribution $P$; empirical risk $\hat{R}$ is its sample estimate. Generalisation is the gap between them, and it grows with model capacity relative to data.

$$\mathbb{E}[(y-\hat{f}(x))^2] = \text{Bias}^2 + \text{Variance} + \sigma^2_{\text{noise}}$$

Bias–variance decomposition for squared loss: systematic error from wrong assumptions, sensitivity to the particular training sample, and irreducible noise. Every modelling choice trades bias against variance.

$$P(y=1\mid x) = \sigma(w^\top x + b), \qquad \mathcal{L} = -[y\log p + (1-y)\log(1-p)]$$

Logistic regression + cross-entropy: the canonical probabilistic classifier. Cross-entropy punishes confident wrongness heavily, which is why it produces better-calibrated probabilities than accuracy-optimising losses.

$$\text{Decision: act if } p \cdot B > (1-p)\cdot C \iff p > \frac{C}{B+C}$$

Threshold from costs: act when expected benefit exceeds expected cost. The model outputs probability; the business chooses the threshold. Conflating the two is a category error.

### Derivation / step-by-step reasoning

1. Assume examples drawn i.i.d. from $P$; we want low true risk but can only compute empirical risk.
2. Minimising empirical risk alone overfits as capacity grows, so add regularisation or constrain $\mathcal{F}$ — equivalent to a prior favouring simpler explanations.
3. Estimate true risk honestly with data the model never saw: validation for choices, test for final reporting, time/group splits when production has time/group structure.
4. For classification, separate scoring (estimating $p$) from deciding (thresholding by costs); evaluate both: ranking/calibration for the score, business outcome for the decision.
5. Monitor after launch because $P$ drifts: the derivation's i.i.d. assumption is a loan production eventually calls in.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Labels define the task

The label is an operational definition: event, window, source, exclusions. 'Churned' as no-login-30-days vs cancelled-paid-plan produce different models, different interventions and different revenue. Label delay (chargebacks arrive weeks later) means recent data is systematically mislabelled as negative unless handled with maturity windows.

**Product implication.** Write the label spec like a PRD: definition, window, source of truth, known biases, owner. Review it with risk/ops who generate the labels.

**Watch out.** Proxy labels: optimising clicks when you wanted purchases, analyst flags when you wanted confirmed fraud. The model faithfully learns the proxy, including its politics.

### Features and representation

Features $x$ are what the model may know at decision time. Good features encode domain structure (velocity counts, ratios, recency); leakage features encode the future (refund status predicting a label defined by refunds). Representation learning (embeddings, deep nets) automates feature construction for raw data but not for business logic.

**Product implication.** Demand a feature list with timestamps and availability-at-decision proof. Leakage audits are PM work, not just engineering hygiene.

**Watch out.** Training-serving skew: feature computed differently offline vs online. Same name, different meaning, silent performance collapse.

### Loss functions encode values

MSE punishes big errors quadratically and estimates the mean; MAE estimates the median; cross-entropy estimates probabilities; focal/asymmetric losses reweight rare or costly errors. Choosing loss is choosing what kind of wrong you prefer — a product decision disguised as maths.

**Product implication.** Ask 'what does this loss assume about error costs?' and check alignment with business asymmetry before tuning anything.

**Watch out.** Optimising accuracy on imbalanced data: predicting 'never fraud' scores 99.9% and catches nothing.

### Capacity, regularisation, data size

More capacity fits training data better and generalises worse past a point; regularisation, early stopping, ensembling and more data push the point outward. Learning curves (performance vs $n$) tell you whether to buy data, features or model complexity.

**Product implication.** Fund the binding constraint: if the learning curve is still rising steeply, data/labelling beats architecture search.

**Watch out.** Comparing models on training performance, or tuning on the test set until it becomes training data in effect.

### Class imbalance

Fraud at 0.1%, defaults at 2%: naive training and accuracy mislead. Remedies: class weights, resampling (carefully — it distorts calibration), threshold tuning, precision–recall evaluation, and cost-sensitive decisions. The base rate also caps achievable precision: even excellent models produce many false alarms at low prevalence.

**Product implication.** Set expectations with base-rate arithmetic before launch; staff the review queue the false-positive rate implies.

**Watch out.** SMOTE/resampling then reporting probabilities as if calibrated to the real population.

### Calibration

A score of 0.8 should mean 80% of such cases are positive. Ranking (AUC) can be perfect while calibration is terrible. Pricing, provisioning and expected-value decisions need calibration; pure ranking for a fixed review queue may not.

**Product implication.** Ask for a calibration curve by segment whenever scores feed money decisions; recalibrate (Platt/isotonic) on held-out data.

**Watch out.** Thresholding uncalibrated scores with cost formulas that assume true probabilities.

### Evaluation design

Random splits flatter models when users repeat, time matters or near-duplicates exist. Use time-based splits for forecasting/fraud, group splits by user/merchant, and purged splits when label windows overlap. The split must mimic the deployment question: 'predict next month for possibly-new users'.

**Product implication.** Approve the evaluation design explicitly; it determines whether every subsequent number means anything.

**Watch out.** Leakage through preprocessing fit on all data (scalers, imputers, target encoding) before splitting.

## 4. Worked numerical example

Fraud model: 1,000,000 transactions, base rate 0.1% (1,000 fraud). At chosen threshold: catches 800 fraud (TP), misses 200 (FN), flags 4,000 good transactions (FP). Average fraud loss prevented USD 200; review cost per flag USD 5; friction cost per false flag USD 2.

1. Precision $= 800/(800+4000) = 16.7\%$. Recall $= 800/1000 = 80\%$. Accuracy $= (800+995{,}000)/1{,}000{,}000 = 99.58\%$ — impressive and useless.
2. Benefit: $800 \times USD 200 = USD 160{,}000$. Costs: reviews $4{,}800 \times USD 5 = USD 24{,}000$; friction $4{,}000 \\times USD 2 = USD 8{,}000$. Net $= USD 128{,}000$ per period before model ops.
3. Threshold check via costs: act if $p > C/(B+C)$ with $B=200$, $C\\approx7$ → $p > 3.4\%$. Flagging low-probability cases is rational because fraud is expensive relative to review.
4. If base rate halves to 0.05% with same TPR/FPR: TP=400, FP≈4,000, precision falls to 9.1%, net $=80{,}000-20{,}000-8{,}000=USD 52{,}000$. Same model, different economics — prevalence is a product variable.

**Interpretation.** Supervised learning success is a joint property of model, threshold, base rate and costs. Report all four together; any subset misleads.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import average_precision_score, roc_auc_score, confusion_matrix

# Time-based split in real fraud work; random split shown for brevity.
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42)
model = HistGradientBoostingClassifier(max_iter=300, learning_rate=0.06)
model.fit(X_train, y_train)
p = model.predict_proba(X_test)[:, 1]
print("ROC-AUC", roc_auc_score(y_test, p))
print("PR-AUC ", average_precision_score(y_test, p))  # honest under imbalance
for thr in [0.03, 0.1, 0.3, 0.5]:
    print(thr, confusion_matrix(y_test, p >= thr).ravel())  # TN FP FN TP
```

- PR-AUC and confusion matrices at business thresholds tell the operational story; ROC-AUC alone flatters imbalanced problems.
- Stratify preserves base rate in splits; in production-like evaluation prefer time splits and report performance by week and segment.
- Persist scores, thresholds, model version and label maturity so post-launch analysis can reconstruct every decision.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Choice | Options | Trade-off | PM question |
|---|---|---|---|
| Model family | Linear / trees / deep | Interpretability vs interactions | Must we explain individual decisions? |
| Loss | MSE / MAE / cross-entropy / asymmetric | Which errors hurt most | Do loss weights match money costs? |
| Split | Random / time / group | Flattering vs honest estimate | What deployment question are we mimicking? |
| Threshold | Fixed 0.5 / cost-derived / capacity-derived | Precision vs recall vs queue size | Who staffs the false positives? |
| Labels | Confirmed / proxy / weak | Purity vs volume vs delay | What exactly does $y$ mean? |

Supervised learning is a chain: label definition → features available at decision time → loss aligned to costs → honest split → calibrated score → cost-derived threshold → monitored deployment. Optimising any link while ignoring the others produces models that demo well and disappoint in production.

### Diagnostics checklist

Before trusting any result on supervised learning, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Label leakage.** Features containing post-outcome information inflate validation and collapse live. Audit timestamps feature by feature.

**Proxy-label drift.** The proxy (analyst flags) changes policy; model learns new politics, not new fraud. Version label definitions and monitor label rates.

**Feedback loops.** Model blocks transactions, so blocked fraud never gets confirmed labels; training data increasingly reflects model policy, not reality. Keep exploration/override samples.

**Threshold by default.** 0.5 is rarely cost-optimal under imbalance or asymmetry. Derive it, and revisit when costs or capacity change.

**Segment blindness.** Aggregate metrics hide failure on new users, regions or devices. Slice evaluation by every segment the business cares about.

## 8. PM decisions, metrics and launch judgment

- Own the label spec and threshold economics; delegate architecture within guardrails.
- Require baselines: current rules, simple logistic model, and 'do nothing' economics in every model review.
- Staff operations for the false-positive volume your threshold implies; unreviewed queues are silent model failure.
- Pre-commit primary metric in money or task terms, guardrails by segment, and rollback trigger.
- Plan label maturity: how long until performance can even be measured truthfully after launch?

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present supervised learning as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Explain bias–variance to an exec.**

Bias is being systematically wrong from oversimplification; variance is being inconsistently wrong from over-sensitivity to the sample. More data reduces variance; richer models reduce bias but raise variance; regularisation trades them deliberately.

**Q2. Accuracy is 99.6%. Ship?**

Ask base rate, precision/recall at the operating threshold, cost-weighted outcome, calibration, segment slices and split honesty. On rare events accuracy is near-meaningless.

**Q3. How much labelled data do we need?**

Use learning curves and label-cost arithmetic: train on fractions, extrapolate gains, compare against labelling cost and the value of error reduction. No universal number exists; anyone quoting one is guessing.

**Q4. Why separate scoring from thresholding?**

Scores estimate probability (a data question); thresholds encode costs and capacity (a business question). Separating them lets ops retune decisions without retraining, and makes accountability clear.

**Q5. Model performs worse live than offline. First checks?**

Leakage, training-serving skew, split mismatch (time/group), label delay/maturity, distribution shift, threshold/capacity differences. In that order — boring causes first.

## 10. Practice problems with solutions

**Problem 1.** TP=90, FP=30, FN=10, TN=870. Precision, recall, accuracy?

**Solution.** Precision 90/120=75%. Recall 90/100=90%. Accuracy 960/1000=96%.

**Problem 2.** Benefit of acting USD 50, cost of false action USD 10. Optimal threshold?

**Solution.** $p > 10/(50+10)=16.7\%$.

**Problem 3.** Training AUC 0.99, validation 0.78. Diagnosis and remedies?

**Solution.** Overfitting or leakage. Check leakage first; then regularise, simplify, add data, early stop, ensemble.

**Problem 4.** Why does resampling break calibration?

**Solution.** It changes the effective base rate the model learns; predicted probabilities reflect the resampled population. Recalibrate on natural-prevalence held-out data.

**Problem 5.** Label window is 90 days; you evaluate last week's model today. Problem?

**Solution.** Labels immature: many positives not yet observed, so recall/precision estimates are biased. Wait, or use maturity-adjusted estimation and state uncertainty.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Objective | Empirical risk + regularisation |
| Generalisation | True risk minus empirical risk |
| Bias–variance | $\text{Bias}^2+\text{Variance}+\text{noise}$ |
| Threshold | Act if $p>C/(B+C)$ |
| Imbalance | PR metrics, cost threshold, calibration check |
| Split rule | Mimic deployment: time/group when relevant |
| Golden rule | Labels define the task; loss defines values |

## 12. Mastery check

You have mastered supervised learning when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Hastie et al., Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- James et al., Introduction to Statistical Learning: [https://www.statlearning.com/](https://www.statlearning.com/)
- scikit-learn user guide: supervised learning: [https://scikit-learn.org/stable/supervised_learning.html](https://scikit-learn.org/stable/supervised_learning.html)
- Sculley et al., Hidden Technical Debt in ML Systems (2015): [https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html](https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html)
