---
title: MCP 2026-07-28 stateless core: no handshake/sessions, server/discover, MRTR, cache hints
group: Latest — Dec 2026 update
order: 325
---
# MCP 2026-07-28 stateless core: no handshake/sessions, server/discover, MRTR, cache hints

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

The MCP 2026-07-28 specification reworks the protocol core toward statelessness: no initialisation handshake or protocol-level sessions, per-request version and capability information, a `server/discover` method for learning what a server offers, Multi Round-Trip Requests (MRTR) for elicitation and other server-initiated needs, and cache hints making list results cacheable. Tasks move to an extension; Roots, Sampling and Logging are deprecated. For PMs this is about scalability, gateway routing, migration planning and what breaks for existing servers. Source: MCP project, "The 2026-07-28 Specification" (2026-07-28), https://blog.modelcontextprotocol.io/posts/2026-07-28/

## Intuition

Stateful sessions are comfortable for a desktop app talking to a local server and painful for a cloud gateway fronting thousands of tenants: sticky routing, session storage, awkward failover. A stateless core treats each request as self-describing, so any server replica can answer, load balancers stay dumb, and caching becomes possible. The cost is that context once implied by the session must now be carried explicitly, and interactive patterns need a defined multi-round-trip shape instead of server push.

## Diagram

```text
before: initialize handshake + Mcp-Session-Id (sticky session)
after (2026-07-28):
  request {_meta: version, identity, capabilities}
        |
        v
  any server instance (round-robin LB, no shared session)
        |  needs input? MRTR: input_required -> client retries
        v
  result (+ ttlMs / cacheScope hints on list/read)
```

## How it works / Formal theory

What changed, mechanically. (1) No handshake/sessions: clients no longer negotiate once and rely on server-side session state; each request carries protocol version and relevant capabilities, letting servers and gateways route, validate and meter per request — including on headers at the gateway layer. (2) `server/discover`: a standard way to fetch server identity, capabilities and supported features without a session, enabling registries, health checks and capability-based routing. (3) MRTR: when a server needs more input mid-operation — elicitation from the user, confirmation, additional parameters — it returns a structured request for another round trip rather than holding a session open; the client fulfils it and retries with the added input, keeping each exchange stateless and auditable. (4) Cache hints: list results (tools, resources, prompts) carry cacheability/TTL guidance so hosts and gateways can cache discovery data instead of re-listing constantly. (5) Lifecycle moves: long-running Tasks become an extension rather than core; Roots, Sampling and Logging are deprecated, signalling where the ecosystem should stop building.

PM implications: horizontal scaling and multi-tenant hosting get cheaper; gateway products can route and enforce policy per request; migration requires servers to drop session assumptions, handle per-request capability variance, implement MRTR flows in UX (elicitation prompts mid-task), and respect deprecations before removal. Compatibility strategy — dual support during transition, version telemetry, clear sunset dates — becomes a product deliverable.

```
stateful:  connect -> handshake -> session state -> requests depend on server memory
stateless: request(version, capabilities, auth, params) -> any replica -> response
           need input? -> MRTR response -> client adds input -> new request
```

Operationally, statelessness changes failure and observability patterns for the better: retries are safer when requests are self-contained and idempotency keys are honoured; tracing can follow a request across replicas without session affinity; capacity planning becomes requests-per-second rather than concurrent sessions. It also raises the bar on request size and auth validation per call, since nothing is pre-negotiated. PMs should ask engineering for migration telemetry — percentage of traffic on the new core, MRTR completion rates, cache hit rates on list results, error classes by version — and plan customer communication around behaviour changes users can feel, such as elicitation prompts appearing mid-task.

## Worked example

Hypothetical: a vendor hosts MCP servers for 300 enterprise tenants. Under sessions, traffic needs sticky load balancing; a replica deploy drops in-flight sessions and support tickets spike. After migrating to the stateless core, any replica serves any request, deploys are rolling without session loss, and gateway routing uses per-request headers to enforce tenant policy and metering. Cache hints cut tool-list traffic by 80% (hypothetical). Migration cost: two servers relied on Sampling for server-initiated model calls — now deprecated — and must be redesigned to return MRTR elicitations or move logic host-side. The PM sequences customer communication by dependency: discover/MRTR support first, deprecation removal last, with version telemetry proving adoption before cutover.

## Comparisons & trade-offs

| Aspect | Stateful core | Stateless core (2026-07-28) |
|---|---|---|
| Scaling | Sticky sessions, session stores | Any-replica, horizontal |
| Gateway routing | Connection-level | Per-request headers/policy |
| Server-initiated input | Session push patterns | MRTR round trips |
| Discovery | Handshake-time negotiation | `server/discover`, cacheable lists |
| Long-running work | Core Tasks | Tasks as extension |
| Migration burden | Existing servers comfortable | Drop session assumptions, handle deprecations |

## Failure modes & traps

- **Hidden session dependence:** servers assuming remembered context break under any-replica routing.
- **MRTR UX gaps:** elicitation prompts confusing users mid-task; abandonment rises.
- **Cache staleness:** tool lists cached past schema changes; models call removed tools.
- **Deprecation denial:** building new features on Roots/Sampling/Logging.
- **Version fragmentation:** hosts and servers on mixed cores without telemetry or sunset plan.
- **Per-request auth cost:** validation overhead ignored in latency budgets.

## Interview follow-ups

**Q1. What changed in MCP 2026-07-28?** A: Stateless core, no handshake/sessions, per-request version/capabilities, `server/discover`, MRTR elicitation, cache hints; Tasks to extension; Roots/Sampling/Logging deprecated.

**Q2. Why stateless?** A: Horizontal scaling, gateway routing/policy per request, caching, cleaner failover for multi-tenant hosting.

**Q3. What breaks for existing servers?** A: Session-state assumptions, Sampling/Roots/Logging dependence, discovery and elicitation flows needing MRTR redesign.

**Q4. Migration plan as PM?** A: Dual support, version telemetry, customer sequencing by dependency, sunset dates, UX design for elicitation.

**Q5. Gateway implications?** A: Route/meter/enforce on per-request headers; cache list results per hints; validate auth per call.

## Cheat sheet

- Stateless core: no handshake, no sessions; version/capabilities per request.
- `server/discover` for capability discovery; cache hints for list results.
- MRTR handles elicitation via structured round trips.
- Tasks → extension; Roots/Sampling/Logging deprecated.
- PM work: migration sequencing, telemetry, elicitation UX, sunset comms.
