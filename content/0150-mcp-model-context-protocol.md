---
title: MCP (Model Context Protocol)
group: TRACK B — AI Product Management (core to frontier)
order: 150
---

# MCP (Model Context Protocol)

## Definition
The Model Context Protocol is an open protocol, introduced by Anthropic in late 2024, that standardises how AI applications (hosts and their clients) connect to external tools, data and prompts provided by servers. An MCP server exposes three primitives — tools (callable functions), resources (readable data identified by URI) and prompts (reusable templates) — over JSON-RPC, typically via stdio for local servers or streamable HTTP for remote ones. The host discovers capabilities at connection time instead of hard-coding each integration.

## Intuition
Before USB, every peripheral had its own cable and driver. MCP is the USB-C bet for AI integrations: build a server once for your CRM, database or ticketing system, and any MCP-compatible host — an IDE, a chat app, an agent framework — can plug into it. The value is not any single integration; it is collapsing an M x N integration matrix into M + N. If there is no matrix, there is no value, only ceremony.

## Diagram

```text
[Host: model+consent] <-> [Client] <-> JSON-RPC <-> [MCP Server]
Server exposes: tools (model-controlled) | resources (app-controlled)
                prompts (user-controlled)   via stdio / Streamable HTTP
```

## How it works / Formal theory
Version matters: revisions before 2026-07-28 used an initialisation handshake exchanging protocol versions and capabilities; the 2026-07-28 revision is stateless at the protocol layer — no `initialize` handshake or protocol session, each request carries its version and capabilities in `_meta`, with optional `server/discover` for capabilities up front. Pin and test the revision you deploy against. The client lists tools (`tools/list`), receiving names, descriptions and JSON Schemas — the same schema discipline as function calling, because underneath, the model still selects a tool and fills arguments. A call (`tools/call`) returns content blocks: text, images or structured data. Resources are read by URI (`resources/read`), suiting reference data the application, not the model, decides to include. Prompts are user-invoked templates, often surfaced as slash commands. Two reverse-direction primitives matter: elicitation, where a server requests input from the user through the client, and sampling, where a server asks the client's model to generate text (deprecated in the 2026-07-28 revision, with a minimum twelve-month deprecation window; both now run through Multi Round-Trip Requests rather than held-open server-initiated streams).

Three product consequences follow. First, integration quality moves to server quality: descriptions, schemas and error messages determine whether any host's model can use your system. Second, the trust boundary moves — a third-party server's tool descriptions enter the model's context, so a malicious or sloppy server can attempt prompt injection through its own metadata. Third, authentication is the hard part: remote servers need OAuth, token scoping and per-user permissions; the specification provides an authorization framework for HTTP transports, but token scoping, per-user permissions, revocation and audit remain implementer responsibilities.

Context cost is concrete and recurring: every connected server's tool list is sent on every turn.

```
context overhead = sum over servers (tools x avg schema tokens)
10 servers x 15 tools x ~150 tokens = ~22,500 tokens before the user speaks
```

That overhead also degrades tool-selection accuracy, so connecting everything available is actively harmful.

## Worked example
Hypothetical: your team maintains integrations between 4 internal AI surfaces (support copilot, sales assistant, IDE agent, ops console) and 6 systems (CRM, billing, tickets, docs, warehouse, HR). Bespoke, that is up to 24 integrations to build and maintain. With MCP: 6 servers plus 4 clients = 10 artefacts, and a seventh system is one server rather than four projects. But the arithmetic cuts both ways: if only one surface will ever use the HR system, a direct function-calling integration is less code than a server with discovery, transport and auth. MCP pays when reuse is real and scheduled, not hoped for in a roadmap slide.

## Comparisons & trade-offs
| Option | Reuse | Control | Overhead | Best for |
|---|---|---|---|---|
| MCP server | Any compatible host | Shared spec, versioning | Discovery, transport, auth | Multi-host use, ecosystem distribution |
| Direct function calling | One application | Full | Minimal | Single product, tight UX |
| Vendor plugin marketplace | One vendor's host | Vendor rules | Review process | Distribution inside one platform |
| Plain REST API plus docs | Humans and code | Full | Model must be taught per app | Non-AI consumers |

## Failure modes & traps
- **Tool-description injection:** server metadata is untrusted input to the model. Vet servers, pin versions, show users exactly what is connected.
- **Permission overreach:** a server authenticated as the user can do anything the user can. Scope tokens, and require approval for mutating tools.
- **Context bloat:** connecting every available server inflates cost and hurts selection. Curate per task or per user role.
- **Versioning drift:** protocol and server versions evolve; a host update can break a server silently. Contract-test the tools you depend on.
- **Treating MCP as a security model:** it standardises transport and discovery, not authorisation. The host still owns approval gates and audit logs.
- **Building servers nobody reuses:** protocol overhead without the M x N payoff, plus a new surface to support.

## Interview follow-ups
**Q: When would you not use MCP?**
A: One application, one integration, tight latency or UX control, or a server that would only ever serve your own host. Direct tool definitions are simpler and easier to secure.

**Q: Name the three server primitives and who controls each.**
A: Tools are model-controlled, resources are application-controlled, prompts are user-controlled. That control distinction is the design's core idea and a favourite interview probe.

**Q: What is the biggest enterprise blocker?**
A: Authentication and authorisation for remote servers — per-user OAuth, scoping, revocation, audit — plus vetting third-party servers whose descriptions enter model context.

**Q: How does MCP change your roadmap?**
A: Integrations become distributable assets: customers' own AI hosts can use your product's server, which is a channel, not just plumbing. Pricing, support and abuse models have to follow.

**Q: How do you evaluate an MCP server's quality?**
A: Tool-selection accuracy using its descriptions, argument error rate, error-message recoverability, latency, and behaviour under permission denial — tested through a real host, not only unit tests.

## Cheat sheet
- Open protocol: hosts connect to servers exposing tools, resources, prompts over JSON-RPC.
- Value = M x N integrations collapse to M + N; pointless without reuse.
- Tools model-controlled, resources app-controlled, prompts user-controlled.
- Tool lists cost context every turn; curate connections aggressively.
- Server metadata is untrusted input; MCP is not an authorisation model.
- Remote servers: OAuth, scoping, revocation and audit remain your problem.

## Sources

- Model Context Protocol, "The 2026-07-28 Specification" (stateless core, MRTR, deprecation policy): https://blog.modelcontextprotocol.io/posts/2026-07-28/
