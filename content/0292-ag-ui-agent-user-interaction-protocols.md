---
title: AG-UI / agent-user interaction protocols
group: Latest — Dec 2026 update
order: 292
---
# AG-UI / agent-user interaction protocols

## Definition

AG-UI, agent-user interaction protocols, standardise how agents communicate with user interfaces: streaming text and tool activity, shared state between agent and app, user interrupts and approvals, and frontend-rendered structured components driven by tool, activity and custom events (generative UI is a pattern built on the protocol, not a core event guarantee). The protocol layer separates agent logic from frontend implementation, so the same agent can drive web, mobile, or embedded interfaces consistently.

## Intuition

Chat text alone is a poor interface for agents that act. Users need to see what the agent is doing, inspect intermediate results, correct course mid-task, approve consequential actions, and interact with structured artefacts — tables, forms, charts, confirmation cards — rather than paragraphs. Without a protocol, every product hand-builds streaming, state sync, and approval plumbing. AG-UI-style standards make these interactions composable and consistent, the way HTTP standardised document exchange.

## Diagram

```text
Agent backend --typed events--> UI: RUN_STARTED, tool calls,
  STATE_SNAPSHOT/DELTA, text stream, RUN_FINISHED (or interrupt)
User approves/edits in UI -> resume run with the answer
```

## How it works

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

## Worked example (hypothetical)

Hypothetical: an expense-management agent prepares a reimbursement submission. Event stream shows it reading receipts, matching transactions, flagging two anomalies — visible progress instead of a blank wait. Shared state holds the expense table; the user edits a miscategorised row while the agent works, and the agent incorporates the correction. Interrupt: one receipt exceeds policy limit; the agent pauses with a confirmation card showing amount, policy clause, and options — submit with justification, split, or exclude. The user chooses justification, types one line, and the agent completes submission, returning a summary card with totals and reference number. Hypothetical pilot results: completion rate up from 71% to 88% versus chat-only version, support contacts about submission status down by half. The model did not change; the interaction protocol did.

## Comparisons & trade-offs

| Interface approach | Strength | Weakness |
| --- | --- | --- |
| Plain chat text | Simple, universal | Actions invisible, approvals clumsy |
| Custom streaming + cards | Tailored UX | Rebuilt per product, inconsistent |
| AG-UI-style protocol | Reusable, stateful, interruptible | Standard maturity, learning curve |
| Fully generative UI | Flexible, agent-driven | Validation, trust, accessibility risk |
| Traditional forms + AI assist | Predictable, auditable | Less adaptive to open-ended tasks |

Trade-off: agent flexibility versus interface predictability. The more UI the agent generates, the more validation, accessibility, and trust design the product must supply. Constrain generation to a vetted component catalogue for consequential actions; allow freer composition for informational displays.

## Failure modes & traps

- **Spinner blindness:** long agent runs with no visible progress; users abandon or duplicate-submit.
- **Approval ambiguity:** user approves something different from what executes; bind approval to displayed details.
- **State conflicts:** user and agent edits overwriting each other silently.
- **Interrupt overload:** constant clarifications training users to click through.
- **Unvalidated generated components** displaying wrong amounts or misleading options.
- **No cancellation path:** runaway agent the user cannot stop.
- **Accessibility neglect** in streamed and generated content.

## Interview follow-ups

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

## Applying it

Accessibility and localisation belong in the protocol conversation early, not as retrofit. Streamed activity needs screen-reader-friendly summaries rather than token-by-token announcements; generated components must meet contrast, focus-order, and labelling standards; confirmation cards must render amounts, dates, and names correctly across locales. Products that bake these requirements into their component catalogue avoid the common outcome where the agent interface is powerful for some users and unusable for others.

## Cheat sheet

- Primitives: event stream, shared state (snapshot/delta), interrupts, lifecycle; generative UI is built on top.
- Show consequential activity; summarise trivial steps.
- Approval bound to exactly what was displayed, with audit record.
- Constrain generated UI to vetted components for consequential actions.
- Cancellation and resume are product requirements, not edge cases.
- Measure completion, gate precision, interrupts, corrections.

## Sources

- AG-UI documentation, Events (lifecycle, state snapshot/delta, interrupt outcome and resume): https://docs.ag-ui.com/concepts/events
- CopilotKit, "Introducing AG-UI 1.0": https://www.copilotkit.ai/blog/ag-ui-1.0
