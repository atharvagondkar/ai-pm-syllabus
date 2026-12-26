---
title: incident response for AI failures
group: TRACK B — AI Product Management (core to frontier)
order: 222
---
# incident response for AI failures

> B10. Responsible AI, safety, security, privacy, governance [P0/L2]

## Definition
Incident response for AI failures is the prepared capability to detect, contain, communicate, remediate and learn from AI-specific incidents: wrong outputs at scale, biased decisions, data leakage, agent misbehaviour, provider outages and safety failures. It extends classic incident management with AI-specific detection, rollback of models and prompts, and customer redress.

## Intuition
AI incidents differ from ordinary outages: the system can be up, fast and confidently wrong. Detection may come from customers or social media rather than alarms. Response must therefore include quality monitoring, the ability to degrade or disable AI behaviour quickly, and remediation for people already affected — not only fixing the system going forward.

## Diagram

```text
Detect (monitoring/complaints) -> contain (disable/rollback)
  -> assess harm -> remediate customers -> root-cause -> prevent
```

## How it works / Formal theory
Prepare before incidents: **detection** — quality monitors, drift and fairness alerts, complaint-theme tracking, provider status, anomaly detection on override and escalation rates; **severity levels** defined by customer harm, scale, regulatory exposure and reversibility; **containment levers** — feature flags to disable or degrade AI, model/prompt rollback, routing to human queues, rate limits, kill switches for agents; **roles** — incident commander, product, engineering, risk/compliance, communications, customer operations; **communication templates** for customers, partners and regulators, pre-approved in structure. During: declare early, contain first (stop the harm), preserve evidence (logs, model and prompt versions, affected population), assess scope from audit records, remediate affected customers proactively — corrections, refunds, reversed decisions — and meet regulatory notification duties. After: blameless postmortem with root cause across data, model, prompt, retrieval, guardrails and process; corrective actions tracked to closure; eval sets updated with incident cases so regression is tested. Game-day exercises rehearse AI scenarios, including the confidently-wrong-at-scale case.

```
AI incident severity = harm per customer × customers affected × duration undetected
detection speed is a severity multiplier — invest in quality monitoring
```

## Worked example (hypothetical)
Hypothetical: a model update causes an assistant to quote outdated fees to 40,000 customers over 6 hours. Detection: complaint-theme alert plus sampled-output quality monitor flag fee mismatches. Containment: feature flag reverts to previous model and prompt within 25 minutes; fee answers temporarily served from pricing engine only. Scope: audit logs identify affected sessions and quoted figures. Remediation: proactive messages, automatic refunds of differences, regulator notification assessment. Postmortem: stale cache plus missing eval slice for fee changes; both fixed, incident cases added to regression suite. Total customer harm contained to small refunds instead of an ombudsman wave.

## Comparisons & trade-offs
| Incident type | Detection | Containment | Remediation |
|---|---|---|---|
| Wrong outputs at scale | Quality monitors, complaints | Rollback, degrade, disable | Corrections, refunds, reversed decisions |
| Bias discovered | Fairness monitoring, audit | Pause decisions, human review | Re-decide affected cases, redress |
| Data leakage | Security alerts, reports | Revoke access, kill agent | Notification, regulator duties |
| Provider outage | Health checks | Failover, queue, manual path | Service credits, backlog clearance |
| Agent misbehaviour | Tool-call anomalies | Kill switch, privilege revoke | Undo actions, customer contact |

## Failure modes & traps
- **Uptime-only monitoring**: system green while outputs are wrong; quality signals must page.
- **No kill switch**: team debates while harm scales; containment levers must be pre-built and authorised.
- **Evidence destruction**: logs rotated or versions overwritten before investigation.
- **Silent fixes**: correcting the system without remediating affected customers; regulators and trust both suffer.
- **Postmortem without eval updates**: same failure recurs next model release.

## Interview follow-ups
**Q: AI is confidently wrong at scale. First hour?** A: Declare incident, contain via rollback or disable, preserve evidence, scope affected customers from logs, start communications and remediation planning.
**Q: How do you detect AI incidents?** A: Quality and fairness monitors, complaint themes, override/escalation anomalies, sampled human review — not uptime alone.
**Q: Who communicates with customers and regulators?** A: Pre-assigned owners with templates; proactive, specific communication beats waiting for discovery.
**Q: What makes AI postmortems different?** A: Root cause spans data, model, prompt, retrieval and guardrails; corrective actions include new eval cases and monitoring thresholds.

## Cheat sheet
- Detect quality failures, not only outages.
- Pre-build containment: flags, rollback, kill switches, human routing.
- Preserve evidence; scope affected customers from audit logs.
- Remediate people, not only systems: corrections, refunds, reversals.
- Incident cases enter regression evals permanently.

## Metrics and rollout
Track time-to-detect, time-to-contain, affected-customer count, remediation completion and repeat-incident rate. Roll out readiness through game days covering wrong-at-scale, leakage and provider-outage scenarios, with communications and compliance at the table. Maintain runbooks per AI feature with containment levers and owners. Review incident metrics in governance forums; a falling time-to-detect is evidence that monitoring investment works.

## Readiness as a launch requirement
No consequential AI feature should launch without a named incident owner, containment levers tested in production-like conditions, monitoring that can detect quality failure, and customer remediation paths agreed with operations and compliance. Include AI scenarios in organisational crisis exercises, not only engineering game days, so communications, legal and executive decision-making are rehearsed. Maintain a severity matrix with notification duties per jurisdiction and sector. After every incident, update runbooks, evals and monitoring, and verify corrective actions closed. Readiness is perishable: rehearse on a calendar, especially after major model or autonomy changes.

Customer remediation should be budgeted and authorised in advance — refund authority, decision-reversal process, communication templates — so incident teams are not negotiating approvals while harm continues. Speed of redress is part of incident severity in regulators' and customers' eyes, and pre-authorisation is what makes speed possible.
