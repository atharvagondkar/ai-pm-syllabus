---
title: A2A task lifecycle: streaming, push notifications, cancellation, artifacts, input-required
group: Latest — Dec 2026 update
order: 331
---

# A2A task lifecycle: streaming, push notifications, cancellation, artifacts, input-required

The A2A task lifecycle governs delegated work between agents: a client sends a message creating a task; the remote agent processes it asynchronously through states such as submitted, working, input-required, auth-required, completed, failed, canceled or rejected; status and artifact updates stream to the client or arrive via push notifications; artifacts are the tangible outputs; cancellation and human-in-the-loop input are first-class. PM concerns are supervision UX, SLA and timeout design, partial results, and billing on completed versus attempted tasks. Source: A2A Protocol Specification, latest released 1.0.0 (accessed Dec 2026), https://a2a-protocol.org/dev/specification/

**Version check (December 2026).** A2A 1.0 operations include SendMessage, SendStreamingMessage, GetTask, ListTasks, CancelTask, SubscribeToTask and GetExtendedAgentCard, plus push-notification configuration operations; task states use upper-case enum names such as TASK_STATE_COMPLETED; bindings are JSON-RPC, gRPC and HTTP+JSON.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="A2A task lifecycle: streaming, push notifications, cancellation, artifacts, input-required flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Send message</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Task working</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Input required</tspan><tspan x="395" dy="15">/ stream</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Artifact +</tspan><tspan x="550" dy="15">terminal</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Split the A2A task lifecycle: states, streaming, push notifications, cancellation, artifacts and input-required. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Delegating to a peer agent is like hiring a contractor, not calling a function: work takes time, questions arise, partial deliverables appear, and sometimes you must cancel. Synchronous request-response thinking breaks immediately. The lifecycle is the product contract for that reality — how progress is communicated, when the client must supply input, what counts as done, and who pays for abandoned or failed work.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Task states

Submitted, working, input-required, completed, failed, cancelled and related states form a contract clients build UX and automation on. Terminal states must be unambiguous.

### Messages and parts

Multi-turn exchanges with text, file and data parts. Part design decides interoperability for documents, structured results and media.

### Artifacts

Task outputs as named artifacts with parts — the deliverable clients validate, store and audit. Artifact schemas are contract surface.

### Streaming updates

Status and artifact updates over streaming connections for progress UX and early partial results.

### Push notifications

Webhooks for long tasks when clients cannot hold connections, with authentication, retries and idempotent handling.

### Cancellation and timeouts

Cancel semantics, partial artifact handling and client timeout policy. Orphaned tasks leak cost and confuse downstream automation.

## 3. How it works, formally

Lifecycle mechanics: task creation returns a task ID and initial state; clients either subscribe to streaming updates (server-sent events carrying status changes and artifact chunks) for interactive work, poll for simple integrations, or register push-notification webhooks for long-running tasks where holding a connection is wasteful. Artifacts — documents, data payloads, structured results — are versioned outputs distinct from conversational messages, so clients can consume results programmatically. Input-required state pauses work pending client/user input, with the question and context packaged for the supervising UI. Cancellation is a request the remote agent honours best-effort, with terminal state confirmation; timeouts and SLA clocks define when clients escalate, retry elsewhere, or declare failure.

Design decisions with product weight:

```
billing_unit = completed_task | attempted_task | artifact_accepted
supervision  = stream (interactive) | push (long-running) | poll (simple)
timeout_policy = per-state deadlines + escalation + partial-artifact salvage
```

Partial results need explicit semantics: is a half-finished report usable, labelled, priced? Idempotency keys prevent duplicate tasks on retry. Correlation IDs tie client task, remote task, artifacts and billing records for dispute resolution. Security: webhook authentication, task-level authorisation (only the creating client may cancel or receive artifacts), and data-retention terms for task content held by the peer.

Supervision UX is where enterprise adoption is decided. Operators need a fleet view of delegated tasks by state, age, counterparty and value at risk; alerts on stuck input-required tasks; one-click cancel with consequence preview; artifact preview before acceptance where human judgement applies. SLA design should differentiate acknowledgement time, first-artifact time and completion time, with remedies per breach type. Retry policy must consider side effects already performed by the peer — re-delegating a half-completed booking task elsewhere can double-book. These operational details, more than protocol elegance, determine whether cross-vendor delegation survives contact with production.

The quantitative core can be written compactly:

$$
P(\text{clean completion}) = P(\text{terminal state reached}) \times P(\text{artifact valid}) \times P(\text{no orphan side effects})
$$

Lifecycle hygiene is measurable: tasks stuck in working, missing terminal states, invalid artifacts and orphaned side effects each break client automation. Instrument state-transition completeness per partner agent.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a procurement agent delegates supplier-research tasks to a specialist A2A agent. Tasks run 5–40 minutes; streaming suits analyst-supervised sessions, push notifications update the procurement system for batch work. Input-required pauses when budget authority is ambiguous, routing the question to a manager with context. Artifacts are structured supplier dossiers; partial artifacts after timeout are labelled draft and billed at 40% (hypothetical terms). Cancellation before artifact delivery bills nothing; after first artifact, a kill fee applies. Disputes drop once artifact versioning and correlation IDs make every deliverable traceable to its task and inputs.

