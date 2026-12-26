---
title: Protocol stack decision: MCP vs A2A vs AG-UI vs plain APIs
group: Latest — Dec 2026 update
order: 334
---

# Protocol stack decision: MCP vs A2A vs AG-UI vs plain APIs

Four integration layers solve four different boundary problems in an agent product. **MCP (Model Context Protocol)** connects an agent host to tools, resources and prompts exposed by a server — agent-to-tools/data. **A2A (Agent2Agent)** connects one autonomous agent to another as a peer that can accept a delegated task, stream progress and return artefacts — agent-to-agent. **AG-UI** connects an agent backend to a user-facing frontend through a typed event stream — agent-to-user interface. A **plain API** (REST, gRPC, GraphQL, webhooks) is deterministic software-to-software integration with no model in the loop on either side. Choosing among them is choosing who the counterparty is, how much autonomy it has, and what contract governs failure.

**Version check (December 2026).** Decision against current versions: MCP 2026-07-28, A2A 1.0, AG-UI 1.0. All three compose; the error is using one where another boundary belongs.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Protocol stack decision: MCP vs A2A vs AG-UI vs plain APIs flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Who controls</tspan><tspan x="85" dy="15">loop?</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Human watching?</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Peer or tool?</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Pick protocol</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Protocol stack decision: MCP for tools, A2A for peer agents, AG-UI for user interaction, plain APIs for deterministic services. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Think of a travel desk. Plain APIs are the booking engine's fixed forms: exact fields, exact responses. MCP is giving your assistant a standardised set of desk tools — a flight search, a calendar, a payments terminal — that any trained assistant can pick up. A2A is phoning another travel agency and asking it to handle the whole visa leg, trusting its internal process. AG-UI is the counter display showing the customer what is happening, asking "approve this fare?" and rendering options as cards rather than raw text. Confusing these layers produces the classic error: exposing a deterministic payment endpoint as an "agent" (adding nondeterminism for nothing), or wiring a peer agent in as a dumb tool (losing its ability to ask clarifying questions).

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### MCP boundary

Host orchestrates model plus tools, resources and prompts. Choose when your application controls the loop and needs discoverable capabilities.

### A2A boundary

Peer agents delegate tasks to opaque counterparties with lifecycle and artifacts. Choose when another party owns judgment and outcome.

### AG-UI boundary

Agent backend streams typed events to a frontend with shared state and interrupts. Choose for user-facing agent experiences across frameworks.

### Plain APIs

Deterministic service-to-service calls with no model choosing actions. Still the right answer for most integration; protocols add value only where models or agents mediate.

### Composition patterns

AG-UI frontend to your agent, MCP tools inside it, A2A delegation to partners — one product, three boundaries, each versioned independently.

### Skills as the fourth layer

Agent Skills package procedure across hosts; they complement protocols rather than compete with them.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
\text{Choose by boundary} = \text{who controls the loop} + \text{who owns state} + \text{who is accountable}
$$

Protocol selection by fashion produces boundary confusion: tools that are secretly agents, peer delegation for function calls, chat streams reinventing event protocols. Answer the three ownership questions per integration and the protocol follows.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a corporate travel assistant. Flight and hotel inventory come through plain GDS APIs (deterministic, high volume, contracted SLAs). Internal expense policy, calendar and traveller profile are exposed to the assistant as MCP tools so other internal agents can reuse them. Visa processing is delegated via A2A to a specialist vendor agent that runs for two days, requests documents mid-task and returns an artefact. The employee sees progress, approves a fare above policy, and picks seats through AG-UI events. Hypothetical numbers: 10,000 trips/month; MCP reuse saves building the policy integration 4 times; A2A delegation costs USD 6/task versus USD 22 for human handling; AG-UI approval interrupts occur on 18% of trips with median approval latency of 3 hours, which becomes the metric to optimise rather than model latency.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a claims platform uses AG-UI for adjuster-facing agent UX, MCP for internal document and payment tools, A2A for a partner fraud-investigation agent and plain APIs for policy administration. Each boundary versions and scales independently; replacing the fraud partner touches only A2A contracts. The architecture review artefact is the boundary map with owners, not a logo diagram.

## 5. Code and artefacts

```markdown
# Boundary map
Adjuster UI <--AG-UI 1.0--> Claims agent (ours)
Claims agent --MCP 2026-07-28--> docs, payments, CRM tools
Claims agent --A2A 1.0--> Partner fraud agent (opaque)
Claims agent --REST--> Policy admin (deterministic)
Skills: claims-handling procedure packaged for agent hosts
```

Draw this map for every agent product and review it when integrations are added. Each arrow names protocol, version, identity model and accountable owner; unlabelled arrows are where incidents breed.

## 6. Options, comparisons and trade-offs

