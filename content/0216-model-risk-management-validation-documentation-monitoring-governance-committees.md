---
title: model risk management (validation, documentation, monitoring, governance committees)
group: TRACK B — AI Product Management (core to frontier)
order: 216
---
# model risk management (validation, documentation, monitoring, governance committees)

> B10. Responsible AI, safety, security, privacy, governance [P0/L2]

## Definition
Model risk management (MRM) is the governance discipline for models whose errors can cause financial, regulatory or customer harm: inventory, risk tiering, independent validation, documentation, monitoring, change control and committee oversight. Originating in banking regulation (US Federal Reserve/OCC SR 11-7 was the canonical reference; it was superseded by revised interagency guidance, SR 26-2, in April 2026 — check current scope, which is risk-based and most relevant to larger banking organisations), its principles are widely adapted to ML and GenAI systems even where a specific guidance's formal scope differs.

## Intuition
A model in production is a standing decision-maker. MRM treats it with the seriousness of any standing authority: know what models exist, what they decide, how they were validated, how they are performing, and who can retire them. The alternative — models scattered across teams, undocumented and unmonitored — guarantees that the first serious failure is also a surprise about what was even running.

## Diagram

```text
Model inventory -> risk tier -> independent validation -> approval
  -> monitoring + change control -> retire/replace (governance loop)
```

## How it works / Formal theory
Core components. **Inventory**: every model, including vendor and GenAI components, with owner, purpose, tier and dependencies. **Risk tiering**: by materiality — decision impact, volume, autonomy, customer harm potential; tier drives validation depth. **Validation**: independent challenge of conceptual soundness, data quality, performance, fairness, stability and implementation; validators must be independent of developers. For GenAI, validation extends to prompts, retrieval, guardrails and eval design. **Documentation**: model cards and development records sufficient for a competent third party to understand purpose, limitations and appropriate use. **Monitoring**: performance, drift, fairness and incident metrics with thresholds and escalation. **Change control**: material changes re-validated; version pinning for vendor models. **Governance**: committee oversight, approval for high-tier models, periodic review and retirement criteria. Effective challenge is the cultural core: validators empowered to say no, with findings tracked to closure.

```
model risk ≈ decision materiality × error probability × exposure
tiering allocates validation effort where the product of these is largest
```

## Worked example (hypothetical)
Hypothetical: a bank inventories AI use and finds 47 models, 11 undocumented, including a vendor GenAI summariser feeding credit memos — tiered high because it influences lending. Validation finds summaries occasionally omit covenant breaches; mitigations: source highlighting, mandatory checklist fields, analyst attestation, monitoring of omission rate on sampled memos. The model stays in production with controls instead of being banned or blindly trusted. Inventory plus tiering converted an unknown exposure into a managed one.

## Comparisons & trade-offs
| Element | Light-touch (low tier) | Full MRM (high tier) |
|---|---|---|
| Validation | Developer testing, peer review | Independent validation, effective challenge |
| Documentation | Model card | Full development and validation record |
| Monitoring | Basic performance | Drift, fairness, thresholds, escalation |
| Approval | Team lead | Governance committee |
| Change control | Versioned releases | Re-validation on material change |

## Failure modes & traps
- **Shadow models**: vendor features and team-built tools outside inventory; discovery must be continuous.
- **Validation as paperwork**: documents produced, challenge absent; findings never block launch.
- **GenAI exceptionalism**: claiming LLM features are not models and exempting them from governance.
- **Monitoring without thresholds**: dashboards watched by nobody, no escalation path.
- **Vendor opacity**: accepting "trust us" for third-party models in high-tier decisions; require evidence or compensating controls.

## Interview follow-ups
**Q: What does MRM add beyond good ML engineering?** A: Independence, inventory, tiering, documentation and committee accountability — organisational controls that survive team changes and satisfy regulators.
**Q: How do you validate a GenAI feature?** A: Evaluate the system: data and retrieval, prompts, guardrails, eval-set quality, failure modes, fairness and monitoring; challenge assumptions independently.
**Q: A vendor won't disclose model details. Options?** A: Compensating controls: your own evals, output monitoring, contractual protections, lower autonomy, or a different vendor for high-tier use.
**Q: How do you keep MRM from blocking innovation?** A: Tier proportionally, pre-approved patterns for common low-risk uses, and validation engaged early rather than as a final gate.

## Cheat sheet
- Inventory everything, including vendor GenAI; tier by materiality.
- Independent validation with effective challenge for high tiers.
- Documentation a third party could reconstruct decisions from.
- Monitoring with thresholds and escalation, not just dashboards.
- SR 11-7 lineage, superseded in the US by SR 26-2 (2026); do not assume GenAI is exempt from governance — check the current guidance's scope.

## Metrics and rollout
Track inventory completeness, validation findings ageing, overdue periodic reviews, monitoring breaches and time-to-approval by tier. Roll out by discovering and tiering existing models first — amnesty for shadow models — then enforce gates for new high-tier deployments. Provide templates and pre-approved patterns so compliance is the easy path. Report model-risk posture to governance committees with the same cadence as credit and operational risk.

## MRM for GenAI and agents
Generative and agentic systems stretch classic MRM: behaviour depends on prompts, retrieval corpora, tools and guardrails as much as model weights, and vendor models change frequently. Validation must therefore cover the whole system and its change cadence, with eval suites as the measurable core. Agent autonomy raises tiering questions — a model that acts needs stronger validation than one that advises. Inventory must capture agents and their tool permissions, not only models. Regulators are extending expectations in this direction; organisations that adapt MRM to GenAI early will validate faster than those bolting it on after findings.

Effective challenge needs organisational protection: validators report outside the delivery line, findings carry severity and due dates, and overdue high-severity findings escalate to committee. Track challenge outcomes — models reshaped, launches delayed, controls added — as evidence the system works. An MRM function that never changes a decision is documentation, not risk management.

## Sources

- Federal Reserve SR 26-2, Revised Guidance on Model Risk Management (17 April 2026, supersedes SR 11-7): https://www.federalreserve.gov/supervisionreg/srletters/SR2602.pdf
