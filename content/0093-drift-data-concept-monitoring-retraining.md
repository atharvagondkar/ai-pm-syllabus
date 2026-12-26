---
title: drift (data/concept), monitoring, retraining
group: TRACK B — AI Product Management (core to frontier)
order: 93
---
# drift (data/concept), monitoring, retraining

> B1. AI/ML foundations [P0/L2]

## Definition

Data drift (covariate shift) is change in the input distribution P(X): new user segments, a marketing campaign, a product change altering feature values. Concept drift is change in the relationship P(y|X): fraudsters change tactics, so yesterday's signals stop meaning the same thing. Label drift is change in outcome prevalence P(y). Monitoring is the instrumentation that detects drift and performance decay — feature distributions, prediction distributions, and, once labels mature, true performance. Retraining is refitting the model on newer data, on a schedule, on drift triggers, or continuously, with validation gates before promotion.

## Intuition

A model is a snapshot of the past deployed into a changing future. Unlike ordinary software, it degrades silently: no exceptions, no crashes, just gradually worse decisions. Fraud is adversarial drift — opponents adapt to your defences. Credit drift is economic — a downturn changes what income and utilisation predict. Even benign product changes (new onboarding flow) shift inputs. The PM question is not whether the model will decay but how fast, how you will notice, and what the refresh machinery costs versus the loss from staleness.

## How it works

Detection without labels: compare live feature distributions to training reference using Population Stability Index (PSI: <0.1 stable, 0.1–0.25 moderate shift, >0.25 large), KL divergence, or KS tests; track prediction score distribution and approval/alert rates; monitor feature missingness and freshness. Detection with labels: mature-cohort performance (AUC, precision/recall at threshold, calibration) by segment and time. Input drift with stable performance may be harmless; performance decay with stable inputs suggests concept drift or label-definition change.

Response ladder: investigate (is it a pipeline bug, a campaign, an attack?), recalibrate thresholds, retrain on recent window, add features for the new pattern, or roll back a bad deploy. Retraining cadence trades freshness against stability and validation cost: fraud models may retrain weekly/daily; credit models quarterly with heavy governance. Champion–challenger and shadow evaluation gate promotion; never auto-promote a retrained model without offline validation on recent mature data plus live guardrails.

Adversarial note: retraining on recent data that includes attacker-generated patterns can be poisoned; label quality checks and anomaly review matter. Also beware feedback loops: the model's own decisions determine which outcomes get observed, so retraining can entrench blind spots.

## Diagram

```text
        [Live inputs + predictions]
            |
            v
        [Drift monitors: data/concept]
            |
            v
        [Performance vs labels]
            |
            v
        [Alert + diagnose cause]
            |
            v
        [Retrain / rollback / adjust]
            ^
            +---- repeat (with updated evidence/state)
```

## Worked example (hypothetical)

Hypothetical: a fraud model's alert precision falls from 32% to 21% over six weeks while alert volume rises 40%. PSI on "device age" feature = 0.31 (large shift): a new low-cost Android launch brought many new devices, and the model treats new device as risky. Simultaneously, confirmed fraud mix shifts to account-takeover, where device signals genuinely matter. Diagnosis separates benign covariate shift (new legitimate users) from concept drift (attack change). Actions: retrain on last 90 days with the new population represented, add account-takeover-specific features (password reset recency, payee addition velocity), recalibrate threshold to restore precision target, and add PSI alerting at 0.2 with a named owner. Hypothetical recovery: precision back to 30% at higher recall than before, because the new features catch the new attack pattern.

## Comparisons & trade-offs

| Drift type | What changed | Detection | Typical response |
|---|---|---|---|
| Data/covariate | P(X) inputs | PSI/KS on features | Check pipeline/campaign; retrain if persistent |
| Concept | P(y\|X) relationship | Performance decay, stable inputs | New features, retrain recent window |
| Label/prevalence | P(y) base rate | Outcome rate by cohort | Recalibrate, threshold review |
| Pipeline break | Feature values wrong/stale | Freshness/missingness alerts | Fix pipeline; fall back safely |

| Retraining style | Pros | Cons |
|---|---|---|
| Scheduled (weekly/quarterly) | Predictable, governable | May miss sudden attacks |
| Trigger-based (drift/performance) | Responsive | Needs reliable detectors |
| Continuous/online learning | Always fresh | Poisoning, instability, governance hard |

## Failure modes & traps

- Monitoring model uptime and latency but not prediction quality — silent decay.
- PSI alerts with no owner or runbook; alert fatigue, then ignored real drift.
- Retraining on immature labels, teaching the model that recent fraud does not exist.
- Retraining away a problem that is actually a pipeline bug or label-definition change.
- Auto-promoting retrained models without champion–challenger validation.
- Aggregate monitoring hiding segment-level drift (one geography or channel decaying).

## Interview follow-ups

**Q: How do you know your model is decaying before labels arrive?** A: Leading indicators: feature PSI, score distribution shift, approval/alert rate changes, missingness and freshness monitors, plus proxy labels for early signal. Mature-cohort performance confirms; leading indicators trigger investigation.

**Q: Data drift vs concept drift — why distinguish?** A: Response differs. Covariate shift from a campaign may need only recalibration or retraining with representative data; concept drift from attacker adaptation needs new signals/features. Misdiagnosis wastes retraining cycles.

**Q: How often should we retrain?** A: Set by decay rate and label delay: measure performance half-life, retrain before decay costs exceed retraining+validation cost, with trigger-based retraining for shocks. Fraud: frequent; credit: slower with governance.

**Q: What guardrails on automated retraining?** A: Validation on recent mature holdout, champion–challenger or shadow comparison, segment performance checks, automatic rollback triggers, and human approval where regulation or loss exposure demands it.

## Cheat sheet

- Drift: P(X) data, P(y|X) concept, P(y) label prevalence.
- PSI <0.1 stable, 0.1–0.25 moderate, >0.25 large shift.
- Monitor features, scores, rates, freshness — and mature-cohort performance.
- Retrain on mature labels; gate promotion with challenger validation.
- Every drift alert needs an owner and a runbook.
