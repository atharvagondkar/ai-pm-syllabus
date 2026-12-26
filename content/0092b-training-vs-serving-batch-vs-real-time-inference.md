---
title: Training vs Serving; Batch vs Real-Time Inference — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 92.2
---

# Training vs Serving; Batch vs Real-Time Inference — Complete Deep Dive

Training learns parameters from historical data; serving applies them to new cases under latency, throughput, cost and reliability constraints. Inference mode — batch scoring, real-time API, streaming, edge/on-device — is an architecture and economics decision: precompute nightly for email targeting, score in 50ms inside checkout for fraud, stream for anomaly alerts, run on-device for privacy/latency. This lesson covers training/serving asymmetry, batch vs online vs streaming vs edge trade-offs, latency budgets and tail latency, model packaging/versioning/shadow deployment, autoscaling and cost per inference, fallback/degradation design, and the feedback logging that makes monitoring and retraining possible.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Training is a factory: throughput-oriented, tolerant of hours, hungry for data/compute. Serving is a shop counter: latency-oriented, every request waits, failures visible immediately. Same model, opposite engineering pressures. Batch inference moves computation off critical path — score everyone overnight, look up at request time — trading freshness for cost/reliability. Real-time inference computes with latest context, paying latency/COGS and operational complexity. Choose by decision timing: when must score exist, how fresh must inputs be, what latency budget, what happens when model unavailable?

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Train offline to Package &amp; version to Serve batch / online to Log, monitor, retrain" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Train offline</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Package &amp;</tspan><tspan x="240" dy="16">version</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Serve batch /</tspan><tspan x="395" dy="16">online</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Log, monitor,</tspan><tspan x="550" dy="16">retrain</tspan></text>
</svg>

*Figure 1: The working flow for training vs serving and inference modes — Train offline → Package & version → Serve batch / online → Log, monitor, retrain. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\text{Latency budget}=\text{feature fetch}+\text{model inference}+\text{network}+\text{overhead} \le \text{SLA}_{p99}$$

Tail latency (p95/p99) governs user experience and timeouts; mean latency marketing hides queueing. Budget each component, measure under load.

$$\text{Cost/inference}=\frac{\text{compute}+\text{feature reads}+\text{network}}{\text{requests}} \times \frac{1}{\text{utilisation}}$$

Unit economics: batching/GPU utilisation, model size, sequence length, cache hit rate drive COGS. Idle capacity for peak latency is paid insurance.

$$\text{Batch freshness lag} \in [0, \text{batch interval}] + \text{pipeline lag}$$

Nightly batch scores up to 24h+ stale at use; acceptable for churn email, fatal for fraud interdiction. Freshness requirement selects mode.

$$\text{Throughput} \approx \frac{\text{batch size}}{\text{latency per batch}} \quad\text{(GPU batching trade-off)}$$

Dynamic batching raises throughput/utilisation, adds queueing latency. Tune batch window to latency SLA; separate latency-critical and throughput paths.

$$\text{Availability}_{\text{system}}=\prod_i \text{Availability}_i \quad\text{(serial dependencies)}$$

Feature store, model server, network serial availability multiplies down. Fallback policy (cached score, rules, simpler model) converts outage to degradation.

### Derivation / step-by-step reasoning

1. Decision timing analysis: score needed before/during/after user action; input freshness decay; latency SLA from UX/transaction timeout.
2. Mode selection: batch precompute, online synchronous, streaming asynchronous, edge on-device, hybrid (batch features + online model, cached scores + real-time refresh).
3. Packaging: model artifact + preprocessing + config versioned together; canary/shadow deployment; rollback tested.
4. Load/cost modelling: peak QPS, batching, autoscaling lag, cold starts, GPU/CPU choice, quantisation/distillation if latency/cost binds.
5. Logging: request features, score, model/policy version, latency, outcome join keys — monitoring/retraining/feedback depend on it.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Batch inference

Score large sets scheduled: churn propensity nightly, credit portfolio monthly, recommendations precomputed. Cheap, reliable, backfillable; stale between runs, cold entities unscored.

**Product implication.** Default to batch unless freshness/latency proves real-time value.

