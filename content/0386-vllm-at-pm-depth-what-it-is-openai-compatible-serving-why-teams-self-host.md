---
title: vLLM at PM depth: what it is, OpenAI-compatible serving, why teams self-host
group: Latest — Dec 2026 update
order: 386
---
# vLLM at PM depth: what it is, OpenAI-compatible serving, why teams self-host

> L11. Inference economics & vLLM for PMs (2026)

## Definition
vLLM is an open-source, high-throughput serving engine for large language models: it loads model weights onto GPUs and answers inference requests with techniques — PagedAttention, continuous batching, prefix caching — that pack far more concurrent requests onto each GPU than naive serving. It exposes an OpenAI-compatible API, so applications built against hosted model APIs can point at a self-hosted vLLM endpoint with minimal code change. For PMs, vLLM appears in build-versus-buy decisions: self-hosting open-weight models versus paying per token to a provider.

## Intuition
A hosted API is renting taxis: convenient, priced per trip. vLLM is running your own fleet: you buy or lease the cars (GPUs), hire the drivers (platform engineers), and win on cost only if the fleet stays busy. vLLM's contribution is making each car carry many more passengers at once without slowing the journey unacceptably.

## Diagram

```text
app --OpenAI-compatible API--> vLLM server --> GPU(s)
                                  |  continuous batching, KV cache
                                  v
                            tokens streamed back
```

## How it works / Formal theory
The serving stack: requests arrive via the OpenAI-compatible endpoint; a scheduler batches them continuously; the engine runs prefill (processing the prompt) and decode (generating tokens) on GPU; KV cache memory is paged so many sequences share the device. PM-relevant outputs are throughput (tokens/second/GPU), latency (TTFT and per-token time), concurrency at a latency SLO, and the resulting cost per million tokens or per task:

```
cost per 1M output tokens = GPU $/hour ÷ (output tokens/sec × 3600) × 1,000,000
break-even utilisation    = self-host fixed cost ÷ (API price − self-host variable cost) per unit volume
```

Self-hosting wins when volume is high and steady (utilisation is everything — an idle GPU burns the same rent), when data residency or privacy forbids external APIs, when a fine-tuned or open-weight model is the product, or when latency control matters. APIs win at low or spiky volume, when frontier model quality is required, and when the team lacks GPU operations depth: driver/CUDA issues, model loading, autoscaling, and on-call are real costs. Model support matters: vLLM supports a wide range of open architectures, but day-one support for a new model release can lag; quantised variants trade quality for capacity. The PM decision framework: forecast volume and its shape (steady vs bursty), quality bar versus available open models, compliance constraints, team capability, and total cost at realistic utilisation (40–60% is honest for many products; 90% claims deserve scrutiny) — then pilot on real traffic shape before committing.

## Worked example
Hypothetical: a classification-heavy feature makes 90M output tokens/month. API price is a hypothetical $0.60 per 1M output tokens → $54,000/month at full API. A self-hosted setup: 4 GPUs at $2.20/hour each ≈ $6,400/month, sustaining the required throughput at 55% average utilisation with p95 latency inside SLO, plus an estimated 0.3 engineer for operations. Even loading operations cost, self-hosting saves substantially — because volume is high and steady. Contrast a second feature with 3M tokens/month in spiky bursts: API costs $1,800/month; a dedicated GPU would idle 85% of the time and cost more while adding on-call burden. Same technology, opposite decisions; volume shape decides.

## Comparisons & trade-offs
| Dimension | Hosted API | Self-host vLLM |
|---|---|---|
| Cost shape | Per token, zero idle cost | Fixed GPU rent; wins at high steady utilisation |
| Model quality | Frontier proprietary models | Open-weight models; quality gap varies by task |
| Data control | Provider processes data | Full residency/privacy control |
| Operations | Provider's problem | Drivers, scaling, on-call are yours |
| Flexibility | Provider roadmap | Any supported model, fine-tunes, custom settings |
| Time to launch | Hours | Days–weeks with capacity procurement |

## Failure modes & traps
- **Utilisation fantasy:** business case assumes 90% GPU utilisation; real traffic shape delivers 35% and the saving evaporates.
- **Quality gap denial:** open model benchmarked on easy cases, deployed on hard ones; eval on production slices before switching.
- **Hidden ops cost:** on-call, upgrades, capacity procurement lead times excluded from the comparison.
- **Capacity cliff:** self-hosted fleet cannot burst for a launch spike; hybrid API overflow is a design requirement.
- **Version lag:** new model architecture unsupported for weeks; roadmap dependency on an open-source release cycle.

Procurement and placement are part of the vLLM decision: GPU availability by region, committed-use discounts, and the latency consequences of where the fleet sits relative to users and data. A self-hosted fleet in the wrong region can lose on latency and residency what it wins on token cost. Exit thinking applies as well — weights, prompts, and eval assets remain portable, but operational runbooks and capacity commitments are the real switching costs, so keep the API boundary standard and the deployment reproducible.

## Interview follow-ups
**Q: When should a team self-host with vLLM?** A: High steady volume, residency constraints, fine-tuned/open model strategy, or latency control — validated by cost per task at honest utilisation including operations.
**Q: How do you compare API versus self-host cost?** A: Cost per successful task at forecast volume shape, with utilisation sensitivity: show the break-even volume and what happens at half and double traffic.
**Q: What breaks first when self-hosting?** A: Capacity at peaks and operations depth: autoscaling lag, cold starts, driver issues; plan API overflow and on-call before launch.
**Q: Does OpenAI-compatible API mean zero switching cost?** A: Code changes are small; behaviour changes are not — tokenisation, quality, latency, and failure modes differ and need eval gates.
**Q: Which metric convinces finance?** A: Fully loaded cost per successful task by month with utilisation stated, versus the API invoice for the same volume.

## Cheat sheet
- vLLM: high-throughput open-source LLM serving, OpenAI-compatible endpoint.
- Economics hinge on GPU utilisation; steady volume favours self-host, spiky favours API.
- Cost per 1M tokens = GPU $/hour ÷ tokens-per-hour × 1M; include ops cost.
- Residency, fine-tunes, and latency control are non-cost reasons to self-host.
- Pilot on real traffic shape; keep API overflow for peaks.
