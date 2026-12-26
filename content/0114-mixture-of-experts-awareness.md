---
title: mixture-of-experts awareness
group: TRACK B — AI Product Management (core to frontier)
order: 114
---
# mixture-of-experts awareness

# Mixture-of-experts awareness

## Definition

Mixture-of-experts (MoE) is a transformer architecture where the feed-forward layers are split into many specialised sub-networks called experts, and a router (gating network) sends each token to only a few of them — commonly top-1 or top-2 out of 8 to 256 experts. Total parameters can therefore be huge while active parameters per token stay modest. A model advertised as "400B parameters, 17B active" stores 400B weights in memory but computes with roughly 17B per token. For a PM, MoE explains why some very large models are surprisingly cheap and fast per token, yet still expensive to host and awkward to run on small hardware.

## Intuition

A hospital does not have every specialist examine every patient. Triage sends you to cardiology or dermatology, and only those doctors spend time on you. MoE is triage for tokens: the router learns which experts handle which patterns — code syntax, a language, arithmetic shapes — so capacity grows without proportional compute. The catch is the hospital building still houses all specialists: memory must hold every expert even though each token visits few.

## How it works

In each MoE layer, the router computes scores over experts for a token and picks the top-k. Experts are usually feed-forward networks; attention layers are typically shared and dense. Training adds a load-balancing (auxiliary) loss so the router does not collapse onto a few favourite experts while others starve, plus sometimes router z-loss for stability and expert-choice routing variants. Capacity limits per expert mean overflow tokens may be dropped or rerouted during training, a subtle source of quality variance.

```
compute per token  ~ proportional to ACTIVE parameters (attention + k experts)
memory required    ~ proportional to TOTAL parameters (all experts resident)
e.g. 400B total, 17B active, FP8 weights -> ~400 GB memory, ~17B-class compute
```

Serving MoE well requires expert parallelism: experts sharded across GPUs, tokens dispatched over fast interconnect (NVLink/NVSwitch). All-to-all communication between devices can dominate latency at small batch sizes, which is why MoE models shine in high-throughput API serving and disappoint on a single consumer GPU — the weights simply do not fit, and offloading experts to CPU RAM destroys speed. Quantisation helps memory but routing patterns can make some experts more sensitive than others.

Quality-wise, MoE tends to give better capability per unit of compute than a dense model of the same active size, because total capacity stores more knowledge. But comparisons must use active parameters for cost/latency and total parameters for hosting feasibility. Fine-tuning MoE models is also trickier: updating only some experts, router drift, and larger checkpoint sizes raise the bar for self-hosting customisation.

## Diagram

```text
        [Token enters MoE layer]
            |
            v
        [Router picks top-k experts]
            |
            v
        [Active params compute]
            |
            v
        [All experts resident in memory]
            |
            v
        [Output to next layer]
```

## Worked example

Hypothetical: you compare two open models for a document-understanding feature. Model A is dense 32B. Model B is MoE, 120B total / 12B active. On your eval set both score within a point. API pricing for B is lower per token because the provider's compute follows active parameters. But self-hosting B needs roughly 120 GB at FP8 (or 60 GB at INT4) plus KV cache, versus 32 GB / 16 GB for A — B needs a multi-GPU node or aggressive quantisation, while A fits one 40 GB GPU. Hypothetical result: choose B via API for cost, choose A if data residency forces single-tenant hosting. Same models, opposite answers depending on deployment constraint.

## Comparisons & trade-offs

| Dimension | Dense model | MoE model |
|---|---|---|
| Parameters quoted | Total = active | Total >> active |
| Compute/token | Scales with size | Scales with active subset |
| Memory to host | Proportional to size | Proportional to total, often large |
| Serving complexity | Standard tensor parallelism | Expert parallelism, all-to-all traffic |
| Fine-tuning | Straightforward | Router/expert complications |
| Edge/on-device | Feasible when small | Rarely feasible |

## Failure modes & traps

- Comparing a "400B" MoE against a 70B dense model as if compute were 6x; active parameters tell the real story.
- Planning self-hosting from active parameters and discovering the weights do not fit.
- Assuming experts correspond to clean human topics ("the French expert"); routing is statistical and entangled.
- Ignoring batch-size effects: MoE latency at low concurrency can be worse than dense equivalents due to dispatch overhead.
- Fine-tuning an MoE on narrow data and degrading routing for everything else.
- Treating provider MoE pricing as permanent; routing efficiency gains may be repriced.

## Interview follow-ups

**Q1. Why do MoE models exist?** They decouple capacity from compute: more stored knowledge per FLOP, which lowers serving cost at scale.

**Q2. What two numbers do you ask for?** Total parameters for memory/hosting and active parameters for compute, latency, and price sanity.

**Q3. Why not run MoE on a phone?** All experts must be resident or fetched; memory and bandwidth make it impractical versus a small dense model.

**Q4. How does MoE affect your vendor evaluation?** I benchmark quality, latency at my concurrency, and price per successful task — architecture only matters through those.

**Q5. Any product risk unique to MoE?** Behaviour can shift unevenly across topics if routing changes between versions, so regression evals should slice by task type and language.

## Cheat sheet

- Router sends each token to top-k experts (often k=1 or 2).
- Compute ∝ active params; memory ∝ total params.
- Load-balancing loss prevents expert collapse.
- Great for high-throughput APIs; poor fit for edge/single-GPU.
- Always ask: total vs active, and latency at your batch size.
