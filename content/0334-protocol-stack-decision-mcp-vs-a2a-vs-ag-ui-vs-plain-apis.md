---
title: Protocol stack decision: MCP vs A2A vs AG-UI vs plain APIs
group: Latest — Dec 2026 update
order: 334
---
# Protocol stack decision: MCP vs A2A vs AG-UI vs plain APIs

## Definition

Four integration layers solve four different boundary problems in an agent product. **MCP (Model Context Protocol)** connects an agent host to tools, resources and prompts exposed by a server — agent-to-tools/data. **A2A (Agent2Agent)** connects one autonomous agent to another as a peer that can accept a delegated task, stream progress and return artefacts — agent-to-agent. **AG-UI** connects an agent backend to a user-facing frontend through a typed event stream — agent-to-user interface. A **plain API** (REST, gRPC, GraphQL, webhooks) is deterministic software-to-software integration with no model in the loop on either side. Choosing among them is choosing who the counterparty is, how much autonomy it has, and what contract governs failure.

## Intuition

Think of a travel desk. Plain APIs are the booking engine's fixed forms: exact fields, exact responses. MCP is giving your assistant a standardised set of desk tools — a flight search, a calendar, a payments terminal — that any trained assistant can pick up. A2A is phoning another travel agency and asking it to handle the whole visa leg, trusting its internal process. AG-UI is the counter display showing the customer what is happening, asking "approve this fare?" and rendering options as cards rather than raw text. Confusing these layers produces the classic error: exposing a deterministic payment endpoint as an "agent" (adding nondeterminism for nothing), or wiring a peer agent in as a dumb tool (losing its ability to ask clarifying questions).

## Diagram

```text
counterparty?  deterministic code -> plain API
               capability I use   -> MCP
               autonomous peer    -> A2A
               human's screen     -> AG-UI
  (one product usually needs several layers at once)
```

Primary source: MCP project, "The 2026-07-28 Specification", https://blog.modelcontextprotocol.io/posts/2026-07-28/ ; A2A Protocol Specification (latest released 1.0.0), https://a2a-protocol.org/dev/specification/ ; AG-UI, https://docs.ag-ui.com/introduction

## How it works / Formal theory

Decide per boundary, not per product; a mature stack uses all four. Score each integration on autonomy of the counterparty, statefulness, latency budget, and who owns the user relationship.

```
counterparty is deterministic code        -> plain API
counterparty is a capability my agent uses -> MCP tool/resource
counterparty is an autonomous peer agent   -> A2A task delegation
counterparty is the human's screen         -> AG-UI event stream

expected cost per task = sum over layers (calls x unit cost)
                         + P(failure at layer) x recovery cost
```

MCP servers advertise tools with JSON schemas; the host model decides when to call them, so the contract is semantic (descriptions matter) as well as syntactic. A2A peers advertise an Agent Card with skills; the delegating agent sends a task and receives status updates and artefacts, without seeing the peer's internal tools or prompts — opacity is a feature for cross-vendor work. AG-UI emits events such as text deltas, tool-call starts, state snapshots and interrupt requests that the frontend renders. Plain APIs remain best where inputs are known in advance, volume is high, and you need strict SLAs, idempotency keys and versioned contracts. Auth differs by layer: API keys/OAuth scopes for APIs and MCP servers, mutual identity plus delegated authority for A2A, and session-bound consent for AG-UI approvals. Ecosystem gravity matters too: a protocol only pays if counterparties actually implement it, so adoption in your segment beats elegance.

## Worked example

Hypothetical: a corporate travel assistant. Flight and hotel inventory come through plain GDS APIs (deterministic, high volume, contracted SLAs). Internal expense policy, calendar and traveller profile are exposed to the assistant as MCP tools so other internal agents can reuse them. Visa processing is delegated via A2A to a specialist vendor agent that runs for two days, requests documents mid-task and returns an artefact. The employee sees progress, approves a fare above policy, and picks seats through AG-UI events. Hypothetical numbers: 10,000 trips/month; MCP reuse saves building the policy integration 4 times; A2A delegation costs $6/task versus $22 for human handling; AG-UI approval interrupts occur on 18% of trips with median approval latency of 3 hours, which becomes the metric to optimise rather than model latency.

## Comparisons & trade-offs

| Layer | Counterparty | Control | State | Typical failure |
|---|---|---|---|---|
| Plain API | Deterministic service | Caller controls flow | Stateless or explicit | Schema/version break |
| MCP | Tool/data server | Host model decides calls | Session-scoped | Bad tool description, wrong tool chosen |
| A2A | Peer agent | Peer controls its process | Long-running task | Peer stalls, opaque errors |
| AG-UI | Frontend/user | Shared, interruptible | Shared UI state | Event/state desync |

## Failure modes & traps

- **Protocol theatre:** adopting A2A between two components you own that could be a function call; you pay discovery, auth and streaming complexity for zero autonomy benefit.
- **Tool-ifying a peer:** wrapping a vendor agent as an MCP tool hides its clarifying questions and progress, so long tasks look like hangs.
- **Agent-ifying an API:** putting a model in front of a deterministic endpoint adds cost, latency and nondeterminism to a solved problem.
- **Auth flattening:** using one broad credential across layers, so a compromised frontend session inherits tool and delegation rights.
- **Version drift:** MCP tool schemas and A2A skills evolve; without contract tests, a renamed field silently degrades task success.

## Interview follow-ups

**Q: When would you skip MCP and call APIs directly from your agent code?** A: When the tool set is small, fixed and owned by you, direct function calling is simpler and cheaper. MCP pays when tools are shared across hosts/teams, supplied by third parties, or need runtime discovery and permission scoping.

**Q: What does A2A give you that an MCP tool wrapping a remote agent does not?** A: Task lifecycle: streaming status, input-required states, cancellation, artefacts and peer opacity. A tool call is request/response; delegation is a managed, resumable engagement.

**Q: How do you prevent lock-in?** A: Keep domain logic behind your own interfaces, treat protocols as adapters, store task/state in your schema, and require export of logs and artefacts in contracts.

**Q: Which layer owns approval for a payment?** A: AG-UI surfaces the interrupt and captures consent; the payment itself executes via a plain API with idempotency; MCP/A2A must not bypass that consent gate.

## Cheat sheet

- MCP = agent-to-tools/data; A2A = agent-to-agent; AG-UI = agent-to-frontend; API = code-to-code.
- Autonomy of counterparty decides the layer; most products need several layers.
- Opacity (A2A) suits cross-vendor; transparency (MCP tools) suits your own stack.
- Metrics: task success per layer, interrupt rate, approval latency, cost per completed task.
- Red flag: a protocol adopted where a function call or REST endpoint suffices.
