---
title: AG-UI deep dive: event streams, shared state, interrupts, generative UI
group: Latest — Dec 2026 update
order: 335
---

# AG-UI deep dive: event streams, shared state, interrupts, generative UI

AG-UI (Agent–User Interaction Protocol) is an open, event-based protocol between an agent backend and a frontend application. Instead of the frontend polling a chat endpoint and receiving only text, the agent emits a typed stream of events — run started/finished, text message deltas, tool-call start/args/end, state snapshots and deltas, and interrupt requests — and the frontend can send back user messages, tool results executed client-side, and responses to interrupts. Shared state is a first-class object both sides read and patch, enabling generative UI: the agent drives real interface components rather than describing them in prose.

**Version check (December 2026).** AG-UI 1.0 (September 2026): frozen spec plus JSON Schema, 31 event types in eight families, REASONING replaces THINKING, RUN_FINISHED outcomes include success, interrupt and cancelled; default binding is HTTP POST plus server-sent events.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="AG-UI deep dive: event streams, shared state, interrupts, generative UI flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">RunAgentInput</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Event stream</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Shared state</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Interrupt /</tspan><tspan x="550" dy="15">resume</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Split AG-UI deep dive: event families, shared state, interrupts and generative UI under the 1.0 specification. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A chat bubble is a bad cockpit for an agent that books, edits, approves and waits. AG-UI is closer to a shared whiteboard with a control panel: the user watches steps appear, sees a form pre-filled by the agent, corrects one field, approves a charge, and the agent resumes with that correction in state. The protocol's value is not streaming text faster; it is making agent progress, uncertainty and requests for authority visible and actionable in the product's own UI language.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Event families

Lifecycle, text, tool call, state, reasoning, activity, subagent and passthrough families. Producers must emit lifecycle; consumers must tolerate all families.

### Shared state sync

STATE_SNAPSHOT replaces, STATE_DELTA patches via JSON Patch, MESSAGES_SNAPSHOT syncs history. Conflict policy and ownership per state region are product decisions.

### Interrupts

Run finishes with interrupt outcome carrying structured requests; client resumes with user input or approval. Timeout and expiry semantics per action risk.

### Generative UI

Agents propose interface components through activity and custom events; hosts render from allow-listed component catalogues, never arbitrary code.

### Reasoning events

Showable progress separated from encrypted provider reasoning blobs clients store and return without reading.

### Versioning and conformance

Schema-validated events, in-band version negotiation and contract tests per producer. Unknown events tolerated, malformed events rejected.

## 3. How it works, formally

A run begins with the frontend sending messages, available frontend tools, and current shared state. The agent streams events over SSE or WebSocket. Key event families: lifecycle (run/step started, finished, error), text (message start, content delta, end), tool calls (start, argument deltas, end, result), state (snapshot, JSON-patch delta), and special events such as interrupts requiring human input. Frontend tools let the agent invoke capabilities only the client has — geolocation, camera, local file pickers, navigation — with user consent. Generative UI patterns range from static components the agent fills with data, to declarative component specs the frontend renders safely.

```
approval latency = t(user responds to interrupt) - t(interrupt emitted)
interrupt rate   = interrupts / completed runs
abandonment      = runs abandoned while awaiting input / runs with interrupts
state divergence = patches rejected or overwritten / total state patches
```

Design decisions a PM owns: which agent actions render as visible steps versus silent background work; which require an interrupt (irreversible, costly, policy-sensitive); how shared state is versioned when user and agent edit simultaneously; and what the resume contract is after an interrupt times out. Ordering and idempotency of events matter because networks drop: clients need sequence handling, reconnect with state snapshot, and deduplication so a re-emitted tool call does not double-execute in the browser.

The quantitative core can be written compactly:

$$
\text{UI trust} = \text{ordered events} + \text{state consistency} + \text{honest terminal outcomes}
$$

Frontends build state machines on event ordering and terminal outcomes. Truncated streams, synthesised success or state drift destroy trust faster than slow responses. Contract-test ordering, interrupts and error paths, not only happy streams.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

In production, treat the event stream as a contract with versioning discipline: additive event types are safe, renamed fields are breaking changes for every frontend. Instrument the funnel from interrupt emitted to interrupt answered to run completed, segmented by interrupt type, because a single blended approval-latency number hides which request users actually dread. Provide a reference frontend implementation and a conformance test suite if third parties will build clients; protocol adoption dies when every integrator must reverse-engineer event ordering from examples. Finally, design the disconnected experience explicitly — queued user responses, stale-state banners, and clear rules for what the agent may do while the user is away.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: an insurance claims assistant in a mobile app. The agent reads the policy (backend tool), asks the user to photograph damage (frontend tool: camera), pre-fills a claim form via state patches, and interrupts for confirmation before submitting a claim above a hypothetical USD 2,000 threshold. Metrics over a hypothetical month: 40,000 runs, interrupt rate 0.9 per run, median approval latency 41 seconds, abandonment during interrupts 6%, and state-patch conflicts 0.3%. The team discovers abandonment spikes when the interrupt arrives while the user is mid-photo-upload, so they queue interrupts until uploads finish — a UX sequencing fix no model upgrade would have found.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: co-editing agent emits state deltas while user edits the same fields; conflict rate 6% with silent overwrites causing complaints. Adding per-field ownership, delta versioning and conflict UX cuts silent overwrites to zero and conflicts to 1.5% (teaching numbers). Shared state is a collaboration protocol, not a sync afterthought.

