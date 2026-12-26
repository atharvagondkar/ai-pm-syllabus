---
title: MCP for PMs
group: Latest — Dec 2026 update
order: 290
---
# MCP for PMs

## Definition

MCP, the Model Context Protocol, is an open standard for connecting AI applications to external tools, data sources, and services through a uniform interface. For PMs, MCP matters because it turns integrations from bespoke engineering into a composable ecosystem: a host application (the AI product) connects to MCP servers that expose tools, resources, and prompts, and any compliant client can use any compliant server.

## Intuition

Before a standard, every AI product integrated every tool separately — N products times M tools of custom work, each with its own auth, schema, and error handling. MCP is the USB-C move: define the connector once, and the ecosystem builds to it. The product consequence is that capability breadth stops being purely a function of your engineering backlog; it becomes a function of which servers you adopt, how you govern them, and how well your harness presents their tools to the model.

## Diagram

```text
[Host app] <-> [MCP client] <-> [MCP server: tools/resources/prompts]
Consume servers for breadth; publish yours for distribution
Consent + authorisation + audit at the host/server boundary
```

## How it works

The architecture has three roles:

```
Host:    the AI application the user interacts with; owns the model,
         consent, and policy
Client:  connector inside the host maintaining a session with one server
Server:  exposes capabilities over the protocol:
           Tools     - callable functions with schemas (actions, queries)
           Resources - readable data (files, records, context)
           Prompts   - reusable templated workflows
Transport: local (stdio) or remote (HTTP-based), with authorisation
           for remote servers
```

PM-relevant decisions: which servers to support or build; how tools are described so the model selects them correctly (descriptions are product copy for a model reader); permission and consent UX — users approve server access and sensitive tool calls; trust and vetting of third-party servers, since a malicious or sloppy server can mislead the model through tool descriptions and results; and observability across server boundaries. Tool count is a real constraint: exposing hundreds of tools degrades model selection accuracy and consumes context, so curation, grouping, and progressive disclosure of tools are product design problems.

Building your own MCP server is also a distribution decision: it makes your product's capabilities available inside other AI hosts, turning your service into infrastructure other agents call.

## Worked example (hypothetical)

Hypothetical: a finance operations assistant needs transaction lookup, case notes, and refund execution. Without MCP: three custom integrations, each with auth and schema work, repeated for every new host surface. With MCP: the payments platform team publishes an internal MCP server exposing `get_transaction`, `list_cases`, and `issue_refund` (the last gated by approval policy in the host). The assistant's host connects, the model discovers tool schemas, and a second internal tool — a risk investigation copilot — reuses the same server next quarter with no new integration. Measured hypothetically: integration time per new host drops from weeks to days; the governance work concentrates in one place — server-side authorisation, audit logging of every tool call, and host-side consent for refunds. The PM's roadmap shifts from building integrations to curating capability and trust.

## Comparisons & trade-offs

| Approach | Strength | Weakness |
| --- | --- | --- |
| Bespoke integrations | Full control, tailored UX | N×M cost, slow capability growth |
| MCP adoption (consume servers) | Ecosystem breadth, reuse | Third-party trust, tool overload |
| MCP server (publish yours) | Distribution into other hosts | Support burden, versioning duty |
| Plain APIs + custom tool layer | Familiar, flexible | Reinvents discovery/consent patterns |

Trade-offs centre on control versus leverage. Consuming servers accelerates capability but imports trust and quality variance; publishing a server gains distribution but commits you to compatibility and support. In regulated settings, internal servers with strong authorisation and audit usually precede any third-party server adoption.

## Failure modes & traps

- **Tool overload:** hundreds of tools exposed; model selection accuracy and context suffer.
- **Unvetted servers:** tool descriptions or results manipulating model behaviour (prompt injection via tool output).
- **Consent theatre:** users approving broad access without understanding scope.
- **No audit trail** across server boundaries; incidents become unreconstructable.
- **Schema neglect:** vague tool descriptions causing chronic mis-selection.
- **Versioning surprises:** server changes breaking host behaviour silently.
- **Treating MCP as the product:** protocol adoption without a user problem it solves.

## Interview follow-ups

**Q: "What is MCP and why does it matter commercially?"**
Model answer: an open standard connecting AI hosts to tool/data servers; it collapses N×M integrations, making capability breadth an ecosystem and governance decision.

**Q: "Would you build an MCP server for your product?"**
Model answer: if other agents calling your capability creates distribution or lock-in, yes — with authorisation, audit, and versioning treated as product requirements.

**Q: "What are MCP's risks?"**
Model answer: untrusted servers, injection through tool results, consent scope, tool overload degrading selection; mitigations are vetting, gating, curation, tracing.

**Q: "MCP versus plain APIs?"**
Model answer: APIs remain the substrate; MCP adds discovery, schemas, and interaction patterns designed for model consumption.

**Q: "How do you decide which tools to expose?"**
Model answer: by task analysis and measured selection accuracy; curate and group, disclose progressively, remove tools that confuse more than help.

## Cheat sheet

- Host, client, server; servers expose tools, resources, prompts.
- Value: N×M integrations collapse into a composable ecosystem.
- Tool descriptions are copy written for a model reader; curate tool count.
- Consent, authorisation, and audit are product requirements, not plumbing.
- Publishing a server is a distribution decision with support duties.
- Vet third-party servers; tool results are an injection surface.

## Sources

- Model Context Protocol, "The 2026-07-28 Specification" (stateless revision — pin the protocol version you build against): https://blog.modelcontextprotocol.io/posts/2026-07-28/
