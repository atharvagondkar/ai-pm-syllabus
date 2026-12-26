---
title: Precision, Recall & F1 — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 87.1
---

# Precision, Recall & F1 — Complete Deep Dive

Precision asks: of the cases we flagged, how many were real? Recall asks: of the real cases, how many did we catch? F1 balances them harmonically. These three numbers, derived from the confusion matrix, govern every alert queue, screening programme and retrieval system — yet they are routinely misread because both depend on threshold and prevalence, and F1's equal weighting rarely matches business costs. This lesson derives the metrics, the precision–recall trade-off curve, F-beta generalisation, micro/macro averaging for multi-class, and the base-rate arithmetic that explains why excellent models produce mostly false alarms in rare-event domains. Companion lessons cover ROC/PR curves and calibration; here: counts, costs and threshold choice.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Imagine a fishing net. Recall is fraction of fish caught; precision is fraction of catch that is fish rather than boots. Finer net (lower threshold) catches more fish and more boots. Which matters depends on prices: missing a fraudster vs insulting a customer, missing cancer vs unnecessary biopsy. Prevalence is the lake's fish density: in a lake with almost no fish, even a great net hauls mostly boots. F1 assumes fish and boots trade one-for-one in a specific harmonic way — check that assumption against your costs before optimising it.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Confusion counts to Precision &amp; recall to Threshold trade-off to Cost-optimal point" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Confusion counts</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Precision &amp;</tspan><tspan x="240" dy="16">recall</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Threshold</tspan><tspan x="395" dy="16">trade-off</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Cost-optimal</tspan><tspan x="550" dy="16">point</tspan></text>
</svg>

*Figure 1: The working flow for precision, recall and F1 — Confusion counts → Precision & recall → Threshold trade-off → Cost-optimal point. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\text{Precision}=\frac{TP}{TP+FP}, \qquad \text{Recall}=\frac{TP}{TP+FN}=\text{TPR}$$

Precision conditions on predicted positive; recall on actual positive. Specificity $=TN/(TN+FP)$, FPR $=1-$specificity condition on actual negative.

$$F_1=\frac{2PR}{P+R}=\frac{2TP}{2TP+FP+FN}, \qquad F_\beta=\frac{(1+\beta^2)PR}{\beta^2 P+R}$$

F1 harmonic mean punishes imbalance; count form shows FP and FN weighted equally. $F_\\beta$ with $\\beta>1$ weights recall more (screening), $\\beta<1$ precision more (auto-action).

$$\text{Precision}=\frac{\text{TPR}\cdot\pi}{\text{TPR}\cdot\pi+\text{FPR}\cdot(1-\pi)}$$

Bayes form with prevalence $\\pi$: precision collapses as prevalence falls even at fixed TPR/FPR. Base-rate arithmetic every stakeholder must see.

$$\text{Expected cost}=C_{FN}\cdot FN+C_{FP}\cdot FP+C_{TP}\cdot TP+\dots$$

Cost matrix generalises F1: choose threshold minimising expected cost (or maximising net value) on validation, subject to capacity. F1 optimal threshold rarely equals cost optimal.

$$\text{Micro: pool counts first; Macro: average per-class metrics}$$

Micro averaging dominated by frequent classes; macro weights rare classes equally. Report per-class plus macro when rare classes matter (fraud types, diseases).

### Derivation / step-by-step reasoning

1. From confusion counts at a threshold, precision/recall are conditional probabilities estimated by ratios; CIs via binomial/Wilson intervals, especially small counts.
2. Varying threshold traces PR curve: recall non-decreasing as threshold falls; precision generally falls (not strictly monotone in finite samples).
3. F1 maximisation implicit cost ratio depends on operating point — derive by differentiating; generally not equal to business $C_{FN}/C_{FP}$, hence prefer explicit cost optimisation.
4. Prevalence shift: TPR/FPR (class-conditional) transport across populations if class-conditional distributions stable; precision does not — recompute via Bayes form for new prevalence.
5. Capacity-constrained optimum: rank by score, flag top B (budget); precision@B/recall@B are then the operative metrics.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Threshold dependence

Precision/recall are properties of model+threshold+population, not model alone. Comparing models at arbitrary thresholds (0.5) is meaningless; compare curves or cost-optimal points.

