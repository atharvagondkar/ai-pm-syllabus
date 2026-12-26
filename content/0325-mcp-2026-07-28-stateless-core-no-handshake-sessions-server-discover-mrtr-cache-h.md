---
title: MCP 2026-07-28 stateless core: no handshake/sessions, server/discover, MRTR, cache hints
group: Latest — Dec 2026 update
order: 325
---

# MCP 2026-07-28 stateless core: no handshake/sessions, server/discover, MRTR, cache hints

The MCP 2026-07-28 specification reworks the protocol core toward statelessness: no initialisation handshake or protocol-level sessions, per-request version and capability information, a `server/discover` method for learning what a server offers, Multi Round-Trip Requests (MRTR) for elicitation and other server-initiated needs, and cache hints making list results cacheable. Tasks move to an extension; Roots, Sampling and Logging are deprecated. For PMs this is about scalability, gateway routing, migration planning and what breaks for existing servers. Source: MCP project, "The 2026-07-28 Specification" (2026-07-28), https://blog.modelcontextprotocol.io/posts/2026-07-28/

**Version check (December 2026).** MCP 2026-07-28 is current as of December 2026, replacing 2025-11-25: initialize handshake and Mcp-Session-Id removed, per-request _meta carries version/capabilities, server/discover required, MRTR replaces server-initiated elicitation/sampling/roots, ttlMs/cacheScope on list and read results, Tasks moved to an extension, Roots/Sampling/Logging deprecated with a 12-month deprecation policy; next revision targeted 2027-03-30.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="MCP 2026-07-28 stateless core: no handshake/sessions, server/discover, MRTR, cache hints flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Self-describing</tspan><tspan x="85" dy="15">request</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Any replica</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">MRTR if input</tspan><tspan x="395" dy="15">needed</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Cacheable</tspan><tspan x="550" dy="15">result</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: The 2026-07-28 stateless core: no handshake or sessions, server/discover, MRTR and cache hints. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Stateful sessions are comfortable for a desktop app talking to a local server and painful for a cloud gateway fronting thousands of tenants: sticky routing, session storage, awkward failover. A stateless core treats each request as self-describing, so any server replica can answer, load balancers stay dumb, and caching becomes possible. The cost is that context once implied by the session must now be carried explicitly, and interactive patterns need a defined multi-round-trip shape instead of server push.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### No handshake, no sessions

Each request carries protocol version, client identity and capabilities in _meta. Any replica can serve any request behind a plain load balancer; sticky sessions and session stores disappear.

### server/discover

Standard capability and identity discovery without session establishment, enabling registries, health checks and capability-based routing. Cacheable like other list results.

### MRTR: Multi Round-Trip Requests

When a server needs input — elicitation, confirmation, parameters — it returns an input-required result; the client fulfils and retries with input responses and opaque request state. No held-open bidirectional stream.

### Cache hints

ttlMs and cacheScope (public or private) on tools/list, prompts/list, resources/list, resources/read, templates and discover results, so hosts and gateways cache discovery safely.

### Headers for gateways

Streamable HTTP carries protocol version, method and name headers, letting gateways route, meter and enforce policy per request without parsing bodies.

### Deprecations and extensions

Tasks move to an extension; Roots, Sampling and Logging deprecated. Migration planning must sequence dependency removal inside the deprecation window.

## 3. How it works, formally

What changed, mechanically. (1) No handshake/sessions: clients no longer negotiate once and rely on server-side session state; each request carries protocol version and relevant capabilities, letting servers and gateways route, validate and meter per request — including on headers at the gateway layer. (2) `server/discover`: a standard way to fetch server identity, capabilities and supported features without a session, enabling registries, health checks and capability-based routing. (3) MRTR: when a server needs more input mid-operation — elicitation from the user, confirmation, additional parameters — it returns a structured request for another round trip rather than holding a session open; the client fulfils it and retries with the added input, keeping each exchange stateless and auditable. (4) Cache hints: list results (tools, resources, prompts) carry cacheability/TTL guidance so hosts and gateways can cache discovery data instead of re-listing constantly. (5) Lifecycle moves: long-running Tasks become an extension rather than core; Roots, Sampling and Logging are deprecated, signalling where the ecosystem should stop building.

