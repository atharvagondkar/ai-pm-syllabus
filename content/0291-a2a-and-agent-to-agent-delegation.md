---
title: A2A and agent-to-agent delegation
group: Latest — Dec 2026 update
order: 291
---
# A2A and agent-to-agent delegation

## Definition

A2A, agent-to-agent communication, refers to protocols and patterns by which autonomous agents delegate tasks to other agents — often built by different teams or vendors — exchanging requests, status, and results. Where MCP connects an agent to tools and data, A2A connects an agent to another agent as a peer worker with its own capabilities, reasoning, and accountability boundary.

## Intuition

Some work is better delegated as a task than invoked as a function. A tool call is deterministic and narrow: fetch this record, execute this refund. Delegation is open-ended: investigate this dispute, negotiate this schedule, research this market — the receiving agent plans its own steps. A2A standardises that handoff so products can compose specialist agents across organisational boundaries without sharing internals, the way APIs let services compose without sharing code.

## Diagram

```text
Delegating agent -> discovery (Agent Card) -> task (goal, scoped
  context, budget, deadline) -> status/clarifications -> artefact
  -> acceptance checks before the result is trusted or shown
```

## How it works

A delegation interaction typically includes:

```
Discovery:   agent card / capability description - what it can do,
             inputs it accepts, auth requirements, pricing/SLA hints
Task:        goal, context, constraints, deadline, budget
Execution:   asynchronous; status updates, clarifying questions,
             intermediate artefacts streamed back
Result:      deliverable plus evidence, confidence, cost incurred
Accountability: identity, authorisation scope, audit trail across agents
```

PM decisions: when delegation beats tool use or a single agent with more tools; how much context to share (enough to succeed, not so much that privacy or competitive information leaks); how to verify results from an agent you do not control — acceptance tests, sampling, evidence requirements; and how failure propagates — timeouts, partial results, fallback to human or alternative agent. Cost control matters doubly: a delegated agent spends its own tokens and tool calls, so budgets, caps, and per-task pricing must be explicit in the contract.

Trust is the central design problem. The delegating product remains accountable to its user for outcomes produced by another party's agent, so identity, authorisation scoping, and audit records across the boundary are product requirements, especially in financial workflows.

## Worked example (hypothetical)

Hypothetical: a merchant-support agent receives a complex chargeback dispute. Instead of handling evidence assembly itself, it delegates to a specialist dispute agent operated by the payments platform: task includes transaction identifiers, dispute reason, deadline, and a budget cap; context is scoped to the case, excluding unrelated merchant data. The specialist agent gathers evidence from transaction systems, drafts the representment, and returns it with citations and a confidence assessment. The support agent verifies the draft against acceptance checks — amounts match records, evidence items present, no unsupported claims — then presents it for human approval before submission. Hypothetical pilot metrics: evidence assembly time down from 45 to 12 minutes per case, representment acceptance rate unchanged, cost per case predictable under the cap. Delegation worked because the subtask was bounded, verifiable, and owned by a specialist with better data access.

## Comparisons & trade-offs

| Pattern | Best for | Weakness |
| --- | --- | --- |
| Tool call (MCP/API) | Deterministic, narrow actions | No autonomous planning |
| Subagent (same system) | Parallel work, context isolation | Same trust boundary, shared fate |
| A2A delegation (cross-boundary) | Specialist capability, vendor composition | Trust, verification, cost opacity |
| Single agent, more tools | Simplicity, coherence | Context overload, capability ceiling |
| Human handoff | Judgement, accountability | Cost, latency, scale limits |

Trade-off: capability access versus control. Delegation buys specialisation and organisational leverage at the price of verification burden and accountability complexity. Delegate bounded, verifiable subtasks first; keep open-ended, irreversible, or trust-critical work inside your own boundary until verification proves reliable.

## Failure modes & traps

- **Delegating unverifiable work:** results you cannot check become results you cannot stand behind.
- **Context over-sharing:** sensitive data sent to another party's agent beyond task need.
- **Budget blindness:** delegated agent spending without caps or cost reporting.
- **Accountability gaps:** user harmed, each side blames the other's agent.
- **Timeout and partial-result chaos** with no fallback path defined.
- **Identity spoofing:** accepting tasks or results from unauthenticated agents.
- **Delegation for its own sake** where a tool call or single agent is simpler and safer.

## Interview follow-ups

**Q: "MCP versus A2A — what is the difference?"**
Model answer: MCP connects agents to tools and data; A2A delegates tasks to peer agents with their own planning and accountability boundary.

**Q: "When would you delegate rather than build?"**
Model answer: bounded, verifiable subtasks where a specialist has better data or capability, with budget caps and acceptance checks defined.

**Q: "How do you trust another vendor's agent?"**
Model answer: identity and authorisation scoping, scoped context, evidence-bearing results, sampling verification, audit trails, and contractual accountability.

**Q: "What happens when the delegated agent fails mid-task?"**
Model answer: status and timeout contract, partial artefacts, fallback to alternative agent or human, and user communication that does not expose internal blame.

**Q: "How do you control cost across agents?"**
Model answer: per-task budgets in the delegation contract, cost reporting with results, and routing by task value.

## Applying it

Contract design deserves the same rigour as API design. Specify input schema, output schema, error taxonomy, and versioning for delegated tasks, so either side can evolve without breaking the other. Include a capability handshake: the receiving agent confirms it can perform the task class within the stated budget before work begins, rather than failing expensively halfway. These unglamorous details determine whether delegation survives contact with production traffic and organisational change.

## Cheat sheet

- MCP: agent to tools/data. A2A: agent to peer agent as delegated worker.
- Delegation contract: goal, scoped context, constraints, deadline, budget.
- Verify results with acceptance checks; require evidence, not just answers.
- Identity, authorisation, audit across the boundary are product requirements.
- Delegate bounded, verifiable subtasks first; keep irreversible work in-house.
- Define timeout, partial-result, and fallback behaviour before launch.

## Sources

- A2A Protocol, "What's New in v1.0": https://a2a-protocol.org/latest/whats-new-v1/
