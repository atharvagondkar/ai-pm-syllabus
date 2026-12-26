---
title: Quality & cost SLOs, alerting and incident response for AI features
group: Latest — Dec 2026 update
order: 383
---
# Quality & cost SLOs, alerting and incident response for AI features

> L10. Telemetry & observability for PMs (2026)

## Definition
Quality and cost SLOs are explicit service-level objectives for AI features beyond uptime: task success rate, groundedness or safety failure ceilings, latency percentiles, and cost per task bounds, each with a measurement window, an error budget, and alerting tied to budget burn. Incident response for AI features adds playbooks for quality collapses and cost spikes — kill switches, model or prompt rollback, traffic shedding, and customer communication — rehearsed before they are needed.

## Intuition
Traditional SLOs ask "is it up and fast?" AI features can be up, fast, and confidently wrong, or up, fast, and bankrupting you through a retry loop. Quality and cost SLOs extend the definition of "working" to "working correctly at a sustainable price".

## Diagram

```text
SLOs: task success, safety ceiling, p95 latency, cost/task
        |  error budget + burn-rate alerts
        v
incident playbook: kill switch, rollback, comms, postmortem
```

## How it works / Formal theory
Choose SLIs (indicators) users actually feel: task success from sampled scoring or outcome joins, critical-failure rate (safety/policy breaches — often a zero-tolerance SLI), p95 end-to-end latency, and cost per successful task. Set SLO targets by harm: a drafting assistant tolerates 85% success; an autonomous payments agent needs far higher plus zero unauthorised actions. Error budgets convert targets into operational tempo:

```
error budget = (1 − SLO) × window volume        # e.g. 90% SLO, 100k tasks/mo → 10k failures
burn rate    = observed failure rate / (1 − SLO)  # burn 2× exhausts budget in half the window
alert: page on fast burn (e.g. 14× over 1h), ticket on slow burn (2× over 3d)
```

Multi-window burn alerts separate incidents from noise. Cost SLOs mirror this: alert when cost per task or spend rate exceeds budget multiples, with automatic guardrails — per-user token caps, loop/step limits, circuit breakers that degrade to a cheaper model or queue rather than failing open. Incident playbooks are AI-specific: quality collapse (roll back prompt/model/index version, enable human review, banner users), cost spike (identify abusive or looping traffic, tighten caps, shed low-tier load), safety breach (kill switch for the tool or feature, preserve traces for investigation, notify affected customers per policy). Every incident ends with traces promoted to the regression suite and SLO/threshold review. The PM owns target levels and the customer-facing trade-offs; engineering owns measurement and response mechanics; both rehearse with game days using injected failures.

## Worked example
Hypothetical: a support agent runs at 91% task success against a 90% SLO, cost per successful task $0.42 against a $0.50 ceiling. A provider model update (detected via version attribution) drops success to 84% within two hours — burn rate roughly (16% failures)/(10% budget) = 1.6× sustained, with the 1-hour window burning far faster, paging the on-call. Playbook: pin back to the previous model version, success recovers to 90.5%, and the new model version enters offline evaluation before any re-adoption. Separately, a cost alert fires when one tenant's looping integration burns $900 in a day; per-tenant caps and a step limit contain it, and the tenant gets a usage report rather than a surprise bill. Both events consume error budget visibly, informing the next release's risk appetite.

## Comparisons & trade-offs
| SLO type | Protects | Measurement challenge |
|---|---|---|
| Availability/latency | Responsiveness | Easy; misses wrong-but-fast |
| Task success quality | User outcomes | Needs sampled scoring/outcome joins; lag |
| Critical-failure ceiling | Safety, trust, compliance | Rare events; needs complete capture |
| Cost per successful task | Margin | Needs full attribution + outcome join |
| Freshness (index/data age) | Answer currency | Often forgotten until stale answers surface |

## Failure modes & traps
- **Uptime-only SLOs:** green dashboards while quality collapses; AI incidents are usually correctness or cost events.
- **Unmeasurable targets:** 99.9% quality with a 200-item weekly sample cannot be verified; match targets to measurement precision.
- **Alerts without playbooks:** paging someone who has no kill switch, rollback path, or authority to degrade the feature.
- **Budget-free cost monitoring:** noticing the bill at month-end; spend-rate alerts with automatic caps act in minutes.
- **Silent degradation:** falling back to a weaker model during incidents without user or support visibility.

SLOs also shape roadmap negotiation: when error budget is healthy, the team can afford riskier launches; when it is exhausted, reliability work outranks features by pre-agreed policy rather than by argument. Communicating budget status to stakeholders in plain language — how much failure headroom remains this month and what it buys — turns abstract reliability into a shared planning resource. Review targets after incidents and after major traffic changes, because an SLO set for last year's scale and user mix silently stops representing current harm.

## Interview follow-ups
**Q: Define SLOs for an AI support agent.** A: Task success ≥90% monthly from sampled scoring plus outcome joins, zero unauthorised actions, p95 latency under a stated bound, cost per resolution ceiling, burn-rate alerts, and rollback/kill-switch playbooks.
**Q: Quality SLO is burning but a big launch is due. Call?** A: Error budget policy decides: exhausted budget pauses risky launches until quality recovers; that is the point of pre-committing.
**Q: Cost spiked 5× overnight. Response?** A: Slice by tenant/feature/version, check loops and retries, enforce caps and circuit breakers, then fix root cause; communicate with affected customers proactively.
**Q: How do you alert on rare safety failures?** A: Complete capture of critical classes with immediate alerting on any occurrence; rate-based burn logic suits common failures, not zero-tolerance ones.
**Q: Who owns AI incident response?** A: Named on-call with PM partnership for customer trade-offs, rehearsed playbooks, and authority to roll back or disable without escalation delay.

## Cheat sheet
- SLIs: task success, critical-failure ceiling, p95 latency, cost per successful task.
- Error budget + multi-window burn-rate alerts (page fast burn, ticket slow).
- Playbooks: version rollback, kill switch, caps/circuit breakers, customer comms.
- Match SLO targets to measurement precision; sample sizes bound verifiable quality.
- Every incident feeds the regression suite and an SLO review.
