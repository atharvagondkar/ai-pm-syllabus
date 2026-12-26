---
title: Features & Feature Engineering — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 85.1
---

# Features & Feature Engineering — Complete Deep Dive

Features are the model's view of the world: variables computed from raw data, available at decision time, encoding domain knowledge in numeric form. In tabular business ML, feature quality routinely beats algorithm choice — velocity counts, ratios, recency, aggregates over windows, categorical encodings and embeddings carry the signal trees and linear models merely combine. Feature engineering is also where leakage, training-serving skew and fairness problems enter. This lesson covers feature types and encodings, aggregation windows, target encoding done safely, embeddings for categoricals, feature selection/importance pitfalls, and point-in-time correctness — the discipline that separates offline prototypes from production systems.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

A model cannot use what it cannot see, and sees only what features expose. Raw timestamp is weak; 'transactions in last hour vs usual hourly rate' is strong because it encodes the fraud hypothesis. Good features are hypotheses made computable: each should have a story linking it to outcome, a timestamp proving availability, and an owner maintaining its pipeline. Representation learning automates this for pixels/text, but business logic — account age, utilisation, bureau attributes, merchant risk — still rewards engineered features, and even deep models consume them alongside embeddings.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Raw events to Point-in-time features to Model-ready matrix to Serve identically" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Raw events</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Point-in-time</tspan><tspan x="240" dy="16">features</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Model-ready</tspan><tspan x="395" dy="16">matrix</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Serve</tspan><tspan x="550" dy="16">identically</tspan></text>
</svg>

*Figure 1: The working flow for features and feature engineering — Raw events → Point-in-time features → Model-ready matrix → Serve identically. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$x_j = g_j(\text{events with } t < t_{\text{decision}})$$

Point-in-time correctness: feature $g_j$ may use only events strictly before decision time. Violations are leakage, however innocent the SQL looks.

$$\text{velocity ratio}=\frac{\text{count}_{1h}}{\text{mean hourly count}_{30d}+\epsilon}$$

Ratio features normalise by entity baseline, turning absolute counts into anomaly-relative signal. Epsilon guards division by zero; smoothing guards small denominators.

$$\text{target encoding: } \hat{x}_c=\frac{\sum_{i\in c} y_i + m\bar{y}}{n_c+m}$$

Smoothed target encoding for high-cardinality categoricals: category mean shrunk toward global mean with strength $m$. Must be computed out-of-fold or it leaks labels.

$$\text{WoE}_b=\ln\frac{P(\text{bin }b\mid y=1)}{P(\text{bin }b\mid y=0)}, \qquad \text{IV}=\sum_b (P_b^1-P_b^0)\text{WoE}_b$$

Weight of Evidence / Information Value from credit scoring: binned log-odds features, interpretable and monotone-friendly for scorecards.

$$x_{\text{cat}} \rightarrow E[x_{\text{cat}}] \in \mathbb{R}^d$$

Categorical embeddings: learned dense vectors per category, sharing statistical strength across similar categories. Dimension grows with cardinality; unseen categories need fallback vector.

### Derivation / step-by-step reasoning

1. Start from decision and label; hypothesise causal/predictive drivers; express each as computable function of pre-decision events.
2. Aggregation windows trade recency vs stability: short windows catch bursts, long windows estimate baselines; multi-window features let model choose.
3. Encodings: one-hot (low cardinality), target/WoE (high cardinality, leakage-controlled), hashing (unbounded), embeddings (learned, deep models).
4. Selection: filter (IV, mutual information), wrapper (recursive elimination), embedded (L1, tree importance) — validate selection inside CV or selection itself leaks.
5. Serving parity: same code/logic offline and online, feature store with point-in-time joins; monitor feature distributions for skew/drift.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Numeric, categorical, text, temporal, graph features

Numeric: scale/transform skewed (log), clip outliers, missing indicators. Categorical: encoding by cardinality. Text: TF-IDF/embeddings. Temporal: recency, cyclical sin/cos for hour/day, time-since-event. Graph: degree, neighbour aggregates, community risk — fraud rings live in graph features.

**Product implication.** Feature inventory with type, source, timestamp semantics, owner, freshness SLA per feature.

**Watch out.** Treating IDs as numeric; ordinal encoding nominal categories for linear models, inventing false order.

### Aggregation windows and baselines

