---
title: champion–challenger
group: TRACK B — AI Product Management (core to frontier)
order: 94
---
# champion–challenger

> B1. AI/ML foundations [P0/L2]

## Definition

Champion–challenger is the practice of running the incumbent production model (champion) against one or more candidate models (challengers) on live traffic or live-shadow data, promoting a challenger only when it demonstrably beats the champion on agreed metrics with guardrails intact. Variants: shadow mode (challenger scores but does not act), split-traffic A/B (each model acts on a random slice), and interleaving for ranking. It is the ML analogue of A/B testing, adapted for label delay, risk exposure and the fact that model decisions affect the outcomes you later measure.

## Intuition

Offline validation says a model should be better; live traffic decides whether it is. Data distributions, feature freshness, user behaviour and attacker adaptation all differ between backtest and production. Champion–challenger converts model promotion from an act of faith into a measured experiment with bounded blast radius: start shadow, then small traffic slice, then ramp, with automatic rollback if guardrails breach. It also creates healthy pressure — there is always a challenger being built against the champion's known weaknesses.

## How it works

Design decisions: assignment unit (random by user/account to avoid contamination, not by transaction when users repeat); traffic split (shadow 100% scoring, then 5–10% acting, ramp 25/50/100); duration and sample size from the metric's variance and label delay — a fraud challenger needs mature labels, so decisions lag weeks unless proxy metrics are trusted; primary metric (net loss per 1,000 transactions, approval rate at fixed fraud bps, precision at review capacity) plus guardrails (false decline rate, segment performance, latency, complaint rate); promotion and rollback criteria written before launch.

Statistical care: pre-register the decision rule to avoid peeking-and-stopping bias; account for seasonality (compare concurrent slices, never challenger-this-week vs champion-last-week); watch novelty and feedback effects — a challenger that approves more changes the label pool. In credit, challenger exposure is capped because losses are real money and slow to observe; sometimes challengers run only on marginal applicants near the cutoff where uncertainty is highest and learning value per rupee of risk is greatest.

Governance: model registry with versions, training data snapshot, validation report; approval workflow proportional to risk; audit trail of which model made which decision (essential for disputes and regulators).

## Diagram

```text
        [Champion serves most traffic]
            |
            v
        [Challenger gets small slice]
            |
            v
        [Compare outcomes + guardrails]
            |
            v
        < Winner promoted gradually >
            |
            v
        [Loser retired, learnings logged]
```

## Worked example (hypothetical)

Hypothetical: champion fraud model v12 vs challenger v13 with new device-intelligence features. Shadow two weeks: v13 scores agree 94%, disagreements concentrated in new-device segment. Live split: 10% of transactions to v13 for three weeks, randomised by account. Results on mature labels: fraud loss 18.2 vs 21.5 bps of volume, false decline rate 0.21% vs 0.23%, review precision 34% vs 29%. Guardrails: latency p99 +12ms within budget; no segment precision collapse. Estimated annual value at hypothetical volume: 3.3 bps on ₹50,000 crore annual volume ≈ ₹16.5 crore/year loss avoided. Ramp 50% for one week, then 100%, v12 retained as instant rollback for 30 days. A new challenger (v14, graph features) enters shadow the following month — the cycle is the system.

## Comparisons & trade-offs

| Method | Risk exposure | Evidence quality | Fits |
|---|---|---|---|
| Offline backtest only | None | Weakest; leakage/shift blind | Early screening |
| Shadow mode | None (no actions) | Medium; no outcome feedback on disagreements | Pre-launch safety |
| Split-traffic A/B | Bounded slice | Strongest causal evidence | Promotion decisions |
| Interleaving | Low | Sensitive for ranking | Search/recommendations |
| Bandit allocation | Adaptive | Efficient but complex inference | Many variants, fast feedback |

## Failure modes & traps

- Declaring a winner on immature labels; early cohorts flatter whichever model flags slower-arriving fraud.
- Non-random assignment (challenger gets one region/channel) confounding the comparison.
- Peeking daily and stopping when results look good — inflated false-positive rate.
- Guardrail-free promotion: primary metric wins while a segment or latency quietly breaches.
- Challenger starved of traffic so small the test can never reach significance; size the slice from power calculations.
- No rollback path or decision audit trail when the promoted model misbehaves.

## Interview follow-ups

**Q: How do you promote a new fraud model safely?** A: Offline validation on time-based holdout, shadow scoring, small randomised live slice with pre-registered primary metric and guardrails, mature-label evaluation, staged ramp, instant rollback retained. Duration set by label delay and required sample size.

**Q: Shadow vs A/B — when is shadow enough?** A: Shadow validates scoring stability, latency and disagreement patterns with zero risk, but cannot measure outcome effects of different decisions. Promotion on business metrics needs live split, except where acting is too risky and proxy evidence must suffice.

**Q: How do you size the challenger slice?** A: Power analysis on the primary metric: baseline rate, minimum detectable effect worth promoting for, variance, label delay. In high-loss domains, cap exposure by expected loss budget and concentrate on marginal cases.

**Q: Challenger wins overall but loses on a key segment. Promote?** A: Not blindly. Options: segment-specific routing (challenger where it wins, champion where it loses), investigate the segment failure for feature/data issues, or reject if the segment is strategically or regulatorily important. Aggregate wins hiding segment harm is a recurring ML failure.

## Cheat sheet

- Champion = incumbent; challenger must earn promotion on live evidence.
- Shadow → small randomised slice → ramp; rollback always armed.
- Pre-register metric, guardrails, duration, decision rule.
- Randomise by user/account; compare concurrent slices; respect label delay.
- Audit trail: which model version decided what, forever queryable.
