---
title: offline vs online performance gaps
group: TRACK B — AI Product Management (core to frontier)
order: 95
---
# offline vs online performance gaps

> B1. AI/ML foundations [P0/L2]

## Definition

The offline–online gap is the difference between a model's measured performance in backtests/validation and its realised performance in production. Offline evaluation uses historical data with known labels; online performance is what live users, attackers, pipelines and label delays actually deliver. A small gap is normal (distribution shift, sampling noise); a large gap signals leakage, training-serving skew, unrepresentative evaluation data, feedback loops, or a metric that does not track business value. Managing this gap — predicting it, measuring it, shrinking it — is core AI PM craft.

## Intuition

Backtests are exams with last year's questions, taken at leisure, with complete information. Production is the live game: features arrive late or missing, users behave differently because the model changed the experience, fraudsters probe the new defences, and labels trickle in over weeks. Teams that celebrate offline AUC improvements without a theory of the gap repeatedly ship "better" models that lose money. The antidote is evaluation design that mimics production as closely as possible, plus live measurement machinery (shadow, A/B, mature-cohort tracking) that tells the truth quickly.

## How it works

Gap sources, in rough order of frequency. Leakage: features or preprocessing using future/target information — offline stellar, online ordinary. Training-serving skew: feature computation differs online (freshness, defaults, code paths). Distribution shift: evaluation period differs from live (seasonality, campaigns, new segments, attacker adaptation). Selection/feedback effects: historical labels exist only for cases the old policy acted on (approved loans, reviewed alerts), so offline data is biased. Label mismatch: offline label definition or maturity differs from live measurement. Metric mismatch: AUC improves while the operating-point economics worsen. Implementation bugs: wrong model version, feature order, scaling constants.

Shrinking the gap: time-based splits with a gap for label maturity; point-in-time feature reconstruction; replay/shadow evaluation on live traffic before acting; evaluation slices matching live mix; simulating the policy (what would have been approved/blocked) not just scoring; champion–challenger live tests for promotion; post-launch mature-cohort reconciliation comparing predicted vs realised performance, with the gap itself tracked as a metric per release.

## Diagram

```text
        [Offline metric strong]
            |
            v
        [Online A/B or shadow test]
            |
            v
        [Gap? data/feedback/serving]
            |
            v
        < Fix mismatch cause >
            |
            v
        [Promote only on online proof]
```

## Worked example (hypothetical)

Hypothetical: a collections propensity model shows offline AUC 0.86; live, contact-to-payment conversion implies AUC ≈ 0.74. Investigation checklist: (1) Leakage — feature "days since last payment" computed at extraction date, not prediction date: fixing point-in-time logic drops offline AUC to 0.80. (2) Skew — online feature defaults missing bureau score to 0, offline rows with missing bureau were dropped: aligning handling, offline 0.79. (3) Shift — evaluation used festive-season months with higher payment rates: re-evaluating on recent quarter, 0.77. (4) Feedback — training data only includes accounts the old strategy contacted: acknowledged, mitigation via exploration sample. Remaining gap 0.77 offline vs ~0.75 live is acceptable shift/noise. The team now reports "expected live AUC" with a gap budget, and launch decisions use the discounted number.

## Comparisons & trade-offs

| Gap source | Offline symptom | Live symptom | Fix |
|---|---|---|---|
| Leakage | Suspiciously high scores | Collapse at launch | Point-in-time features, time splits |
| Training-serving skew | Good backtest | Immediate underperformance | Feature store, skew monitors |
| Distribution shift | Good on old period | Gradual decay | Recent-window eval, drift monitoring |
| Selection bias | Good on acted cases | Poor on new population | Exploration, reject inference |
| Metric mismatch | AUC up | Money down | Operating-point economics |
| Label immaturity | Recent cohorts look great | Revisions weeks later | Mature-cohort reporting |

## Failure modes & traps

- Promoting models on offline gains smaller than the historical gap noise.
- Random splits on time data, guaranteeing an optimistic backtest.
- Evaluating on the same distribution the model trained on, then launching into a campaign-driven population change.
- No live truth machinery: months pass before anyone can say whether the model works.
- Blaming "drift" generically instead of diagnosing leakage/skew/shift/selection specifically.
- Incentivising data science on offline metrics only; tie goals to live, matured outcomes.

## Interview follow-ups

**Q: Offline AUC 0.95, live results poor. Your debugging order?** A: Leakage audit of top features, training-serving skew comparison, split validity (time-based, entity overlap), label definition/maturity match, then distribution shift by segment. In my experience leakage and skew explain most dramatic gaps.

**Q: How do you set stakeholder expectations for a new model?** A: Report offline performance with an explicit expected live discount based on past releases' gaps, the evaluation design used, and when live truth will be known (label maturity timeline). Commit to a measurement date, not just a launch date.

**Q: How can offline evaluation better predict online?** A: Time-based splits, point-in-time features, policy simulation, live-mix slice weighting, shadow scoring on real traffic, and evaluating the exact serving artefact including preprocessing.

**Q: When is a gap acceptable?** A: When it is small, explained (known shift/noise), stable across releases, and decisions use gap-adjusted numbers. Unexplained or growing gaps block promotion until diagnosed.

Institutionally, the gap shrinks when the same team owns offline evaluation and live outcomes, and when launch reviews require a gap forecast: expected live metric, evidence date, and the reconciliation report that will compare prediction with reality. Over releases, this creates a calibration record — teams learn their typical discount and stop over-promising. Incentives matter as well: rewarding live, matured business outcomes rather than offline leaderboard gains aligns data science, engineering and product on the number customers and the P&L actually experience.

## Cheat sheet

- Gap causes: leakage, skew, shift, selection bias, label/metric mismatch, bugs.
- Time splits + point-in-time features + shadow + live A/B shrink the gap.
- Track predicted-vs-realised performance per release as its own metric.
- Report expected live numbers, not raw offline numbers.
- Diagnose specifically; "drift" is not a root cause.
