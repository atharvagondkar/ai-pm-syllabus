---
title: launch go/no-go thresholds and rollback triggers
group: TRACK B — AI Product Management (core to frontier)
order: 181
---

# Launch go/no-go thresholds and rollback triggers

## Definition
Launch thresholds are pre-agreed, measurable criteria an AI system must meet to ship or expand: quality by slice, harm limits, latency and cost ceilings, operational readiness. Rollback triggers are the pre-agreed conditions under which a launched system is reverted, throttled or paused, with named authority and a rehearsed mechanism. Both convert launch from an argument into a decision procedure.

## Intuition
Aviation does not debate at the end of the runway whether the weather feels acceptable; minima are published in advance, and below them you do not take off, whoever is waiting. Rollback triggers are the same discipline after takeoff: defined conditions for returning to the airport, decided calmly on the ground. AI launches need minima because demo enthusiasm and deadline pressure are exactly the weather that bends judgement.

## Diagram

```text
Eval + shadow results -> go/no-go: quality per critical slice?
  zero severe failures? latency/cost within ceilings? rollback ready?
  all yes -> launch;  any no -> fix list, not launch-and-hope
```

## How it works / Formal theory
Thresholds span four families. Quality: headline and per-slice scores on golden sets, with sample sizes adequate to resolve the threshold. Harm: zero-tolerance categories (safety, compliance, privacy) plus harm-weighted failure ceilings. Performance: latency percentiles and cost per successful task under realistic load. Readiness: monitoring, alerting, rollback rehearsed, support briefed, incident owner named.

Set thresholds from stakes and alternatives, not aspiration. The relevant comparison is the status quo — human process, previous model, no feature — including its error rate, which is rarely zero.

```
go if: quality >= threshold per critical slice
       AND zero severity-5 failures in eval + shadow
       AND p95 latency and cost/task within ceilings
       AND rollback rehearsed, monitoring live, owner named
no-go is a decision with a fix list, not a verdict on the team
```

Rollback triggers mirror thresholds in production terms: harm signal, sustained quality or success drop versus control, cost or latency breach, error-rate spike. Each trigger names the metric, window, threshold, action (full rollback, throttle to previous version, disable feature flag) and who may pull it without escalation. Speed matters: a trigger that requires a meeting is a suggestion. Partial rollback options — by segment, region or feature — should exist where blast radius can be contained more precisely.

Decisions and overrides are recorded: who approved launch against which numbers, who overrode a trigger and why. This record is what makes the next launch smarter and audits survivable.

## Worked example
Hypothetical: launching an AI triage assistant for insurance claims. Thresholds: routing accuracy at least 92% overall and 88% in each language slice, zero missed fraud-flag cases in eval, p95 latency under 3 seconds, cost per claim below the manual baseline. Eval: 93% overall, one language at 86% — no-go for that slice, go for others with the weak slice routed to humans. Two weeks later the slice clears 89% after corpus work and launches. In production, a rollback trigger on escalation-rate spike fires during a storm-related surge; investigation shows genuine volume change, not quality failure, and the trigger is refined with volume normalisation. The system of thresholds caught a real gap, permitted a partial launch, and improved itself — each outcome better than a binary ship/delay argument.

## Comparisons & trade-offs
| Decision style | Speed | Risk | Learning | Fits |
|---|---|---|---|---|
| Pre-agreed thresholds + triggers | Fast when green | Bounded | Recorded, cumulative | Consequential launches |
| Stakeholder judgement on demo | Fast | Unbounded tail | Anecdotal | Prototypes only |
| Zero-risk absolutism | Never ships | Opportunity cost | None | Nothing; status quo has risks too |
| Ship and monitor vaguely | Fast | Incidents as discovery | Expensive | Low-stakes, reversible only |

## Failure modes & traps
- **Thresholds set after seeing results:** minima negotiated to fit the weather; the procedure becomes theatre.
- **Headline-only thresholds:** slice failures launch inside a passing average.
- **No zero-tolerance category:** severity-5 harm averaged against tone improvements.
- **Rollback unrehearsed or unauthorised:** trigger fires, mechanism fails or nobody dares pull it.
- **Status quo assumed perfect:** AI held to 100% against a human process at 91%.
- **Overrides unrecorded:** the organisation relearns the same lesson at full price.

## Interview follow-ups
**Q: How do you set launch thresholds?**
A: From stakes and the status-quo baseline: quality per critical slice, zero-tolerance harm categories, latency and cost ceilings, readiness checks — agreed before results are seen.

**Q: Quality passes overall, one slice fails. Ship?**
A: Partial launch excluding or human-routing the failing slice, with a fix plan and re-test. Binary thinking wastes both safety and speed.

**Q: What makes a rollback trigger real?**
A: Named metric, window, threshold, action and authorised puller, with the mechanism rehearsed. Anything requiring a meeting is a suggestion.

**Q: Stakeholder pushes to ship below threshold. Response?**
A: Show the numbers against pre-agreed minima, name the specific risk and its owner, offer partial launch or a dated fix path. If overridden, record who accepted the risk.

**Q: Thresholds versus canary gates?**
A: Launch thresholds govern initial exposure; canary gates govern expansion. Same discipline, applied at each stage of exposure.

## Cheat sheet
- Minima agreed before results; below them, no takeoff.
- Thresholds: quality per slice, harm zero-tolerance, latency, cost, readiness.
- Compare against the real status quo, not perfection.
- Partial launch beats binary ship/delay when one slice fails.
- Rollback triggers: metric, window, threshold, action, authorised puller, rehearsed.
- Record decisions and overrides; audits and learning both need it.
