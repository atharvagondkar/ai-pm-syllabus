---
title: Inference economics
group: Latest — Dec 2026 update
order: 314
---
# Inference economics

> L4. AI economics, strategy & governance (2026)

## Definition

Inference economics is the unit-cost discipline of running models in production: cost per successful task (not per token), shaped by token pricing, prompt and semantic caching, model routing and cascades, batch versus realtime processing, context size, retries, and utilisation of provisioned capacity. For PMs it connects product design to gross margin: every feature choice — longer context, bigger model, more agent steps — is a cost decision multiplied by volume.

## Intuition

Tokens are the raw material, but customers buy outcomes. A cheap model that fails and retries three times, escalates to a human, or churns the user is expensive; a pricier model that resolves in one pass can be cheaper per success. Likewise, sending 60k tokens of context to answer a question needing 4k is burning margin for worse quality. The PM's job is to engineer cost per successful outcome down without quietly taxing quality, latency or trust.

## Diagram

```text
cost/task = tokens x price/token + tools + retries + review
                 |              |
           context size     model tier / caching / batching
        margin = price charged - cost per successful task
```

## How it works / Formal theory

Core accounting:

```
cost_per_success = (input_tokens x p_in + output_tokens x p_out + tool/infra cost
                    + retry + escalation cost) / successful_tasks
```

Levers. (1) Model routing/cascades: classify difficulty; small model handles routine, escalate low-confidence or complex cases to frontier models. (2) Caching: prompt/prefix caching for stable system+policy text; semantic caching for near-duplicate queries (with correctness and permission care). (3) Context discipline: retrieve top-k, compact history, cap tool outputs. (4) Output discipline: structured, concise responses; stop sequences; smaller max tokens. (5) Batch versus realtime: asynchronous workloads (summaries, enrichment, evals) at batch discounts versus interactive latency needs. (6) Self-hosting economics: GPU utilisation, quantisation, speculative decoding versus API pricing at volume. (7) Retry and step budgets for agents: loop detection, max steps, verification only where value warrants.

Watch second-order effects: routing classifiers err, caches serve stale or cross-permission answers, batch delays break freshness, and cost cuts that lower success raise cost per success. Always report cost alongside quality and latency per slice; a cheaper system that fails high-value tasks is a margin illusion. Forecast with volume scenarios and price-decline assumptions, and negotiate committed-use discounts only against predictable baseload.

Capacity planning adds a fixed-cost dimension when self-hosting or reserving throughput: provisioned capacity paid at low utilisation can exceed API costs, while under-provisioning creates latency queues at peak. Model peak-to-average ratios, autoscaling lag and cold starts explicitly. Also account for non-model costs that scale with inference: vector search, tool API fees, logging/trace storage, human review of low-confidence outputs, and support contacts from failures. A complete unit-cost model includes these, or the "cheap" architecture wins on token price and loses on total cost. Review the model quarterly as prices, traffic mix and model quality shift; last quarter's routing thresholds are rarely still optimal.

## Worked example

Hypothetical: a support agent handles 1M tasks/month on a frontier model at $0.24/task, 78% success: cost per success ≈ $0.31, monthly spend $240k. Redesign: router sends 65% routine tasks to a small model ($0.03/task, 76% success on that slice), 35% stay frontier; prefix caching cuts input cost 30% on frontier calls; context trimmed from 18k to 7k tokens. New blended cost ≈ 0.65×0.03 + 0.35×0.24×0.7 ≈ $0.078/task; success 77.5%; cost per success ≈ $0.10 (hypothetical). Monthly saving ≈ $162k at near-equal quality. The PM protects the win with slice gates: refund and complaint tasks bypass the small model regardless of router confidence.

## Comparisons & trade-offs

| Lever | Saving potential | Quality risk | Latency effect | Watch out |
|---|---|---|---|---|
| Routing/cascade | High | Misrouted hard cases | Lower average | Classifier errors, slice floors |
| Prefix caching | Medium-high | Stale policy if unmanaged | Lower | Cache invalidation |
| Semantic caching | Medium | Wrong/stale/cross-user answers | Much lower | Permission and freshness |
| Context trimming | Medium | Missing evidence | Lower | Retrieval quality first |
| Batch processing | High for async | None if freshness allows | Hours | SLA mismatch |
| Self-hosting | High at steady volume | Ops burden | Tunable | Utilisation, GPU scarcity |

## Failure modes & traps

- **Cost per token vanity:** cheap tokens, expensive failures; measure per success.
- **Router overreach:** hard/high-risk tasks sent to small models to hit savings targets.
- **Cache correctness bugs:** stale prices, another user's answer, outdated policy.
- **Retry storms:** agents looping on errors, multiplying cost per incident.
- **Context bloat:** stuffing documents because window allows it.
- **Committed-spend trap:** discounts locking in volume before product-market fit.

## Interview follow-ups

**Q1. Inference bill doubled. Diagnosis?** A: Decompose volume, tokens/task, model mix, retries, cache hit rate, success rate; find which term moved.

**Q2. Cut cost 50% without hurting quality?** A: Routing with slice floors, prefix caching, context/output discipline, batch for async; verify with eval gates per slice.

**Q3. API or self-host?** A: Compare at realistic utilisation including ops and peak capacity; API for spiky/uncertain, self-host for steady high volume with team to run it.

**Q4. Semantic cache risks?** A: Stale, wrong-context and cross-permission answers; scope by user/permissions, TTLs, similarity thresholds, audit hits.

**Q5. Metric on the exec dashboard?** A: Cost per successful task by slice, with quality and latency guardrails beside it.

## Cheat sheet

- Optimise cost per successful task, never cost per token alone.
- Route by difficulty with high-risk slice floors; cascade on low confidence.
- Cache stable prefixes; trim context; discipline outputs.
- Batch async work; reserve realtime for interactive value.
- Include retries, escalation, tools and review in unit cost.
