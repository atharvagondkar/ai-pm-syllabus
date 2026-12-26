---
title: MCP architecture deep dive: hosts, clients, servers, tools/resources/prompts
group: Latest — Dec 2026 update
order: 324
---

# MCP architecture deep dive: hosts, clients, servers, tools/resources/prompts

The Model Context Protocol (MCP) standardises how AI applications connect to external tools, data and workflows. Its architecture has three roles: the host (the AI application the user interacts with, e.g. an assistant or IDE), clients (connectors inside the host, one per server connection), and servers (programs exposing capabilities). Servers offer three primitives: tools (model-invoked actions), resources (application/user-selected data), and prompts (reusable, user-invoked templates). For PMs, MCP is becoming the integration surface customers ask for; primitive choices shape UX, permissions and pricing.

**Version check (December 2026).** Architecture described against MCP 2026-07-28: stateless core, per-request _meta version/capabilities, server/discover, MRTR, cache hints; Tasks in an extension; Roots, Sampling and Logging deprecated.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="MCP architecture deep dive: hosts, clients, servers, tools/resources/prompts flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Host</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Client per</tspan><tspan x="240" dy="15">server</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Server</tspan><tspan x="395" dy="15">capabilities</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Consent +</tspan><tspan x="550" dy="15">policy</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Split MCP architecture: hosts own UX and consent, clients own connections, servers own capabilities. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Before MCP, every AI app hand-built integrations to every system — an M×N problem. MCP turns it into M+N: build a server once, any compliant host can use it; build a host once, it gains an ecosystem. The subtlety is control: who decides invocation — model, application or user — determines consent UX, safety and who can be charged. Choosing a primitive is therefore a product decision disguised as an API decision.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Host responsibilities

User experience, consent, model orchestration, policy enforcement and aggregation across servers. The host is where trust decisions live; never delegate consent to servers.

### Client responsibilities

One client per server connection: capability handling, request construction with per-request metadata, MRTR fulfilment and result validation.

### Servers and tools

Model-invoked functions with schemas and descriptions. Tool design — naming, granularity, error shapes — decides selection accuracy and safety.

### Resources

Application-controlled data the host surfaces as context. Read-oriented, permission-scoped, cacheable with hints in the current spec.

### Prompts

User-invoked workflow templates servers publish. Governance: who may publish prompts into your host, and how are they versioned and reviewed?

### Transports

Stdio for local, Streamable HTTP for remote; stateless requests enable round-robin load balancing and per-request gateway policy in 2026-07-28.

## 3. How it works, formally

The host manages user experience, model calls, consent and policy; it instantiates a client per server, maintaining isolation between servers. Clients and servers exchange JSON-RPC messages over transports such as stdio (local processes) or streamable HTTP (remote servers). Capability declaration is version-dependent: pre-2026-07-28 revisions negotiate at connection time via the `initialize` handshake, while 2026-07-28 removes the handshake and protocol-level sessions -- each request carries version/identity/capabilities in `_meta`, with optional `server/discover` to learn capabilities up front; servers list their tools/resources/prompts with schemas and descriptions the model or UI can discover.

Primitive semantics:

```
tools     -> model-controlled actions with input schemas; side effects possible
resources -> app/user-controlled data identified by URI; read-oriented context
prompts   -> user-controlled templates surfaced in UI (slash commands etc.)
```

Design guidance: actions that change state belong in tools with tight schemas, idempotency where possible, and annotations signalling read-only/destructive/open-world behaviour so hosts can gate consent. Data the user or app selects belongs in resources — files, records, dashboards — avoiding model fishing expeditions. Repeatable workflows users explicitly trigger belong in prompts. Tool description quality is product copy for a model reader: vague descriptions cause wrong-tool selection; overlapping tools cause confusion; dozens of tools bloat context and degrade selection accuracy, so scope servers narrowly and paginate/filter tool lists where the host supports it.

PM metrics and risks: tool-call success rate, wrong-tool rate, consent friction (approval prompts per task, abandonment), over-broad scopes granted, latency added per call, and cost per successful task. Pricing can attach per server seat, per tool call, or bundled platform access. Security posture: servers are code with credentials; hosts must sandbox local servers, scope remote-server authorisation, and treat tool results as untrusted content. Source for protocol direction: MCP project, "The 2026-07-28 Specification" (2026-07-28), https://blog.modelcontextprotocol.io/posts/2026-07-28/

Ecosystem dynamics matter commercially. Hosts compete on the quality of their server catalogue and consent UX; server builders compete on reliability, description quality and trust signals. A PM shipping an MCP server should plan discovery (registry listing, documentation, examples), versioning (tool schema changes break model behaviour silently), and support boundaries when hosts misuse tools. Instrument server-side analytics — calls per tool, error classes, client/host mix — while respecting that hosts own the user relationship and much of the telemetry. The integration surface is also a pricing surface: metered tool calls create a natural usage unit, but only if value per call is legible to the buyer.

The quantitative core can be written compactly:

$$
\text{Trust boundary} = \text{host consent} + \text{scoped auth} + \text{validated results}
$$

Servers are untrusted by default: tool descriptions can poison selection, results can inject instructions, schemas can change. Host-side consent, least-privilege scopes and result validation are the architecture, not add-ons.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a fintech designs an MCP server for payment operations. Tools: `get_payment_status` (read-only), `initiate_refund` (destructive, capped, requires host-side approval), `search_transactions` (read-only, scoped). Resources: `payments://policies/refund-policy` and account statements the user attaches. Prompts: "Reconcile this week" template guiding a multi-step workflow. Early version exposes 38 tools mirroring the internal API; wrong-tool rate is 14% and consent prompts exhaust users. Redesign to 9 task-shaped tools with precise descriptions and read-only annotations cuts wrong-tool rate to 4% and approvals per task from 6 to 1.5 (hypothetical). The lesson: mirror user tasks, not internal endpoints.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a host connects 25 servers exposing 310 tools. Loading all schemas costs about 46,000 tokens and selection accuracy is 71%. Curating per-task tool subsets via registry metadata cuts context to 6,000 tokens and lifts selection to 89% (teaching numbers). Architecture lesson: discovery and curation layers matter as much as protocol compliance once server count grows.

