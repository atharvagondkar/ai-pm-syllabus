---
title: Confusion Matrices in Fraud & Credit Terms — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 88
---

# Confusion Matrices in Fraud & Credit Terms — Complete Deep Dive

The confusion matrix is the accounting ledger of classification: true positives, false positives, false negatives, true negatives. In fraud and credit, each cell has a distinct money value, operational consequence and human impact — caught fraud, insulted customer, missed fraud, clean pass; caught default, declined good borrower, approved defaulter, performing loan. Every metric (precision, recall, specificity, approval rate, loss rate) is a ratio of these cells, and every threshold policy trades cells against each other. This lesson builds fluency: deriving all rates from counts, translating cells to P&L and operations, reject inference and label-delay complications, vintage analysis in credit, and presenting confusion matrices to executives without statistical malpractice.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Four boxes, four stories. Fraud: TP = fraud stopped (money saved, maybe customer friction if false alarm in disguise — no, TP is real fraud), FP = good customer flagged/declined (friction, churn, review cost), FN = fraud through (loss, chargeback fees), TN = clean traffic passed (the vast silent majority). Credit: TP/FN definitions flip depending whether 'positive' means default or approve — always state convention. The matrix at operating threshold, with volumes and money per cell, is the most honest one-page model summary: it forces prevalence, capacity and cost conversations that AUC evades.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Score &amp; threshold to TP FP FN TN to Money &amp; operations to Policy adjustment" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Score &amp;</tspan><tspan x="85" dy="16">threshold</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">TP FP FN TN</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Money &amp;</tspan><tspan x="395" dy="16">operations</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Policy</tspan><tspan x="550" dy="16">adjustment</tspan></text>
</svg>

*Figure 1: The working flow for confusion matrices in fraud and credit — Score & threshold → TP FP FN TN → Money & operations → Policy adjustment. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\begin{array}{c|cc} & \hat{y}=1 & \hat{y}=0\\ \hline y=1 & TP & FN\\ y=0 & FP & TN\end{array}$$

Convention: positive = event of interest (fraud/default). State it explicitly; credit teams sometimes define positive=approve, inverting cells and confusing everyone.

$$\text{TPR}=\frac{TP}{TP+FN},\ \text{FPR}=\frac{FP}{FP+TN},\ \text{Precision}=\frac{TP}{TP+FP},\ \text{NPV}=\frac{TN}{TN+FN}$$

Row/column conditionals: TPR/FPR condition on truth (transport across prevalence), precision/NPV condition on prediction (prevalence-dependent).

$$\text{Net value}=v_{TP}TP+v_{TN}TN-c_{FP}FP-c_{FN}FN-\text{ops cost}$$

Cell values convert matrix to P&L. Threshold/policy comparison = net value comparison at feasible capacity, with segment matrices for fairness.

$$\text{Approval rate}=\frac{TN+FN}{n}\ (\text{positive=default, approve}=\hat{y}=0)$$

Credit dialect: approval rate, bad rate among approved $=FN/(TN+FN)=1-$NPV, capture rate $=$TPR. Translate vendor metrics into cell language.

$$\text{Expected loss}=\text{PD}\times\text{LGD}\times\text{EAD}$$

Credit expected loss: probability of default × loss given default × exposure at default. Confusion matrix at cutoff is discretised view; PD calibration drives provisioning/pricing.

### Derivation / step-by-step reasoning

