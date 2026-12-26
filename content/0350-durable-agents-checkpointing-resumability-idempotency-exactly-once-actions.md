---
title: Durable agents: checkpointing, resumability, idempotency, exactly-once actions
group: Latest — Dec 2026 update
order: 350
---

# Durable agents: checkpointing, resumability, idempotency, exactly-once actions

Durable agents are agent systems designed to survive crashes, deploys, rate limits and multi-day waits without losing work or repeating side effects. The core mechanisms: **checkpointing** (persisting task state at step boundaries), **resumability** (restarting from the last checkpoint, possibly on another machine), **idempotency** (repeating an action safely because the system recognises it as the same action), and the pursuit of **exactly-once effects** for actions like charging, sending and booking — achieved in practice by at-least-once execution plus idempotent receivers, since true exactly-once delivery is impossible in distributed systems.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Durable agents: checkpointing, resumability, idempotency, exactly-once actions flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Checkpoint</tspan><tspan x="85" dy="15">state</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Idempotent</tspan><tspan x="240" dy="15">action</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Resume safely</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Reconcile</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Durable agents checkpoint state, make actions idempotent and reconcile — effectively-once instead of exactly-once myths. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A three-day workflow run by a process that forgets everything when it restarts is a house of cards in a corridor. Durability turns the agent from a performance into a process: like a well-run back office where every case file shows what was done, what is pending, and what must never be done twice. Users experience this as trust — the agent that was "working on it" overnight either finishes, or explains exactly where it stopped, but never charges twice or silently vanishes.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Checkpointing

State persisted at step boundaries with versioning; resume tested by killing workers, not assumed.

### Idempotency keys

Logical action identity deduplicated server-side so retries are safe across crashes and timeouts.

### Exactly-once reality

Distributed exactly-once delivery is unattainable; effectively-once via idempotency, state checks and reconciliation is the engineering target.

### Compensating actions

Undo paths for completed steps when later steps fail: refunds, cancellations, corrections with audit.

### Durable timers and waits

Long waits for humans or external events survive deploys without holding resources.

### Reconciliation

Periodic comparison of agent records against systems of record, repairing drift and surfacing anomalies.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
P(\text{duplicate side effect}) \approx P(\text{retry}) \times P(\text{no idempotency or state check})
$$

Retries are inevitable; duplicates are a design choice. Idempotency keys and pre-action state checks drive the second factor toward zero, reconciliation catches the residue.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Test durability by breaking things on purpose. Chaos drills that kill agent processes mid-task, simulate vendor timeouts after side effects, and expire approvals should run in staging on a schedule, with resume success and duplicate rates reported like uptime. Monitor checkpoint age and exception-queue depth as operational metrics; a growing queue of ambiguous tasks is a reliability incident in slow motion. Define data-retention for checkpoints that satisfies audit needs without keeping sensitive task state forever. In vendor selection, idempotency support and dedup windows belong in evaluation criteria beside price and features.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a procurement agent running 3-day approval-and-ordering workflows. V1 keeps state in memory: deploys kill 4% of in-flight tasks, and retries after timeouts double-order in 0.8% of cases — small rates, expensive incidents. V2 checkpoints each step to durable storage, sends idempotency keys on order/payment calls, persists approval waits with 48-hour expiry and reminders, and re-validates price/stock on resume. Hypothetical results over 20,000 tasks: resume success 99.2%, duplicate orders zero, tasks lost to deploys zero, added latency 60ms/step, storage cost negligible against order values. The exception queue receives 0.5% of tasks — mostly vendor APIs without idempotency where a timeout leaves genuine ambiguity a human must resolve.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: payment agent retries after timeouts; without idempotency, 0.8% of payments duplicate. Adding keys bound to logical payment identity plus status checks before re-issue cuts duplicates below 0.01%, with reconciliation flagging residual ambiguous cases for humans (teaching numbers). Durability work priced in prevented duplicates.

## 5. Code and artefacts

```python
def act(step, store, executor):
    key = f"{step.task_id}:{step.logical_id}"
    prior = store.get_action(key)
    if prior and prior.status == "completed":
        return prior.result                    # retry is safe
    result = executor.execute(step, idempotency_key=key)
    store.save_action(key, result)
    store.checkpoint(step.task_id, step.next_state)
    return result
```

Key bound to logical identity, prior-result return, checkpoint after action. Ambiguous outcomes — timeout after possible execution — resolve via status query or reconciliation, never blind re-issue.

## 6. Options, comparisons and trade-offs