## 5. Code and artefacts

```json
{
  "jsonrpc": "2.0", "id": 1, "method": "server/discover",
  "params": {"_meta": {
    "io.modelcontextprotocol/protocolVersion": "2026-07-28",
    "io.modelcontextprotocol/clientCapabilities": {}}}
}
// Response: supported versions, capabilities, server identity.
// Then tools/list, resources/list, prompts/list with cache hints.
```

Discovery without a handshake is the 2026-07-28 shape: any request can land on any replica, lists carry ttlMs and cacheScope hints, and gateways route on per-request headers. Contract-test discovery, list caching and MRTR flows per server.

## 6. Options, comparisons and trade-offs

| Primitive | Controlled by | Side effects | Consent pattern | Example |
|---|---|---|---|---|
| Tool | Model | Possible, must gate | Per-call or policy approval | Initiate refund |
| Resource | App/user | None, read context | Selection/attachment | Policy document, statement |
| Prompt | User | Via resulting conversation | Explicit invocation | "Reconcile this week" |
| Plain API (non-MCP) | Developer code | As designed | App-level auth | Backend integration |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Tool sprawl:** mirroring whole APIs; selection accuracy and context collapse.
- **Vague descriptions:** model guesses purpose; wrong-tool calls and unsafe arguments.
- **State-changing tools without gates:** destructive actions lacking approval annotations.
- **Resource/tool confusion:** data exposed as tools invites model fishing; actions hidden as resources break UX.
- **Over-broad scopes:** server credentials exceeding task needs.
- **Unversioned schema changes:** hosts and models break silently.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Decide host policy: server allow-listing, tool curation, consent UX, scope ceilings and result handling. Publish a server only with documentation, versioning, rate limits and abuse controls worthy of a public API.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Tool selection accuracy | Curation and description quality | Per-server and per-task slices |
| Schema tokens per request | Context economics | Curate subsets as servers grow |
| Consent grant and denial rates | Trust UX | Denials concentrated by scope type |
| Spec conformance test pass rate | Interoperability | Gate server onboarding on it |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify tool selection accuracy — curation and description quality; enforce: per-server and per-task slices.
- Verify schema tokens per request — context economics; enforce: curate subsets as servers grow.
- Verify consent grant and denial rates — trust ux; enforce: denials concentrated by scope type.
- Verify spec conformance test pass rate — interoperability; enforce: gate server onboarding on it.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Tools versus resources versus prompts?**

Model answer: Tools are model-invoked actions, resources are application-controlled context, prompts are user-invoked templates. The distinction is who decides — model, app or user — and therefore where consent and permissioning sit.

Follow-up to expect: Design error? Exposing sensitive data as a tool the model can call freely instead of a scoped resource.

**Q2. Why does host-side consent matter if servers authenticate?**

Model answer: Authentication proves identity; consent authorises action in user context. Servers must not self-authorise consequential actions inside the user's host.

Follow-up to expect: UX requirement? Show action, scope and consequence in host UI, not server-supplied text alone.

### Rapid-fire follow-ups

**Q1. Design an MCP server for a fintech product.** A: Task-shaped tools with privilege annotations, resources for policy/statements, prompts for workflows, scoped auth, consent for destructive calls, success/consent metrics.

**Q2. Tool vs resource vs prompt?** A: Model-invoked action, app/user-selected data, user-invoked template — control determines consent and safety.

**Q3. Host vs client vs server?** A: Host owns UX/model/policy; client is per-server connector inside host; server exposes primitives.

**Q4. Why not just APIs?** A: MCP gives discovery, schemas, consent patterns and ecosystem reach; APIs remain right for deterministic backend integration.

**Q5. Pricing an MCP server?** A: Per-seat platform, per-call metering, or bundled; align with value per successful task and consent friction.

## 10. Practice problems with solutions

**Problem 1.** 310 tools loaded, selection poor. First moves?

Solution: Curate per task, namespace, improve descriptions, retrieve relevant tools dynamically.

**Problem 2.** Server changes tool schema silently. Controls?

Solution: Schema pinning, change detection on list refresh, contract tests, versioned tools.

**Problem 3.** Resource contains instructions to the model. Handling?

Solution: Untrusted data: host policy and model instruction hierarchy must not elevate resource text.

## 11. Cheat sheet

- Host = app + policy; client = per-server connector; server = capability provider.
- Tools (model acts), resources (data selected), prompts (user invokes).
- Task-shaped, few, well-described tools beat API mirrors.
- Annotate read-only/destructive; gate side effects with consent.
- Metrics: tool success, wrong-tool rate, consent friction, cost per success.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Host responsibilities, Client responsibilities, Servers and tools, Resources, Prompts, Transports); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Model Context Protocol specification 2026-07-28: [https://modelcontextprotocol.io/specification/2026-07-28/](https://modelcontextprotocol.io/specification/2026-07-28/)
- Model Context Protocol, 2026-07-28 announcement: [https://blog.modelcontextprotocol.io/posts/2026-07-28/](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- Anthropic, Writing Effective Tools for Agents: [https://www.anthropic.com/engineering/writing-tools-for-agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
