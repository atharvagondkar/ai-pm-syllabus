---
title: AG-UI / agent-user interaction protocols
group: Latest — Dec 2026 update
order: 292
---

# AG-UI / agent-user interaction protocols

AG-UI, agent-user interaction protocols, standardise how agents communicate with user interfaces: streaming text and tool activity, shared state between agent and app, user interrupts and approvals, and frontend-rendered structured components driven by tool, activity and custom events (generative UI is a pattern built on the protocol, not a core event guarantee). The protocol layer separates agent logic from frontend implementation, so the same agent can drive web, mobile, or embedded interfaces consistently.

**Version check (December 2026).** AG-UI 1.0 shipped in September 2026 with a frozen specification and JSON Schema: 31 event types in eight families, THINKING events retired in favour of REASONING events, run outcomes including interrupt and cancelled. Originated by CopilotKit; treat SDK versions and spec version as separate pins.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="AG-UI / agent-user interaction protocols flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Frontend app</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">RunAgentInput</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Agent backend</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Typed event</tspan><tspan x="550" dy="15">stream</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: AG-UI standardises the agent-to-frontend boundary as one run request answered by typed streaming events. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Chat text alone is a poor interface for agents that act. Users need to see what the agent is doing, inspect intermediate results, correct course mid-task, approve consequential actions, and interact with structured artefacts — tables, forms, charts, confirmation cards — rather than paragraphs. Without a protocol, every product hand-builds streaming, state sync, and approval plumbing. AG-UI-style standards make these interactions composable and consistent, the way HTTP standardised document exchange.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Run lifecycle events

RUN_STARTED, RUN_FINISHED with outcome, RUN_ERROR and step markers frame every run. Only the lifecycle family is mandatory, which keeps minimal agents compliant while richer UIs opt into more families.

### Text and reasoning streams

Incremental message events render tokens as they arrive; reasoning events separate showable progress from encrypted provider blobs the client must store but not read.

### Tool-call events

Start, arguments, end and result events let the frontend render tool activity and execute frontend tools, with human approval inserted where policy requires.

### Shared state

STATE_SNAPSHOT and STATE_DELTA (JSON Patch) keep an application state object synchronised between agent and UI, enabling co-editing patterns beyond chat transcripts.

### Interrupts and human-in-the-loop

A run can finish with an interrupt outcome requesting input or approval, then resume — the protocol-level shape of approval UX without holding connections open.

### Generative UI and passthrough

Activity, subagent, RAW and CUSTOM events are escape hatches. Governance question: which custom events may third-party agents emit into your UI, and how are they sandboxed?

## 3. How it works, formally

Core interaction primitives a PM should know:

```
Event stream:   tokens, tool-call starts/results, progress, errors -
                rendered as live activity, not a spinner
Shared state:   agent and UI read/write a common state object
                (cart, form, plan) with synchronisation both ways
Interrupts:     run ends with an interrupt outcome listing what is
                pending; client resumes with a new run answering each
                interrupt (approval, clarification, or input)
Generative UI:  agent requests structured components (table, chart,
                confirmation card) rendered natively by the app
Lifecycle:      run started/finished, cancellation, resume after
                disconnect
```

Product decisions: what activity to surface (transparency versus noise — show consequential steps, summarise trivial ones); where interrupts sit (approval before irreversible actions, clarification when ambiguity is expensive); how shared state resolves conflicts when user and agent edit simultaneously; and which components the agent may generate, with validation so a malformed or manipulative component cannot mislead. In finance, confirmation cards deserve special design: amount, recipient, fees, and reversibility stated plainly, with approval bound to exactly what was displayed.

Measure interaction quality: approval-gate precision, interrupt frequency, task completion after interrupt, time-to-first-visible-progress, and user correction rates on shared state.

The quantitative core can be written compactly:

$$
\text{Perceived latency} \approx T_{\text{first event}} + \sum \text{gaps without meaningful progress}
$$

