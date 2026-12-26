---
title: Regression & Forecasting — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 83.2
---

# Regression & Forecasting — Complete Deep Dive

Regression predicts quantities: revenue, loss amount, latency, demand, price. Forecasting is regression with time as the organising principle — the future must be predicted from the past without peeking, seasonality and trend dominate, and uncertainty grows with horizon. Both are judged not by point accuracy alone but by decision quality under asymmetric costs: over-forecast inventory and you hold stock; under-forecast and you stock out. This lesson derives least squares and quantile regression, time-series decomposition, forecast evaluation (including why MAPE misleads), prediction intervals, and the PM discipline of baselines, horizons and scenario planning. Linear regression mechanics are derived in lesson 0089a; here the focus is the task framing across model families and time.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Regression estimates a conditional summary — usually the mean, sometimes the median or a quantile — not 'the' future value. Forecasting adds three complications: dependence (today resembles yesterday), calendar structure (weekly/yearly seasonality, holidays, paydays), and leakage temptation (using information unavailable at forecast time). A forecast without an interval is half an answer; a forecast without a baseline (naive, seasonal naive, moving average) is an ungraded exam. The best forecast for a decision may deliberately be biased — the 80th percentile for capacity planning, the 20th for revenue commitments.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: History &amp; drivers to Predict value / path to Interval &amp; scenarios to Decision under uncertainty" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">History &amp;</tspan><tspan x="85" dy="16">drivers</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Predict value /</tspan><tspan x="240" dy="16">path</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Interval &amp;</tspan><tspan x="395" dy="16">scenarios</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Decision under</tspan><tspan x="550" dy="16">uncertainty</tspan></text>
</svg>

*Figure 1: The working flow for regression and forecasting — History & drivers → Predict value / path → Interval & scenarios → Decision under uncertainty. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\hat{y}=f(x), \qquad \min_f \mathbb{E}[(y-f(x))^2] \Rightarrow f^*(x)=\mathbb{E}[y\mid x]$$

Squared loss is minimised by conditional mean — derivation: expand expectation, derivative zero at mean. Absolute loss gives conditional median. Loss choice chooses the summary.

$$\rho_\tau(u)=u(\tau-\mathbf{1}[u<0]), \qquad \hat{q}_\tau(x)=\arg\min_q \mathbb{E}[\rho_\tau(y-q)]$$

Pinball loss for quantile regression: minimiser is conditional $\tau$-quantile. Asymmetric costs (stockout vs overstock) map directly to optimal $\tau$ — newsvendor logic.

$$y_t = T_t + S_t + R_t \qquad \text{or} \qquad y_t = T_t \times S_t \times R_t$$

Decomposition: trend + seasonality + remainder (additive or multiplicative). STL/Prophet-style models formalise this; deep forecasters learn it implicitly. Diagnose components before modelling.

$$\text{RMSE}=\sqrt{\tfrac{1}{n}\sum e_i^2},\quad \text{MAE}=\tfrac{1}{n}\sum|e_i|,\quad \text{MAPE}=\tfrac{100}{n}\sum\left|\tfrac{e_i}{y_i}\right|$$

Metric trio with traps: RMSE punishes large errors; MAE robust; MAPE explodes near zero and asymmetrically penalises over-forecasts. Prefer MAE/RMSE in business units, sMAPE/MASE for scale-free comparison.

$$\tau^*=\frac{C_u}{C_u+C_o}$$

Newsvendor critical fractile: underage cost $C_u$ (stockout) vs overage $C_o$ (leftover). Forecast the $\tau^*$-quantile, not the mean, when costs are asymmetric.

### Derivation / step-by-step reasoning

1. Mean optimality: $E[(y-c)^2]$ derivative $-2E[y-c]=0\\Rightarrow c=E[y]$; conditional version gives regression function.
2. Median/quantile optimality via subgradients of absolute/pinball loss; hence quantile regression needs no distributional assumption.
3. Time-series validation: rolling-origin evaluation — train on past, test on next horizon, roll forward. Random splits leak future into training and flatter scores.
4. Interval calibration: nominal 80% intervals should contain ~80% of outcomes, by horizon and segment; conformal prediction gives distribution-free coverage guarantees under exchangeability (careful with time dependence).
5. Aggregation coherence: forecasts by region/product should sum to total; hierarchical reconciliation enforces consistency decisions rely on.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Point, quantile and distributional forecasts

Mean for expected value, quantiles for risk/capacity, full distribution for simulation/optimisation. Probabilistic forecasts (quantile regression, distributional heads, conformal) are strictly more useful if calibrated.

