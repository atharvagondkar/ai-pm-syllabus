---
title: A2A task lifecycle: streaming, push notifications, cancellation, artifacts, input-required
group: Latest — Dec 2026 update
order: 331
---
# A2A task lifecycle: streaming, push notifications, cancellation, artifacts, input-required

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

The A2A task lifecycle governs delegated work between agents: a client sends a message creating a task; the remote agent processes it asynchronously through states such as submitted, working, input-required, auth-required, completed, failed, canceled or rejected; status and artifact updates stream to the client or arrive via push notifications; artifacts are the tangible outputs; cancellation and human-in-the-loop input are first-class. PM concerns are supervision UX, SLA and timeout design, partial results, and billing on completed versus attempted tasks. Source: A2A Protocol Specification, latest released 1.0.0 (accessed Dec 2026), https://a2a-protocol.org/dev/specification/

## Intuition

Delegating to a peer agent is like hiring a contractor, not calling a function: work takes time, questions arise, partial deliverables appear, and sometimes you must cancel. Synchronous request-response thinking breaks immediately. The lifecycle is the product contract for that reality — how progress is communicated, when the client must supply input, what counts as done, and who pays for abandoned or failed work.

## Diagram

```text
submitted --> working --> completed (artifacts)
                |  ^          |
                v  |          +--> failed / canceled / rejected
           input-required / auth-required (human or client input)
  updates: streaming events or push notifications
```

Primary source: A2A, Life of a Task, https://a2a-protocol.org/latest/topics/life-of-a-task/ ; A2A Protocol Specification (latest released 1.0.0), https://a2a-protocol.org/dev/specification/ Note: 1.0 wire enums are TASK_STATE_* (e.g. TASK_STATE_INPUT_REQUIRED, TASK_STATE_AUTH_REQUIRED, TASK_STATE_REJECTED); prose here uses readable names.

## How it works / Formal theory

Lifecycle mechanics: task creation returns a task ID and initial state; clients either subscribe to streaming updates (server-sent events carrying status changes and artifact chunks) for interactive work, poll for simple integrations, or register push-notification webhooks for long-running tasks where holding a connection is wasteful. Artifacts — documents, data payloads, structured results — are versioned outputs distinct from conversational messages, so clients can consume results programmatically. Input-required state pauses work pending client/user input, with the question and context packaged for the supervising UI. Cancellation is a request the remote agent honours best-effort, with terminal state confirmation; timeouts and SLA clocks define when clients escalate, retry elsewhere, or declare failure.

Design decisions with product weight:

```
billing_unit = completed_task | attempted_task | artifact_accepted
supervision  = stream (interactive) | push (long-running) | poll (simple)
timeout_policy = per-state deadlines + escalation + partial-artifact salvage
```

Partial results need explicit semantics: is a half-finished report usable, labelled, priced? Idempotency keys prevent duplicate tasks on retry. Correlation IDs tie client task, remote task, artifacts and billing records for dispute resolution. Security: webhook authentication, task-level authorisation (only the creating client may cancel or receive artifacts), and data-retention terms for task content held by the peer.

Supervision UX is where enterprise adoption is decided. Operators need a fleet view of delegated tasks by state, age, counterparty and value at risk; alerts on stuck input-required tasks; one-click cancel with consequence preview; artifact preview before acceptance where human judgement applies. SLA design should differentiate acknowledgement time, first-artifact time and completion time, with remedies per breach type. Retry policy must consider side effects already performed by the peer — re-delegating a half-completed booking task elsewhere can double-book. These operational details, more than protocol elegance, determine whether cross-vendor delegation survives contact with production.

## Worked example

Hypothetical: a procurement agent delegates supplier-research tasks to a specialist A2A agent. Tasks run 5–40 minutes; streaming suits analyst-supervised sessions, push notifications update the procurement system for batch work. Input-required pauses when budget authority is ambiguous, routing the question to a manager with context. Artifacts are structured supplier dossiers; partial artifacts after timeout are labelled draft and billed at 40% (hypothetical terms). Cancellation before artifact delivery bills nothing; after first artifact, a kill fee applies. Disputes drop once artifact versioning and correlation IDs make every deliverable traceable to its task and inputs.

Client-side resilience completes the lifecycle. Clients need reconnection logic for dropped streams that resumes from last-seen event rather than restarting tasks, deduplication for push notifications delivered twice, and local state machines that tolerate out-of-order updates. Test these paths deliberately: kill connections mid-task, delay webhooks, cancel at every state, and verify billing and artifact handling each time. Delegation failures in production are usually lifecycle-handling failures, not model failures, and they are preventable with this unglamorous engineering.

## Comparisons & trade-offs

| Update mode | Latency of awareness | Infrastructure burden | Best for |
|---|---|---|---|
| Streaming (SSE) | Real-time | Held connections | Interactive supervision |
| Push notifications | Near real-time | Webhook auth/reliability | Long-running, system-to-system |
| Polling | Interval-bound | Simple, wasteful at scale | Simple clients, low volume |
| Synchronous call | Immediate | Timeout-prone | Short deterministic tasks (not A2A's strength) |

| Billing basis | Incentive | Dispute risk |
|---|---|---|
| Per completed task | Finish work | "Completed" definition games |
| Per attempt | Effort regardless | Paying for failures |
| Per accepted artifact | Usable output | Acceptance subjectivity |

## Failure modes & traps

- **Stuck input-required:** questions nobody is alerted to answer; SLA silently burns.
- **Cancel ambiguity:** work continues and bills after cancellation request.
- **Partial-result confusion:** drafts consumed as final artifacts.
- **Duplicate delegation:** retries without idempotency double-executing side effects.
- **Webhook insecurity:** unauthenticated push endpoints spoofing completion.
- **No correlation:** billing disputes unresolvable without task/artifact traceability.

## Interview follow-ups

**Q1. Design cross-vendor delegation with approvals.** A: Async tasks, streaming for supervision, input-required for approvals, artifacts with versioning, cancellation semantics, SLA/timeout and billing contract.

**Q2. Streaming vs push vs polling?** A: Streaming interactive, push long-running system-to-system, polling simple/low-volume.

**Q3. Billing on completed vs attempted?** A: Prefer completed/accepted-artifact with partial-result terms; define completion precisely to avoid disputes.

**Q4. Cancellation design?** A: Best-effort honour, terminal confirmation, kill-fee terms by stage, side-effect disclosure.

**Q5. Supervision UX essentials?** A: Fleet view by state/age/counterparty, stuck-task alerts, artifact preview, cancel with consequences.

## Cheat sheet

- Async-first: submitted → working → input-required → completed/failed/canceled.
- Stream for interactive, push for long-running, poll for simple.
- Artifacts are versioned deliverables, distinct from messages.
- Define partial results, cancellation fees, idempotency, correlation IDs.
- SLA clocks per state; alert on stuck input-required tasks.
