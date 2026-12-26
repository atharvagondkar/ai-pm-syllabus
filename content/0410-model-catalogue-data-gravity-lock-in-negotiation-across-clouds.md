---
title: Model catalogue, data gravity & lock-in negotiation across clouds
group: Latest — Dec 2026 update
order: 410
---
# Model catalogue, data gravity & lock-in negotiation across clouds

## Definition

Data gravity is the tendency of applications and AI workloads to cluster where large datasets already live, because moving data is slow, expensive and risky. A model catalogue is the set of models a cloud makes available under its commercial and compliance wrapper. Lock-in is the total cost — technical, contractual and organisational — of leaving. For an AI PM these three combine into one negotiation: the cloud whose catalogue contains the model you want, sitting next to the data you cannot move, will try to convert that advantage into proprietary agent services, committed spend and egress fees that raise your future switching cost.

## Intuition

Imagine data as a heavy object bending the space around it: every new service you place nearby — vector indexes, agent memory, eval history, fine-tunes — adds mass and makes escape harder. Early choices feel free because the managed service is genuinely convenient. The bill arrives at renewal, when the vendor knows your migration would take two quarters and prices accordingly. The PM skill is not avoiding gravity; often the data really should stay put. It is deciding consciously which layers may become proprietary and which must remain portable, before convenience decides for you.

## Diagram

```text
data gravity pulls workloads to where data already lives
model catalogue = models under that cloud's commercial wrapper
lock-in = technical + contractual + organisational exit cost
```

## How it works / Formal theory

Run a lock-in audit per layer: models, prompts, retrieval indexes, agent runtime, memory/state, eval datasets, observability traces, identity and billing commitments. Score each layer for portability (open format or protocol?), rebuild cost in engineer-weeks, and data volume to move. Portable layers use open protocols such as MCP for tools and A2A for agent-to-agent communication, standard containers, and exportable data formats. Proprietary layers are acceptable when they buy measurable speed or quality — but price that trade:

```
switching_cost = rebuild_engineer_weeks x loaded_cost
               + data_egress_GB x egress_rate
               + dual_run_months x monthly_spend
               + revalidation_cost (evals, security review, customer approvals)
lock_in_ratio  = switching_cost / annual_platform_spend
```

A ratio above roughly 0.5 means the vendor can raise prices materially before leaving is rational. Negotiation levers follow from the audit: price-protection caps on renewal, model-substitution rights when a model is deprecated, egress-fee waivers on exit, data-export formats and timelines written into the contract, termination assistance, and committed-spend flexibility across services rather than a single proprietary SKU. Keep a credible alternative warm — even a small workload elsewhere changes renewal dynamics.

## Worked example (hypothetical)

Hypothetical: your product runs on one cloud with $1.2M annual spend. The audit finds prompts and tools portable, but agent memory and eval history are proprietary, and 40 TB of customer documents would incur egress fees. Rebuild is estimated at 14 engineer-weeks ($70,000 loaded), egress at $0.05/GB is about $2,000, dual-running for three months costs $300,000, and customer revalidation adds $80,000. Switching cost is roughly $452,000, a lock-in ratio near 0.38 — meaningful but not captive. You use that number to negotiate a 3% annual price cap, egress waiver on termination, and quarterly export of memory and eval data in open formats, reducing future switching cost before signing a larger commitment.

## Comparisons & trade-offs

| Layer | Portable pattern | Proprietary pattern | PM stance |
| --- | --- | --- | --- |
| Models | Multi-model routing, abstraction | Single frontier model, deep feature use | Hedge if quality parity is close |
| Tools | MCP servers you own | Vendor-only tool registry | Own the tool contracts |
| Memory/state | Exportable store, TTLs | Managed memory, no export | Demand export or avoid |
| Evals | Datasets in your repo | Portal-only eval history | Always own the golden set |
| Runtime | Containers, standard orchestration | Managed agent runtime | Accept for speed, price the exit |
| Commercials | Flexible commit, price caps | SKU-locked commit, auto-renew uplift | Negotiate before signature |

## Failure modes & traps

- **Catalogue chasing:** re-platforming for each new model release; capability gaps usually close within quarters, migration costs do not refund.
- **Egress blindness:** discovering data-exit fees only when leaving; model egress in the audit, including backups, logs and indexes.
- **Fine-tune captivity:** a fine-tuned model that cannot be exported is a hostage; check weights and adapter export rights before training.
- **Commitment mismatch:** committed spend locked to a service the roadmap may abandon; prefer portfolio-level commits.
- **Paper portability:** an abstraction layer never tested by actually running elsewhere; rehearse a small exit annually.

## Interview follow-ups

**Q: How do you negotiate a platform deal that keeps a credible exit?** A: Audit switching cost per layer, keep tools/evals/data portable, contract price caps, egress waivers, export formats and termination assistance, and keep a minor workload on an alternative.

**Q: When is lock-in acceptable?** A: When the proprietary layer buys quantified speed, quality or compliance that exceeds the expected renewal premium implied by the lock-in ratio.

**Q: Data lives on cloud A, best model is on cloud B — what do you do?** A: Compare moving data, calling across clouds (latency, egress, residency), and waiting for catalogue parity; usually keep data put and route only non-sensitive tasks out.

**Q: What metric do you report to leadership?** A: Lock-in ratio and percentage of stack layers with tested export, reviewed at each renewal.

## Cheat sheet

- Data gravity: workloads cluster where data lives; every nearby managed service adds switching mass.
- Audit per layer: portability, rebuild weeks, data volume, revalidation cost.
- lock_in_ratio = switching_cost / annual_spend; above ~0.5, vendor pricing power is high.
- Own tools (MCP), eval golden sets and data exports; rent runtime convenience consciously.
- Contract levers: price caps, egress waivers, model-substitution rights, export timelines.