| Layer | Counterparty | Control | State | Typical failure |
|---|---|---|---|---|
| Plain API | Deterministic service | Caller controls flow | Stateless or explicit | Schema/version break |
| MCP | Tool/data server | Host model decides calls | Session-scoped | Bad tool description, wrong tool chosen |
| A2A | Peer agent | Peer controls its process | Long-running task | Peer stalls, opaque errors |
| AG-UI | Frontend/user | Shared, interruptible | Shared UI state | Event/state desync |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Protocol theatre:** adopting A2A between two components you own that could be a function call; you pay discovery, auth and streaming complexity for zero autonomy benefit.
- **Tool-ifying a peer:** wrapping a vendor agent as an MCP tool hides its clarifying questions and progress, so long tasks look like hangs.
- **Agent-ifying an API:** putting a model in front of a deterministic endpoint adds cost, latency and nondeterminism to a solved problem.
- **Auth flattening:** using one broad credential across layers, so a compromised frontend session inherits tool and delegation rights.
- **Version drift:** MCP tool schemas and A2A skills evolve; without contract tests, a renamed field silently degrades task success.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Own the boundary map and version pins; challenge integrations that blur boundaries. Procurement should require spec-version conformance evidence per protocol claimed.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Integrations by boundary type | Architecture clarity | Boundary violations reviewed |
| Version mix per protocol | Migration risk | Sunset plans per boundary |
| Incident attribution by boundary | Operability | Failures localise to one arrow |
| Partner onboarding time | Interoperability value | Standard boundaries should compress it |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify integrations by boundary type — architecture clarity; enforce: boundary violations reviewed.
- Verify version mix per protocol — migration risk; enforce: sunset plans per boundary.
- Verify incident attribution by boundary — operability; enforce: failures localise to one arrow.
- Verify partner onboarding time — interoperability value; enforce: standard boundaries should compress it.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. MCP versus A2A in one sentence each?**

Model answer: MCP: a host gives a model discoverable tools and context. A2A: agents delegate tasks to opaque peers. Control of the loop decides.

Follow-up to expect: AG-UI? The agent-to-frontend event boundary for user experience.

**Q2. When are plain APIs better than all three?**

Model answer: Deterministic calls with no model mediation, strict contracts and existing service infrastructure. Protocols earn their overhead only where discovery, delegation or streaming interaction matters.

Follow-up to expect: Risk of protocol-everything? Ceremony, version churn and boundary confusion without benefit.

### Rapid-fire follow-ups

**Q: When would you skip MCP and call APIs directly from your agent code?** A: When the tool set is small, fixed and owned by you, direct function calling is simpler and cheaper. MCP pays when tools are shared across hosts/teams, supplied by third parties, or need runtime discovery and permission scoping.

**Q: What does A2A give you that an MCP tool wrapping a remote agent does not?** A: Task lifecycle: streaming status, input-required states, cancellation, artefacts and peer opacity. A tool call is request/response; delegation is a managed, resumable engagement.

**Q: How do you prevent lock-in?** A: Keep domain logic behind your own interfaces, treat protocols as adapters, store task/state in your schema, and require export of logs and artefacts in contracts.

**Q: Which layer owns approval for a payment?** A: AG-UI surfaces the interrupt and captures consent; the payment itself executes via a plain API with idempotency; MCP/A2A must not bypass that consent gate.

## 10. Practice problems with solutions

**Problem 1.** Partner offers autonomous investigations. Boundary?

Solution: A2A task delegation with artifact contract and scorecard.

**Problem 2.** Internal document search for your agent. Boundary?

Solution: MCP resource/tool or plain API behind your harness; MCP if model-discoverable across hosts.

**Problem 3.** Frontend needs streaming progress and approvals. Boundary?

Solution: AG-UI events with interrupts and shared state.

## 11. Cheat sheet

- MCP = agent-to-tools/data; A2A = agent-to-agent; AG-UI = agent-to-frontend; API = code-to-code.
- Autonomy of counterparty decides the layer; most products need several layers.
- Opacity (A2A) suits cross-vendor; transparency (MCP tools) suits your own stack.
- Metrics: task success per layer, interrupt rate, approval latency, cost per completed task.
- Red flag: a protocol adopted where a function call or REST endpoint suffices.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (MCP boundary, A2A boundary, AG-UI boundary, Plain APIs, Composition patterns, Skills as the fourth layer); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Model Context Protocol specification 2026-07-28: [https://modelcontextprotocol.io/specification/2026-07-28/](https://modelcontextprotocol.io/specification/2026-07-28/)
- A2A Protocol specification: [https://a2a-protocol.org/latest/specification/](https://a2a-protocol.org/latest/specification/)
- AG-UI documentation: [https://docs.ag-ui.com/introduction](https://docs.ag-ui.com/introduction)