1. Fix convention, threshold, population, period, label maturity; count cells; derive rates with CIs (binomial intervals, small-cell caution).
2. Attach money/ops per cell: review cost per FP+TP flagged, loss per FN, margin per TN approval, recovery per TP.
3. Sweep threshold: cells trade along ROC/PR curves; net-value curve optimum under capacity gives operating policy (lesson 0087d).
4. Segment matrices: channel, region, new/existing, amount band; aggregate matrix can hide segment harm (Simpson's paradox).
5. Credit vintage: matrix by origination cohort as labels mature; early-warning indicators before full default window; reject inference bounds for declined segment.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Fraud cell economics

TP saves loss minus review/friction; FP costs review + friction + churn + possible lost sale; FN costs fraud loss + chargeback fee + scheme penalties; TN free. Amount-weighted cells beat count cells: catching USD 10k fraud ≠ USD 10.

**Product implication.** Report count and amount-weighted matrices; expected-value ranking for review queue.

**Watch out.** Optimising count recall while high-amount fraud slips through.

### Credit cell economics

Positive=default: FN approved defaulter (credit loss), FP declined good borrower (lost margin, fairness/acquisition waste), TN performing loan (margin), TP declined defaulter (avoided loss, unobservable directly — reject inference). Approval rate vs bad rate trade-off is the business.

**Product implication.** Present cutoff policy as approval/bad-rate frontier with margin/loss P&L per cohort.

**Watch out.** Claiming TP count known: declined applicants' would-be default unobserved.

### Label delay in matrices

Fraud FN/TP confirm over weeks; credit FN over months/years. Immature matrices understate FN and overstate precision/NPV. Cohort maturity labelling mandatory.

**Product implication.** Matrix by cohort age with maturity %; compare like-matured cohorts only.

**Watch out.** Comparing this month's matrix (immature) to last year's (mature) as performance improvement.

### Capacity and queue cells

Flagged cells TP+FP must fit review capacity at SLA; precision determines analyst yield; FN discovered later via chargebacks/complaints measure leakage.

**Product implication.** Staffing model from flagged volume × handle time; precision@capacity tracking.

**Watch out.** Threshold set without queue arithmetic; backlog silently converts TP to FN (fraud completes while waiting).

### Segment matrices and fairness

FP rate (false decline/flag) by segment is fairness-relevant; FN rate by segment is risk-relevant. Equal aggregate performance can mask segment disparity.

**Product implication.** Segment matrices with counts/CIs; fairness review appropriate to regulation (adverse action, disparate impact).

**Watch out.** Reporting aggregate precision while one segment bears most false declines.

### Matrix vs score quality

Matrix evaluates decision at threshold; AUC/calibration evaluate scorer. Both needed: good scorer + bad threshold = bad matrix; lucky threshold + weak scorer = fragile matrix.

**Product implication.** Review scorer metrics and matrix economics together, separately owned.

**Watch out.** Threshold tuned on test matrix reported as model quality.

## 4. Worked numerical example

Fraud: 1,000,000 txns/month, fraud prevalence 0.2% (2,000). Threshold flags 10,000: TP=1,600, FP=8,400, FN=400, TN=989,600. Avg fraud amount USD 250, review cost USD 6/flag, FP friction USD 3, chargeback fee USD 25/FN.

1. Precision $=1600/10000=16\\%$; recall/TPR $=1600/2000=80\\%$; FPR $=8400/998000=0.84\\%$; specificity 99.16%; accuracy 99.12% (meaningless headline).
2. Money: fraud prevented $1600\\times250=400{,}000$; FN loss $400\\times(250+25)=110{,}000$; review $10000\\times6=60{,}000$; friction $8400\\times3=25{,}200$. Net vs no-model (loss $2000\\times275=550{,}000$): model cost total $110{,}000+60{,}000+25{,}200=195{,}200$, saving USD 354,800/month before platform cost.
3. Credit translation same counts, positive=default, approve=not flagged: approval rate $=990000/1000000=99\\%$ unrealistic for credit — prevalence/threshold differ; bad rate among approved $=400/990000=0.04\\%$. Dialect translation exposes domain differences.
4. Capacity: 10,000 flags × 6 min review = 1,000 analyst-hours/month ≈ 6–7 FTE. Precision 16% means 5 of 6 reviews clear good customers — staffing and morale plan accordingly.

**Interpretation.** Confusion matrix + cell economics + capacity + maturity = complete operating picture. Present that page; AUC belongs in appendix.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
from sklearn.metrics import confusion_matrix
import numpy as np
tn, fp, fn, tp = confusion_matrix(y_true, y_pred).ravel()
prec = tp/(tp+fp); rec = tp/(tp+fn); fpr = fp/(fp+tn)
print(f"TP={tp} FP={fp} FN={fn} TN={tn}")
print(f"precision={prec:.3f} recall={rec:.3f} FPR={fpr:.4f}")
# Money matrix
net = tp*250 - fn*275 - (tp+fp)*6 - fp*3
print("net vs no-model saving approx:", net + 0)  # define cell values explicitly
# Segment matrices: loop segments, report counts + rates + CIs.
# Amount-weighted: weight cells by transaction amount for fraud P&L.
```

- confusion_matrix label order: verify positive class convention; ravel order TN,FP,FN,TP for binary [0,1].
- Amount-weighted matrices for fraud; exposure-weighted for credit. Counts alone mislead P&L.
- Cohort-age matrices with maturity labels; never compare immature vs mature raw.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Cell | Fraud meaning | Credit meaning (pos=default) | Cost/value driver |
|---|---|---|---|
| TP | Fraud caught | Defaulter declined (unobserved) | Loss avoided − review |
| FP | Good customer flagged | Good borrower declined | Review + friction / lost margin |
| FN | Fraud through | Defaulter approved | Loss + fees / credit loss |
| TN | Clean pass | Performing loan | Free / margin earned |

State convention, threshold, population, maturity, counts, rates, money and capacity on one page. That discipline ends most metric arguments in fraud/credit reviews.

### Diagnostics checklist

Before trusting any result on confusion matrices in fraud and credit, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Convention confusion.** Positive=approve vs default flips cells. State convention on every matrix.

**Accuracy headline.** 99% accuracy, useless model under rarity. Precision/recall/FPR + money.

**Immature matrix comparison.** Label delay flatters recent cohorts. Maturity-matched cohorts.

**Count-only P&L.** Amount/exposure weighting ignored. Weighted matrices.

**Aggregate-only matrix.** Segment harm hidden. Segment matrices with CIs.

## 8. PM decisions, metrics and launch judgment

- Present matrix+money+capacity+maturity as standard model page.
- Own cell value assumptions with finance/ops/risk.
- Staff review from flagged volume; track precision@capacity.
- Segment matrices for fairness/risk review.
- Vintage/cohort tracking in credit; maturity curves in fraud.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present confusion matrices in fraud and credit as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Precision 16%, recall 80%: good fraud model?**

Depends money/capacity: worked example saves USD 355k/month with 10k reviews. Judge net value at feasible capacity, segment outcomes, trend.

**Q2. Why TP unobservable in credit?**

Declined applicants don't get loans, default counterfactual unknown. Reject inference/exploration/bounds required.

**Q3. FPR 0.84% but FP 8,400: reconcile?**

Huge negative pool: small rate × 998k = large volume. Rates for transport, counts for operations.

**Q4. Approval rate up, bad rate up: policy assessment?**

Compare margin on incremental approvals vs incremental credit loss by cohort/vintage; frontier P&L decides.

**Q5. Matrix improves this month vs last: checks?**

Label maturity, prevalence shift, threshold/policy change, segment mix, amount weighting — before crediting model.

## 10. Practice problems with solutions

**Problem 1.** TP=90,FP=10,FN=30,TN=870: precision, recall, FPR?

**Solution.** P=90%, R=75%, FPR=10/880=1.14%.

**Problem 2.** Positive=default, TP=200,FP=800,FN=100,TN=8900: approval rate, bad rate approved?

**Solution.** Approve=TN+FN=9000/10000=90%; bad=100/9000=1.11%.

**Problem 3.** Flags 5,000, precision 20%: TP, FP?

**Solution.** TP=1,000, FP=4,000.

**Problem 4.** PD=3%, LGD=60%, EAD=USD 10,000: expected loss?

**Solution.** 0.03×0.6×10000=USD 180.

**Problem 5.** Recall 80%→90% adds TP 200, FP +3,000. Fraud USD 250, FP cost USD 9 total. Worth?

**Solution.** Gain 50,000 vs FP cost 27,000 plus review on TP — likely yes if capacity exists.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Convention | State positive class explicitly |
| Rates | TPR/FPR truth-conditional; precision prediction-conditional |
| Money | Cell values → net P&L |
| Capacity | TP+FP flags vs review budget |
| Maturity | Cohort-age matrices only |
| Credit | Approval rate, bad rate, PD×LGD×EAD |

## 12. Mastery check

You have mastered confusion matrices in fraud and credit when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Hastie et al., Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- scikit-learn confusion matrix documentation: [https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html)
- Hand & Till, A Simple Generalisation of AUC (2001): [https://link.springer.com/article/10.1023/A:1010920819831](https://link.springer.com/article/10.1023/A:1010920819831)
- Basel Committee, Credit Risk Modelling principles: [https://www.bis.org/publ/bcbs_wp14.htm](https://www.bis.org/publ/bcbs_wp14.htm)
