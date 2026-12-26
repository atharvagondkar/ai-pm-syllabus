---
title: ML Systems: Pipelines, Feature Stores & Serving — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 92
---

# ML Systems: Pipelines, Feature Stores & Serving — Overview & Map

Production ML systems split into data pipelines/feature stores and training-vs-serving inference modes. Model quality behind broken pipelines or wrong inference mode is theoretical.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Data Pipelines & Feature Stores | [Data Pipelines & Feature Stores](0092a-data-pipelines-and-feature-stores.html) | Contracts, point-in-time joins, parity, freshness |
| Training vs Serving; Batch vs Real-Time | [Training vs Serving; Batch vs Real-Time](0092b-training-vs-serving-batch-vs-real-time-inference.html) | Latency budgets, unit cost, fallback, deployment |

## How to choose and sequence

Default batch, earn real-time with freshness value; gate launches on pipeline parity, p99 latency, fallback and decision logging.

## Sources

- Sculley et al., Hidden Technical Debt in ML Systems (2015): [https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html](https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html)
- Feast feature store documentation: [https://docs.feast.dev/](https://docs.feast.dev/)
