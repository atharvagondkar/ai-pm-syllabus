---
title: Long-running and background agents
group: Latest — Dec 2026 update
order: 295
---

# Long-running and background agents

Long-running and background agents execute tasks over extended periods — minutes to days — without continuous user attention: monitoring, researching, preparing, and acting when conditions are met. They differ from conversational agents in state management, scheduling, interruption handling, and how results are delivered, because the user is absent for most of the work.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Long-running and background agents flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Trigger /</tspan><tspan x="85" dy="15">schedule</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Checkpointed</tspan><tspan x="240" dy="15">run</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Progress +</tspan><tspan x="395" dy="15">approval</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Report + audit</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Long-running agents are durable workflows: checkpointed state, resumability, progress reporting and bounded budgets. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Many valuable tasks are not conversations: watch this portfolio, prepare tomorrow's briefing, reconcile these accounts overnight, chase these approvals. Background agents convert waiting time into work, but absence changes the design contract. The user cannot correct course mid-task, may return to a changed world, and needs a trustworthy account of what happened while they were gone. Reliability, resumability, and reporting matter more than conversational charm.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Durability and checkpointing

State persisted at step boundaries so crashes, deploys and model timeouts resume rather than restart. Checkpoint contents and frequency are cost-versus-recovery decisions.

### Idempotency

Every external action carries an idempotency key so retries cannot double-charge, double-send or double-book. Exactly-once is an illusion; effectively-once via keys and reconciliation is the design.

### Triggers and scheduling

Cron, events, webhooks and human starts, each with deduplication and backpressure. A trigger storm must queue, not multiply spend.

### Progress and intervention

Users need status, partial results, pause, cancel and approve-continue controls over hours or days. Silence reads as failure even when work is proceeding.

### Budget and lifetime caps

Wall-clock, token, tool and money caps with graceful stop and partial-result reporting. Unbounded background agents are unbounded invoices.

### Completion semantics

What counts as done, partial, failed or expired, and what artefact proves it. Ambiguous completion corrupts downstream automation that trusts the result.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
\text{Cost per completed task} = \frac{\text{total spend including retries and idle checks}}{\text{tasks reaching a valid terminal state}}
$$

Background agents hide cost in retries, polling, duplicated triggers and abandoned runs. The honest denominator is valid completions, and the numerator includes human rescue time. Report this beside latency-to-completion percentiles, or the system will look cheap by failing quietly.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Cost governance needs explicit design because background work lacks a user watching the meter. Per-run ceilings, daily aggregate caps, model routing by task difficulty, and alerts on anomalous spend prevent the classic incident where a looping agent quietly consumes a month of budget. Report cost alongside outcomes in the delivery artefact, so value per run stays visible and the agent must continually justify its unattended operation.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: an overnight reconciliation agent for a small-business finance product. Trigger: 02:00 daily. Task: match the day's transactions to invoices, flag anomalies, draft a morning summary. Envelope: read-only on accounts, may draft but not send customer messages, may create tasks for humans. Checkpoints after each account; idempotency keys on task creation so a restart does not duplicate flags. Budget ceiling per run with graceful degradation — if exceeded, process highest-value accounts first and report the remainder as pending. Delivery at 07:30: summary card — 1,240 transactions matched, 17 anomalies ranked by value, 3 drafted customer messages awaiting approval, full action log linked. Hypothetical pilot: manual reconciliation time down from 90 to 20 minutes daily, anomaly detection earlier by a day, zero unauthorised sends. The product value is the morning artefact and the exception list, not the overnight activity itself.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: 1,000 overnight research tasks spend 4,200 dollars in model and tool costs; 860 complete validly, 90 fail, 50 expire. Cost per completed task is $4{,}200/860 \approx 4.88$ dollars, not the 4.20 average per started task. If checkpointing cuts restart waste by 600 dollars and lifts completions to 920, cost falls to $3{,}600/920 \approx 3.91$ dollars. The PM case for durability work is written in this denominator.

## 5. Code and artefacts

```python
def run_durable(task_id, store, budget):
    state = store.load(task_id) or init(task_id)
    while not state.terminal:
        step = next_step(state)
        if budget.exceeded():
            return store.save(state.expire(partial=True))
        result = execute(step, idempotency_key=f"{task_id}:{step.id}")
        state = state.apply(result)
        store.save(state)               # checkpoint every step
        notify_progress(task_id, state.summary())
    return state.artifact
```

