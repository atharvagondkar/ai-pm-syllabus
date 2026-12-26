---
title: Durable agents: checkpointing, resumability, idempotency, exactly-once actions
group: Latest — Dec 2026 update
order: 350
---
# Durable agents: checkpointing, resumability, idempotency, exactly-once actions

## Definition

Durable agents are agent systems designed to survive crashes, deploys, rate limits and multi-day waits without losing work or repeating side effects. The core mechanisms: **checkpointing** (persisting task state at step boundaries), **resumability** (restarting from the last checkpoint, possibly on another machine), **idempotency** (repeating an action safely because the system recognises it as the same action), and the pursuit of **exactly-once effects** for actions like charging, sending and booking — achieved in practice by at-least-once execution plus idempotent receivers, since true exactly-once delivery is impossible in distributed systems.

## Intuition

A three-day workflow run by a process that forgets everything when it restarts is a house of cards in a corridor. Durability turns the agent from a performance into a process: like a well-run back office where every case file shows what was done, what is pending, and what must never be done twice. Users experience this as trust — the agent that was "working on it" overnight either finishes, or explains exactly where it stopped, but never charges twice or silently vanishes.

## Diagram

```text
run --> checkpoint state --> crash/restart --> resume from checkpoint
  idempotency keys on side effects: retry != duplicate action
```

## How it works / Formal theory

The harness checkpoints after each meaningful step: plan, completed steps with outputs, pending approvals, budgets consumed, and external references (order IDs, message IDs). On failure, a new process loads the checkpoint and resumes; steps whose side effects may have occurred but were not recorded are the danger zone, handled by idempotency keys: each consequential tool call carries a unique key derived from task+step, and receivers deduplicate on it. Waiting states (approval pending, vendor reply expected, scheduled time) are persisted with timers, not held in memory. Exception queues route unresumable tasks to humans with full context.

```
duplicate-action rate = repeated side effects / total side effects (target ~0)
resume success rate   = tasks resumed to completion / tasks interrupted
checkpoint cost       = write latency + storage per step
recovery point        = work lost on crash <= one checkpoint interval
exactly-once effect   = at-least-once execution + idempotent receiver
                        + deduplication window >= max retry horizon
```

PM decisions: checkpoint frequency (every step vs every expensive step — cost against rework), which actions require idempotency support from vendors (and what to do when a vendor API lacks it: pre-checks, reconciliation jobs, human confirmation), resume UX (notify user? show progress restored?), and retention of checkpoints for audit. Long waits change product design too: approval requests expire, prices change, context stales — resumed agents must re-validate assumptions made days earlier before acting on them.

## Worked example

Hypothetical: a procurement agent running 3-day approval-and-ordering workflows. V1 keeps state in memory: deploys kill 4% of in-flight tasks, and retries after timeouts double-order in 0.8% of cases — small rates, expensive incidents. V2 checkpoints each step to durable storage, sends idempotency keys on order/payment calls, persists approval waits with 48-hour expiry and reminders, and re-validates price/stock on resume. Hypothetical results over 20,000 tasks: resume success 99.2%, duplicate orders zero, tasks lost to deploys zero, added latency 60ms/step, storage cost negligible against order values. The exception queue receives 0.5% of tasks — mostly vendor APIs without idempotency where a timeout leaves genuine ambiguity a human must resolve.

## Comparisons & trade-offs

| Approach | Crash behaviour | Duplicate risk | Complexity | Fits |
|---|---|---|---|---|
| In-memory agent | Loses task | High on retry | Lowest | Short interactive tasks |
| Checkpoint + resume | Resumes from step | Medium without idempotency | Medium | Long-running tasks |
| + Idempotency keys | Resumes safely | Near zero | Vendor dependence | Money/sending/booking |
| Workflow engine (durable execution) | Built-in timers/retries | Managed | Platform adoption | Multi-day processes |
| Human exception queue | Escalates ambiguity | Human-resolved | Staffing | Irreducible ambiguity |

## Failure modes & traps

- **Retry without idempotency:** timeout, retry, double charge — the canonical durable-agent incident.
- **Checkpointing intentions, not outcomes:** recording "about to pay" without reconciling whether payment landed.
- **Stale resume:** acting on three-day-old prices/approvals without re-validation.
- **Infinite resume loops:** a poisoned checkpoint crashes every resumer; cap attempts and quarantine.
- **Vendor without dedup:** assuming exactly-once where the API cannot support it; needs reconciliation or human checks.

## Interview follow-ups

**Q: Design a 3-day agent workflow.** A: Durable checkpoints per step, persisted waits with timers/expiry, idempotency keys on side effects, re-validation on resume, exception queue, user-visible progress and notifications.

**Q: Is exactly-once achievable?** A: Not as delivery; as effect, yes — at-least-once execution plus idempotent receivers with dedup windows longer than the retry horizon.

**Q: How often do you checkpoint?** A: After every step with side effects or expensive computation; cheaper steps can be replayed. Balance write cost against rework and duplicate risk.

**Q: What if a vendor API lacks idempotency?** A: Pre-flight existence checks, reconciliation jobs, narrower retry policy, human confirmation for ambiguous timeouts — and contract pressure.

**Q: What metrics prove durability?** A: Resume success rate, duplicate-action rate, tasks lost per deploy, exception-queue rate and resolution time.

## Operating notes

Test durability by breaking things on purpose. Chaos drills that kill agent processes mid-task, simulate vendor timeouts after side effects, and expire approvals should run in staging on a schedule, with resume success and duplicate rates reported like uptime. Monitor checkpoint age and exception-queue depth as operational metrics; a growing queue of ambiguous tasks is a reliability incident in slow motion. Define data-retention for checkpoints that satisfies audit needs without keeping sensitive task state forever. In vendor selection, idempotency support and dedup windows belong in evaluation criteria beside price and features.

## Cheat sheet

- Checkpoint state per meaningful step; resume from last checkpoint, anywhere.
- Exactly-once effect = at-least-once + idempotency keys + dedup window.
- Persist waits with timers and expiry; re-validate stale assumptions on resume.
- Ambiguous side effects go to a human exception queue with context.
- Metrics: resume success, duplicate rate (target zero), lost tasks.