**Watch out.** Real-time infrastructure for daily decision; cost/complexity without benefit.

### Real-time online inference

Synchronous API in transaction path: fraud, pricing, ranking. Fresh context, latency SLA, high availability, autoscaling, feature-fetch latency often dominates model time.

**Product implication.** Latency budget p99 end-to-end; feature fetch optimisation before model micro-optimisation.

**Watch out.** Model latency quoted without feature/network/queueing; SLA missed in production.

### Streaming inference

Event-driven scoring as data arrives: anomaly alerts, session personalisation. Stateful features, exactly-once/dedup, late-event handling complexity.

**Product implication.** Use when action triggered by event arrival, not user request.

**Watch out.** Streaming complexity for request-response problem.

### Edge / on-device inference

Model on phone/device: latency, privacy, offline; model size/battery/thermal limits, version fragmentation, telemetry limits. Wake-word, face unlock, keyboard prediction.

**Product implication.** Privacy/latency/offline value vs fleet management cost.

**Watch out.** Cloud model shrunk naively to device; accuracy/battery collapse.

### Shadow, canary, rollback

Shadow: score live traffic without acting, compare. Canary: small % act, guardrails. Blue-green/rollback tested before needed. Model version + threshold policy version together.

**Product implication.** Deployment plan with rollback trigger and owner in launch review.

**Watch out.** Big-bang model swap Friday evening, no rollback rehearsal.

### Fallback and degradation

Timeouts, feature missing, model down: cached score, rules baseline, simpler model, queue for review, fail-open vs fail-closed by risk. Degradation policy is product/risk decision.

**Product implication.** Specify fail-open/closed per use case with risk owner; test chaos drills.

**Watch out.** Fail-open fraud model during outage exploited by attackers within hours.

## 4. Worked numerical example

Fraud scoring in checkout: SLA p99 200ms. Feature fetch p99 80ms, model inference 30ms, network/overhead 40ms. Volume peak 2,000 QPS. Alternative nightly batch churn scoring 5M users.

1. Latency sum p99 approx 150ms if components independent-ish; tail composition not simply additive — measure end-to-end under load; headroom 50ms for queueing/retries. Feature fetch largest component: cache/online-store optimisation priority.
2. Throughput: inference 30ms single-request CPU → ~33 QPS/core; 2,000 QPS needs ~60 cores plus headroom/autoscaling, or GPU batching with queueing trade-off. Cost/inference from provisioned peak capacity, not average utilisation.
3. Batch churn: 5M scores nightly, 2-hour window → 694 scores/sec average, trivially parallel, freshness ≤24h acceptable for email. Real-time API would waste money.
4. Fallback: fraud model timeout → step-up authentication / rules score (fail-closed-ish), not approve-all. Churn batch failure → yesterday's scores (graceful staleness). Different risk, different degradation.

**Interpretation.** Inference mode follows decision timing, freshness decay, latency SLA, unit cost and failure consequence — in that order.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# Serving sketch: versioned model + feature fetch + logging + fallback
def score_transaction(txn, timeout_ms=200):
    feats = feature_store.get_online(txn.user_id, timeout_ms=80)  # p99 budget
    if feats is None:
        return fallback_rules(txn), "fallback"     # fail-closed-ish policy
    p = model_v42.predict_proba(feats)             # versioned artifact
    log_decision(txn.id, feats, p, model="v42", policy="thr-2026-12")
    return p, "model"
