---
title: MCP for PMs
group: Latest — Dec 2026 update
order: 290
---

# MCP for PMs

MCP, the Model Context Protocol, is an open standard for connecting AI applications to external tools, data sources, and services through a uniform interface. For PMs, MCP matters because it turns integrations from bespoke engineering into a composable ecosystem: a host application (the AI product) connects to MCP servers that expose tools, resources, and prompts, and any compliant client can use any compliant server.

**Version check (December 2026).** Current specification is 2026-07-28 (stateless core; see lesson 325), superseding 2025-11-25. MCP is governed under the Linux Foundation's Agentic AI Foundation. Pin the spec revision in every integration contract and test against it; do not write 'MCP-compatible' without a version.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="MCP for PMs flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Host</tspan><tspan x="85" dy="15">application</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">MCP client</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">MCP server</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Tools + data</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: MCP standardises how a host application discovers and calls tools, resources and prompts exposed by servers. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Before a standard, every AI product integrated every tool separately — N products times M tools of custom work, each with its own auth, schema, and error handling. MCP is the USB-C move: define the connector once, and the ecosystem builds to it. The product consequence is that capability breadth stops being purely a function of your engineering backlog; it becomes a function of which servers you adopt, how you govern them, and how well your harness presents their tools to the model.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Hosts, clients, servers

The host is the user-facing application, clients maintain server connections, servers expose capabilities. Keeping these roles straight prevents the common error of putting user consent or credentials in the wrong layer.

### Tools

Model-invoked functions with schemas. Tool descriptions are prompts: they decide selection quality and are an injection surface, so they need review, versioning and least-privilege scopes like code.

### Resources

Application-controlled context data, read rather than executed. Resources suit documents and records the host chooses to surface; confusing them with tools creates permission bugs.

### Prompts

User-invoked templates exposed by servers. Prompts are a distribution channel for vetted workflows and a governance surface: who may publish a prompt into your product?

### Transports and the stateless core

Local stdio versus remote Streamable HTTP; since 2026-07-28 requests are self-describing with per-request version and capabilities, no handshake or session id, plus server/discover and cache hints.

### Authorisation

OAuth-based, with Client ID Metadata Documents preferred and Dynamic Client Registration deprecated in 2026-07-28. Consent UX and scope design are PM-owned surfaces, detailed in lesson 326.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
\text{Integration cost} \approx H + S \;\; \text{with a protocol, versus} \;\; H \times S \;\; \text{bespoke}
$$

With $H$ hosts and $S$ servers, bespoke integrations multiply while a protocol makes each side integrate once. The saving is real only if versions, auth and semantics actually align; a protocol with five incompatible dialects returns you to $H \times S$ with extra ceremony. Hence conformance tests and version pins are part of the value proposition.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a finance operations assistant needs transaction lookup, case notes, and refund execution. Without MCP: three custom integrations, each with auth and schema work, repeated for every new host surface. With MCP: the payments platform team publishes an internal MCP server exposing `get_transaction`, `list_cases`, and `issue_refund` (the last gated by approval policy in the host). The assistant's host connects, the model discovers tool schemas, and a second internal tool — a risk investigation copilot — reuses the same server next quarter with no new integration. Measured hypothetically: integration time per new host drops from weeks to days; the governance work concentrates in one place — server-side authorisation, audit logging of every tool call, and host-side consent for refunds. The PM's roadmap shifts from building integrations to curating capability and trust.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: 6 host products need 40 internal and partner servers. Bespoke: up to 240 integrations to build and maintain. With MCP: 46 implementations plus conformance testing. If each bespoke integration costs 3 engineer-weeks a year in maintenance and protocol maintenance costs 0.5, annual saving is roughly $240\times3 - 46\times0.5 \approx 697$ engineer-weeks before counting faster partner onboarding. The PM must still fund registry, trust review and gateway policy — the protocol removes wiring cost, not governance cost.

## 5. Code and artefacts

