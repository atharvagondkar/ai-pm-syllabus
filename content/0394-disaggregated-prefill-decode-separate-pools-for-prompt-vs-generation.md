---
title: Disaggregated prefill/decode: separate pools for prompt vs generation
group: Latest — Dec 2026 update
order: 394
---
# Disaggregated prefill/decode: separate pools for prompt vs generation

> L11. Inference economics & vLLM for PMs (2026)

## Definition
Disaggregated prefill/decode serving splits the two phases of LLM inference onto separate GPU pools: prefill workers process prompts (compute-bound, parallel), then transfer the resulting KV cache to decode workers that generate tokens (memory-bandwidth-bound, sequential). Each pool can use hardware, batching, and scaling policies matched to its phase. It is an at-scale architecture: powerful for large fleets with heavy mixed workloads, unjustified complexity for small deployments.

## Intuition
A restaurant separating prep kitchen from the pass: prep cooks chop in bulk with big machines, line cooks plate to order. When one station backs up, you staff that station, not the whole kitchen. Disaggregation lets operators scale prompt-processing and token-generation independently instead of compromising both on every machine.

## Diagram

```text
prefill pool (compute-bound) --> KV transfer --> decode pool
                                                    (memory-bound)
  scale each pool independently; transfer cost is the tax
```

## How it works / Formal theory
Prefill and decode have opposing resource profiles. Prefill over a long prompt is a large matrix-multiply workload: high compute utilisation, benefits from compute-dense GPUs and large token batches. Decode reads all weights per token for a batch of sequences: bandwidth-bound, benefits from memory bandwidth and capacity for KV cache, with compute often underutilised. Colocating them forces interference — prefill bursts stall decode (the chunked-prefill problem) — and forces one hardware/batch compromise. Disaggregation removes interference and allows independent autoscaling: scale prefill pool for document-heavy traffic spikes, decode pool for many concurrent chat users. The cost is KV transfer: after prefill, the cache (prompt tokens × ~128KB/token for an 8B-class model; a 10K prompt ≈ 1.3GB) must move to a decode worker over fast interconnect, adding latency and requiring high-bandwidth networking (NVLink/InfiniBand-class) and careful scheduling so transfer overlaps and queues do not eat the gains:

```
gain = interference removed + independent scaling + hardware matching
cost = KV transfer time/bandwidth + scheduling complexity + failure modes
adopt when fleet scale × utilisation gain > operational complexity cost
```

Vendor and framework claims (in the Dynamo / llm-d class of systems) should be probed at your workload: prompt-length distribution, concurrency, SLOs, and interconnect. PM awareness level: recognise when scale justifies it — sustained large fleets, long prompts mixed with interactive decode, utilisation targets that colocation cannot hit — and what questions expose hand-waving: measured TTFT/TPOT percentiles under mixed load, KV transfer overhead at your prompt lengths, failure handling when a pool saturates, and cost per successful task versus a well-tuned colocated baseline with chunked prefill.

## Worked example
Hypothetical: a platform serves 40M requests/day mixing 30K-token document analysis with interactive chat. Colocated fleet: chat p99 inter-token latency spikes during document bursts despite chunked prefill, and GPU utilisation averages 48% because pools are provisioned for combined peaks. A disaggregated design with prefill:decode ratio tuned to traffic (roughly 1:3 in this hypothetical) lifts utilisation to 71%, holds chat p99 inter-token latency under 200ms, and cuts cost per task ~25% after KV-transfer overhead. The same design proposed for a startup at 50K requests/day is rejected: two pools, interconnect, and scheduling complexity to save a fraction of one GPU.

## Comparisons & trade-offs
| Architecture | Interference | Scaling | Complexity |
|---|---|---|---|
| Colocated, no chunking | High; decode stalls | Whole-fleet only | Lowest |
| Colocated + chunked prefill | Managed | Whole-fleet | Low–medium |
| Separate pools by workload | Isolated by product | Per-workload | Medium; utilisation loss |
| Disaggregated prefill/decode | Removed by design | Per-phase, hardware-matched | Highest; KV transfer + scheduling |

## Failure modes & traps
- **Premature disaggregation:** adopting fleet-scale architecture at startup scale; complexity cost dwarfs utilisation gains.
- **KV transfer underestimation:** long prompts mean gigabytes per request; interconnect becomes the bottleneck.
- **Pool imbalance:** wrong prefill:decode ratio strands capacity in one pool while the other queues; ratio must follow traffic mix.
- **Vendor benchmark transfer:** gains shown on their workload mix, not yours; demand mixed-load percentiles on your distributions.
- **Failure-mode multiplication:** two pools plus transfer layer, each with saturation behaviour to design and rehearse.

Scheduling across pools introduces a new queueing question: a request's latency is now prefill queue plus transfer plus decode queue, and each stage needs its own SLO and backpressure behaviour. When decode saturates, admitting more prefill only builds a KV traffic jam; admission control should throttle at the front door. Observability must follow the request across pools with a single trace, or the architecture that removed interference also removes diagnosability. These operational details are where disaggregation projects succeed or quietly revert to colocated serving.

## Interview follow-ups
**Q: Why split prefill and decode?** A: Opposite resource profiles — compute-bound versus bandwidth-bound — plus interference removal and independent scaling/hardware matching at fleet scale.
**Q: What does disaggregation cost?** A: KV-cache transfer bandwidth/latency, scheduling complexity, and more failure modes; it pays only when utilisation gains at scale exceed those.
**Q: Chunked prefill or disaggregation?** A: Chunking first — it solves most interference colocated; disaggregate when scale, prompt lengths, and utilisation targets outgrow it.
**Q: Questions for a vendor claiming 2× efficiency?** A: Workload mix, prompt lengths, TTFT/TPOT percentiles under mixed load, KV transfer overhead, pool-ratio sensitivity, and cost per successful task versus tuned colocated baseline.
**Q: How do you size the pools?** A: From traffic: prefill tokens/sec versus decode concurrency and TPOT SLO, with headroom and rebalancing as mix shifts.

## Cheat sheet
- Prefill: compute-bound. Decode: bandwidth-bound. Colocation forces compromise + interference.
- Disaggregation: separate pools, KV transfer between them, independent scaling.
- KV transfer size ≈ prompt tokens × ~128KB (8B-class); interconnect matters.
- Justified at large scale/mixed workloads; chunked prefill is the first step.
- Probe vendor claims with your mix and percentile SLOs, cost per successful task.
