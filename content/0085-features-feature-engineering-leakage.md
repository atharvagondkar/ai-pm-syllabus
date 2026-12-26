---
title: features, feature engineering, leakage
group: TRACK B — AI Product Management (core to frontier)
order: 85
---
# features, feature engineering, leakage

> B1. AI/ML foundations [P0/L2]

## Definition

A feature is an input variable a model uses to predict: transaction amount, account age, device type, time since last login. Feature engineering is constructing informative features from raw data — ratios, aggregates over windows, categorical encodings, embeddings, interactions. Leakage is when a feature contains information that would not be available at prediction time in production, or that is derived from the target itself, producing offline performance that cannot be reproduced live. Leakage is the single most common cause of "great model, failed launch" in applied ML.

## Intuition

A model is only as good as the signals it can legitimately see at decision time. Predicting fraud at authorisation using "whether the transaction was later charged back" is perfect in training and useless in production, because the chargeback happens weeks after the decision. Every feature needs a timestamp and an availability story: when is this value known, in the serving system, with what latency and what missingness? Feature engineering is where domain knowledge enters ML; leakage is where wishful thinking enters.

## How it works

Feature types and handling: numeric (scale for linear/neural models; trees are scale-invariant), categorical (one-hot for low cardinality, target/mean encoding or embeddings for high cardinality like merchant ID), temporal (hour, day-of-week, cyclical sin/cos encoding), text (TF-IDF historically, embeddings now), and aggregates (count/mean/max of user activity over trailing 1h/24h/30d windows — the workhorse of fraud and risk features). Velocity features ("5 transactions in 10 minutes from 3 countries") often beat raw fields.

Leakage taxonomy. Target leakage: feature derived from the label (chargeback flag, collections outcome). Temporal leakage: aggregates computed over windows that include the future, or random splits on time data. Train-serving skew: feature computed differently offline vs online (different code, fresher data offline, joins that silently drop rows). Preprocessing leakage: scalers/imputers/feature selection fit on the full dataset including test. Duplicate leakage: same user/entity in train and test with near-identical rows.

Defences: point-in-time correctness — every training row's features computed as of the prediction timestamp (feature stores exist largely to enforce this); time-based splits; fitting preprocessing inside cross-validation folds; a feature availability review with engineering before training; and sanity checks — a single feature with suspiciously high importance or an AUC jump from 0.85 to 0.99 after adding one field is leakage until proven otherwise.

Feature selection and importance: permutation importance and SHAP values explain contributions; correlated features split importance, so interpret groups. More features is not better: each adds serving cost, missingness risk and drift surface. A PM should ask for the top-20 feature list with definitions, owners and freshness SLAs.

## Diagram

```text
        [Raw data + target defined]
            |
            v
        [Features engineered point-in-time]
            |
            v
        [Leakage check: future info?]
            |
            v
        [Train/serve parity]
            |
            v
        [Monitor feature drift]
```

## Worked example (hypothetical)

Hypothetical: a churn model reports validation AUC 0.98. Feature list includes "days since last support ticket resolution" and "account closure reason code". The second is target leakage — closure reason exists only after churn. The first is subtly temporal: computed at data-extraction date, not at prediction date, so churned users show stale values. Removing both, rebuilding aggregates point-in-time, and switching to a time-based split drops AUC to 0.81 — the honest number. The team then adds legitimate velocity features (login frequency trend over 28 days, failed payment count) and reaches 0.84. Launch expectations, staffing and the business case are set on 0.84, and live performance lands at 0.83 instead of collapsing from 0.98.

## Comparisons & trade-offs

| Feature approach | Strength | Risk |
|---|---|---|
| Raw fields only | Simple, robust serving | Leaves signal on the table |
| Windowed aggregates | Captures behaviour/velocity | Point-in-time complexity, leakage risk |
| Target encoding | Handles high cardinality | Leaks if computed without fold discipline |
| Embeddings (learned) | Rich similarity structure | Opacity, drift, serving cost |
| Third-party data | Signal you cannot collect | Cost, consent, vendor dependency |
| LLM-extracted features | Unstructured → structured | Extraction errors become feature noise |

## Failure modes & traps

- Features unavailable at serving time, or available only with delay the product cannot tolerate.
- Training on data joined with future records; "as-of" joins done wrong.
- Identifiers as features (user ID memorisation) that inflate validation and fail on new users.
- Feature drift: a field's meaning changes after an app release; nobody owns monitoring it.
- Missingness handled differently offline (dropped) vs online (default value), creating skew.
- Over-engineering hundreds of features when ten well-chosen ones carry the signal and the rest add fragility.

## Interview follow-ups

**Q: How do you detect leakage?** A: Suspiciously high performance or single-feature importance, features whose availability timestamp is after the decision, random-split scores far above time-split scores, and live performance collapsing at launch. I ask for each top feature: when is this known in production?

**Q: What makes a good feature?** A: Predictive, available at decision time with acceptable latency, stable in meaning, computable identically offline and online, and legally/ethically usable. A slightly weaker feature that is robust beats a stronger fragile one.

**Q: Who owns features in a product team?** A: Data science/ML engineering builds them; the PM owns the availability and business-logic review, the feature store contract (definition, freshness, owner), and ensuring serving parity is tested before launch.

**Q: When do embeddings replace hand-engineered features?** A: For high-cardinality categorical and unstructured data — merchants, products, text — where similarity structure matters. For tabular business logic (amounts, velocities, ratios), engineered features remain interpretable and strong, often alongside embeddings.

## Cheat sheet

- Every feature needs: definition, availability time, owner, freshness SLA.
- Leakage types: target, temporal, preprocessing, duplicate, train-serving skew.
- Point-in-time correctness + time-based splits are the main defences.
- AUC jump to ~0.99 = leakage until proven otherwise.
- Velocity/window aggregates are the workhorse of risk features.