## 5. Code and artefacts

```json
{"type": "STATE_SNAPSHOT", "snapshot": {"draft": "", "status": "planning"}}
{"type": "STATE_DELTA", "delta": [{"op": "replace", "path": "/status", "value": "awaiting_approval"}]}
{"type": "RUN_FINISHED", "outcome": {"type": "interrupt",
  "interrupts": [{"id": "i-1", "reason": "approval",
    "message": "Send refund of 42.00?"}]}}
// Client resumes with approval; agent continues the run.
```

Interrupts carry structured reasons the UI renders as approval cards with evidence. Generative UI components come from a host-owned catalogue with schema validation; agent-supplied markup is an injection surface.

## 6. Options, comparisons and trade-offs

| Approach | Progress visibility | Human approval | UI richness | Cost/complexity |
|---|---|---|---|---|
| Plain chat API | Text only | Conversational, unstructured | Low | Lowest |
| Custom WebSocket events | Full | Custom-built | Full | You own the schema forever |
| AG-UI | Typed event stream | Interrupt/resume built in | Generative UI, shared state | Adopt spec + SDKs |
| Polling REST | Delayed snapshots | Awkward | Medium | Simple, laggy |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Interrupt spam:** asking approval for reversible trivia trains users to click through the one approval that matters — approval fatigue.
- **State desync:** agent and user edit the same object; last-write-wins silently discards the user's correction.
- **Unsafe generative UI:** rendering agent-supplied markup/code without a component allowlist invites injection through tool outputs.
- **Consent laundering:** a frontend tool (e.g. contacts access) invoked without a clear, specific consent prompt because "the agent asked".
- **Zombie runs:** user closes the app mid-interrupt; without timeout/resume semantics the task hangs or, worse, auto-approves.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Own event-to-UX mapping, state ownership rules, interrupt design and component catalogue governance. Require conformance tests from agent framework vendors and monitor silent-gap and conflict metrics.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Event ordering violations | Protocol integrity | Producer contract tests gate releases |
| State conflict rate | Collaboration quality | Silent overwrites must be zero |
| Interrupt resolution time and abandonment | Approval UX | By interrupt reason |
| Time to first event and silent gaps | Perceived latency | Budgets per run type |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify event ordering violations — protocol integrity; enforce: producer contract tests gate releases.
- Verify state conflict rate — collaboration quality; enforce: silent overwrites must be zero.
- Verify interrupt resolution time and abandonment — approval ux; enforce: by interrupt reason.
- Verify time to first event and silent gaps — perceived latency; enforce: budgets per run type.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. How do interrupts differ from chat questions?**

Model answer: Structured run outcomes with typed reasons, evidence and resume semantics, rendered as approval or input UI with audit — not free-text the user must parse.

Follow-up to expect: Design requirements? Expiry, escalation, editability and who may approve.

**Q2. Generative UI safely?**

Model answer: Allow-listed components with schemas, host rendering, no arbitrary code or markup, data binding validation and fallback rendering.

Follow-up to expect: Risk? Injection and phishing-like UI from compromised agents; catalogue governance is security.

### Rapid-fire follow-ups

**Q: Why not just stream markdown in chat?** A: Approvals, form edits, client-side tools and progress state need structure. Markdown forces parsing prose for control flow and gives no shared-state or interrupt contract.

**Q: How do you decide what needs an interrupt?** A: Irreversibility × cost × policy sensitivity. Reversible and cheap: proceed with undo. Irreversible or above a spend threshold: interrupt with a clear summary of consequence.

**Q: How do you handle reconnects?** A: Server keeps run state; client reconnects, receives a state snapshot plus missed events by sequence, and deduplicates tool calls by ID.

**Q: What metrics prove AG-UI is working?** A: Interrupt rate, approval latency, abandonment at interrupts, task completion, and correction rate on agent-filled state.

## 10. Practice problems with solutions

**Problem 1.** Stream truncates mid-run. Client behaviour?

Solution: Show failure with recovery; never synthesise RUN_FINISHED success.

**Problem 2.** State delta conflicts with user edit. Policy?

Solution: Ownership rules, versioning, conflict UX; no silent overwrite.

**Problem 3.** Agent emits unknown custom event. Consumer behaviour?

Solution: Tolerate and ignore gracefully; log for conformance review.

## 11. Cheat sheet

- AG-UI = typed agent-to-frontend events: lifecycle, text, tool calls, state, interrupts.
- Shared state via snapshot + JSON-patch deltas; version it, expect conflicts.
- Frontend tools run client-side capabilities under explicit consent.
- Generative UI: agent fills allowlisted components, never raw markup.
- Watch: interrupt rate, approval latency, abandonment, state divergence.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Event families, Shared state sync, Interrupts, Generative UI, Reasoning events, Versioning and conformance); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- AG-UI documentation, events: [https://docs.ag-ui.com/concepts/events](https://docs.ag-ui.com/concepts/events)
- AG-UI protocol repository: [https://github.com/ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)
- CopilotKit, AG-UI 1.0 announcement: [https://www.copilotkit.ai/blog/ag-ui-1.0](https://www.copilotkit.ai/blog/ag-ui-1.0)
