---
title: AG-UI deep dive: event streams, shared state, interrupts, generative UI
group: Latest — Dec 2026 update
order: 335
---
# AG-UI deep dive: event streams, shared state, interrupts, generative UI

## Definition

AG-UI (Agent–User Interaction Protocol) is an open, event-based protocol between an agent backend and a frontend application. Instead of the frontend polling a chat endpoint and receiving only text, the agent emits a typed stream of events — run started/finished, text message deltas, tool-call start/args/end, state snapshots and deltas, and interrupt requests — and the frontend can send back user messages, tool results executed client-side, and responses to interrupts. Shared state is a first-class object both sides read and patch, enabling generative UI: the agent drives real interface components rather than describing them in prose.

## Intuition

A chat bubble is a bad cockpit for an agent that books, edits, approves and waits. AG-UI is closer to a shared whiteboard with a control panel: the user watches steps appear, sees a form pre-filled by the agent, corrects one field, approves a charge, and the agent resumes with that correction in state. The protocol's value is not streaming text faster; it is making agent progress, uncertainty and requests for authority visible and actionable in the product's own UI language.

## Diagram

```text
agent backend --typed event stream--> frontend
  run/text/tool/state/interrupt events     | renders UI
        ^                                  v
        +---- user input, tool results, interrupt replies ----+
```

Primary source: AG-UI documentation, https://docs.ag-ui.com/introduction

## How it works / Formal theory

A run begins with the frontend sending messages, available frontend tools, and current shared state. The agent streams events over SSE or WebSocket. Key event families: lifecycle (run/step started, finished, error), text (message start, content delta, end), tool calls (start, argument deltas, end, result), state (snapshot, JSON-patch delta), and special events such as interrupts requiring human input. Frontend tools let the agent invoke capabilities only the client has — geolocation, camera, local file pickers, navigation — with user consent. Generative UI patterns range from static components the agent fills with data, to declarative component specs the frontend renders safely.

```
approval latency = t(user responds to interrupt) - t(interrupt emitted)
interrupt rate   = interrupts / completed runs
abandonment      = runs abandoned while awaiting input / runs with interrupts
state divergence = patches rejected or overwritten / total state patches
```

Design decisions a PM owns: which agent actions render as visible steps versus silent background work; which require an interrupt (irreversible, costly, policy-sensitive); how shared state is versioned when user and agent edit simultaneously; and what the resume contract is after an interrupt times out. Ordering and idempotency of events matter because networks drop: clients need sequence handling, reconnect with state snapshot, and deduplication so a re-emitted tool call does not double-execute in the browser.

## Worked example

Hypothetical: an insurance claims assistant in a mobile app. The agent reads the policy (backend tool), asks the user to photograph damage (frontend tool: camera), pre-fills a claim form via state patches, and interrupts for confirmation before submitting a claim above a hypothetical $2,000 threshold. Metrics over a hypothetical month: 40,000 runs, interrupt rate 0.9 per run, median approval latency 41 seconds, abandonment during interrupts 6%, and state-patch conflicts 0.3%. The team discovers abandonment spikes when the interrupt arrives while the user is mid-photo-upload, so they queue interrupts until uploads finish — a UX sequencing fix no model upgrade would have found.

## Comparisons & trade-offs

| Approach | Progress visibility | Human approval | UI richness | Cost/complexity |
|---|---|---|---|---|
| Plain chat API | Text only | Conversational, unstructured | Low | Lowest |
| Custom WebSocket events | Full | Custom-built | Full | You own the schema forever |
| AG-UI | Typed event stream | Interrupt/resume built in | Generative UI, shared state | Adopt spec + SDKs |
| Polling REST | Delayed snapshots | Awkward | Medium | Simple, laggy |

## Failure modes & traps

- **Interrupt spam:** asking approval for reversible trivia trains users to click through the one approval that matters — approval fatigue.
- **State desync:** agent and user edit the same object; last-write-wins silently discards the user's correction.
- **Unsafe generative UI:** rendering agent-supplied markup/code without a component allowlist invites injection through tool outputs.
- **Consent laundering:** a frontend tool (e.g. contacts access) invoked without a clear, specific consent prompt because "the agent asked".
- **Zombie runs:** user closes the app mid-interrupt; without timeout/resume semantics the task hangs or, worse, auto-approves.

## Interview follow-ups

**Q: Why not just stream markdown in chat?** A: Approvals, form edits, client-side tools and progress state need structure. Markdown forces parsing prose for control flow and gives no shared-state or interrupt contract.

**Q: How do you decide what needs an interrupt?** A: Irreversibility × cost × policy sensitivity. Reversible and cheap: proceed with undo. Irreversible or above a spend threshold: interrupt with a clear summary of consequence.

**Q: How do you handle reconnects?** A: Server keeps run state; client reconnects, receives a state snapshot plus missed events by sequence, and deduplicates tool calls by ID.

**Q: What metrics prove AG-UI is working?** A: Interrupt rate, approval latency, abandonment at interrupts, task completion, and correction rate on agent-filled state.

## Operating notes

In production, treat the event stream as a contract with versioning discipline: additive event types are safe, renamed fields are breaking changes for every frontend. Instrument the funnel from interrupt emitted to interrupt answered to run completed, segmented by interrupt type, because a single blended approval-latency number hides which request users actually dread. Provide a reference frontend implementation and a conformance test suite if third parties will build clients; protocol adoption dies when every integrator must reverse-engineer event ordering from examples. Finally, design the disconnected experience explicitly — queued user responses, stale-state banners, and clear rules for what the agent may do while the user is away.

## Cheat sheet

- AG-UI = typed agent-to-frontend events: lifecycle, text, tool calls, state, interrupts.
- Shared state via snapshot + JSON-patch deltas; version it, expect conflicts.
- Frontend tools run client-side capabilities under explicit consent.
- Generative UI: agent fills allowlisted components, never raw markup.
- Watch: interrupt rate, approval latency, abandonment, state divergence.
