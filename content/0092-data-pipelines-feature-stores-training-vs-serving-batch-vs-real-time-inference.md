---
title: data pipelines, feature stores, training vs serving, batch vs real-time inference
group: TRACK B — AI Product Management (core to frontier)
order: 92
---
# data pipelines, feature stores, training vs serving, batch vs real-time inference

> B1. AI/ML foundations [P0/L2]

## Definition

A data pipeline moves and transforms data from source systems (app events, transaction databases, third-party feeds) into datasets for training and features for serving, via ETL/ELT jobs, streaming systems (Kafka/Kinesis) and orchestration (Airflow-style schedulers). A feature store is a managed layer that defines features once and serves them consistently to both training (offline store, point-in-time-correct historical values) and inference (online store, low-latency latest values), with metadata, lineage and freshness monitoring. Training is the offline process of fitting model parameters; serving/inference is applying the trained model to new inputs, either in batch (scoring many records on a schedule) or real-time (scoring per request within a latency budget).

## Intuition

Most ML failures in production are data plumbing failures wearing a model costume. The classic is training-serving skew: the feature "transactions last 24h" is computed one way in the training SQL and slightly differently in the online service, so the live model sees a distribution it never trained on. Feature stores exist to kill that class of bug by making one definition serve both worlds. Batch vs real-time is a product decision disguised as architecture: how fresh must the decision be, and what latency can the user journey tolerate?

## How it works

Pipeline layers: ingestion (events, CDC from databases, files), validation (schema checks, null/range monitors, data contracts), transformation (cleaning, joins, aggregates), storage (warehouse/lakehouse for offline; key-value store like Redis/DynamoDB for online features). Point-in-time correctness: training rows must join feature values as they were at prediction time, not as later corrected — feature stores automate these "as-of" joins.

Serving patterns: batch inference (nightly churn scores, credit portfolio re-scoring) — cheap, simple, stale by up to a day; real-time inference (fraud scoring inside the payment authorisation path, p99 latency budget often 50–200ms) — fresh features, strict latency/availability requirements, fallback logic when the model times out (approve with rules? decline? step-up? — a product decision); near-real-time streaming (features updated within seconds/minutes, scores computed on triggers). Model deployment mechanics: versioned artefacts, shadow mode, canary rollout, rollback, and logging inputs/outputs for monitoring and retraining.

Cost shape: batch is compute-cheap and forgiving; real-time needs always-on infrastructure, feature freshness pipelines and on-call. Choose per use case: fraud needs real-time; churn offers tolerate daily batch; recommendations often precompute candidates in batch and rank in real time.

## Diagram

```text
        [Sources -> pipelines]
            |
            v
        [Feature store (offline/online)]
            |
            v
        [Train model versioned]
            |
            v
        [Serve batch or real-time]
            |
            v
        [Log predictions + outcomes]
```

## Worked example (hypothetical)

Hypothetical: a fraud model scores transactions in the authorisation path. Budget: total added latency p99 ≤ 120ms. Breakdown: feature fetch from online store 15ms, model inference 25ms, network/orchestration 40ms, headroom 40ms. Features include velocity aggregates updated via streaming (transactions last 10 minutes) and batch features (30-day behaviour profile refreshed nightly). Incident drill: if the feature store times out, policy is step-up verification for high amounts, approve-with-monitoring for low amounts — never silent hard-decline of everything, never silent approve-all. Training data is built from the offline store with point-in-time joins; a skew check compares online vs offline feature distributions daily, alerting if means diverge beyond a threshold. Hypothetical result: skew incidents drop from monthly to near zero after feature-store adoption; model AUC live vs offline gap narrows from 0.04 to 0.01.

## Comparisons & trade-offs

| Pattern | Freshness | Latency/cost | Fits |
|---|---|---|---|
| Batch inference | Hours–day stale | Cheapest, simplest | Churn, portfolio risk, reports |
| Real-time inference | Current request | Always-on, strict SLOs | Fraud, pricing, ranking |
| Streaming features + batch score | Minutes | Middle complexity | Alerts, collections triggers |
| Precompute + real-time rank | Mixed | Moderate | Recommendations, search |

| Store | Serves | Optimised for |
|---|---|---|
| Offline feature store | Training/backfill | Point-in-time joins, throughput |
| Online feature store | Inference | Millisecond key-value reads |

## Failure modes & traps

- Training-serving skew from duplicated feature logic in SQL vs service code.
- Silent pipeline failures: features go stale, model keeps scoring on old values, metrics degrade gradually.
- No fallback policy for model/feature timeout in the payment path.
- Training joins that leak future data because point-in-time logic was hand-rolled wrong.
- Real-time everything: paying always-on costs for decisions that tolerate daily batch.
- Schema changes upstream breaking features without data contracts or validation alerts.

## Interview follow-ups

**Q: Batch or real-time for this feature?** A: Ask how quickly the decision loses value and what the journey's latency budget is. Fraud and pricing: real-time. Churn, credit line reviews, marketing audiences: batch. Hybrid precompute-plus-rank for recommendations. Cost and reliability follow from that answer.

**Q: What is training-serving skew and how do you prevent it?** A: Features computed differently offline vs online, so live inputs differ from training. Prevent with a feature store (single definition), skew monitoring comparing distributions, and shadow scoring before launch.

**Q: What happens when the model is down in a payment flow?** A: A pre-agreed degraded policy by amount/risk: step-up, rules-only scoring, or approve-with-monitoring, with alerting and a kill switch. Deciding this during the incident is the failure.

**Q: Why a feature store instead of just SQL and Redis?** A: Point-in-time-correct training joins, single feature definitions, lineage, freshness SLAs and reuse across models. Below a few models it may be overkill; past that, hand-rolled joins become the top source of leakage and skew.

## Cheat sheet

- Feature store = one definition, offline point-in-time + online low-latency serving.
- Batch = cheap/stale; real-time = fresh/SLO-bound; choose by decision freshness value.
- Latency budget breakdown and timeout fallback are product decisions.
- Monitor feature freshness and online/offline distribution skew daily.
- Data contracts + validation catch upstream schema breaks before models do.
