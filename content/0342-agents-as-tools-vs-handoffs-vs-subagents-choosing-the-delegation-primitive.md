---
title: Agents-as-tools vs handoffs vs subagents: choosing the delegation primitive
group: Latest — Dec 2026 update
order: 342
---
# Agents-as-tools vs handoffs vs subagents: choosing the delegation primitive

## Definition

Three delegation primitives cover most multi-agent designs. **Agents-as-tools:** a parent agent calls a specialist agent like a function — bounded input, returned output, parent retains control and conversation ownership. **Handoffs:** control transfers to a peer agent, which owns the interaction until it hands off again. **Subagents:** a parent spawns isolated workers (often in parallel) with fresh context, which return distilled results; the parent merges and remains accountable. They differ in control flow, context sharing, autonomy granted, and how failure surfaces.

## Intuition

Agents-as-tools is asking a colleague a question in the corridor: you keep the meeting, they answer and leave. A handoff is transferring the client to that colleague entirely — their meeting now. Subagents are sending three analysts to three archives simultaneously and reading their one-page summaries. Choosing wrongly creates familiar pain: a handoff where you needed a quick answer loses your place in the conversation; an agent-as-tool where the specialist needed a ten-turn dialogue with the user strangles it into single exchanges; subagents where context was deeply shared return summaries missing the one detail that mattered.

## Diagram

```text
agents-as-tools: caller keeps control, callee returns result
handoffs:        control + conversation transfer to specialist
subagents:       isolated context, parallel work, result contract
```

## How it works / Formal theory

Decide on four axes. **Task coupling:** tightly coupled, context-heavy work favours keeping one owner (tool calls or single agent); loosely coupled subtasks favour subagents. **Context size:** if the subtask needs a huge context the parent should not carry (searching 500 files), subagent isolation protects the parent's window. **Autonomy and duration:** long, open-ended, user-facing phases suit handoffs; bounded queries suit tools. **Audit and accountability:** tool calls and subagents keep a clear parent owner; handoffs move ownership and need explicit transfer records.

```
choose tool-call  if: bounded I/O, parent must retain control,
                      specialist needs no user dialogue
choose handoff    if: sequential phase change, specialist should
                      own user interaction, persona/tools differ
choose subagent   if: parallelisable, context-heavy exploration,
                      parent needs summary not transcript
overhead(tool) < overhead(subagent) < overhead(handoff) typically,
in context transferred and coordination risk
```

Primitives compose: a supervisor spawns subagents, one of which calls a pricing agent-as-tool, then hands the user to a billing agent for payment. Define result contracts for tools/subagents (schema, evidence, confidence, failure format) and handoff contracts for transfers (facts, commitments, open items). Budgets attach at each delegation: tokens, time, tool permissions — narrower than the parent's, always.

## Worked example

Hypothetical: redesigning a monolithic support-and-sales agent that resolves 52% of sessions. Analysis shows three distinct needs. Product-compatibility questions are bounded lookups → pricing/compatibility agent-as-tool, parent keeps conversation. Deep troubleshooting needs 15-turn dialogue with device tools → handoff to a technical agent with a structured contract. "Compare plans for my 40-person company" needs parallel research across catalogues → three subagents return comparison tables for the parent to present. Hypothetical result after redesign: resolution 66%, average handoffs 0.4/session, subagent tasks on 12% of sessions costing $0.35 each but lifting enterprise conversion enough to pay for themselves. The monolith's problem was never intelligence; it was one control shape forced onto three kinds of work.

## Comparisons & trade-offs

| Primitive | Control | Context | Parallelism | Accountability | Failure mode |
|---|---|---|---|---|---|
| Agent-as-tool | Parent retains | Scoped input/output | Possible | Parent | Specialist starved of context/dialogue |
| Handoff | Transfers to peer | Contract or history moves | No | Current owner | Loops, context loss |
| Subagent | Parent retains | Isolated, summary returns | Yes | Parent | Summary omits key detail |
| Single agent | One owner | One window | No | Clear | Context overflow, no specialisation |

## Failure modes & traps

- **Handoff for a lookup:** user loses conversational thread for a question a tool call would have answered invisibly.
- **Tool-call straitjacket:** specialist needing iterative clarification is forced into one-shot exchanges, guessing instead of asking.
- **Subagent summary loss:** parallel workers return confident summaries; the contradicting evidence stayed in their discarded context.
- **Unbounded delegation:** no budget or permission narrowing at any primitive, so cost and risk compound invisibly.
- **Primitive soup:** all three used everywhere with no decision rule, making traces unreadable and ownership unanswerable.

## Interview follow-ups

**Q: Give your decision rule in one breath.** A: Bounded query, keep control: agent-as-tool. Phase change with user dialogue: handoff. Parallel context-heavy exploration: subagents. Otherwise, one agent.

**Q: How do you redesign a monolithic agent without losing reliability?** A: Mine failure traces to find distinct work shapes, extract one primitive at a time behind evals, keep the parent accountable, and compare against the monolith baseline per slice.

**Q: What goes in a subagent result contract?** A: Answer, evidence pointers, confidence, assumptions, and explicit gaps — so the parent can merge and challenge rather than trust.

**Q: Which primitive is hardest to audit?** A: Handoffs, because ownership moves; mitigate with transfer records and shared task state enforced by the harness.

**Q: Can a subagent hand off?** A: It can request escalation to its parent; letting subagents transfer user ownership breaks the parent's accountability model.

## Operating notes

Document the delegation decision rule where engineers will actually find it, with worked examples from your own system, and review architecture proposals against it. In traces, tag every delegation with its primitive type so cost, latency and failure can be sliced by primitive rather than guessed. Audit a sample of agent-as-tool calls for context starvation and a sample of handoffs for commitment loss; these two failure classes are invisible in aggregate success metrics. When a specialist's usage pattern changes — a lookup tool that now needs dialogue, a handoff target that mostly answers one question — migrate its primitive deliberately instead of letting the mismatch calcify.

## Cheat sheet

- Tool = ask and retain control; handoff = transfer ownership; subagent = parallel isolated worker, summary returns.
- Axes: coupling, context size, autonomy/duration, audit needs.
- Narrow budgets and permissions at every delegation.
- Result contracts for tools/subagents; handoff contracts for transfers.
- Compose deliberately; document the decision rule for the team.
