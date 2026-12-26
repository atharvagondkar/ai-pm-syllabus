---
title: Long-running and background agents
group: Latest — Dec 2026 update
order: 295
---
# Long-running and background agents

## Definition

Long-running and background agents execute tasks over extended periods — minutes to days — without continuous user attention: monitoring, researching, preparing, and acting when conditions are met. They differ from conversational agents in state management, scheduling, interruption handling, and how results are delivered, because the user is absent for most of the work.

## Intuition

Many valuable tasks are not conversations: watch this portfolio, prepare tomorrow's briefing, reconcile these accounts overnight, chase these approvals. Background agents convert waiting time into work, but absence changes the design contract. The user cannot correct course mid-task, may return to a changed world, and needs a trustworthy account of what happened while they were gone. Reliability, resumability, and reporting matter more than conversational charm.

## Diagram

```text
user request --> queue --> agent run (checkpointed state)
                              |  minutes..days, tools/events
                              v
                    progress / approval ping --> resume --> result
                    (no open chat window required)
```

## How it works

Core design elements:

```
Trigger:     schedule, event, condition, or user request with deadline
State:       durable checkpointing; resume after failure or restart
Budget:      token, tool-call, time, and spend ceilings per run
Permissions: autonomy envelope scoped for unattended action
Progress:    status visibility without demanding attention
Delivery:    summary artefact, exceptions highlighted, actions logged
Interruption: user can pause, redirect, or cancel; agent handles
              changed inputs on resume
```

State and idempotency are the engineering heart: a background agent that crashes mid-payment and retries must not pay twice, so actions need idempotency keys and checkpointed progress. Context management over long horizons requires summarisation and external memory rather than ever-growing transcripts. Scheduling design includes backoff on failures, avoiding thundering herds at popular times, and respecting quiet hours for notifications. Delivery design is product-critical: lead with outcome and exceptions, link evidence, state what was not done and why, and make every autonomous action inspectable.

Measure: completion rate, cost per completed run, exception rate, user correction rate on delivered work, and stale-result rate — work invalidated by changes during execution.

## Worked example (hypothetical)

Hypothetical: an overnight reconciliation agent for a small-business finance product. Trigger: 02:00 daily. Task: match the day's transactions to invoices, flag anomalies, draft a morning summary. Envelope: read-only on accounts, may draft but not send customer messages, may create tasks for humans. Checkpoints after each account; idempotency keys on task creation so a restart does not duplicate flags. Budget ceiling per run with graceful degradation — if exceeded, process highest-value accounts first and report the remainder as pending. Delivery at 07:30: summary card — 1,240 transactions matched, 17 anomalies ranked by value, 3 drafted customer messages awaiting approval, full action log linked. Hypothetical pilot: manual reconciliation time down from 90 to 20 minutes daily, anomaly detection earlier by a day, zero unauthorised sends. The product value is the morning artefact and the exception list, not the overnight activity itself.

## Comparisons & trade-offs

| Mode | Strength | Weakness |
| --- | --- | --- |
| Conversational agent | Immediate correction, clarity | User time consumed, no waiting work |
| Background scheduled agent | Works unattended, predictable | Stale inputs, reporting burden |
| Event-triggered agent | Timely response | Trigger storms, false positives |
| Long-running interactive task | Deep work with oversight | Session fragility, attention cost |
| Batch workflow (non-agent) | Deterministic, cheap | No judgement on exceptions |

Trade-off: autonomy over time versus control. The longer the unattended window, the tighter the envelope and the stronger the reporting must be. Deterministic workflows remain better where judgement is unnecessary; background agents earn their place on exception-heavy, judgement-requiring work.

## Failure modes & traps

- **Non-idempotent retries** duplicating payments, messages, or records.
- **Silent failure:** run dies overnight, user discovers at deadline.
- **Stale-world actions:** executing on inputs that changed during the run.
- **Notification spam** from over-eager triggers; users disable the agent entirely.
- **Budget runaway** across long horizons without ceilings or alerts.
- **Uninspectable work:** summary without action log or evidence links.
- **No interruption path:** user cannot pause or cancel a misdirected run.
- **Context collapse** on long tasks without summarisation or external state.

## Interview follow-ups

**Q: "How do background agents differ from chat agents as products?"**
Model answer: user absence changes everything — durable state, idempotency, budgets, scoped autonomy, exception-based delivery, interruption handling.

**Q: "How do you prevent duplicate actions on retry?"**
Model answer: idempotency keys, checkpointed progress, and action logs checked before re-execution.

**Q: "What should the morning report contain?"**
Model answer: outcome first, exceptions ranked, actions taken with evidence links, what was not done and why, approvals awaiting the user.

**Q: "When is a background agent the wrong choice?"**
Model answer: deterministic, judgement-free work belongs in workflows; high-error-cost irreversible actions need humans present.

**Q: "How do you bound cost and risk overnight?"**
Model answer: per-run budgets, tight autonomy envelope, anomaly alerts, graceful degradation, kill switch.

## Applying it

Cost governance needs explicit design because background work lacks a user watching the meter. Per-run ceilings, daily aggregate caps, model routing by task difficulty, and alerts on anomalous spend prevent the classic incident where a looping agent quietly consumes a month of budget. Report cost alongside outcomes in the delivery artefact, so value per run stays visible and the agent must continually justify its unattended operation.

## Cheat sheet

- Design for absence: durable state, idempotency, budgets, scoped autonomy.
- Delivery artefact leads with outcome and exceptions; full action log linked.
- Interruption, pause, and cancel paths are mandatory.
- Handle stale inputs on resume; report what was not done.
- Measure completion, cost per run, exceptions, corrections, staleness.
- Deterministic work stays in workflows; agents handle judgement and exceptions.