# Batch path: nightly job scores all users -> lookup table for campaigns.
# Shadow: score with challenger, log only, compare distributions/outcomes.
# Monitor p50/p95/p99 latency, timeout rate, fallback rate, cost/1k scores.
```

- Timeouts per component with overall deadline; retries in latency path usually harmful (retry storms).
- Log model+policy version, features, score, latency for every decision; sampling only if volume forces, with bias awareness.
- Load test at peak×headroom; autoscaling lag and cold starts included in p99.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Mode | Freshness | Latency | Cost | Use |
|---|---|---|---|---|
| Batch | Hours–day stale | Off critical path | Lowest | Targeting, portfolio, precompute |
| Online real-time | Latest context | ms SLA in path | Higher, peak-provisioned | Fraud, pricing, ranking |
| Streaming | Event-fresh | Seconds async | Medium-high complexity | Alerts, session adaptation |
| Edge/on-device | Local instant | Lowest, offline | Fleet/model-size limits | Privacy, wake-word, keyboard |
| Hybrid cache+refresh | Mostly fresh | Lookup + async update | Balanced | Recommendations, risk scores |

Start batch, earn real-time with freshness value evidence. Engineer tail latency, fallback and logging as first-class features; model accuracy behind unreliable serving is theoretical.

### Diagnostics checklist

Before trusting any result on training vs serving and inference modes, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Latency budget fantasy.** Mean model time quoted, p99 end-to-end missed. Component budgets, load tests.

**Fail-open by default.** Outage disables protection. Risk-owned degradation policy.

**No decision logging.** Monitoring/retraining impossible. Log features/score/version/outcome keys.

**Peak capacity surprise.** Average QPS provisioned, peak queue collapse. Peak+headroom, autoscaling lag.

**Version chaos.** Model/threshold/feature versions unlinked. Atomic versioned deployment, rollback rehearsal.

## 8. PM decisions, metrics and launch judgment

- Decision timing/freshness analysis selects inference mode; default batch.
- p99 latency budget and cost/1k inferences in launch criteria.
- Fallback/fail-open-closed policy signed by risk owner.
- Shadow/canary/rollback plan with triggers and owner.
- Decision logging completeness as launch gate.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present training vs serving and inference modes as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Batch vs real-time fraud?**

Fraud interdiction during transaction needs real-time; portfolio review/batch rescoring complements. Churn targeting batch suffices. Freshness value decides.

**Q2. p99 vs mean latency?**

Users/timeouts live in tail; queueing/GC/network spikes. SLA and budgets on p95/p99 end-to-end under load.

**Q3. Feature fetch dominates latency: options?**

Online store caching, precomputed features, fewer/cheaper features, co-location, async enrichment, model redesign.

**Q4. Shadow deployment purpose?**

Live-traffic scoring without acting: distribution/latency comparison, outcome estimation where labels allow, de-risk canary.

**Q5. Fail-open vs fail-closed?**

Risk consequence: fraud/security fail-closed/step-up; recommendations fail-open to popular. Explicit policy per use case.

## 10. Practice problems with solutions

**Problem 1.** Components p99 50+30+20ms, SLA 120ms: headroom?

**Solution.** Sum approx100ms, 20ms headroom; measure end-to-end tail under load.

**Problem 2.** Peak 1,000 QPS, 25ms inference single core: cores approx?

**Solution.** 1000×0.025=25 cores plus headroom/overhead.

**Problem 3.** Nightly batch score used 20h later for fraud block: problem?

**Solution.** Staleness: behaviour changed; real-time/hybrid needed for interdiction.

**Problem 4.** GPU batching window ↑: trade-off?

**Solution.** Throughput/utilisation up, queueing latency up. Tune to SLA.

**Problem 5.** Model timeout fallback approve-all in payments: risk?

**Solution.** Attackers induce/exploit outage; fail-closed/step-up/rules fallback.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Mode choice | Decision timing + freshness decay |
| Latency | p99 end-to-end component budget |
| Cost | Peak-provisioned unit economics |
| Deployment | Shadow→canary→ramp, rollback rehearsed |
| Fallback | Fail-open/closed by risk, explicit |
| Logging | Features/score/version/outcome every decision |

## 12. Mastery check

You have mastered training vs serving and inference modes when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Huyen, Designing Machine Learning Systems (O'Reilly): [https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/)
- Google, Rules of Machine Learning: [https://developers.google.com/machine-learning/guides/rules-of-ml](https://developers.google.com/machine-learning/guides/rules-of-ml)
- Sculley et al., Hidden Technical Debt in ML Systems (2015): [https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html](https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html)
- TensorFlow Serving documentation: [https://www.tensorflow.org/tfx/guide/serving](https://www.tensorflow.org/tfx/guide/serving)