```json
{
  "jsonrpc": "2.0", "id": 7, "method": "tools/call",
  "params": {
    "name": "get_invoice_status",
    "arguments": {"invoice_id": "INV-1042"},
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

Note what the 2026-07-28 core changed: version and capabilities travel per request in _meta, so any server replica can answer and gateways can route and meter per request. In product terms, your integration contract must specify spec revision, auth scopes, tool schema versions and error behaviour — the JSON shape alone is not the contract.

## 6. Options, comparisons and trade-offs

| Approach | Strength | Weakness |
| --- | --- | --- |
| Bespoke integrations | Full control, tailored UX | N×M cost, slow capability growth |
| MCP adoption (consume servers) | Ecosystem breadth, reuse | Third-party trust, tool overload |
| MCP server (publish yours) | Distribution into other hosts | Support burden, versioning duty |
| Plain APIs + custom tool layer | Familiar, flexible | Reinvents discovery/consent patterns |

Trade-offs centre on control versus leverage. Consuming servers accelerates capability but imports trust and quality variance; publishing a server gains distribution but commits you to compatibility and support. In regulated settings, internal servers with strong authorisation and audit usually precede any third-party server adoption.

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Tool overload:** hundreds of tools exposed; model selection accuracy and context suffer.
- **Unvetted servers:** tool descriptions or results manipulating model behaviour (prompt injection via tool output).
- **Consent theatre:** users approving broad access without understanding scope.
- **No audit trail** across server boundaries; incidents become unreconstructable.
- **Schema neglect:** vague tool descriptions causing chronic mis-selection.
- **Versioning surprises:** server changes breaking host behaviour silently.
- **Treating MCP as the product:** protocol adoption without a user problem it solves.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Decide your MCP posture explicitly: consumer of servers, publisher of a server, or both; which servers are allow-listed; who reviews tool descriptions and scope requests; how versions migrate. Treat a public MCP server as a public API with model-mediated callers: documentation, rate limits, abuse controls and a deprecation policy are launch requirements.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Tool-call success rate by server | Integration health | Gate new servers on conformance plus eval pass |
| Tool selection accuracy | Description quality | Rewrite descriptions before blaming the model |
| Scope grants per server | Permission sprawl | Review servers requesting write scopes |
| Spec-version mix | Migration risk | Sunset date once legacy traffic falls below threshold |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify tool-call success rate by server — integration health; enforce: gate new servers on conformance plus eval pass.
- Verify tool selection accuracy — description quality; enforce: rewrite descriptions before blaming the model.
- Verify scope grants per server — permission sprawl; enforce: review servers requesting write scopes.
- Verify spec-version mix — migration risk; enforce: sunset date once legacy traffic falls below threshold.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. MCP versus plain REST APIs?**

Model answer: MCP adds model-oriented discovery, schemas, capability negotiation and consent patterns on top of familiar transports; REST remains better for deterministic service-to-service calls with no model in the loop. Choose MCP where a model chooses and composes capabilities, APIs where code does.

Follow-up to expect: When would you expose both? When partners need programmatic access and agent hosts need discoverable tools over the same backend.

**Q2. What breaks when MCP went stateless in 2026-07-28?**

Model answer: Servers assuming session memory, server-initiated sampling/roots/logging patterns, and sticky-load-balancer designs. Migration means explicit state handles, MRTR for input, server/discover support and cache-hint handling, sequenced with version telemetry.

Follow-up to expect: How do you de-risk migration? Dual support, per-version error dashboards and customer communication ordered by dependency.

### Rapid-fire follow-ups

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

## 10. Practice problems with solutions

**Problem 1.** A server needs user confirmation mid-tool-call under the stateless core. Mechanism?

Solution: Multi Round-Trip Requests: return an input-required result, let the client collect input, and retry with the added input — no held-open session.

**Problem 2.** Your host supports 30 servers; tool selection accuracy falls as you add more. First fixes?

Solution: Curate and namespace tools, improve descriptions, retrieve relevant tools per task instead of loading all schemas into context.

**Problem 3.** Why pin spec revision in contracts?

Solution: Behaviour, auth and deprecations differ across revisions; unpinned 'MCP support' is untestable and unbillable.

## 11. Cheat sheet

- Host, client, server; servers expose tools, resources, prompts.
- Value: N×M integrations collapse into a composable ecosystem.
- Tool descriptions are copy written for a model reader; curate tool count.
- Consent, authorisation, and audit are product requirements, not plumbing.
- Publishing a server is a distribution decision with support duties.
- Vet third-party servers; tool results are an injection surface.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Hosts, clients, servers, Tools, Resources, Prompts, Transports and the stateless core, Authorisation); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Model Context Protocol, 2026-07-28 specification announcement: [https://blog.modelcontextprotocol.io/posts/2026-07-28/](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- Model Context Protocol specification: [https://modelcontextprotocol.io/specification/2026-07-28/](https://modelcontextprotocol.io/specification/2026-07-28/)
- Anthropic, Introducing the Model Context Protocol: [https://www.anthropic.com/news/model-context-protocol](https://www.anthropic.com/news/model-context-protocol)
