---
title: AI governance operating models (policies, risk tiers, approval workflows, model inventory)
group: TRACK B — AI Product Management (core to frontier)
order: 221
---
# AI governance operating models (policies, risk tiers, approval workflows, model inventory)

> B10. Responsible AI, safety, security, privacy, governance [P0/L2]

## Definition
An AI governance operating model is how an organisation makes and enforces AI decisions: policies, risk tiers, approval workflows, model and use-case inventory, roles and committees, monitoring and incident processes. It converts principles into repeatable practice so that hundreds of AI decisions are consistent, auditable and proportional to risk.

## Intuition
Principles without an operating model are posters. The operating model answers practical questions: who may approve a customer-facing agent, what evidence a high-risk model needs, how exceptions are granted, and who is paged when AI misbehaves. Done well, governance accelerates safe work by making the path clear; done badly, it is a queue where innovation waits and shadow AI flourishes.

## Diagram

```text
AI use-case intake -> risk tier -> approval workflow -> model inventory
  -> monitoring + periodic review; policy enables speed, not just gates
```

## How it works / Formal theory
Components. **Policy**: acceptable use, data rules, autonomy limits, prohibited applications — short, specific, versioned. **Risk tiering**: classify use cases by impact, autonomy, data sensitivity and customer exposure; tier determines approval depth. **Inventory**: registry of models, agents, vendors and use cases with owners and tiers — the foundation everything else references. **Approval workflows**: stage gates from idea to production with evidence requirements per tier: evals, fairness and security testing, privacy review, oversight design, monitoring plan. **Roles**: accountable executive, AI product owners, model risk, privacy, security, legal, and a governance committee for high-tier decisions and exceptions. **Monitoring and incidents**: performance, drift, fairness and harm indicators; incident classification, response and learning loops. **Enablement**: pre-approved patterns, templates, platform guardrails and training so compliance is the easy path. Proportionality is the design principle: lightweight for internal productivity tools, rigorous for autonomous customer decisions. Measure governance by cycle time and incident outcomes, not document volume.

```
governance quality = risk caught early × delivery speed preserved
maximising only one term produces either recklessness or shadow AI
```

## Worked example (hypothetical)
Hypothetical: a regional bank replaces ad-hoc AI approvals — average 11 weeks, inconsistent evidence — with a tiered model. Tier 1 internal tools: self-service with guardrails, 2-day registration. Tier 2 customer-facing assistance: product, privacy and security review with eval evidence, target 3 weeks. Tier 3 autonomous decisions: committee approval, independent validation, enhanced monitoring. Inventory grows from 30 known systems to 120 registered, including shadow tools brought into the open. Hypothetical result: median approval time falls, audit findings fall, and two high-risk proposals are reshaped early instead of blocked late.

## Comparisons & trade-offs
| Model | Consistency | Speed | Failure mode |
|---|---|---|---|
| Central committee approves all | High | Slow | Bottleneck, shadow AI |
| Tiered with pre-approved patterns | High where it matters | Fast for low risk | Tier misclassification |
| Fully federated | Low | Fast | Inconsistent risk, audit gaps |
| Principles only | Low | Fast | Poster governance |

## Failure modes & traps
- **Governance theatre**: policies and committees with no evidence standards or enforcement.
- **Tier inflation or deflation**: everything high-risk (paralysis) or everything low-risk (exposure).
- **Inventory decay**: registry accurate at launch, stale within a year; tie registration to deployment pipelines.
- **Exception permanence**: temporary waivers never revisited.
- **No enablement**: rules without templates, patterns or platform support; teams route around.

## Interview follow-ups
**Q: How do you design AI governance that doesn't kill speed?** A: Tier by risk, pre-approve common patterns, automate evidence collection, and measure cycle time as a governance KPI.
**Q: What belongs in the AI inventory?** A: Models, agents, vendors and use cases with owner, tier, data classes, autonomy level and monitoring status.
**Q: Who approves high-risk AI?** A: A cross-functional committee with risk, privacy, security, legal and business accountability, on documented evidence.
**Q: How do you handle shadow AI?** A: Amnesty plus registration, guardrailed alternatives that meet the underlying need, and pipeline controls for production.

## Cheat sheet
- Policy, tiering, inventory, approvals, roles, monitoring, enablement.
- Proportionality: light for internal tools, rigorous for autonomous decisions.
- Inventory tied to deployment, or it decays.
- Pre-approved patterns make compliance the easy path.
- Measure cycle time and incidents, not document count.

## Metrics and rollout
Track approval cycle time by tier, inventory completeness, exception ageing, monitoring breaches and incident rates. Roll out governance with the platform: guardrails, templates and registration embedded in delivery pipelines. Review tiering criteria after incidents and regulatory change. Report governance health to executives as risk caught early and speed preserved — the two numbers that keep the model balanced.

## Governance maturity path
Start with inventory, tiering and approval basics for high-risk uses; add pre-approved patterns, automated evidence and monitoring integration as volume grows; mature toward continuous assurance where evals, fairness and security signals feed governance dashboards automatically. Avoid importing a heavyweight framework wholesale before the organisation has the use-case volume to need it — proportionality applies to governance itself. Benchmark against peers and regulatory expectations annually. The goal is a system where doing the safe thing is also the fastest legitimate path, and where governance data improves product decisions rather than merely recording them.

Exceptions deserve special discipline: time-boxed, risk-accepted by a named owner, visible in the inventory, and reviewed before expiry. An exception register that only grows signals either unrealistic policy or uncontrolled risk; either way governance should act. Report exception ageing alongside approval cycle time so speed is never bought with silent permanent waivers.
