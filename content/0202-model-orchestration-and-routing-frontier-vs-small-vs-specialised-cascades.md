---
title: model orchestration and routing (frontier vs small vs specialised, cascades)
group: TRACK B — AI Product Management (core to frontier)
order: 202
---
# model orchestration and routing (frontier vs small vs specialised, cascades)

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Model orchestration and routing is the layer that decides, per request, which model or sequence of models handles it — frontier, small, specialised or deterministic — based on task difficulty, quality needs, latency, cost and risk. Cascades try cheap models first and escalate on low confidence; routers classify upfront; orchestrators decompose tasks across models and tools.

## Intuition
Using a frontier model for every request is like sending every parcel by private jet: some deserve it, most do not. Most production traffic is easy — classification, extraction, formatting, routine answers — where small models match frontier quality at a fraction of cost and latency. Routing captures that margin; the craft is knowing which requests are actually hard before you have paid to answer them.

## Diagram

```text
Request -> router (difficulty/risk) -> small model --confident--> answer
                                  \--uncertain--> frontier model
Cascade: cheap first, escalate only when quality needs it
```

## How it works / Formal theory
Patterns: **rule-based routing** (task type, customer tier, language, document length) — simple, predictable; **classifier routing** — a small model predicts difficulty or category; **cascade** — small model answers, confidence or verifier checks, escalate if below threshold; **ensemble/verifier** — generate cheap, verify with a stronger model or rules; **decomposition** — planner model splits work, specialists execute. Design variables: quality threshold per task, escalation rate, latency budget (cascades add serial latency when escalating), and failure behaviour. Confidence signals include self-reported certainty (poorly calibrated), log-probabilities, agreement across samples, verifier scores and schema validity. Economics:

```
routed cost = Σ share_i × cost_i + escalation_rate × frontier_cost
win when: quality_routed ≥ quality_target AND routed cost << frontier-only cost
```

Evaluate routing as a system: end-to-end quality on golden sets, cost per successful task, p95 latency, escalation precision (escalated cases truly needed it) and recall (hard cases caught). Log routing decisions for audit; in regulated flows, the route is part of the decision record. Gateways implement routing with rate limits, caching, fallbacks and per-tenant budgets.

## Worked example (hypothetical)
Hypothetical: support copilot, 1M requests monthly. Frontier-only: $0.030/request = $30k monthly, quality 94% task success. Routed: 70% to small model at $0.002, 20% to mid model at $0.008, 10% escalate to frontier at $0.030, plus verifier cost $0.001 average. Blended ≈ 0.7×0.002 + 0.2×0.008 + 0.1×0.030 + 0.001 = $0.007 — about $7k monthly, 77% saving, quality 93.5% (hypothetical). The 0.5-point quality delta is bought back by spending part of the saving on better retrieval. Latency improves for the 70% small-model path.

## Comparisons & trade-offs
| Pattern | Cost saving | Latency | Risk |
|---|---|---|---|
| Frontier only | None | Predictable | Margin destruction at scale |
| Rule-based routing | High | Low | Rules miss difficulty variance |
| Classifier router | High | Low | Router errors send hard cases cheap |
| Cascade + verifier | Highest | Higher on escalation | Confidence miscalibration |
| Decomposition/orchestration | Varies | Highest | Complexity, compounding errors |

## Failure modes & traps
- **Confidence that lies**: escalating on self-reported certainty without calibration against real outcomes.
- **Quality cliff by segment**: routed quality holds on average but collapses for a language, document type or customer segment; slice evals.
- **Latency tail**: cascades make hard cases slowest exactly when users are most frustrated; set time budgets and partial responses.
- **Router as single point of failure**: routing layer outage or misconfiguration sends everything to the wrong tier.
- **Optimising cost per request** instead of cost per successful task; cheap failures that create support tickets are expensive.

## Interview follow-ups
**Q: How do you decide routing thresholds?** A: From eval data: quality by model per task slice, cost and latency budgets, and error cost. Thresholds are tuned on golden sets and monitored in production.
**Q: Cascade or upfront router?** A: Router when difficulty is predictable from features; cascade when only the attempt reveals difficulty and latency budget allows escalation.
**Q: How do you prevent silent quality decay?** A: Continuous sampled evaluation per route, escalation-rate monitoring, and automatic threshold tightening on drift.
**Q: Where do specialised models fit?** A: Narrow high-volume tasks — extraction, classification, translation — where fine-tuned small models beat generalists on cost and consistency.

## Cheat sheet
- Route by difficulty, risk and latency budget; frontier is the escalation tier, not default.
- Cascades need calibrated confidence or verifiers, not self-reported certainty.
- Optimise cost per successful task; slice quality by segment.
- Log routing decisions; they are part of the audit record.
- Gateway implements routing, caching, budgets and fallbacks.

## Metrics and rollout
Dashboard per route: volume share, quality, cost, latency percentiles, escalation rate and downstream outcomes. Alert on escalation-rate shifts, which signal traffic or model drift. Roll out routing in shadow mode first — route decisions logged, frontier still answers — to estimate quality and saving before switching traffic. Then shift gradually with automatic rollback if quality gates breach. Re-tune thresholds at every model generation; yesterday's frontier-only task is tomorrow's small-model task, and routing tables that never update quietly overpay.

## Operational discipline for routing
Routing tables are production configuration and deserve versioning, review and rollback like code. Every threshold change should cite eval evidence and expected cost/quality impact. Monitor per-route quality with sampled human review, because automated metrics can miss segment-level decay. Plan capacity per tier: a marketing launch that shifts traffic mix can overwhelm the frontier tier's rate limits while small-model capacity idles. Include routing in incident playbooks — forcing all traffic to a known-good tier is a containment lever. Over time, expect the frontier share to shrink as small models improve; a routing mix that never changes signals stale thresholds.