**Product implication.** Specify which summary each decision consumes; capacity, finance and marketing legitimately need different quantiles of same forecast.

**Watch out.** Single point forecast used for every decision, with buffers added ad hoc and unaudited.

### Seasonality, trend, events

Calendar effects (day-of-week, month-end, festivals, payday), trend breaks (pricing changes, launches), exogenous drivers (marketing, weather, macro). Feature engineering of calendar + known-future variables is most of forecasting craft.

**Product implication.** Maintain events calendar as product data; unexplained spikes become next year's known seasonality only if recorded.

**Watch out.** Model 'learns' a one-off campaign as seasonality and repeats it annually.

### Baselines and forecast value added

Naive (last value), seasonal naive (same day last week/year), moving average, ETS/ARIMA. A complex model must beat baselines out-of-sample by enough to pay its ops cost — forecast value added (FVA) discipline from supply-chain practice.

**Product implication.** Require FVA reporting per horizon; kill models that don't beat seasonal naive.

**Watch out.** Deep forecaster celebrated without baseline; seasonal naive quietly better.

### Horizon and granularity

Accuracy decays with horizon; granularity (SKU-store-day) multiplies noise and sparsity. Forecast at decision granularity, aggregate/disaggregate coherently, and match horizon to lead time of decision.

**Product implication.** Decide horizon from decision lead time, not data availability.

**Watch out.** Daily SKU forecasts for monthly purchasing decisions — noise dressed as precision.

### Intermittent and zero-inflated demand

Many series are mostly zeros with spikes (spare parts, niche products). MSE-optimal forecast ≈ small constant, useless for stocking. Croston/TSB methods, classification-then-regression, quantile approaches fit better.

**Product implication.** Segment series by intermittency; one model for all series is a smell.

**Watch out.** MAPE on zero-heavy series: infinite/undefined, teams quietly drop zeros and bias evaluation.

### Causal drivers vs correlation

Forecasting under intervention (price change, promotion) needs causal response, not just extrapolation. Elasticity estimates, experiments and structural models complement pure forecasting.

**Product implication.** Label forecasts 'if nothing changes' vs scenario forecasts under planned actions.

**Watch out.** Using trend forecast to evaluate the promotion that breaks the trend.

## 4. Worked numerical example

Weekly demand forecast: actuals $[100,120,110,130]$, forecasts $[95,125,105,120]$. Stockout cost USD 9/unit, overstock cost USD 1/unit.

1. Errors $e=y-\\hat{y}=[5,-5,5,10]$. MAE $=(5+5+5+10)/4=6.25$. RMSE $=\\sqrt{(25+25+25+100)/4}=\\sqrt{43.75}=6.61$. Bias $=(5-5+5+10)/4=+3.75$ (systematic under-forecast).
2. MAPE $=\\frac{100}{4}(5/100+5/120+5/110+10/130)=\\frac{100}{4}(0.050+0.042+0.045+0.077)=5.35\\%$.
3. Critical fractile $\\tau^*=9/(9+1)=0.90$: stock to 90th percentile of demand distribution, well above mean forecast. If demand ~ Normal(mean 120, sd 15), $q_{0.9}\\approx120+1.28\\times15=139$.
4. Seasonal-naive baseline check: if last-week actuals were $[98,115,108,125]$, its MAE $=(2+5+2+5)/4=3.5$ beats model MAE 6.25 — model destroys value; fix or discard.

**Interpretation.** Regression/forecasting quality = error metric in business units + bias + interval coverage + baseline comparison + cost-optimal quantile. Report all five.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
import numpy as np
from sklearn.ensemble import HistGradientBoostingRegressor
from sklearn.linear_model import QuantileRegressor

# Rolling-origin evaluation sketch: features must use only past data.
# X columns: lags, rolling means (shifted!), calendar, known-future events.
for train_end in range(len(df)-28, len(df)-7, 7):
    tr, te = df.iloc[:train_end], df.iloc[train_end:train_end+7]
    m = HistGradientBoostingRegressor().fit(tr[FEATURES], tr["y"])
    pred = m.predict(te[FEATURES])
    print("MAE", np.mean(np.abs(te["y"]-pred)),
          "bias", np.mean(te["y"]-pred))