Checkpoint after every externally visible step, key every side effect, and make expiry a first-class terminal state with partial results. Test recovery by killing workers mid-task in staging; durability that has never been crash-tested is a hypothesis.

## 6. Options, comparisons and trade-offs

| Mode | Strength | Weakness |
| --- | --- | --- |
| Conversational agent | Immediate correction, clarity | User time consumed, no waiting work |
| Background scheduled agent | Works unattended, predictable | Stale inputs, reporting burden |
| Event-triggered agent | Timely response | Trigger storms, false positives |
| Long-running interactive task | Deep work with oversight | Session fragility, attention cost |
| Batch workflow (non-agent) | Deterministic, cheap | No judgement on exceptions |

Trade-off: autonomy over time versus control. The longer the unattended window, the tighter the envelope and the stronger the reporting must be. Deterministic workflows remain better where judgement is unnecessary; background agents earn their place on exception-heavy, judgement-requiring work.

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Non-idempotent retries** duplicating payments, messages, or records.
- **Silent failure:** run dies overnight, user discovers at deadline.
- **Stale-world actions:** executing on inputs that changed during the run.
- **Notification spam** from over-eager triggers; users disable the agent entirely.
- **Budget runaway** across long horizons without ceilings or alerts.
- **Uninspectable work:** summary without action log or evidence links.
- **No interruption path:** user cannot pause or cancel a misdirected run.
- **Context collapse** on long tasks without summarisation or external state.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Sell outcomes with completion semantics and SLAs, not 'agents that work while you sleep'. Define terminal states, progress UX, caps, data retention for checkpoints and the human rescue path. Price on completed tasks where possible so incentives align with durability investment.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Completion rate by terminal state | Durability and honesty | Expired and partial rates reviewed weekly |
| Cost per completed task | True unit economics | Alert on retry-driven inflation |
| Resume success after interruption | Checkpoint quality | Crash-test in staging on a cadence |
| Time to completion p50/p95 | User-visible latency | Publish per task class, not globally |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify completion rate by terminal state — durability and honesty; enforce: expired and partial rates reviewed weekly.
- Verify cost per completed task — true unit economics; enforce: alert on retry-driven inflation.
- Verify resume success after interruption — checkpoint quality; enforce: crash-test in staging on a cadence.
- Verify time to completion p50/p95 — user-visible latency; enforce: publish per task class, not globally.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. How do you prevent duplicate side effects on retry?**

Model answer: Idempotency keys per logical action, server-side deduplication, state checks before acting and reconciliation jobs for the residual window. Design for effectively-once and prove it with kill-and-retry tests.

Follow-up to expect: What if the downstream API lacks idempotency? Wrap it: record intent, check status before re-issuing, and escalate ambiguous cases.

**Q2. Background agent costs spike overnight. Diagnosis path?**

Model answer: Slice spend by trigger source, task class, retry count and terminal state; check trigger duplication, loop behaviour and budget enforcement before blaming model price.

Follow-up to expect: Immediate containment? Per-tenant caps, queue pause and kill switch with partial-result reporting.

### Rapid-fire follow-ups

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

## 10. Practice problems with solutions

**Problem 1.** Spend 9,000, completions 1,500 of 2,000 starts. Cost per completed task?

Solution: $9{,}000/1{,}500=6$ per completion versus 4.50 per start. Report both; decide on the former.

**Problem 2.** Checkpoint every step costs 8% overhead but halves restart waste of 20%. Worth it?

Solution: Yes on these numbers: net saving about 2% plus completion-rate gains, before counting trust.

**Problem 3.** Name four terminal states.

Solution: Completed, partial, failed, expired; cancelled is a fifth worth distinguishing.

## 11. Cheat sheet

- Design for absence: durable state, idempotency, budgets, scoped autonomy.
- Delivery artefact leads with outcome and exceptions; full action log linked.
- Interruption, pause, and cancel paths are mandatory.
- Handle stale inputs on resume; report what was not done.
- Measure completion, cost per run, exceptions, corrections, staleness.
- Deterministic work stays in workflows; agents handle judgement and exceptions.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Durability and checkpointing, Idempotency, Triggers and scheduling, Progress and intervention, Budget and lifetime caps, Completion semantics); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Effective Harnesses for Long-Running Agents: [https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- Temporal, Workflow execution and durability documentation: [https://docs.temporal.io/workflow-execution](https://docs.temporal.io/workflow-execution)
- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
