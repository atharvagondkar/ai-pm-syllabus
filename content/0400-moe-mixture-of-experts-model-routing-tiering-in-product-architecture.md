---
title: MoE (mixture-of-experts) & model routing/tiering in product architecture
group: Latest — Dec 2026 update
order: 400
---
# MoE (mixture-of-experts) & model routing/tiering in product architecture

> L12. Latest model & product landscape (2026)

## Definition
Mixture-of-experts (MoE) models contain many specialised sub-networks (experts) but activate only a fraction per token via a router, so total parameters can be huge while compute per token stays moderate. Model routing/tiering is the product-architecture counterpart: directing each task to the cheapest model that can handle it — small, frontier, or specialist — with cascades and fallbacks. Both are the same idea at different layers: spend capacity selectively instead of uniformly.

## Intuition
A hospital does not send every patient to the chief surgeon; triage routes sprains to nurses and transplants to specialists. MoE is triage inside one model; product routing is triage across models. Either way, uniform maximum effort for every case is waste dressed as quality.

## Diagram

```text
token --> router --> expert 1 / expert 2 / ... / expert N
  only k experts active per token: big capacity, sparse compute
  product view: routing quality, tiering, cost per task
```

## How it works / Formal theory
In MoE, a gating network scores experts per token and activates top-k (often 2 of 8, or finer-grained variants); total parameters might be 8× active parameters. Consequences: memory footprint follows total parameters (all experts must be stored, often across GPUs), compute follows active parameters, and serving needs expert-parallel placement and load balancing so popular experts do not become hotspots. Quality per FLOP improves versus dense models, which is why many frontier open models are MoE. Product routing operates above models:

```
expected cost with cascade = cost_small + P(escalate) × cost_frontier
quality ≈ quality_small on accepted + quality_frontier on escalated
route on: task type, difficulty/confidence, user tier, latency budget, data sensitivity
metrics: routing accuracy, escalation rate, cost saved, quality delta vs always-frontier
```

Cascade design: small model answers, confidence or verifier checks, low-confidence escalates. The verifier's quality bounds the system — a weak checker either escalates everything (no saving) or accepts errors (quality loss). Specialist routing sends code to code models, extraction to small fine-tunes, sensitive data to self-hosted models regardless of cost. Fallbacks handle provider outages and rate limits. Routing decisions are versioned, logged on traces, and eval-gated like prompts, because a router change silently redistributes quality across user segments.

## Worked example
Hypothetical: a support platform routes 1M tasks/month. Always-frontier costs $0.09/task at 88% success. A cascade sends tasks to a small model first ($0.008/task); 62% are accepted by a verifier, 38% escalate to frontier. Expected cost = 0.008 + 0.38×0.09 ≈ $0.042/task, success 87.4% — a 0.6-point quality delta for 53% cost saving. Slice check: billing-dispute tasks show success down 4 points under cascade, so that class routes directly to frontier; blended success recovers to 87.8%, cost $0.046. The routing table, not a model upgrade, was the margin lever — and its exceptions came from slice evals, not intuition.

## Comparisons & trade-offs
| Architecture | Cost profile | Quality | Complexity/risk |
|---|---|---|---|
| Single frontier model | Highest per task | Uniform ceiling | Simple; margin pressure |
| Single small model | Lowest | Ceiling on hard tasks | Quality complaints concentrate |
| Cascade small→frontier | Scales with escalation rate | Near-frontier if verifier is good | Verifier quality bounds system |
| Specialist routing | Matched to task | Best per class | More models to eval/operate |
| MoE model (internal routing) | Compute of active params | Strong quality/FLOP | Memory footprint; serving complexity |

## Failure modes & traps
- **Verifier theatre:** confidence scores uncalibrated, so cascade accepts errors or escalates everything; calibrate acceptance on labelled data.
- **Slice-blind routing:** average quality holds while a valuable segment degrades; route exceptions by slice evidence.
- **Router as single point of failure:** misclassification sends sensitive data to wrong provider or hard tasks to weak models; log and audit routing decisions.
- **MoE memory surprise:** active parameters small, total footprint huge; capacity planning uses total.
- **Fallback storms:** primary outage shifts all traffic to fallback, overwhelming it; load-test fallbacks.

Routing also creates a data asset: escalation logs show exactly which tasks the small model cannot handle, which becomes the training set for improving it or the specification for a specialist model. Over time the cascade should get cheaper as the small model absorbs yesterday's escalations — track escalation rate as a trend and set expectations accordingly. Conversely, silent quality drift in the small model shows up first as rising escalations or falling verifier acceptance, making routing telemetry an early-warning system for model health that pure frontier serving never provides.

## Interview follow-ups
**Q: Explain MoE to an executive.** A: The model contains many specialists but consults only a few per word, so it can know more without thinking proportionally slower; memory cost follows total size, speed follows active size.
**Q: Design routing for a support agent.** A: Classify task and difficulty, small model first with calibrated verifier, escalate low-confidence and high-risk classes to frontier, log decisions, eval by slice.
**Q: How much can routing save?** A: Expected cost = small + escalation-rate × frontier; savings depend on acceptance rate at acceptable quality — measure, do not assume.
**Q: What bounds cascade quality?** A: Verifier accuracy: false accepts cap quality, false escalations cap savings.
**Q: Risks of many models in production?** A: Eval/versioning burden per model, routing errors, fallback capacity; keep the fleet as small as the economics justify.

## Cheat sheet
- MoE: total params = memory, active params = compute; router picks top-k experts/token.
- Cascade cost = cost_small + P(escalate) × cost_frontier.
- Verifier calibration bounds both quality and savings.
- Route exceptions by slice evals; log routing decisions on traces.
- Fallbacks need load testing, not just configuration.