PM implications: horizontal scaling and multi-tenant hosting get cheaper; gateway products can route and enforce policy per request; migration requires servers to drop session assumptions, handle per-request capability variance, implement MRTR flows in UX (elicitation prompts mid-task), and respect deprecations before removal. Compatibility strategy — dual support during transition, version telemetry, clear sunset dates — becomes a product deliverable.

```
stateful:  connect -> handshake -> session state -> requests depend on server memory
stateless: request(version, capabilities, auth, params) -> any replica -> response
           need input? -> MRTR response -> client adds input -> new request
```

Operationally, statelessness changes failure and observability patterns for the better: retries are safer when requests are self-contained and idempotency keys are honoured; tracing can follow a request across replicas without session affinity; capacity planning becomes requests-per-second rather than concurrent sessions. It also raises the bar on request size and auth validation per call, since nothing is pre-negotiated. PMs should ask engineering for migration telemetry — percentage of traffic on the new core, MRTR completion rates, cache hit rates on list results, error classes by version — and plan customer communication around behaviour changes users can feel, such as elicitation prompts appearing mid-task.

The quantitative core can be written compactly:

$$
\text{Capacity} \approx \text{requests/sec per replica} \times \text{replicas} \quad \text{(no session affinity term)}
$$

Statelessness removes the affinity term from capacity planning: scale by adding replicas, deploy rolling without session loss, retry safely with idempotency. The cost is explicit state handles and per-request auth validation, budgeted in latency.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a vendor hosts MCP servers for 300 enterprise tenants. Under sessions, traffic needs sticky load balancing; a replica deploy drops in-flight sessions and support tickets spike. After migrating to the stateless core, any replica serves any request, deploys are rolling without session loss, and gateway routing uses per-request headers to enforce tenant policy and metering. Cache hints cut tool-list traffic by 80% (hypothetical). Migration cost: two servers relied on Sampling for server-initiated model calls — now deprecated — and must be redesigned to return MRTR elicitations or move logic host-side. The PM sequences customer communication by dependency: discover/MRTR support first, deprecation removal last, with version telemetry proving adoption before cutover.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a gateway fronts 300 tenants. Session-based design needs sticky balancing and deploys drop in-flight sessions, spiking tickets. Stateless migration: rolling deploys with zero session loss, tool-list traffic down 80% via cache hints, per-request metering by tenant header. Migration cost concentrates in two servers using deprecated Sampling, redesigned to MRTR elicitation. Sequence by dependency with version telemetry proving adoption before cutover.

## 5. Code and artefacts

```json
{
  "jsonrpc": "2.0", "id": 9, "method": "tools/call",
  "params": {"name": "book_meeting", "arguments": {"title": "Review"},
    "_meta": {"io.modelcontextprotocol/protocolVersion": "2026-07-28",
              "io.modelcontextprotocol/clientCapabilities": {"elicitation": {}}}}}
// Server needs a time -> resultType: "input_required",
// inputRequests: [...], requestState: "opaque-signed-state"
// Client retries with inputResponses; any replica can serve it.
```

MRTR request state must be treated as untrusted on return: sign it, bind it to user and expiry, validate on retry. Elicitation UX mid-task needs design — abandonment rises when prompts confuse. Test MRTR completion rates as a product metric.

## 6. Options, comparisons and trade-offs

