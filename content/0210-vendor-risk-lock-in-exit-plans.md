---
title: vendor risk, lock-in, exit plans
group: TRACK B — AI Product Management (core to frontier)
order: 210
---
# vendor risk, lock-in, exit plans

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Vendor risk, lock-in and exit plans cover the exposure created by depending on external model and platform providers: price changes, model deprecation, quality drift, outages, data-use terms, provider viability and strategic conflict. An exit plan is the tested ability to move workloads to another provider or in-house within acceptable time, cost and quality loss.

## Intuition
Every vendor integration is a loan against future flexibility. The interest shows up as proprietary APIs, prompt formats tuned to one model, fine-tunes that cannot be exported, and data sitting in vendor systems. Lock-in is not always wrong — depth of integration buys capability — but it must be chosen knowingly, priced, and hedged where the dependency is critical.

## Diagram

```text
Vendor -> exit plan: data export, re-integration, re-validation,
  quality delta x volume = switching cost (measure, do not assert)
```

## How it works / Formal theory
Map dependencies by criticality: which customer journeys fail if this vendor is down, reprices, or deprecates? Then assess lock-in surfaces: **API and prompt formats**, **fine-tuned models and embeddings** (embedding models are a classic trap — switching means re-embedding everything), **data residency and export**, **workflow integration depth**, and **commercial terms**. Mitigations: abstraction layer or gateway with multi-provider routing; portable eval sets so alternatives can be qualified quickly; version pinning with deprecation notice periods; contractual price caps, data-use prohibitions, audit and exit-assistance clauses; periodic exit drills where a workload actually runs on the fallback. Concentration risk matters at portfolio level: five features on one provider is one outage or price shock from a company-wide incident. Financial-services regulators increasingly expect exit strategies for critical ICT providers (e.g. under DORA in the EU and outsourcing guidelines in Singapore), so exit plans are compliance artefacts as well as engineering ones.

```
switching cost = re-integration + re-embedding/re-tuning + re-validation + quality delta × volume
exit plan credible only if switching cost and time are measured, not asserted
```

## Worked example (hypothetical)
Hypothetical: a lender's document AI depends on one vendor's proprietary extraction API and embeddings. Vendor announces 40% price rise and model deprecation in 90 days. Because the team had a gateway abstraction, portable evals (2,000 labelled documents) and a quarterly fallback drill, they qualify an alternative in 3 weeks: quality within 0.3 points, migration cost $60k, negotiation leverage restored — vendor moderates the rise. Without preparation, the same announcement forces acceptance or a panicked rebuild under deadline.

## Comparisons & trade-offs
| Mitigation | Protection | Cost | Limit |
|---|---|---|---|
| Gateway abstraction | Swap routing quickly | Platform effort | Deep features still vendor-specific |
| Portable eval sets | Qualify alternatives fast | Labelling upkeep | Evals must stay representative |
| Contractual protections | Price/deprecation notice | Negotiation effort | Vendor may refuse; enforcement slow |
| Multi-provider active-active | Outage resilience | Complexity, dual spend | Quality inconsistency |
| Exit drills | Proves the plan | Engineering time | Only as good as last drill |

## Failure modes & traps
- **Exit plan as document fiction**: written for audit, never tested; first real switch discovers undocumented dependencies.
- **Embedding lock-in**: vector stores built on proprietary embeddings; migration means re-embedding and re-validating retrieval.
- **Fine-tune hostage**: quality depends on vendor-hosted fine-tunes with no export; behaviour cannot be reproduced elsewhere.
- **Silent quality drift**: vendor updates models behind the same name; pin versions and monitor evals.
- **Data gravity**: logs, feedback and documents accumulated vendor-side without export rights or deletion proof.

## Interview follow-ups
**Q: How do you balance deep integration against lock-in?** A: Integrate deeply where capability differentiates, abstract where commodity; price the switching cost explicitly and keep exit credible for critical journeys.
**Q: What contract terms matter most?** A: Data-use prohibition, version pinning and deprecation notice, price-change caps, export and deletion rights, audit rights, exit assistance.
**Q: How often do you test exit?** A: At least annually for critical providers, with measured time, cost and quality delta reported to risk governance.
**Q: Single provider for everything — acceptable?** A: Only with eyes open: concentration risk quantified, failover tested, and commercial protections in place; otherwise diversify critical paths.

## Cheat sheet
- Map dependencies by journey criticality; price switching cost.
- Watch embeddings, fine-tunes and data gravity as lock-in surfaces.
- Abstraction + portable evals + contract terms + exit drills.
- Pin model versions; monitor for silent drift.
- Regulators expect exit strategies for critical providers.

## Metrics and rollout
Maintain a vendor register: criticality, spend, data classes processed, contract protections, last exit-drill date and measured switching cost. Report concentration risk quarterly. Roll out mitigations by criticality — abstraction and evals first for customer-facing journeys, contractual fixes at renewal, drills on a calendar. When incidents or price changes occur, record actual impact against the plan; the gap between planned and real resilience is the metric that improves the next plan.

## Commercial and operational hedges
Diversify deliberately where criticality warrants: dual-provider routing for customer-facing journeys, contractual commitments on support response and incident communication, and financial-health monitoring of smaller vendors. Keep data export formats tested, not merely promised — export a sample quarterly and verify it loads into your environment. For fine-tunes and embeddings, document retraining and re-embedding procedures with time and cost estimates. Exit readiness also strengthens negotiation: vendors price differently when the customer demonstrably can leave. Treat the exit plan as a living operational capability with an owner and a drill calendar, reviewed whenever architecture or contracts change.
