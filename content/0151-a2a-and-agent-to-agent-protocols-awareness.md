---
title: A2A and agent-to-agent protocols awareness
group: TRACK B — AI Product Management (core to frontier)
order: 151
---

# A2A and agent-to-agent protocols awareness

## Definition
Agent-to-agent protocols standardise how autonomous agents discover each other, advertise capabilities, delegate tasks and exchange results across organisational or vendor boundaries. The best-known example is Google's Agent2Agent (A2A) protocol, announced by Google in 2025 and now at v1.0: each agent publishes an Agent Card, a JSON document describing identity, skills, supported interfaces and authentication requirements, and clients submit tasks that move through states (`TASK_STATE_SUBMITTED`, `TASK_STATE_WORKING`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_AUTH_REQUIRED`, then terminal completed/failed/canceled/rejected), exchanging messages and artefacts over JSON-RPC, gRPC or HTTP+JSON bindings, with streaming and push notifications for long-running work.

## Intuition
MCP connects an agent to tools: things that do exactly what they are told. A2A connects an agent to another agent: a counterpart that interprets, plans, may ask clarifying questions, may refuse, and returns a result whose steps you cannot fully inspect. The analogy is API versus hiring a contractor. With a tool you specify the operation; with an agent you specify the outcome and negotiate the rest.

## Diagram

```text
Client agent -> fetch Agent Card (/.well-known/agent-card.json)
  -> SendMessage(task) -> SUBMITTED -> WORKING -> COMPLETED + artefacts
                     \-> INPUT_REQUIRED / AUTH_REQUIRED -> resume
                     \-> FAILED / CANCELED / REJECTED (terminal)
```

## How it works / Formal theory
Discovery means fetching the Agent Card from its well-known URL (`/.well-known/agent-card.json`), a registry, or direct configuration and reading skills and authentication schemes. Delegation means sending a task with a message; the remote agent may stream status updates, request more input — a first-class state, unlike tool calls — and finally return artefacts: documents, structured data, files. Identity and trust rest on standard web mechanisms: TLS, OAuth or API keys declared in the card, and JWS-signed Agent Cards (in v1.0) for card-integrity verification. The remote agent's reasoning, tools and prompts stay opaque; you contract on inputs, outputs and service levels.

Opacity changes the product maths. With a tool, failure is an error code. With a delegated agent, failure can be a plausible-looking wrong artefact delivered on time. The contract therefore needs acceptance criteria, and the client needs verification: programmatic checks, sampling, or a reviewing agent. Cost becomes two-sided — your agent's tokens plus the remote agent's price — and latency sums two planning loops.

```
total latency ~ client planning + remote task time + verification
total cost    = client tokens + remote agent fee + verification cost
```

MCP standardises vertical integration (agent down to tools and data); A2A standardises horizontal collaboration (agent across to peers). They compose: your agent uses MCP to reach your systems and A2A to delegate, say, travel booking or compliance review to a specialist agent run by another firm.

## Worked example
Hypothetical: a procurement agent must source quotes for 200 laptops. It discovers three supplier agents from their cards and sends each the same specification task. One returns in 40 seconds; one asks a clarifying question about warranty, entering input-required; one returns a quote 18% below the others but with consumer-grade machines quietly substituted. Without verification, the cheapest wins and the error surfaces at delivery. With an acceptance check — quoted model numbers must match the specification exactly, verified programmatically — the substitution is caught and that agent's reliability score drops. Notice where the product work sits: the acceptance test and the scorecard, not the protocol plumbing.

## Comparisons & trade-offs
| Dimension | Tool via MCP | Peer agent via A2A | Human contractor |
|---|---|---|---|
| Contract | Exact operation | Outcome plus acceptance criteria | Outcome plus judgement |
| Transparency | Full | Opaque internals | Partial |
| Failure mode | Error code | Plausible wrong result | Variable, accountable |
| Clarifying questions | No | Yes, as a task state | Yes |
| Accountability to user | Yours | Still yours, contractually shared | Theirs, partly |

## Failure modes & traps
- **Trusting the Agent Card:** capability claims are self-declared. Verify with test tasks; track delivered quality per agent over time.
- **No acceptance criteria:** delegating outcomes without machine-checkable criteria invites plausible wrong artefacts.
- **Looping delegation:** agents delegating to each other in cycles, burning budget. Carry task lineage and depth limits in every task.
- **Data leakage:** the task message may carry customer data to a third party. Classify what may leave your boundary before delegating anything.
- **Accountability gap:** your user blames you, not the remote agent. UX, refunds and escalation must assume the failure is yours.
- **Premature standardisation bets:** the space is young; isolate protocol specifics behind your own delegation interface so you can swap.

## Interview follow-ups
**Q: MCP versus A2A in one line?**
A: MCP connects agents to tools and data; A2A connects agents to other agents as opaque peers. Most systems need the first today and may need the second for cross-company workflows.

**Q: When delegate to an external agent rather than build?**
A: The capability is specialised, the provider holds data or licences you lack, volume is low or spiky, and you can write acceptance criteria that catch bad output cheaply.

**Q: How do you price a product built on delegated agents?**
A: Bundle remote fees with margin for verification and failure handling, cap per-task spend, and never let an unbounded remote task run against a fixed-price user plan.

**Q: Biggest risk in multi-vendor agent chains?**
A: Compounding opacity — nobody can reconstruct why the final artefact is wrong. Require task IDs, artefacts and status history at every hop for audit.

**Q: Is A2A ready for production dependence?**
A: The concepts — cards, task states, artefacts — are sound and worth designing around; treat any specific protocol version as replaceable and keep your delegation layer protocol-agnostic.

## Cheat sheet
- A2A: Agent Cards for discovery, tasks with states including input-required, artefacts as outputs.
- Tools are exact operations; peer agents are opaque outcome contracts.
- Verification and acceptance criteria are the product, not the transport.
- Carry lineage and depth limits to prevent delegation loops.
- Classify data before it crosses to another operator's agent.
- Design protocol-agnostic; the standard is still settling.

## Sources

- A2A Protocol, "What's New in v1.0" (task states, signed Agent Cards, bindings): https://a2a-protocol.org/latest/whats-new-v1/
- A2A Protocol specification: https://a2a-protocol.org/dev/specification/