Client-side resilience completes the lifecycle. Clients need reconnection logic for dropped streams that resumes from last-seen event rather than restarting tasks, deduplication for push notifications delivered twice, and local state machines that tolerate out-of-order updates. Test these paths deliberately: kill connections mid-task, delay webhooks, cancel at every state, and verify billing and artifact handling each time. Delegation failures in production are usually lifecycle-handling failures, not model failures, and they are preventable with this unglamorous engineering.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: 10,000 delegated tasks; 91% reach completed, 4% fail cleanly, 2% cancel, 3% hang past timeout with no terminal state. The 3% hang rate drives support tickets and duplicate submissions. Adding heartbeat status, server-side timeouts with terminal failure and push notifications cuts hangs below 0.5% (teaching numbers). Lifecycle completeness is a feature clients pay for.

## 5. Code and artefacts

```json
{"jsonrpc": "2.0", "id": 3, "method": "SendMessage",
 "params": {"message": {"role": "ROLE_USER",
   "parts": [{"text": "Reconcile invoice INV-1042"}]},
   "configuration": {"acceptedOutputModes": ["application/json"]}}}
// Headers: A2A-Version: 1.0, Authorization: Bearer <token>
// Poll GetTask or SubscribeToTask; validate artifact parts on completion.
```

Clients must handle input-required as a first-class pause with structured questions, not as failure. Validate artifacts against expected schemas before downstream automation trusts them, and make webhook handlers idempotent.

## 6. Options, comparisons and trade-offs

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

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Stuck input-required:** questions nobody is alerted to answer; SLA silently burns.
- **Cancel ambiguity:** work continues and bills after cancellation request.
- **Partial-result confusion:** drafts consumed as final artifacts.
- **Duplicate delegation:** retries without idempotency double-executing side effects.
- **Webhook insecurity:** unauthenticated push endpoints spoofing completion.
- **No correlation:** billing disputes unresolvable without task/artifact traceability.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Specify lifecycle SLAs in partner contracts: terminal-state guarantees, timeout behaviour, push reliability and artifact schemas. Design client UX for input-required, partial artifacts and cancellation truthfully.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Terminal-state completeness | Lifecycle hygiene | Hung tasks alert per partner |
| Input-required rate and resolution time | Specification quality | High rates mean skill or input design gaps |
| Artifact validation pass rate | Output contract | Rejects feed partner scorecards |
| Cancellation success and orphan rate | Control reliability | Orphans trigger contract review |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify terminal-state completeness — lifecycle hygiene; enforce: hung tasks alert per partner.
- Verify input-required rate and resolution time — specification quality; enforce: high rates mean skill or input design gaps.
- Verify artifact validation pass rate — output contract; enforce: rejects feed partner scorecards.
- Verify cancellation success and orphan rate — control reliability; enforce: orphans trigger contract review.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Streaming or push notifications for long tasks?**

Model answer: Streaming for interactive clients holding connections; push for server-to-server and very long tasks. Mature agents support both with consistent state semantics.

Follow-up to expect: Reliability design? Idempotent webhook handling, retries with backoff, GetTask reconciliation.

**Q2. Task hangs in working forever. Systemic fixes?**

Model answer: Heartbeats, server timeouts to terminal failure, client deadlines, cancellation propagation and hang-rate SLAs in partner contracts.

Follow-up to expect: Client behaviour meanwhile? Timeout, query state, avoid duplicate submission without idempotency.

### Rapid-fire follow-ups

**Q1. Design cross-vendor delegation with approvals.** A: Async tasks, streaming for supervision, input-required for approvals, artifacts with versioning, cancellation semantics, SLA/timeout and billing contract.

**Q2. Streaming vs push vs polling?** A: Streaming interactive, push long-running system-to-system, polling simple/low-volume.

**Q3. Billing on completed vs attempted?** A: Prefer completed/accepted-artifact with partial-result terms; define completion precisely to avoid disputes.

**Q4. Cancellation design?** A: Best-effort honour, terminal confirmation, kill-fee terms by stage, side-effect disclosure.

**Q5. Supervision UX essentials?** A: Fleet view by state/age/counterparty, stuck-task alerts, artifact preview, cancel with consequences.

## 10. Practice problems with solutions

**Problem 1.** Artifact arrives without expected schema fields. Client action?

Solution: Reject or quarantine, do not feed downstream automation, record partner scorecard event.

**Problem 2.** Input-required loops repeatedly. Diagnosis?

Solution: Underspecified skill inputs or client not supplying structured answers; fix contracts and examples.

**Problem 3.** Cancel requested, task completes anyway with side effects. Requirement?

Solution: Cancellation semantics and side-effect reporting in contract; audit and compensate.

## 11. Cheat sheet

- Async-first: submitted → working → input-required → completed/failed/canceled.
- Stream for interactive, push for long-running, poll for simple.
- Artifacts are versioned deliverables, distinct from messages.
- Define partial results, cancellation fees, idempotency, correlation IDs.
- SLA clocks per state; alert on stuck input-required tasks.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Task states, Messages and parts, Artifacts, Streaming updates, Push notifications, Cancellation and timeouts); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- A2A Protocol specification: [https://a2a-protocol.org/latest/specification/](https://a2a-protocol.org/latest/specification/)
- A2A, Life of a Task: [https://a2a-protocol.org/latest/topics/life-of-a-task/](https://a2a-protocol.org/latest/topics/life-of-a-task/)
- A2A, What's new in v1.0: [https://a2a-protocol.org/latest/whats-new-v1/](https://a2a-protocol.org/latest/whats-new-v1/)