| Approach | Crash behaviour | Duplicate risk | Complexity | Fits |
|---|---|---|---|---|
| In-memory agent | Loses task | High on retry | Lowest | Short interactive tasks |
| Checkpoint + resume | Resumes from step | Medium without idempotency | Medium | Long-running tasks |
| + Idempotency keys | Resumes safely | Near zero | Vendor dependence | Money/sending/booking |
| Workflow engine (durable execution) | Built-in timers/retries | Managed | Platform adoption | Multi-day processes |
| Human exception queue | Escalates ambiguity | Human-resolved | Staffing | Irreducible ambiguity |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Retry without idempotency:** timeout, retry, double charge — the canonical durable-agent incident.
- **Checkpointing intentions, not outcomes:** recording "about to pay" without reconciling whether payment landed.
- **Stale resume:** acting on three-day-old prices/approvals without re-validation.
- **Infinite resume loops:** a poisoned checkpoint crashes every resumer; cap attempts and quarantine.
- **Vendor without dedup:** assuming exactly-once where the API cannot support it; needs reconciliation or human checks.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Require durability evidence in launch reviews: kill-and-resume tests, duplicate-rate metrics, reconciliation reports. Price effectively-once design into consequential workflows from the start.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Duplicate side-effect rate | Idempotency effectiveness | Near zero for payments and sends |
| Resume success after interruption | Checkpoint quality | Crash-tested cadence |
| Reconciliation discrepancy rate | Drift detection | Ambiguous cases to humans |
| Compensation success rate | Undo reliability | By action class |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify duplicate side-effect rate — idempotency effectiveness; enforce: near zero for payments and sends.
- Verify resume success after interruption — checkpoint quality; enforce: crash-tested cadence.
- Verify reconciliation discrepancy rate — drift detection; enforce: ambiguous cases to humans.
- Verify compensation success rate — undo reliability; enforce: by action class.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Exactly-once actions: promise or myth?**

Model answer: Myth at delivery level; effectively-once through idempotency keys, state checks, compensations and reconciliation is achievable and measurable.

Follow-up to expect: Contract language? Duplicate-rate bounds and reconciliation SLAs, not absolutes.

**Q2. Timeout after payment request. Next step?**

Model answer: Query status by idempotency key before any retry; if ambiguous, reconcile or escalate. Blind retry manufactures duplicates.

Follow-up to expect: Design prerequisite? Downstream API supporting keys or status lookup; wrap if absent.

### Rapid-fire follow-ups

**Q: Design a 3-day agent workflow.** A: Durable checkpoints per step, persisted waits with timers/expiry, idempotency keys on side effects, re-validation on resume, exception queue, user-visible progress and notifications.

**Q: Is exactly-once achievable?** A: Not as delivery; as effect, yes — at-least-once execution plus idempotent receivers with dedup windows longer than the retry horizon.

**Q: How often do you checkpoint?** A: After every step with side effects or expensive computation; cheaper steps can be replayed. Balance write cost against rework and duplicate risk.

**Q: What if a vendor API lacks idempotency?** A: Pre-flight existence checks, reconciliation jobs, narrower retry policy, human confirmation for ambiguous timeouts — and contract pressure.

**Q: What metrics prove durability?** A: Resume success rate, duplicate-action rate, tasks lost per deploy, exception-queue rate and resolution time.

## 10. Practice problems with solutions

**Problem 1.** Retry rate 5%, no idempotency. Duplicate exposure?

Solution: Up to roughly 5% of retried consequential actions; add keys and state checks.

**Problem 2.** Checkpoint only at task end. Failure mode?

Solution: Crash loses all progress and may repeat side effects; checkpoint per step.

**Problem 3.** Reconciliation finds agent record without payment. Action?

Solution: Investigate, compensate or complete per policy, audit trail preserved.

## 11. Cheat sheet

- Checkpoint state per meaningful step; resume from last checkpoint, anywhere.
- Exactly-once effect = at-least-once + idempotency keys + dedup window.
- Persist waits with timers and expiry; re-validate stale assumptions on resume.
- Ambiguous side effects go to a human exception queue with context.
- Metrics: resume success, duplicate rate (target zero), lost tasks.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Checkpointing, Idempotency keys, Exactly-once reality, Compensating actions, Durable timers and waits, Reconciliation); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Temporal, Workflow execution documentation: [https://docs.temporal.io/workflow-execution](https://docs.temporal.io/workflow-execution)
- Anthropic, Effective Harnesses for Long-Running Agents: [https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- Stripe, Idempotent requests documentation: [https://docs.stripe.com/api/idempotent_requests](https://docs.stripe.com/api/idempotent_requests)