Counts/sums/means/max over 1h/24h/7d/30d, ratios to entity baseline, trend slopes. Window choice encodes hypothesis timescale; leakage hides in windows extending past decision time.

**Product implication.** Review window definitions against decision timestamp in every feature spec.

**Watch out.** 'Last 30 days' computed including current/future events in training but not serving — skew plus leakage.

### Missing values as signal

Missingness often informative (no bureau record = thin file). Indicators plus imputation; tree models handle native missing. Missing mechanism may differ train vs serve (new channel).

**Product implication.** Monitor missing-rate by segment/time as data-quality metric.

**Watch out.** Imputing with full-data statistics before split; dropping rows with missing in training but serving them live.

### Interactions and crosses

Trees find interactions automatically; linear models need explicit crosses/polynomials/splines. Feature crosses (device×merchant, amount×hour) capture conjunctive fraud patterns; explosion controlled by hashing/selection.

**Product implication.** Ask which interactions domain expects; verify model family can express them.

**Watch out.** Thousands of crosses on small data: variance explosion dressed as richness.

### Feature importance pitfalls

Impurity importance biased to high-cardinality; permutation importance distorted by correlation; SHAP explains model, not causality. Importance ≠ actionability, and correlated features split credit arbitrarily.

**Product implication.** Use importance for debugging/leakage suspicion (one feature dominating = audit it), not causal claims.

**Watch out.** Dropping 'unimportant' correlated feature that is the stable one; keeping leaky proxy because importance high.

### Feature stores and parity

Offline store for training (point-in-time joins), online store for serving (low-latency lookup), shared definitions. Without parity, training-serving skew silently degrades models.

**Product implication.** Fund feature platform as product infrastructure; measure skew via logged served features vs recomputed.

**Watch out.** Notebook features reimplemented in production SQL by different team — divergence guaranteed.

## 4. Worked numerical example

Fraud feature: user made 6 transactions in last hour; 30-day baseline mean 0.2/hour. Amount USD 900 vs user median USD 40. Merchant category target encoding: category fraud rate from 200 txns with 10 fraud, global rate 0.5%, smoothing m=100.

1. Velocity ratio $=6/(0.2+\\epsilon)\\approx30$x baseline — strong burst signal. Raw count 6 alone weaker: power users normally do 6/hour.
2. Amount ratio $=900/40=22.5$x median; log-ratio $\\ln22.5=3.11$ — skewed ratios log-transformed for linear models, trees indifferent.
3. Target encoding: $(10+100\\times0.005)/(200+100)=(10+0.5)/300=3.5\\%$ vs raw category rate 5% — shrinkage toward global 0.5% given modest count.
4. If encoding computed on full data including each row's own label, fraud rows inflate own feature — out-of-fold computation mandatory; difference can be several AUC points of phantom performance.

**Interpretation.** Features encode hypotheses (burst vs baseline, amount vs habit, category risk shrunk by evidence). Review the hypothesis, timestamp and shrinkage — not just importance rank.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
import numpy as np, pandas as pd
# Point-in-time aggregates: only events strictly before decision time.
def velocity(events, user, t_decision):
    past = events[(events.user == user) & (events.ts < t_decision)]
    last_1h = past[past.ts >= t_decision - pd.Timedelta(hours=1)]
    base_30d = past[past.ts >= t_decision - pd.Timedelta(days=30)]
    return len(last_1h) / (len(base_30d) / (30*24) + 1e-6)

# Target encoding out-of-fold (inside CV) to avoid label leakage:
from sklearn.model_selection import KFold
def oof_target_encode(X_cat, y, m=100):
    global_mean = y.mean(); out = np.zeros(len(y))
    for tr, te in KFold(5, shuffle=True, random_state=42).split(X_cat):
        stats = pd.DataFrame({"c": X_cat[tr], "y": y[tr]}).groupby("c")["y"].agg(["sum","count"])
        enc = (stats["sum"] + m*global_mean) / (stats["count"] + m)
        out[te] = pd.Series(X_cat[te]).map(enc).fillna(global_mean).values
    return out
