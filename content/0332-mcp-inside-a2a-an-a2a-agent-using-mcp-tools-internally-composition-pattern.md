---
title: MCP inside A2A: an A2A agent using MCP tools internally (composition pattern)
group: Latest — Dec 2026 update
order: 332
---
# MCP inside A2A: an A2A agent using MCP tools internally (composition pattern)

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

This composition pattern places A2A at the agent-to-agent boundary and MCP inside each agent: a client delegates a task via A2A to a specialist agent, which internally uses MCP servers for its tools, data and prompts to do the work, returning artifacts through the A2A task lifecycle. The protocols are complements, not competitors — A2A governs delegation between opaque peers, MCP governs integration between an agent and its capabilities. PM decisions centre on where accountability sits, what context crosses the boundary, and how traces correlate across both protocols.

## Intuition

Think of a specialist firm: clients engage it through a contract and deliverables (A2A), while inside, staff use their own systems, databases and tools (MCP) that clients neither see nor govern directly. The firm is accountable for outcomes; its internal tool choices are its own business — until something goes wrong, when the client needs enough transparency to diagnose without demanding the firm's entire playbook. Composition design is drawing that boundary well.

## Diagram

```text
client agent --A2A task--> specialist agent (opaque peer)
                                |  internally:
                                v
                           MCP servers (tools/data/prompts)
                                |
                           artifacts back via A2A
```

Primary source: MCP project, "The 2026-07-28 Specification", https://blog.modelcontextprotocol.io/posts/2026-07-28/ ; A2A Protocol Specification (latest released 1.0.0), https://a2a-protocol.org/dev/specification/

## How it works / Formal theory

Flow: client agent discovers the specialist via its Agent Card, creates an A2A task with inputs and constraints; the specialist's internal agent plans, calling MCP tools (search, databases, payment or document systems) under its own credentials and policy; progress streams back as A2A status/artifact updates; input-required pauses when client input is needed; final artifacts complete the task. Context crossing the boundary should be minimal and purposeful: task inputs, constraints, identity claims needed for authorisation — not the client's full memory or unrelated data. Inside, MCP scopes are the specialist's responsibility, enforced by its gateway/policy layer.

Accountability and observability design:

```
client task ID --correlates--> specialist task ID --correlates--> internal MCP trace IDs
client sees: states, artifacts, errors, SLA, billing
client does not see: internal prompts, tool-by-tool reasoning (unless contracted)
```

Error semantics must translate: internal MCP tool failures become A2A task states or structured errors the client can act on, not raw stack traces or silent stalls. Security: the specialist must treat client task content as untrusted input to its internal tools (injection can ride delegation), and the client must treat returned artifacts as untrusted content. Identity delegation needs care: when the specialist acts on the client's behalf in third systems, whose credentials, what scopes, what audit trail? Pricing composes too: A2A per-task price must absorb internal MCP call costs, with budgets preventing runaway tool use.

Operationally, this pattern lets each side evolve independently: the specialist swaps internal MCP servers or models without client changes; the client swaps specialists behind the same A2A contract. That independence is the strategic value — and it depends on contract discipline at the boundary: skill definitions, artifact schemas, error taxonomy, SLA, data-retention and sub-processor disclosure. Enterprises will ask which internal systems touch their data even if they cannot see tool calls; a data-flow summary per skill answers without surrendering implementation. Versioning applies at both layers, and compatibility testing should cover the composed system, because failures often live at the seam: artifact schema drift, timeout mismatches between A2A SLA and internal tool latency, input-required questions the client UI cannot render.

## Worked example

Hypothetical: a bank's client agent delegates "enhanced due diligence on supplier X" via A2A to a specialist compliance agent. Internally, the specialist queries MCP servers for corporate registries, sanctions lists, adverse-media search and document stores, under its own scoped credentials. The bank receives streamed status, an input-required pause when ownership documents are ambiguous, and a final artifact: a structured risk report with citations. Internal tool traces stay with the specialist; correlation IDs let both sides reconstruct the task during a dispute. When the specialist later replaces its media-search MCP server with a better one, bank-side integration is untouched and report quality rises — composition paying off (hypothetical).

## Comparisons & trade-offs

| Pattern | Boundary | Transparency | Accountability | Best for |
|---|---|---|---|---|
| MCP inside A2A | A2A outside, MCP inside | Artifacts/states only | Specialist owns outcome | Cross-vendor specialist delegation |
| MCP only | Host to tools | Full tool visibility | Host owns everything | Single-organisation agents |
| A2A only, no MCP inside | Peer delegation | Artifacts only | Specialist, ad-hoc internals | Simple specialist agents |
| Shared MCP across agents | Common tool layer | Tool-level shared | Blurred between agents | Internal multi-agent platforms |
| Monolith agent | None | Internal | One team | Prototypes, tight coupling |

## Failure modes & traps

- **Boundary leakage:** client data over-shared into specialist context, or internal details leaking into artifacts.
- **Accountability gap:** client blames specialist, specialist blames internal tool vendor; contract silent.
- **Injection across layers:** client task content steering specialist's privileged MCP tools.
- **Error opacity:** internal failures surfacing as stalls or meaningless task errors.
- **Timeout mismatch:** A2A SLA shorter than internal tool chains can honour.
- **Cost runaway:** internal MCP usage unbounded inside a fixed per-task price.

## Interview follow-ups

**Q1. Draw the stack for a multi-vendor workflow.** A: Client agent → A2A task → specialist agent → internal MCP servers/tools → artifacts back; correlation IDs across layers, policy at each boundary.

**Q2. What context crosses the A2A boundary?** A: Minimal task inputs, constraints, identity claims; not full memory or unrelated data.

**Q3. Who is accountable for failure?** A: Specialist for outcome under SLA; internal tool accountability is theirs to manage, with data-flow and sub-processor disclosure.

**Q4. Security across composition?** A: Treat task content and artifacts as untrusted both ways; scoped internal credentials; egress and approval controls inside.

**Q5. Why compose rather than pick one protocol?** A: A2A delegates between opaque peers, MCP integrates tools; each layer evolves independently behind its contract.

## Cheat sheet

- A2A outside (delegation), MCP inside (tools/data) — complements.
- Minimal context crosses the boundary; artifacts and states return.
- Correlate IDs across client task, specialist task, internal traces.
- Translate internal errors into client-actionable task states.
- Specialist owns outcome, internal costs and tool governance.
