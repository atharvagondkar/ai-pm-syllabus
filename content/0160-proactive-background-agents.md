---
title: proactive/background agents
group: TRACK B — AI Product Management (core to frontier)
order: 160
---

# Proactive/background agents

## Definition
Proactive or background agents work without being prompted in the moment: they run on schedules, watch for events, and initiate contact or action when conditions are met — a daily briefing, a price-drop alert, a draft prepared before a meeting, a stuck process nudged. The defining shift is initiative: the system decides when to speak, which makes relevance, timing and restraint the core product problems.

## Intuition
A reactive assistant is a good employee who answers questions. A proactive agent is a chief of staff who walks in and says "this needs you now, and here is the draft." That is enormously valuable when right and infuriating when wrong: every interruption spends trust. The product is therefore mostly a judgement about when *not* to speak.

## Diagram

```text
Trigger (schedule/event) -> agent checks relevance + permission
  -> expected value of interrupting > cost? --yes--> notify/act
                                             --no---> stay silent, log
```

## How it works / Formal theory
The architecture: triggers (schedule, event stream, threshold crossing), a relevance filter, preparation (gather context, draft the artefact), a delivery decision (interrupt now, batch into a digest, or stay silent), and feedback capture. Each stage needs its own quality bar, because errors multiply: a real event, poorly judged, badly timed, is still a bad interruption.

The governing trade-off is precision versus recall of interruptions. Users forgive a missed low-value alert; they disable a system that cries wolf. In practice, proactive systems should start high-precision and earn recall.

```
value per interruption = P(relevant) x benefit if relevant
                         - interruption cost - trust erosion if wrong
ship only when expected value is clearly positive
```

Controls that make initiative acceptable: explicit subscriptions ("watch this, tell me if X"), quiet hours and channel choice, frequency caps, one-tap feedback ("useful / not now / never this"), and visible reasoning ("because the price fell 12% since Tuesday"). Autonomy should also be tiered: notify, prepare a draft, act within an envelope — each tier opt-in separately. Background action without notification is the highest tier and needs the strongest audit trail.

Evaluation is longitudinal: acceptance rate of suggestions, disable/mute rate, time saved claimed versus measured, and — hardest — the counterfactual of what would have been missed. Short-term click rates reward clickbait interruptions; retention and mute rate tell the truth.

## Worked example
Hypothetical: an agent watches a merchant's settlements and alerts on anomalies. Version one alerts on any day-over-day change over 5%: 22 alerts a week, 3 genuinely useful, mute rate 31% within a month. Version two learns each merchant's weekday seasonality, alerts only on deviations from expected pattern with a prepared explanation and suggested action, caps at 3 alerts a week, and batches low-severity items into a Monday digest: 4 alerts a week, 3 useful, mute rate 4%. Recall of true anomalies barely changed; precision and restraint transformed the product.

There is also a cold-start problem unique to proactive systems: the agent must learn what a user values without spamming them during the learning. The honest solution is explicit preference capture at setup — topics, thresholds, channels, quiet hours — refined by feedback, rather than silent inference from behaviour. Users who configured the watch forgive its occasional misses; users who never asked to be interrupted forgive nothing. Consent, in other words, is not a legal wrapper on proactive design; it is the mechanism that makes the precision problem solvable.

## Comparisons & trade-offs
| Mode | User value | Interruption cost | Trust risk | Fits |
|---|---|---|---|---|
| Immediate alert | High when urgent | High | High if wrong | Fraud, outages, deadlines |
| Digest/batch | Medium | Low | Low | Trends, summaries, FYIs |
| Prepared draft, silent | High, discovered in flow | Near zero | Low | Meetings, replies, reports |
| Autonomous action + report | Highest | Low | Highest | Proven, bounded, reversible |
| Reactive only | On demand | Zero | None | Baseline; misses time-sensitive value |

## Failure modes & traps
- **Crying wolf:** low-precision alerts train users to ignore or disable the system permanently.
- **Trigger without judgement:** firing on raw events instead of relevance to this user, now.
- **No frequency cap or quiet hours:** technically correct alerts at 3 a.m.
- **Opaque initiative:** acting or alerting without showing why; users cannot calibrate trust or correct the system.
- **Feedback ignored:** "not useful" taps that change nothing teach users the controls are decorative.
- **Autonomy creep:** notify quietly becomes act, without fresh consent.
- **Measuring clicks:** optimising interruption copy for engagement instead of outcomes and mute rate.

## Interview follow-ups
**Q: How do you decide an agent may interrupt?**
A: Expected value: probability of relevance times benefit, minus interruption and trust cost. Start high-precision, use subscriptions and caps, and let users tune.

**Q: Alert versus digest versus silent draft?**
A: Urgency and actionability decide: immediate only when delay destroys value; digest for awareness; silent preparation when the artefact will be found in flow.

**Q: Metrics for proactive features?**
A: Suggestion acceptance, mute/disable rate, precision of alerts sampled by humans, retention of the feature at 30/90 days — not click-through.

**Q: How does autonomy tiering work?**
A: Notify, then prepare, then act within an envelope, each separately opted in, with audit and easy demotion. Evidence earns each tier.

**Q: Biggest design mistake?**
A: Treating initiative as a capability demo instead of a trust budget. Every interruption is a withdrawal; the system must deposit more value than it withdraws.

## Cheat sheet
- Initiative shifts the problem to relevance, timing and restraint.
- Precision before recall; crying wolf gets the feature disabled.
- Triggers need a relevance filter and a delivery decision, not raw firing.
- Subscriptions, quiet hours, frequency caps, one-tap feedback.
- Tier autonomy: notify, prepare, act — separately consented.
- Judge by acceptance and mute rate over months, not clicks.
