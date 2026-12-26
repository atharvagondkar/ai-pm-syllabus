---
title: MCP inside A2A: an A2A agent using MCP tools internally (composition pattern)
group: Latest — Dec 2026 update
order: 332
---

# MCP inside A2A: an A2A agent using MCP tools internally (composition pattern)

This composition pattern places A2A at the agent-to-agent boundary and MCP inside each agent: a client delegates a task via A2A to a specialist agent, which internally uses MCP servers for its tools, data and prompts to do the work, returning artifacts through the A2A task lifecycle. The protocols are complements, not competitors — A2A governs delegation between opaque peers, MCP governs integration between an agent and its capabilities. PM decisions centre on where accountability sits, what context crosses the boundary, and how traces correlate across both protocols.

**Version check (December 2026).** Composes A2A 1.0 externally with MCP 2026-07-28 internally; the two protocols govern different boundaries and version independently — pin both.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="MCP inside A2A: an A2A agent using MCP tools internally (composition pattern) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Client</tspan><tspan x="85" dy="15">delegates (A2A)</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Remote agent</tspan><tspan x="240" dy="15">reasons</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">MCP tools</tspan><tspan x="395" dy="15">execute</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Artifact</tspan><tspan x="550" dy="15">returns</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Composition pattern: an A2A agent uses MCP tools internally while presenting one accountable task interface. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Think of a specialist firm: clients engage it through a contract and deliverables (A2A), while inside, staff use their own systems, databases and tools (MCP) that clients neither see nor govern directly. The firm is accountable for outcomes; its internal tool choices are its own business — until something goes wrong, when the client needs enough transparency to diagnose without demanding the firm's entire playbook. Composition design is drawing that boundary well.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Boundary separation

A2A governs peer delegation and task accountability; MCP governs tool and data access inside the agent. Mixing the boundaries leaks internals and confuses consent.

### Identity propagation

Whose credentials do internal MCP calls use — the agent's, the delegating user's, or scoped delegation tokens? Decide explicitly per tool class.

### Consent and approval

Approvals needed mid-task surface through A2A input-required, not by exposing internal MCP elicitation to the client.

### Observability

Client sees task status and artifacts; operator sees internal tool traces. Contract what trace evidence partners receive for disputes.

### Failure mapping

Internal tool failures become task states and artifact quality, not raw MCP errors leaked across the boundary.

### Version independence

MCP spec upgrades inside the agent should not break A2A clients; test both contracts separately.

## 3. How it works, formally

Flow: client agent discovers the specialist via its Agent Card, creates an A2A task with inputs and constraints; the specialist's internal agent plans, calling MCP tools (search, databases, payment or document systems) under its own credentials and policy; progress streams back as A2A status/artifact updates; input-required pauses when client input is needed; final artifacts complete the task. Context crossing the boundary should be minimal and purposeful: task inputs, constraints, identity claims needed for authorisation — not the client's full memory or unrelated data. Inside, MCP scopes are the specialist's responsibility, enforced by its gateway/policy layer.

Accountability and observability design:

```
client task ID --correlates--> specialist task ID --correlates--> internal MCP trace IDs
client sees: states, artifacts, errors, SLA, billing
client does not see: internal prompts, tool-by-tool reasoning (unless contracted)
```

Error semantics must translate: internal MCP tool failures become A2A task states or structured errors the client can act on, not raw stack traces or silent stalls. Security: the specialist must treat client task content as untrusted input to its internal tools (injection can ride delegation), and the client must treat returned artifacts as untrusted content. Identity delegation needs care: when the specialist acts on the client's behalf in third systems, whose credentials, what scopes, what audit trail? Pricing composes too: A2A per-task price must absorb internal MCP call costs, with budgets preventing runaway tool use.

Operationally, this pattern lets each side evolve independently: the specialist swaps internal MCP servers or models without client changes; the client swaps specialists behind the same A2A contract. That independence is the strategic value — and it depends on contract discipline at the boundary: skill definitions, artifact schemas, error taxonomy, SLA, data-retention and sub-processor disclosure. Enterprises will ask which internal systems touch their data even if they cannot see tool calls; a data-flow summary per skill answers without surrendering implementation. Versioning applies at both layers, and compatibility testing should cover the composed system, because failures often live at the seam: artifact schema drift, timeout mismatches between A2A SLA and internal tool latency, input-required questions the client UI cannot render.

The quantitative core can be written compactly:

$$
\text{Accountability} = \text{one task owner} + \text{auditable artifacts} + \text{internal trace retention}
$$

Composition works when accountability stays singular: the A2A agent owns the outcome, MCP tools are its instruments. If clients must debug internal tool calls, the abstraction has failed.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a bank's client agent delegates "enhanced due diligence on supplier X" via A2A to a specialist compliance agent. Internally, the specialist queries MCP servers for corporate registries, sanctions lists, adverse-media search and document stores, under its own scoped credentials. The bank receives streamed status, an input-required pause when ownership documents are ambiguous, and a final artifact: a structured risk report with citations. Internal tool traces stay with the specialist; correlation IDs let both sides reconstruct the task during a dispute. When the specialist later replaces its media-search MCP server with a better one, bank-side integration is untouched and report quality rises — composition paying off (hypothetical).

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a dispute agent exposed via A2A uses six MCP servers internally for records, payments and documents. Clients integrate once against tasks and artifacts; internal server swaps and MCP version migration happen without client changes. When a task fails, artifact plus status explain outcome while internal traces support dispute investigation under contract. Boundary discipline converted integration churn into internal freedom.