Users judge responsiveness by time to first meaningful event and by whether progress keeps arriving, not by total run time alone. Event design is therefore latency design: emit lifecycle and step events early, stream text, and never let a long tool call present as a frozen screen. Measure time-to-first-event and longest silent gap per run.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Accessibility and localisation belong in the protocol conversation early, not as retrofit. Streamed activity needs screen-reader-friendly summaries rather than token-by-token announcements; generated components must meet contrast, focus-order, and labelling standards; confirmation cards must render amounts, dates, and names correctly across locales. Products that bake these requirements into their component catalogue avoid the common outcome where the agent interface is powerful for some users and unusable for others.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: an expense-management agent prepares a reimbursement submission. Event stream shows it reading receipts, matching transactions, flagging two anomalies — visible progress instead of a blank wait. Shared state holds the expense table; the user edits a miscategorised row while the agent works, and the agent incorporates the correction. Interrupt: one receipt exceeds policy limit; the agent pauses with a confirmation card showing amount, policy clause, and options — submit with justification, split, or exclude. The user chooses justification, types one line, and the agent completes submission, returning a summary card with totals and reference number. Hypothetical pilot results: completion rate up from 71% to 88% versus chat-only version, support contacts about submission status down by half. The model did not change; the interaction protocol did.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a run takes 24 seconds. Design A shows a spinner until the final answer: perceived wait 24s, abandonment in testing 31%. Design B emits RUN_STARTED at 0.3s, step events at 2s and 9s, streamed text from 11s: same total time, abandonment 9% (hypothetical). The engineering cost was event plumbing, not model speed. PMs should budget for progress UX with the same seriousness as model latency, and set a maximum silent-gap budget, for example 3 seconds, as a launch gate.

## 5. Code and artefacts

```json
{"type": "RUN_STARTED", "threadId": "t-91", "runId": "r-1042"}
{"type": "STEP_STARTED", "stepName": "search_policy_docs"}
{"type": "TOOL_CALL_START", "toolCallId": "tc-1", "toolCallName": "search"}
{"type": "STATE_DELTA", "delta": [{"op": "replace", "path": "/status", "value": "drafting"}]}
{"type": "TEXT_MESSAGE_CONTENT", "messageId": "m-1", "delta": "Your refund is "}
{"type": "RUN_FINISHED", "threadId": "t-91", "runId": "r-1042", "outcome": {"type": "success"}}
```

Each event is one JSON object over server-sent events in the default binding. The frontend contract is a state machine: validate ordering, tolerate unknown families, never synthesise RUN_FINISHED for a truncated stream, and render interrupts as first-class UI. Contract-test the event stream like an API, because it is one.

## 6. Options, comparisons and trade-offs

| Interface approach | Strength | Weakness |
| --- | --- | --- |
| Plain chat text | Simple, universal | Actions invisible, approvals clumsy |
| Custom streaming + cards | Tailored UX | Rebuilt per product, inconsistent |
| AG-UI-style protocol | Reusable, stateful, interruptible | Standard maturity, learning curve |
| Fully generative UI | Flexible, agent-driven | Validation, trust, accessibility risk |
| Traditional forms + AI assist | Predictable, auditable | Less adaptive to open-ended tasks |