**Product implication.** Every reported P/R must carry threshold, prevalence, population, period.

**Watch out.** Vendor quotes recall without precision/threshold — unusable claim.

### Prevalence and precision collapse

Rare events: FPR applied to huge negative pool swamps TP. Improving specificity from 99% to 99.9% can multiply precision; recall improvements cannot.

**Product implication.** Compute expected FP volume and queue staffing from prevalence before launch.

**Watch out.** Promising precision from enriched validation set (50% positives) to production (0.1%).

### F-beta and cost alignment

Choose beta from cost ratio intuition, or skip F and optimise cost directly. Screening (cancer, fraud review) recall-weighted; auto-block/auto-send precision-weighted.

**Product implication.** State error costs in money/harm units; derive threshold; report F only as summary.

**Watch out.** Optimising F1 because leaderboard does, while FN costs 100x FP.

### Multi-class averaging

Per-class P/R, macro (equal class weight), micro (pool), weighted (support). Rare critical class hidden by micro/weighted averages.

**Product implication.** Report per-class table; macro when rare classes matter.

**Watch out.** Overall F1 0.95 hiding fraud-type class F1 0.30.

### Uncertainty in small counts

TP=8/10 precision 80% has wide CI. Decisions on small-count metrics need intervals and pooled periods.

**Product implication.** Wilson intervals on P/R; minimum count thresholds for segment claims.

**Watch out.** Segment precision rankings from handfuls of cases.

### Precision/recall in retrieval & ranking

Precision@k, recall@k for top-k lists; graded relevance needs NDCG (lesson 0083c). Queue capacity defines k.

**Product implication.** Match k to UI/queue; report @k metrics.

**Watch out.** Recall@1000 for 10-slot UI.

## 4. Worked numerical example

Screening: 100,000 cases, prevalence 0.5% (500 positives). Threshold A: TP=450, FP=1,950. Threshold B (stricter): TP=350, FP=350. FN cost USD 1,000, FP cost USD 20.

1. A: precision $=450/2400=18.75\\%$, recall $=450/500=90\\%$, F1 $=2(0.1875)(0.9)/(1.0875)=0.310$. Cost $=50\\times1000+1950\\times20=50{,}000+39{,}000=89{,}000$.
2. B: precision $=350/700=50\\%$, recall $=70\\%$, F1 $=2(0.5)(0.7)/1.2=0.583$. Cost $=150\\times1000+350\\times20=150{,}000+7{,}000=157{,}000$.
3. F1 prefers B; cost prefers A by USD 68,000 — because FN costs 50x FP, recall matters far more than F1 assumes. $F_2$ check: A $=5PR/(4P+R)=5(0.16875)/(0.75+0.9)=0.511$; B $=5(0.35)/(2+0.7)=0.648$ — even F2 prefers B; explicit cost wins as decision criterion.
4. Prevalence halved to 0.25% at threshold A rates (TPR .9, FPR 1950/99500≈1.96%): TP≈225, FP≈1,955, precision≈10.3%. Same model, precision nearly halved.

**Interpretation.** Precision/recall describe; costs decide. Report curve + cost-optimal threshold + capacity, with prevalence explicit.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
from sklearn.metrics import (precision_score, recall_score, f1_score,
                             fbeta_score, precision_recall_curve, confusion_matrix)
import numpy as np
# Sweep thresholds, compute business cost, choose optimum on validation.
costs = []
for thr in np.linspace(0.01, 0.9, 90):
    pred = p_val >= thr
    tn, fp, fn, tp = confusion_matrix(y_val, pred).ravel()
    costs.append((1000*fn + 20*fp, thr, tp, fp, fn))
best = min(costs); print("best cost/thr/TP/FP/FN:", best)
prec, rec, thr = precision_recall_curve(y_val, p_val)  # PR curve for plotting
print("P/R/F1 at best:", precision_score(y_val, p_val>=best[1]),
      recall_score(y_val, p_val>=best[1]), f1_score(y_val, p_val>=best[1]))
