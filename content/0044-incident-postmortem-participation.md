---
title: incident/postmortem participation
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 44
---
# incident/postmortem participation

> A4. Execution and delivery [P0/L2]

## Definition
An incident is an unplanned disruption or degradation of a service, graded by severity from Sev-1 (critical outage) to Sev-4 (minor). Response assigns roles — incident commander, technical lead, communications lead, scribe — and runs a fixed update cadence until mitigation. A postmortem is the blameless written analysis afterwards: timeline, customer impact, root and contributing causes, detection and response quality, and corrective actions with owners and dates.

## Intuition
During an incident the scarcest resource is coordinated attention. The PM rarely adds value debugging; the value is customer-impact clarity (who is affected, how badly, what workaround exists), stakeholder communication that stops executives interrupting engineers, and product decisions under pressure — disable the feature, extend a deadline, compensate users. Afterwards the PM ensures corrective actions compete fairly in the backlog instead of evaporating once adrenaline fades.

## How it works / Formal theory
Core measures:

```
MTTD = mean time to detect;  MTTR = mean time to restore
Impact = affected users x duration x severity of harm
Error budget: 99.9% monthly SLO allows ~43 minutes downtime;
              one 30-minute Sev-1 burns roughly 70% of the budget
```

Flow: detect, declare severity, assemble roles, mitigate first (rollback, flag off, failover) before root-causing, communicate every 30 minutes for Sev-1, verify recovery in customer metrics, then postmortem within a few business days. Analysis separates trigger, latent conditions (missing alert, untested rollback), and systemic causes (review capacity, launch pressure), using five whys or contributing-factor mapping. Corrective actions are typed — prevent, detect faster, mitigate faster, reduce impact — and detection or mitigation actions often beat prevention on cost-effectiveness. Sev-1 actions commonly gate related launches until complete.

## Diagram

```text
        [Detect + declare incident]
            |
            v
        [Mitigate user impact first]
            |
            v
        [Timeline + root cause]
            |
            v
        [Blameless postmortem]
            |
            v
        [Action items tracked to done]
```

## Worked example
Hypothetical: payment success falls from 92% to 71% at 11:04; an alert fires at 11:09, so MTTD is five minutes. The PM confirms scope — card payments in one region, wallets unaffected — and posts a status update and support macro by 11:15. The incident commander rolls back a retry-logic flag at 11:32 and success recovers by 11:40. The postmortem finds retries amplified a downstream timeout, and the guardrail dashboard averaged across regions, masking the drop initially. Actions: per-region alerting, a retry budget cap, and a one-click rollback runbook, each owned and dated.

## Comparisons & trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| Mitigate first | Restores users fastest | Recurrence if follow-up slips |
| Root-cause first | Fixes properly once | Prolongs customer harm |
| Blameless postmortem | Honest timelines, systemic fixes | Needs discipline to stay blameless |
| Blame-oriented review | Feels accountable | Teaches concealment |
| Actions in normal backlog | Transparent trade-offs | Starved by feature pressure |
| Launch-gating Sev-1 actions | Guaranteed follow-through | Visibly slows roadmap |

## Failure modes & traps
- PM freelancing technical direction, undermining the incident commander and confusing the channel.
- Communication silence, which stakeholders fill with escalation calls that pull engineers off the fix.
- Actions like "be more careful" — unowned, unmeasurable, guaranteed to recur.
- Severity inflated or deflated politically, corrupting error-budget accounting.
- Declaring resolution at mitigation without verifying recovery in customer-facing metrics.

## Interview follow-ups
**Q1. Your role in a Sev-1?** Impact assessment, communications cadence, support enablement, product trade-offs; not directing the technical fix.
**Q2. Prioritising postmortem actions against features?** Risk reduction per effort, Sev-1 actions time-boxed; exhausted error budget means reliability wins by policy.
**Q3. Executives demand root cause in 20 minutes?** Give impact, mitigation status, next update time, and a postmortem date rather than speculating.
**Q4. The same incident recurs. What failed?** Usually action follow-through or detection coverage, not knowledge; audit both.
**Q5. When do you compensate users?** Pre-agreed policy by harm type — failed payments, wrongful fees, data loss — applied consistently.

## Signals & measurement
Judge incident practice by trends, not single events: incident count by severity per quarter, MTTD and MTTR medians, percentage detected by monitoring versus customer reports, repeat-incident rate, and postmortem action completion within deadline. A rising share detected by customers means observability investment is overdue, whatever feature pressure says. Review error-budget consumption monthly with engineering leadership and agree in advance what happens at 50% and 100% burn — typically reliability work displaces features — so the decision is policy, not an argument during exhaustion. Publish a short internal incident summary each month; transparency normalises reporting and prevents the quiet under-declaration that makes metrics look calm while customers suffer.

## PM practice notes
Prepare before incidents: severity definitions, communication templates, status-page access, support macros for the top failure modes, and a list of product levers (flags, throttles, maintenance modes) with who may pull them. Shadow on-call occasionally to learn detection reality. Track themes quarterly — repeat causes by service, MTTD and MTTR trends, action completion rate — and bring that data to roadmap planning so reliability is argued with numbers. Thank responders visibly; incident load is uneven and burnout is itself a reliability risk.

## Scenario drill
During a Sev-1, a senior leader joins the bridge demanding a root cause. The PM gives impact, mitigation status, and the next update time, then moves detailed speculation offline. Protecting responders' attention is a product decision with customer consequences measured in minutes of outage.

## Cheat sheet
- Roles: commander decides, technical lead fixes, comms updates, scribe records.
- Mitigate first, root-cause second; Sev-1 updates every 30 minutes.
- MTTD, MTTR, and error-budget burn quantify response quality.
- Postmortem: timeline, impact, contributing factors, owned dated actions.
- PM owns impact, communication, and follow-through.
