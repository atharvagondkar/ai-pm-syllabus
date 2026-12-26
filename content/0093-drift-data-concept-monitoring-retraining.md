---
title: Drift, Monitoring & Retraining — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 93
---

# Drift, Monitoring & Retraining — Overview & Map

Models decay as world, population and adversaries change. Split into drift taxonomy/detection/diagnosis and monitoring/retraining lifecycle operations.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Data & Concept Drift | [Data & Concept Drift](0093a-data-and-concept-drift.html) | Covariate/concept/prior drift, PSI/KS, diagnosis order |
| Monitoring & Retraining | [Monitoring & Retraining](0093b-monitoring-and-retraining.html) | Layered monitoring, triggers, champion-challenger gates |

## How to choose and sequence

Drift alerts trigger diagnosis (bug → seasonality → mix → prevalence → concept), not automatic retraining. No launch without monitoring, runbook and rollback.

## Sources

- Gama et al., Concept Drift Adaptation Survey (2014): [https://dl.acm.org/doi/10.1145/2523813](https://dl.acm.org/doi/10.1145/2523813)
- Evidently AI documentation: [https://docs.evidentlyai.com/](https://docs.evidentlyai.com/)