## 5. Code and artefacts

```python
class DisputeAgent:  # A2A server externally
    async def handle_task(self, task):
        plan = self.model.plan(task.message)
        for step in plan.steps:
            result = await self.mcp.call(step.tool, step.args,
                                         credentials=self.scoped(task))
            if result.needs_approval:
                return task.input_required(result.question)
        return task.complete(artifact=build_evidence_pack(plan.results))
```

Scoped credentials per task, approvals translated to input-required, artifacts as the contract. Internal MCP errors are mapped to task states with sanitised reasons; raw internal detail stays in operator traces.

## 6. Options, comparisons and trade-offs

| Pattern | Boundary | Transparency | Accountability | Best for |
|---|---|---|---|---|
| MCP inside A2A | A2A outside, MCP inside | Artifacts/states only | Specialist owns outcome | Cross-vendor specialist delegation |
| MCP only | Host to tools | Full tool visibility | Host owns everything | Single-organisation agents |
| A2A only, no MCP inside | Peer delegation | Artifacts only | Specialist, ad-hoc internals | Simple specialist agents |
| Shared MCP across agents | Common tool layer | Tool-level shared | Blurred between agents | Internal multi-agent platforms |
| Monolith agent | None | Internal | One team | Prototypes, tight coupling |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Boundary leakage:** client data over-shared into specialist context, or internal details leaking into artifacts.
- **Accountability gap:** client blames specialist, specialist blames internal tool vendor; contract silent.
- **Injection across layers:** client task content steering specialist's privileged MCP tools.
- **Error opacity:** internal failures surfacing as stalls or meaningless task errors.
- **Timeout mismatch:** A2A SLA shorter than internal tool chains can honour.
- **Cost runaway:** internal MCP usage unbounded inside a fixed per-task price.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Sell the task outcome and artifact contract; keep internal tool choices as implementation freedom. Negotiate trace-evidence sharing for disputes and identity propagation rules with security before launch.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Task completion and artifact acceptance | External contract health | Client-visible SLA |
| Internal tool failure contribution | Composition reliability | Operator-side decomposition |
| Approval translation abandonment | Input-required UX | Questions must be client-answerable |
| Client impact of internal changes | Boundary integrity | Zero client changes per internal migration |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify task completion and artifact acceptance — external contract health; enforce: client-visible sla.
- Verify internal tool failure contribution — composition reliability; enforce: operator-side decomposition.
- Verify approval translation abandonment — input-required ux; enforce: questions must be client-answerable.
- Verify client impact of internal changes — boundary integrity; enforce: zero client changes per internal migration.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Why not expose MCP tools directly to clients instead?**

Model answer: When clients should orchestrate functions, do. When you sell an outcome with your own judgment and accountability, A2A task interface protects internals and simplifies client integration.

Follow-up to expect: Hybrid? Offer both: tools for builders, agent tasks for outcome buyers.

**Q2. Whose credentials run internal tools?**

Model answer: Scoped delegation: agent identity plus task-bound authorisation, least privilege per tool, auditable to the delegating party without credential sharing.

Follow-up to expect: Anti-pattern? Passing client tokens through to every internal server.

### Rapid-fire follow-ups

**Q1. Draw the stack for a multi-vendor workflow.** A: Client agent → A2A task → specialist agent → internal MCP servers/tools → artifacts back; correlation IDs across layers, policy at each boundary.

**Q2. What context crosses the A2A boundary?** A: Minimal task inputs, constraints, identity claims; not full memory or unrelated data.

**Q3. Who is accountable for failure?** A: Specialist for outcome under SLA; internal tool accountability is theirs to manage, with data-flow and sub-processor disclosure.

**Q4. Security across composition?** A: Treat task content and artifacts as untrusted both ways; scoped internal credentials; egress and approval controls inside.

**Q5. Why compose rather than pick one protocol?** A: A2A delegates between opaque peers, MCP integrates tools; each layer evolves independently behind its contract.

## 10. Practice problems with solutions

**Problem 1.** Internal MCP server upgrades spec version. Client impact target?

Solution: None: boundary isolation verified by A2A contract tests.

**Problem 2.** Client demands raw internal traces. Negotiation?

Solution: Sanitised evidence pack and dispute process; full traces expose internals and other tenants.

**Problem 3.** Approval needed mid-task. Surface how?

Solution: A2A input-required with structured question and consequences.

## 11. Cheat sheet

- A2A outside (delegation), MCP inside (tools/data) — complements.
- Minimal context crosses the boundary; artifacts and states return.
- Correlate IDs across client task, specialist task, internal traces.
- Translate internal errors into client-actionable task states.
- Specialist owns outcome, internal costs and tool governance.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Boundary separation, Identity propagation, Consent and approval, Observability, Failure mapping, Version independence); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- A2A Protocol specification: [https://a2a-protocol.org/latest/specification/](https://a2a-protocol.org/latest/specification/)
- Model Context Protocol specification 2026-07-28: [https://modelcontextprotocol.io/specification/2026-07-28/](https://modelcontextprotocol.io/specification/2026-07-28/)
- A2A, A2A and MCP: [https://a2a-protocol.org/latest/topics/a2a-and-mcp/](https://a2a-protocol.org/latest/topics/a2a-and-mcp/)