| Aspect | Stateful core | Stateless core (2026-07-28) |
|---|---|---|
| Scaling | Sticky sessions, session stores | Any-replica, horizontal |
| Gateway routing | Connection-level | Per-request headers/policy |
| Server-initiated input | Session push patterns | MRTR round trips |
| Discovery | Handshake-time negotiation | `server/discover`, cacheable lists |
| Long-running work | Core Tasks | Tasks as extension |
| Migration burden | Existing servers comfortable | Drop session assumptions, handle deprecations |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Hidden session dependence:** servers assuming remembered context break under any-replica routing.
- **MRTR UX gaps:** elicitation prompts confusing users mid-task; abandonment rises.
- **Cache staleness:** tool lists cached past schema changes; models call removed tools.
- **Deprecation denial:** building new features on Roots/Sampling/Logging.
- **Version fragmentation:** hosts and servers on mixed cores without telemetry or sunset plan.
- **Per-request auth cost:** validation overhead ignored in latency budgets.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Own migration sequencing, customer communication by dependency, elicitation UX and sunset dates for deprecated features. Demand version-mix telemetry and cache-hit reporting from platform teams; dual support until legacy traffic is negligible.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Traffic share by spec revision | Migration progress | Sunset when legacy below threshold |
| MRTR completion and abandonment | Elicitation UX | Redesign prompts where abandonment spikes |
| Cache hit rate on list results | Hint effectiveness | Staleness incidents tracked beside hits |
| Per-request auth latency | Stateless overhead | Budget in p95, optimise validation path |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify traffic share by spec revision — migration progress; enforce: sunset when legacy below threshold.
- Verify mrtr completion and abandonment — elicitation ux; enforce: redesign prompts where abandonment spikes.
- Verify cache hit rate on list results — hint effectiveness; enforce: staleness incidents tracked beside hits.
- Verify per-request auth latency — stateless overhead; enforce: budget in p95, optimise validation path.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Why did MCP go stateless?**

Model answer: Multi-tenant hosting and gateways: horizontal scaling, per-request policy and metering, cacheable discovery, clean failover. Stateful sessions suited local desktop use and taxed cloud deployment.

Follow-up to expect: What was lost? Server-initiated push patterns, replaced by MRTR round trips with explicit state.

**Q2. What breaks in migration?**

Model answer: Hidden session dependence, Sampling/Roots/Logging usage, discovery assumptions and elicitation flows. Inventory dependencies, dual-support, migrate by customer dependency order.

Follow-up to expect: Proof of readiness? Version telemetry, MRTR completion, error classes by revision.

### Rapid-fire follow-ups

**Q1. What changed in MCP 2026-07-28?** A: Stateless core, no handshake/sessions, per-request version/capabilities, `server/discover`, MRTR elicitation, cache hints; Tasks to extension; Roots/Sampling/Logging deprecated.

**Q2. Why stateless?** A: Horizontal scaling, gateway routing/policy per request, caching, cleaner failover for multi-tenant hosting.

**Q3. What breaks for existing servers?** A: Session-state assumptions, Sampling/Roots/Logging dependence, discovery and elicitation flows needing MRTR redesign.

**Q4. Migration plan as PM?** A: Dual support, version telemetry, customer sequencing by dependency, sunset dates, UX design for elicitation.

**Q5. Gateway implications?** A: Route/meter/enforce on per-request headers; cache list results per hints; validate auth per call.

## 10. Practice problems with solutions

**Problem 1.** Server remembers user context in session memory. Migration?

Solution: Explicit state handles bound to user, passed per request, validated server-side.

**Problem 2.** Tool list cached past a schema change. Controls?

Solution: Respect ttlMs/cacheScope, invalidate on change signals, pin schemas for consequential tools.

**Problem 3.** Elicitation abandonment 40%. Fixes?

Solution: Clearer prompts, fewer fields, defaults, progress context; measure per server.

## 11. Cheat sheet

- Stateless core: no handshake, no sessions; version/capabilities per request.
- `server/discover` for capability discovery; cache hints for list results.
- MRTR handles elicitation via structured round trips.
- Tasks → extension; Roots/Sampling/Logging deprecated.
- PM work: migration sequencing, telemetry, elicitation UX, sunset comms.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (No handshake, no sessions, server/discover, MRTR, Cache hints, Headers for gateways, Deprecations and extensions); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Model Context Protocol, 2026-07-28 announcement: [https://blog.modelcontextprotocol.io/posts/2026-07-28/](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- Model Context Protocol specification 2026-07-28: [https://modelcontextprotocol.io/specification/2026-07-28/](https://modelcontextprotocol.io/specification/2026-07-28/)
- Model Context Protocol, changelog 2026-07-28: [https://modelcontextprotocol.io/specification/2026-07-28/changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