```

- Strict inequality ts < decision time is the leakage firewall; test it with synthetic future events.
- Out-of-fold target encoding inside CV; final model uses full-training encoding for serving, unseen categories get global mean.
- Log served feature values; compare distributions vs training weekly for skew detection.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Feature type | Encoding | Strength | Trap |
|---|---|---|---|
| Low-card categorical | One-hot | Interpretable, safe | Rare levels, unseen at serve |
| High-card categorical | Target/WoE/embedding/hash | Compact signal | Label leakage if not OOF |
| Skewed numeric | Log/clip/quantile bins | Stable linear behaviour | Outliers = signal in fraud |
| Temporal | Recency, cyclical, windows | Behaviour dynamics | Window leakage, timezone bugs |
| Graph | Neighbour aggregates | Ring/community signal | Future edges leaking into features |
| Text | TF-IDF / embeddings | Semantic signal | PII in text, language drift |

Feature engineering is hypothesis engineering with timestamps. The best feature sets read like domain theory made computable, each feature defensible in review and reproducible identically at serving time.

### Diagnostics checklist

Before trusting any result on features and feature engineering, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Leakage features.** Post-outcome or future-window information. Timestamp audit every feature.

**Training-serving skew.** Different logic/data offline vs online. Shared definitions, logged served features, distribution comparison.

**Importance-driven dropping.** Correlated features misjudged. Use grouped permutation, stability across folds.

**Cardinality explosion.** User/merchant IDs memorised. Smoothed encodings, embeddings with regularisation, group splits.

**Stale features.** Batch feature 24h old served as real-time. Freshness SLA and staleness monitoring per feature.

## 8. PM decisions, metrics and launch judgment

- Maintain feature inventory: hypothesis, timestamp proof, owner, freshness, cost.
- Audit top-importance features for leakage first, celebrate second.
- Fund feature store/parity; skew is silent revenue loss.
- Review missingness and freshness as product metrics.
- Ask effective sample size per categorical level before trusting encodings.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present features and feature engineering as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Why ratio features beat raw counts?**

Normalise by entity baseline: burst relative to habit signals anomaly; raw count confounds activity level with risk.

**Q2. Target encoding leakage mechanism?**

Row's own label contributes to its feature; model learns inflated association. Out-of-fold computation plus smoothing fixes it.

**Q3. Tree importance says feature X dominates. Response?**

Suspect leakage or proxy; audit timestamp/definition, check permutation importance and segment stability before celebrating.

**Q4. One-hot vs embedding for merchant ID (100k values)?**

One-hot infeasible/sparse; smoothed target encoding for GBM, embeddings for deep models, hashing as compromise. Unseen-merchant fallback essential.

**Q5. Feature great offline, useless live. Hypotheses?**

Leakage, skew (different computation), staleness, distribution shift, availability at decision time. Compare logged served vs training distributions.

## 10. Practice problems with solutions

**Problem 1.** Category: 3 fraud / 20 txns, global 1%, m=50. Smoothed encoding?

**Solution.** (3+0.5)/70=5.0% vs raw 15% — heavy shrinkage, appropriately.

**Problem 2.** Hour-of-day encoding for linear model?

**Solution.** Sin/cos cyclical: sin(2πh/24), cos(2πh/24); preserves midnight adjacency.

**Problem 3.** Velocity: 4 txns last hour, baseline 0.5/hour. Ratio?

**Solution.** 8x baseline.

**Problem 4.** Why missing indicator plus imputation?

**Solution.** Imputation fills value; indicator preserves information that it was missing, often predictive.

**Problem 5.** IV interpretation rough scale?

**Solution.** <0.02 useless, 0.1–0.3 medium, >0.5 suspicious — audit for leakage.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Point-in-time | Features use only $t<t_{decision}$ |
| Ratios | Normalise by entity baseline |
| Target encoding | Smoothed, out-of-fold |
| WoE/IV | Credit-style binned log-odds |
| Importance | Debug/leakage tool, not causality |
| Parity | Same logic train/serve; log served values |

## 12. Mastery check

You have mastered features and feature engineering when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Kuhn & Johnson, Feature Engineering and Selection: [https://bookdown.org/max/FES/](https://bookdown.org/max/FES/)
- scikit-learn preprocessing guide: [https://scikit-learn.org/stable/modules/preprocessing.html](https://scikit-learn.org/stable/modules/preprocessing.html)
- Micci-Barreca, Target Encoding (2001): [https://dl.acm.org/doi/10.1145/507533.507538](https://dl.acm.org/doi/10.1145/507533.507538)
- Feast feature store documentation: [https://docs.feast.dev/](https://docs.feast.dev/)