```

- Optimise threshold on validation cost curve; report test metrics at that frozen threshold.
- Check cost-curve flatness: flat optimum = robust threshold; sharp = sensitive, monitor closely.
- Bootstrap validation to get CI on optimal threshold and cost difference vs alternatives.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Metric | Conditions on | Answers | Use when |
|---|---|---|---|
| Precision | Predicted positive | Flag quality / queue purity | Review capacity, auto-action |
| Recall (TPR) | Actual positive | Coverage of real cases | Screening, safety, fraud catch |
| Specificity/FPR | Actual negative | False alarm rate on good cases | Customer friction, prevalence math |
| F1 / F-beta | Both | Balanced summary | Rough comparison, beta from costs |
| Precision@B | Top B ranked | Budget-constrained quality | Fixed investigation capacity |
| Expected cost | All counts × prices | Decision value | Threshold/launch decisions |

Use P/R to communicate, curves to compare models, costs/capacity to choose thresholds. Any single-number summary hides a cost assumption — surface it.

### Diagnostics checklist

Before trusting any result on precision, recall and F1, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Threshold-free P/R quotes.** Numbers without threshold/prevalence/population. Demand full context.

**F1 cost mismatch.** Equal FP/FN weighting vs asymmetric reality. Optimise cost explicitly.

**Enriched validation precision.** Balanced test set precision quoted for rare-event production. Recompute via Bayes.

**Micro-average hiding rare class.** Per-class table mandatory when rare classes critical.

**Small-count certainty.** CIs on all ratio metrics; pool periods for segments.

## 8. PM decisions, metrics and launch judgment

- State error costs and capacity; own threshold choice.
- Staff queues from FP volume at chosen threshold.
- Require PR curve + cost curve, not point metrics.
- Recompute precision under prevalence scenarios (new market/segment).
- Report per-class and per-segment P/R with counts and CIs.
- Revisit threshold when prevalence, costs or capacity change; threshold is an operating policy with an owner and review cadence, not a model constant frozen at launch. Document the chosen operating point, its expected alert volume, staffing implication and cost rationale in the launch review so future teams can distinguish model decay from policy drift when precision or recall moves in production dashboards over time.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present precision, recall and F1 as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Precision up, recall down when threshold rises — always?**

Recall non-increasing with threshold by construction. Precision generally rises but finite-sample non-monotonicity possible; curve view resolves.

**Q2. F1 vs cost optimisation?**

F1 weights FP/FN equally in count form; business costs rarely equal. Derive threshold from costs/capacity; F-beta approximation only.

**Q3. Why precision collapses at low prevalence?**

Bayes: FP from huge negative pool overwhelm TP. Specificity improvements dominate precision gains.

**Q4. Macro vs micro F1?**

Macro averages per-class F1 equally — rare classes count. Micro pools counts — frequent classes dominate. Report per-class regardless.

**Q5. Recall 100% trivially?**

Flag everything: recall 1, precision = prevalence. Metrics jointly or cost framework prevent gaming.

## 10. Practice problems with solutions

**Problem 1.** TP=80,FP=20,FN=20: P,R,F1?

**Solution.** P=80%, R=80%, F1=80%.

**Problem 2.** TPR=0.9,FPR=0.01, prevalence=0.001: precision?

**Solution.** 0.0009/(0.0009+0.00999)=8.3%.

**Problem 3.** FN cost 10x FP. F-beta direction?

**Solution.** Beta>1 recall-weighted, e.g. F2; better optimise cost directly.

**Problem 4.** Flag-all: prevalence 2%. P,R?

**Solution.** P=2%, R=100%, F1≈3.9%.

**Problem 5.** Precision@100=40%, total positives 200. Recall@100?

**Solution.** TP=40, recall=20%.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Precision | TP/(TP+FP) |
| Recall | TP/(TP+FN) |
| F1 | 2TP/(2TP+FP+FN) |
| Bayes precision | TPR·π / (TPR·π+FPR·(1−π)) |
| Threshold | Minimise expected cost / fit capacity |
| Golden rule | P/R describe, costs decide |

## 12. Mastery check

You have mastered precision, recall and F1 when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Hastie et al., Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- scikit-learn precision-recall guide: [https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html](https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html)
- Saito & Rehmsmeier, Precision-Recall Plot vs ROC (2015): [https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0118432](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0118432)
- Davis & Goadrich, Relationship Between PR and ROC Curves (2006): [https://dl.acm.org/doi/10.1145/1143844.1143874](https://dl.acm.org/doi/10.1145/1143844.1143874)
