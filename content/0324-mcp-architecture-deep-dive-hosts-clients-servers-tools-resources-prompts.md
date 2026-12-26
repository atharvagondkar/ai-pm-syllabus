---
title: MCP architecture deep dive: hosts, clients, servers, tools/resources/prompts
group: Latest — Dec 2026 update
order: 324
---
# MCP architecture deep dive: hosts, clients, servers, tools/resources/prompts

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

The Model Context Protocol (MCP) standardises how AI applications connect to external tools, data and workflows. Its architecture has three roles: the host (the AI application the user interacts with, e.g. an assistant or IDE), clients (connectors inside the host, one per server connection), and servers (programs exposing capabilities). Servers offer three primitives: tools (model-invoked actions), resources (application/user-selected data), and prompts (reusable, user-invoked templates). For PMs, MCP is becoming the integration surface customers ask for; primitive choices shape UX, permissions and pricing.

## Intuition

Before MCP, every AI app hand-built integrations to every system — an M×N problem. MCP turns it into M+N: build a server once, any compliant host can use it; build a host once, it gains an ecosystem. The subtlety is control: who decides invocation — model, application or user — determines consent UX, safety and who can be charged. Choosing a primitive is therefore a product decision disguised as an API decision.

## Diagram

```text
+--------------------------------------------------+
| HOST (app: UX, model, consent, policy)           |
|   client A          client B          client C   |
+------|----------------|----------------|---------+
       v                v                v
   MCP server       MCP server       MCP server
   tools (model) / resources (app) / prompts (user)
```

## How it works / Formal theory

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

## Worked example

Hypothetical: a fintech designs an MCP server for payment operations. Tools: `get_payment_status` (read-only), `initiate_refund` (destructive, capped, requires host-side approval), `search_transactions` (read-only, scoped). Resources: `payments://policies/refund-policy` and account statements the user attaches. Prompts: "Reconcile this week" template guiding a multi-step workflow. Early version exposes 38 tools mirroring the internal API; wrong-tool rate is 14% and consent prompts exhaust users. Redesign to 9 task-shaped tools with precise descriptions and read-only annotations cuts wrong-tool rate to 4% and approvals per task from 6 to 1.5 (hypothetical). The lesson: mirror user tasks, not internal endpoints.

## Comparisons & trade-offs

| Primitive | Controlled by | Side effects | Consent pattern | Example |
|---|---|---|---|---|
| Tool | Model | Possible, must gate | Per-call or policy approval | Initiate refund |
| Resource | App/user | None, read context | Selection/attachment | Policy document, statement |
| Prompt | User | Via resulting conversation | Explicit invocation | "Reconcile this week" |
| Plain API (non-MCP) | Developer code | As designed | App-level auth | Backend integration |

## Failure modes & traps

- **Tool sprawl:** mirroring whole APIs; selection accuracy and context collapse.
- **Vague descriptions:** model guesses purpose; wrong-tool calls and unsafe arguments.
- **State-changing tools without gates:** destructive actions lacking approval annotations.
- **Resource/tool confusion:** data exposed as tools invites model fishing; actions hidden as resources break UX.
- **Over-broad scopes:** server credentials exceeding task needs.
- **Unversioned schema changes:** hosts and models break silently.

## Interview follow-ups

**Q1. Design an MCP server for a fintech product.** A: Task-shaped tools with privilege annotations, resources for policy/statements, prompts for workflows, scoped auth, consent for destructive calls, success/consent metrics.

**Q2. Tool vs resource vs prompt?** A: Model-invoked action, app/user-selected data, user-invoked template — control determines consent and safety.

**Q3. Host vs client vs server?** A: Host owns UX/model/policy; client is per-server connector inside host; server exposes primitives.

**Q4. Why not just APIs?** A: MCP gives discovery, schemas, consent patterns and ecosystem reach; APIs remain right for deterministic backend integration.

**Q5. Pricing an MCP server?** A: Per-seat platform, per-call metering, or bundled; align with value per successful task and consent friction.

## Cheat sheet

- Host = app + policy; client = per-server connector; server = capability provider.
- Tools (model acts), resources (data selected), prompts (user invokes).
- Task-shaped, few, well-described tools beat API mirrors.
- Annotate read-only/destructive; gate side effects with consent.
- Metrics: tool success, wrong-tool rate, consent friction, cost per success.