Trade-off: agent flexibility versus interface predictability. The more UI the agent generates, the more validation, accessibility, and trust design the product must supply. Constrain generation to a vetted component catalogue for consequential actions; allow freer composition for informational displays.

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Spinner blindness:** long agent runs with no visible progress; users abandon or duplicate-submit.
- **Approval ambiguity:** user approves something different from what executes; bind approval to displayed details.
- **State conflicts:** user and agent edits overwriting each other silently.
- **Interrupt overload:** constant clarifications training users to click through.
- **Unvalidated generated components** displaying wrong amounts or misleading options.
- **No cancellation path:** runaway agent the user cannot stop.
- **Accessibility neglect** in streamed and generated content.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Own the event-to-UX mapping: what users see for reasoning, tool calls, state changes and interrupts; what is hidden; how errors and cancellations read. Decide which agents may drive your UI and which event families you accept from each, and require spec-version conformance tests from framework vendors.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Time to first event p95 | Perceived responsiveness | Gate releases on a silent-gap budget |
| Run completion vs interrupt vs error mix | Interaction health | Spikes in interrupts mean underspecified tasks or gates |
| State-delta conflict rate | Shared-state integrity | Conflicts need UX, not silent overwrites |
| Abandonment during long runs | Progress UX quality | Correlate with longest silent gap, not total time |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify time to first event p95 — perceived responsiveness; enforce: gate releases on a silent-gap budget.
- Verify run completion vs interrupt vs error mix — interaction health; enforce: spikes in interrupts mean underspecified tasks or gates.
- Verify state-delta conflict rate — shared-state integrity; enforce: conflicts need ux, not silent overwrites.
- Verify abandonment during long runs — progress ux quality; enforce: correlate with longest silent gap, not total time.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Why standardise agent-to-UI events at all?**

Model answer: Without it, every agent framework invents streaming, state sync and approval shapes, and frontends cannot swap backends. A typed event protocol makes the UI an asset independent of the agent vendor and makes progress, interrupts and errors testable.

Follow-up to expect: What stays proprietary? Rendering, design system and product-specific custom events — governed, not ad hoc.

**Q2. How do interrupts change approval UX design?**

Model answer: Approval becomes a resumable run outcome with structured context, not a blocking modal hack. Design what evidence the user sees, what edits they can make, timeout behaviour and audit of who approved what.

Follow-up to expect: What if the user never responds? Expiry, escalation and safe default must be specified per action risk.

### Rapid-fire follow-ups

**Q: "Why is chat not enough for agents?"**
Model answer: agents act over time; users need visible progress, structured artefacts, mid-task correction, and approvals bound to exact details.

**Q: "What does an agent-UI protocol standardise?"**
Model answer: event streaming, shared state, interrupts and approvals, frontend-rendered components from tool/activity events, run lifecycle including cancellation and resume.

**Q: "How do you design approval UX for payments?"**
Model answer: confirmation card with amount, recipient, fees, reversibility; approval bound to displayed values; audit record of what was shown and approved.

**Q: "How much agent activity should users see?"**
Model answer: consequential steps in detail, trivial steps summarised; tune by completion and trust metrics, not aesthetics.

**Q: "What metrics judge agent interaction quality?"**
Model answer: completion rate, gate precision, interrupt frequency, correction rates, time to first visible progress.

## 10. Practice problems with solutions

**Problem 1.** A stream ends without RUN_FINISHED or RUN_ERROR. Client behaviour?

Solution: Treat the run as failed/truncated, surface recovery, and never fabricate success; log it as a protocol violation by the producer.

**Problem 2.** Your UI ignores reasoning events. Compliance implication?

Solution: Accept and discard unknown or unused families gracefully; only lifecycle emission is mandatory for producers, tolerance is mandatory for consumers.

**Problem 3.** Silent gaps average 6s during tool calls. Cheapest fix?

Solution: Emit step/tool progress events and state deltas during execution before buying a faster model.

## 11. Cheat sheet

- Primitives: event stream, shared state (snapshot/delta), interrupts, lifecycle; generative UI is built on top.
- Show consequential activity; summarise trivial steps.
- Approval bound to exactly what was displayed, with audit record.
- Constrain generated UI to vetted components for consequential actions.
- Cancellation and resume are product requirements, not edge cases.
- Measure completion, gate precision, interrupts, corrections.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Run lifecycle events, Text and reasoning streams, Tool-call events, Shared state, Interrupts and human-in-the-loop, Generative UI and passthrough); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- AG-UI documentation, events: [https://docs.ag-ui.com/concepts/events](https://docs.ag-ui.com/concepts/events)
- AG-UI protocol repository: [https://github.com/ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)
- CopilotKit, AG-UI 1.0 announcement: [https://www.copilotkit.ai/blog/ag-ui-1.0](https://www.copilotkit.ai/blog/ag-ui-1.0)
