---
title: Online evals, drift & quality dashboards: from launch gate to continuous quality
group: Latest — Dec 2026 update
order: 377
---
# Online evals, drift & quality dashboards: from launch gate to continuous quality

> L9. Evals as product specification (2026)

## Definition
Online evals are the continuous measurement of AI quality on live production traffic: sampled human and judge review of real interactions, drift detection on inputs and outputs, failure clustering, and quality dashboards sliced by task, language, customer tier, and model version. Where launch gates answer "may this ship?", online evals answer "is it still good, for whom, and what broke first?" — because user behaviour, data, and provider models all change after launch.

## Intuition
A launch gate is a medical exam; online evals are the wearable that notices your resting heart rate creeping up. Most production quality loss is not a dramatic outage but slow drift — a new user segment, a changed document corpus, a provider model tweak — visible only to continuous measurement.

## Diagram

```text
live traffic sample --> human + judge review --> drift detection
        |                                            |
        v                                            v
quality dashboard by slice/version --> failure clusters --> fixes
```

## How it works / Formal theory
Sample production traces for scoring: stratified random sampling (by task, language, tier) plus enriched sampling of suspicious cases (low confidence, user retries, escalations, negative feedback). Score with a calibrated judge for volume and humans for audits and novel failures. Dashboards show quality trend with confidence bands, not naked lines: a daily sample of 200 scored traces has roughly ±5-point noise at p=0.8, so alert on sustained shifts using control-chart logic or sequential tests rather than single-day dips. Drift detection covers three layers: input drift (topic mix, language mix, document sources changing), output drift (length, refusal rate, format), and quality drift (scored success by slice). Population stability index (PSI) is a common input-drift gauge: below 0.1 stable, 0.1–0.25 investigate, above 0.25 significant shift. Failure clustering groups low-scored traces by embedding or error taxonomy so the weekly review fixes the biggest cluster, not the loudest anecdote. The operating loop: dashboard → weekly failure review → top cluster becomes golden-set cases and a fix → fix verified offline and watched online → fix-to-recovery time tracked. Tie alerts to SLO burn: page on fast quality collapse, ticket on slow erosion. Every incident and every newly discovered failure class feeds the offline regression suite, closing the loop between online discovery and pre-launch prevention.

## Worked example
Hypothetical: a summarisation feature holds 88% judge-scored quality for six weeks, then slides to 82% over ten days with no deploys on the team's side. Slice view: quality for PDFs over 50 pages fell from 85% to 63%; input drift shows long-document share rose from 8% to 19% after a customer onboarding. PSI on document length is 0.31. Clustering shows truncation: summaries omit final sections. Fix: chunked summarisation with section coverage checks for long documents. Quality on the slice recovers to 84% within a week; the long-document cases join the golden set, and a slice alert (long-doc quality, 3-day rolling) is added so the next mix shift pages earlier.

## Comparisons & trade-offs
| Signal | Latency | Cost | Blind spot |
|---|---|---|---|
| Judge-scored sampled traces | Hours | Low per trace | Judge bias; novel failure classes |
| Human audit sample | Days | High per label | Small samples, slow |
| Implicit signals (retry, edit, escalate) | Minutes | Near zero | Ambiguous meaning; gaming |
| Input/output drift metrics | Minutes | Near zero | Drift ≠ quality loss by itself |
| User complaints/support tags | Days | Already paid | Vocal minority; lagging |

## Failure modes & traps
- **Dashboard without an owner:** charts nobody reviews weekly; assign the failure review and cluster-fix loop explicitly.
- **Alerting on noise:** daily samples are small; use rolling windows, confidence bands, and burn-rate logic or alerts get muted.
- **Sampling bias:** scoring only traces with feedback over-represents unhappy users; keep a true random stratum.
- **Judge drift masquerading as quality drift:** pin judge versions and audit agreement so measurement change is not mistaken for product change.
- **Fixing anecdotes:** the loudest failure is rarely the biggest cluster; rank by volume × severity.

Quality dashboards earn their keep when tied to decisions: release go/no-go, rollback triggers, staffing of the failure-review loop, and roadmap prioritisation of the biggest failure cluster. Every panel should answer a named question for a named owner; panels without owners get deleted. Review cadence matches signal speed — automated alerts for collapses, weekly human review for clusters and drift, monthly trend review for investment decisions — so the system produces actions at three tempos rather than one undifferentiated stream of charts.

## Interview follow-ups
**Q: Quality dropped 4 points this week, no deploys. Diagnose.** A: Check sample size and significance, slice by task/language/tier/version, look at input drift (mix shift), provider model changes, retrieval corpus changes, and judge version — in that order.
**Q: How much production traffic do you score?** A: Enough for slice-level precision within the alert window: detecting a 5-point drop needs a few hundred scored traces per critical slice per window; enrich suspicious cases on top of a random base.
**Q: What goes on the quality dashboard?** A: Scored success by slice with confidence bands, drift indicators, top failure clusters, cost/latency alongside quality, and fix-to-recovery time.
**Q: Online evals versus A/B tests?** A: Online evals monitor absolute quality continuously; A/B tests compare variants causally. You need monitoring to notice breakage and experiments to attribute improvements.
**Q: When do you page someone for quality?** A: Fast SLO burn — critical slice collapse or safety failures; slow erosion becomes a ticket with an owner and deadline.

## Cheat sheet
- Stratified random sample + enriched suspicious cases; judge for volume, humans for audit.
- Show confidence bands; alert on sustained shifts, not daily noise.
- Drift layers: input mix, output shape, scored quality. PSI >0.25 = significant.
- Weekly failure review fixes the biggest cluster; promote cases to the golden set.
- Pin judge versions so measurement drift is not read as product drift.
