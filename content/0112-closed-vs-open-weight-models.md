---
title: closed vs open-weight models
group: TRACK B — AI Product Management (core to frontier)
order: 112
---
# closed vs open-weight models

# Closed vs open-weight models

## Definition

A closed model is available only through a provider's API or product: you send inputs, receive outputs, and never obtain the trained parameters (weights), training data, or usually the full architecture. An open-weight model publishes downloadable weights under some licence, so you can run, inspect, quantise, and fine-tune it on infrastructure you control. Open-weight is not the same as open-source: the training code, data, and recipe may stay secret, and licences range from permissive (Apache 2.0, MIT) to restrictive community licences with user-count, field-of-use, or redistribution limits. The product question is therefore not "open good, closed bad" but who operates the model, who sees the data, who can change behaviour, and who carries the operational risk.

## Intuition

Think renting a chauffeured car versus owning a car. Renting gives you the newest vehicle, maintenance included, and you pay per trip; you cannot modify the engine and the chauffeur hears every conversation. Owning means fuel, insurance, and repairs are yours, but you choose the route, passengers, and modifications. For a PM, closed models optimise time-to-capability; open weights optimise control, unit cost at scale, and data residency.

## How it works

With a closed API, cost is roughly per-token and capacity is elastic, but you inherit provider rate limits, deprecation schedules, regional availability, and silent version changes unless you pin a dated snapshot. Latency includes network round-trip plus queueing you cannot see. With self-hosted open weights, cost shifts to fixed GPU capacity: you pay for idle time, so utilisation determines unit economics.

```
closed cost/month  = requests x (input_tokens x p_in + output_tokens x p_out)
self-host cost     = GPU_hours x price_per_hour / utilisation + ops + storage
break-even volume  = fixed_self_host_cost / (api_cost_per_request - marginal_self_host_cost)
```

Serving open weights also means choosing an inference stack (vLLM, TensorRT-LLM, llama.cpp for edge), quantisation level, batching, and autoscaling. A 70B model in FP16 needs about 140 GB just for weights (70e9 x 2 bytes), so it spans multiple GPUs; INT4 quantisation cuts that to roughly 35 GB plus KV cache. Fine-tuning freedom differs too: closed providers may offer managed fine-tuning with limited hyperparameters and no weight export, whereas open weights allow LoRA, full fine-tuning, distillation, and merging — and also allow you to break safety behaviour, which becomes your liability.

Governance cuts both ways. Closed providers typically offer SOC 2 reports, data-processing addenda, zero-retention options, and abuse monitoring. Self-hosting keeps prompts inside your VPC, easing residency rules (for example, data that must stay in Singapore or the EU), but you must produce your own audit logs, access controls, and model provenance records. Licence review is a product task: some open-weight licences prohibit using outputs to train competing models or require attribution in the UI.

## Diagram

```text
        [Volume + residency needs]
            |
            v
        [Closed API: per-token cost]
            |
            v
        [Open-weight: GPU + ops cost]
            |
            v
        < Break-even volume computed >
            |
            v
        [Choose + keep exit option]
```

## Worked example

Hypothetical: a support copilot handles 2 million requests/month, averaging 1,500 input and 300 output tokens. A closed model at a hypothetical $2.50 per million input tokens and $10 per million output costs 2M x (1,500x2.5 + 300x10)/1e6 = $13,500/month. Self-hosting an open 32B model on two GPUs at a hypothetical $2/hour each costs about $2,920/month at 100% rental, but at 35% average utilisation the effective capacity cost per request triples, and adding an engineer-week per quarter for upgrades, evaluation, and on-call may erase the saving. The decision flips if volume grows 5x (API scales linearly, GPUs amortise) or if a bank customer requires prompts never leave its tenant — then control, not price, decides.

## Comparisons & trade-offs

| Dimension | Closed API | Open-weight self-host |
|---|---|---|
| Time to launch | Days | Weeks (serving, evals, ops) |
| Frontier capability | Usually highest, earliest | Lags frontier by months |
| Data control | Provider processes prompts | Data stays in your boundary |
| Cost shape | Variable per token | Fixed capacity, utilisation-sensitive |
| Customisation | Prompting, limited fine-tune | Full fine-tune, quantise, merge |
| Reliability | Provider SLA, rate limits | Your uptime, your pager |
| Exit risk | Deprecation, price changes | Licence changes, stale weights |

A common portfolio: closed frontier model for hard reasoning and drafting, open small model for classification, redaction, and high-volume routine work, with a router deciding per request.

## Failure modes & traps

- Calling a model "open source" when only weights are released under a restrictive licence; legal will find the clause you missed.
- Comparing API price per token against GPU rental without utilisation, redundancy, or engineering time.
- Assuming self-hosting automatically means compliant: unpatched inference servers and logged prompts can be worse than a certified provider.
- Fine-tuning open weights on customer data, then discovering you cannot delete one customer's influence from the weights.
- Building on a closed model with no abstraction layer, so a deprecation notice becomes an emergency migration.
- Ignoring output-licence terms when distilling a closed model's outputs into your own model.

## Interview follow-ups

**Q1. When would you self-host?** When data residency, predictable high volume, deep customisation, or offline/edge deployment outweighs the ops burden — and I would prove it with a break-even calculation at realistic utilisation, not peak.

**Q2. How do you avoid vendor lock-in while using a closed model?** Pin versions, keep prompts and evals provider-agnostic, abstract the model call behind an internal interface, and maintain a tested fallback model, even if slightly weaker.

**Q3. Is open-weight safer?** Not inherently. It gives control and inspectability but transfers patching, abuse prevention, and safety tuning to you. Safety is a property of the whole system, not the licence.

**Q4. What would make you switch mid-product?** A sustained cost crossover, a residency requirement, provider deprecation, or eval evidence that an open model now matches quality on my task distribution.

**Q5. How do you evaluate the licence?** Check commercial use, redistribution, derivative models, output ownership, user thresholds, and termination clauses with legal before architecture depends on it.

## Cheat sheet

- Open-weight ≠ open-source: weights released, data/code often not.
- 70B FP16 ≈ 140 GB weights; INT4 ≈ 35 GB before KV cache.
- Break-even = fixed self-host cost ÷ (API cost/request − marginal self-host cost).
- Closed: elastic, frontier, provider risk. Open: control, fixed cost, ops risk.
- Always pin closed-model versions and keep a fallback path.
