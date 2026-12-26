---
title: Proactive agents and ambient AI
group: Latest — Dec 2026 update
order: 300
---
# Proactive agents and ambient AI

> L1. Agentic products & harness era (2026)

## Definition

A proactive agent initiates contact or action without being asked in the moment: it watches triggers — calendar changes, price moves, deadlines, sensor or account events — and decides whether to notify, prepare work, or act. Ambient AI is the broader posture: assistance woven into background context rather than a chat window the user must open. The defining product problems are consent (what may it watch and do), timing (when is an interruption worth it), notification fatigue, and trust calibration through transparent opt-out and undo.

## Intuition

A reactive assistant is judged on answer quality; a proactive one is judged on judgement — mostly on the messages it chose not to send. Every unsolicited ping spends trust; a useful one earns it back with interest. Think of a good chief of staff: they interrupt rarely, batch the rest into a briefing, explain why now, and never book the flight without a standing rule. The design centre is therefore the interruption policy, not the generation quality.

## Diagram

```text
signals (calendar, inbox, sensors, deadlines)
        |
        v
trigger rules --> agent prepares action --> notify / ask / act
                                              (by autonomy level)
```

## How it works / Formal theory

The system has four parts: triggers (event streams, schedules, thresholds), a relevance model (is this important to this user now), a policy layer (consent scope, quiet hours, frequency caps, action authority), and delivery (silent preparation, batched digest, immediate alert, or autonomous action with undo). A useful decision rule:

```
interrupt if P(important) x value_if_timely  >  interruption_cost + P(wrong) x harm
```

Estimate these from behaviour: open/act rate, dismiss rate, opt-out rate, and time-to-act. Tier authority explicitly: Level 0 observe and summarise; Level 1 suggest; Level 2 prepare (draft, hold, pre-fill); Level 3 act within pre-approved bounds (pay bills under a limit, rebook within policy); Level 4 act broadly — rarely justified. Consent must be granular per data source and per action class, revocable in one tap, with a visible log of what the agent did and why. Batching into a morning brief converts many low-value interruptions into one high-value ritual; immediate alerts should be reserved for expiring value (fraud, gate change, price error).

## Worked example

Hypothetical: a finance app launches proactive alerts. Version one sends an average of 3.1 pushes/day; open rate 6%, opt-out 22% in a month. The team introduces tiers: fraud and failed payments immediate; spending insights batched into a Sunday digest; bill reminders only when balance is projected insufficient. Pushes fall to 0.4/day, open rate rises to 31%, opt-out drops to 5% (all hypothetical). The insight: projected-insufficiency reminders prevented a hypothetical 1,900 failed payments monthly, while generic "you spent more on dining" alerts had near-zero action rate and most of the fatigue. Value concentrated in a few trigger types; the rest was noise wearing a smart costume.

Cold start is the fragile phase. With no behavioural history, relevance estimates are guesses, so launch with explicit user-set triggers and high-confidence event types, then earn broader latitude as action and dismissal data accumulate. Onboarding should let users pick alert categories and quiet hours in plain language, preview example messages, and set authority limits before the first interruption arrives. Early opt-outs are disproportionately informative: interview or survey a sample, classify whether timing, relevance, accuracy or creepiness drove the exit, and fix the dominant class before scaling volume. A proactive system that survives its first month with trust intact has usually found its few valuable triggers.

## Comparisons & trade-offs

| Mode | User effort | Trust risk | Value timing | Example |
|---|---|---|---|---|
| Reactive chat | High, must ask | Low | On demand | "Summarise my week" |
| Batched digest | Low, one ritual | Low | Delayed but predictable | Morning brief |
| Immediate alert | Interruption | Medium-high if wrong | Expiring value | Fraud, flight change |
| Autonomous action + undo | Minimal | High without bounds | Immediate | Auto-pay under limit |
| Silent preparation | None until needed | Low | At moment of need | Draft reply waiting |

## Failure modes & traps

- **Notification fatigue:** volume kills the channel; users disable notifications and lose fraud alerts too.
- **Creepy inference:** acting on data the user forgot they shared; always show the trigger ("because your flight lands at 6pm").
- **Wrong-but-confident action:** autonomous booking/payment errors with no undo.
- **Consent dark patterns:** bundled permissions, buried opt-out; regulators and users punish both.
- **Alert inequity:** relevance models trained on power users spam everyone else.
- **Feedback blindness:** no dismiss-reason capture, so the relevance model never learns.

## Interview follow-ups

**Q1. Design a proactive agent for banking.** A: Start with high-value, low-ambiguity triggers — fraud, failed payments, insufficient-balance projection — immediate; insights batched; action authority tiered with limits and undo; measure opt-out and prevented harm.

**Q2. How do you decide to interrupt?** A: Expected value rule using P(important), timeliness value, interruption cost and harm-if-wrong; tune with open/dismiss/opt-out data and frequency caps.

**Q3. How do you earn trust?** A: Explain the trigger, show the log, granular consent, easy opt-out per category, start at suggest-level and promote authority after demonstrated accuracy.

**Q4. Metrics?** A: Action rate per alert type, opt-out and notification-disable rate, prevented-loss value, digest engagement, complaint rate. Never raw sends.

**Q5. Biggest risk?** A: Fatigue destroying the channel for critical alerts, and autonomous action without bounds; both are policy failures, not model failures.

## Cheat sheet

- Proactive value = judgement about when not to speak.
- Interrupt only if P(important) × timely value > interruption cost + harm risk.
- Tier authority: observe → suggest → prepare → act-within-bounds.
- Batch low-urgency into digests; reserve pushes for expiring value.
- Show trigger, log actions, granular consent, one-tap opt-out, undo.