# Quantile model for capacity: tau from cost ratio, e.g. 0.9
qr = QuantileRegressor(quantile=0.9, alpha=0.1, solver="highs")
```

- Shift rolling features: unshifted rolling mean includes current target — classic forecasting leakage.
- Rolling-origin splits mimic deployment; random CV is invalid for time-ordered data.
- Track bias separately from MAE: unbiased-but-noisy and biased-but-precise need different fixes.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| Naive / seasonal naive | Free, robust baseline | Ignores drivers/trend breaks | Always as baseline |
| ETS / ARIMA | Principled, interpretable, intervals | Univariate, manual structure | Stable series, many SKUs |
| Gradient boosting w/ lags | Drivers, interactions, scale | Leakage risk, interval add-ons | Rich features, many series |
| Prophet-style decomposition | Calendar/events, robust defaults | Limited dynamics | Business series with seasonality |
| Deep forecasters (TFT etc.) | Global patterns, probabilistic | Data/compute hungry, opaque | Large related series collections |
| Quantile/conformal layer | Decision-ready uncertainty | Calibration maintenance | Asymmetric costs |

Start with baselines and decomposition; add drivers via boosting; add quantiles for decisions. Deep global models earn complexity only with many related series and proven FVA over simpler methods.

### Diagnostics checklist

Before trusting any result on regression and forecasting, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Future leakage.** Features using post-forecast information (actual promotions, unshifted aggregates). Audit feature timestamps against forecast origin.

**MAPE worship.** Asymmetric, zero-exploding; incentivises under-forecasting. Use MAE/RMSE/MASE plus bias.

**Interval neglect.** Point forecast treated as certainty; buffers political rather than statistical.

**Trend extrapolation through breaks.** Pricing/launch/regulation breaks invalidate trend. Scenario-plan breaks explicitly.

**Granularity mismatch.** Forecast finer than decision; noise mistaken for signal, ops burden explodes.

## 8. PM decisions, metrics and launch judgment

- Specify decision, horizon, granularity, quantile and baseline before modelling.
- Require FVA vs seasonal naive by horizon and segment; publish bias.
- Maintain events/promotions calendar as first-class data.
- Use scenarios for interventions; label 'no-change' forecasts honestly.
- Monitor interval coverage; recalibrate when coverage drifts.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present regression and forecasting as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. MSE vs MAE — what summary each?**

MSE→conditional mean, MAE→conditional median. Choose by error-cost shape: quadratic vs linear, outlier sensitivity.

**Q2. Why rolling-origin validation?**

Mimics forecasting future from past; random splits leak future patterns and overstate accuracy, especially with autocorrelation.

**Q3. MAPE problems?**

Undefined at zero, asymmetric (over-forecast unbounded penalty, under capped at 100%), biased toward low forecasts. Prefer MAE/MASE/sMAPE with bias.

**Q4. Stockout cost 9x overstock: which quantile?**

Critical fractile 9/10=0.9 quantile. Mean forecast systematically under-stocks.

**Q5. Model beats baseline overall but loses at decision horizon?**

Decision horizon governs. Optimise/report per horizon; aggregate wins can hide relevant-horizon failure.

## 10. Practice problems with solutions

**Problem 1.** Errors [2,-2,4]: MAE, RMSE, bias?

**Solution.** MAE=8/3=2.67; RMSE=sqrt(24/3)=2.83; bias=4/3=1.33 under-forecast.

**Problem 2.** C_u=3, C_o=1: tau*?

**Solution.** 3/4=0.75 quantile.

**Problem 3.** Actual 0, forecast 5: MAPE term?

**Solution.** Undefined/infinite — why MAPE fails intermittent demand.

**Problem 4.** Seasonal naive for daily retail with weekly pattern?

**Solution.** Forecast = actual same weekday last week (lag-7).

**Problem 5.** 80% intervals contain 55% of outcomes. Action?

**Solution.** Under-dispersed: widen via recalibration/conformal; investigate regime change; do not present as 80%.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Squared loss | Mean |
| Absolute/pinball | Median/quantile |
| Critical fractile | $\tau^*=C_u/(C_u+C_o)$ |
| Validation | Rolling origin, never random |
| Baselines | Naive, seasonal naive; report FVA |
| Metrics | MAE/RMSE + bias + coverage; distrust MAPE |

## 12. Mastery check

You have mastered regression and forecasting when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Hyndman & Athanasopoulos, Forecasting: Principles and Practice: [https://otexts.com/fpp3/](https://otexts.com/fpp3/)
- Hastie et al., Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- scikit-learn regression guide: [https://scikit-learn.org/stable/supervised_learning.html](https://scikit-learn.org/stable/supervised_learning.html)
- Koenker & Bassett, Regression Quantiles (1978): [https://www.jstor.org/stable/1913643](https://www.jstor.org/stable/1913643)
