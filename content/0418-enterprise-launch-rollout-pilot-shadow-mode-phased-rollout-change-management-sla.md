---
title: Enterprise launch & rollout: pilot, shadow mode, phased rollout, change management, SLA/support tiers
group: Latest — Dec 2026 update
order: 418
---
# Enterprise launch & rollout: pilot, shadow mode, phased rollout, change management, SLA/support tiers

## Definition

Enterprise launch and rollout is the staged introduction of an AI system into a large organisation: a pilot with a bounded cohort, shadow mode where the system runs against real inputs without affecting decisions, phased rollout expanding by team, region or use case behind quality gates, plus the change management — training, communications, workflow redesign — and SLA/support tiers that make adoption stick. Unlike a consumer launch, success is not downloads but sustained usage inside governed processes, with support obligations priced by criticality.

## Intuition

Rolling an agent out to ten thousand regulated-industry users resembles changing the engine of a plane in flight: the old process must keep working while the new one proves itself. Shadow mode is the wind tunnel — real inputs, no consequences — letting you compare agent output with human decisions before anyone depends on it. Each expansion cohort is a bet sized to the evidence: pilot proves quality, early cohorts prove adoption and support load, later cohorts prove the economics. Skipping stages does not save time; it moves discovery of failures to the largest possible audience.

## Diagram

```text
pilot (bounded cohort) --> shadow mode --> phased rollout
        |  quality gates at each stage      |
        +---- change management, SLA, support tiers ----+
```

## How it works / Formal theory

Design gates before launch. Pilot: named cohort, success metrics, eval thresholds, feedback channel, exit criteria. Shadow mode: agent processes live inputs, outputs compared with incumbent decisions, disagreements sampled and labelled; this yields realistic quality data without user risk. Phased rollout: expand by cohort with quality, adoption and support gates between waves; each wave gets training, champions and updated workflow guidance. SLA tiers define uptime, response times, quality monitoring and escalation by criticality — a customer-facing agent and an internal summariser should not carry the same support price.

```
shadow_agreement_rate = agent_outputs_matching_human_decision / compared_outputs
pilot_conversion      = pilots_reaching_production / pilots_started
adoption_by_cohort    = weekly_active_users / eligible_users   (per wave)
support_cost_per_account = support_hours x loaded_rate / active_accounts
```

Quality gates should include eval pass rate on fresh samples, escalation rate, complaint or override rate, and latency. Rollback criteria and a kill switch are agreed with the customer before wave one, not improvised during an incident.

## Worked example (hypothetical)

Hypothetical: an insurer rolls a claims-triage agent to 10,000 staff. Shadow mode runs four weeks on live claims: agreement with human triage is 91%, and disagreement analysis shows the agent is actually right in a third of mismatches, refining the baseline. Pilot wave of 300 users hits 68% weekly adoption after role-based training; support tickets average 0.4 per user in week one, falling to 0.1 by week four. Suppose each wave doubles cohort size and gates require eval pass rate above 90% and adoption above 55%. Two waves pass, one region pauses when document quality drops adoption to 41%, and targeted scanning fixes precede resumption — a controlled delay instead of an organisation-wide credibility loss.

Communications deserve the same staging as technology: announce why the change is happening, what happens to existing roles, where humans remain accountable, and how feedback changes the system. Silence fills with rumour, usually that the agent is a headcount programme, and adoption data then measures fear rather than usefulness. Each wave should publish its gate results to the next cohort; visible evidence from peers persuades more effectively than vendor claims or executive mandates.

## Comparisons & trade-offs

| Stage | Purpose | Gate to proceed |
| --- | --- | --- |
| Shadow mode | Real-input quality evidence, zero user risk | Agreement/eval rate, disagreement analysis |
| Pilot cohort | Adoption, workflow fit, support load | Adoption, satisfaction, eval pass rate |
| Phased waves | Scale with contained blast radius | Quality + adoption + support gates per wave |
| General availability | Full eligible population | SLA attainment, steady-state support cost |
| Optimisation | Expand use cases, raise autonomy | Outcome delta vs baseline |

## Failure modes & traps

- **Big-bang launch:** all users at once, failures discovered at maximum scale with no rollback credibility.
- **Pilot with enthusiasts only:** adoption and quality estimates that collapse on the general population.
- **Training as a PDF:** no role-based practice, champions or workflow redesign; users revert to old habits.
- **SLA overpromise:** consumer-style uptime promises without quality monitoring or staffed escalation behind them.
- **No shadow baseline:** claiming improvement without measured comparison to the incumbent human process.

## Interview follow-ups

**Q: Roll out an agent to 10,000 regulated-industry users.** A: Shadow mode for quality evidence, pilot cohort for adoption, gated waves by region/team, role-based training and champions, SLA tiers by criticality, pre-agreed rollback and kill switch.

**Q: Pilot quality is high but adoption is low — next move?** A: Diagnose workflow fit, trust and incentives with non-users; fix integration points and training before expanding; quality without usage creates no value.

**Q: How do you price support tiers?** A: By criticality, response time, quality-monitoring depth and escalation staffing, using support cost per account from pilot data.

**Q: When do you pause a rollout?** A: When a gate fails — eval, adoption or support load — pause expansion, fix the cause in the current cohort, and resume only on evidence.

## Cheat sheet

- Stages: shadow → pilot → gated waves → GA → optimisation.
- Shadow mode gives real-input quality data with zero user risk.
- Gates: eval pass rate, adoption by cohort, support load, SLA attainment.
- Change management — training, champions, workflow redesign — is part of the launch, not garnish.
- Rollback criteria and kill switch agreed before wave one.
