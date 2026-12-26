---
title: A2A deep dive: Agent Cards, skills, opaque agents, discovery
group: Latest — Dec 2026 update
order: 330
---
# A2A deep dive: Agent Cards, skills, opaque agents, discovery

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

Agent2Agent (A2A) is a protocol for independent agents — potentially from different vendors, frameworks and organisations — to discover each other and collaborate on tasks without sharing internal implementation. Its discovery artefact is the Agent Card: a machine-readable description of an agent's identity, endpoint, capabilities, skills, input/output modes, authentication requirements and provider. Skills declare what the agent can do; opacity means collaborators interact through tasks and messages, not by inspecting prompts, memory or tools. Source: A2A Protocol Specification, latest released 1.0.0 (accessed Dec 2026), https://a2a-protocol.org/dev/specification/

## Intuition

MCP connects an agent downward to tools and data; A2A connects agents sideways to peers. The peer relationship changes the trust model: the other agent is a counterparty with its own incentives, pricing and failure modes, more like a vendor API with judgement than a function call. The Agent Card is its storefront and contract summary — what it claims to do, how to authenticate, what it accepts and returns — while opacity protects its internals and forces collaboration through explicit task artefacts.

## Diagram

```text
Agent Card (identity, endpoint, skills, auth, I/O modes)
        |  discovered via well-known URL / registry
        v
client agent selects peer --> delegates task (internals opaque)
```

## How it works / Formal theory

Discovery: Agent Cards are published at well-known locations or via registries/directories, fetched and cached by client agents, and used to select a suitable peer for a task. A card typically declares name, description, version, endpoint URL, capabilities (streaming, push notifications), skills (id, name, description, tags, examples, input/output modes), authentication schemes, and provider identity. Skill granularity is a product decision: too broad ("finance") gives no selection signal; too narrow fragments the catalogue and leaks internal structure. Examples in skill declarations materially improve client-agent selection accuracy.

Opacity implications: clients cannot see the remote agent's reasoning, tools or memory, so contracts must specify inputs, outputs, artifacts, error semantics, SLAs and pricing explicitly. Trust is established through identity verification, signed cards where supported, registry curation, trial tasks, and reputation telemetry — delegation success rate, time-to-complete, dispute rate. Versioning matters: card or skill changes alter selection and behaviour; clients should pin expectations and monitor drift. Security: authenticate clients, authorise per skill, validate inputs as untrusted, and never let a peer agent's messages become instructions to your privileged tools without policy checks — peer content is data, not authority.

Commercial design follows. What to advertise versus hide balances discoverability against competitive leakage and abuse surface; public cards suit marketplaces, authenticated cards suit enterprise partnerships. Pricing can attach per task, per skill invocation, or subscription, with metering tied to task lifecycle events. Discovery channels — public registries, enterprise directories, direct card exchange — determine distribution strategy much as app stores did for mobile. PMs should instrument selection funnel metrics: card impressions, selection rate, task acceptance, completion, repeat delegation; a skill nobody selects has a description or trust problem, not necessarily a capability problem.

## Worked example

Hypothetical: a travel platform exposes a "disruption rebooking" agent via A2A to airline and corporate-travel agents. Its Agent Card declares skills for rebooking, hotel arrangement and compensation claims, with examples, supported languages, streaming capability and OAuth requirements. Client agents select it when flights cancel; tasks carry passenger constraints, artifacts return new itineraries. Early card describes skills vaguely ("travel help"); selection rate is low and misrouted tasks high. Rewriting skills with precise scope, examples and input modes doubles qualified delegations and cuts disputes (hypothetical). Internals — pricing logic, supplier contracts — remain opaque; the card sells outcomes, not implementation.

Card lifecycle management is unglamorous and essential. Cards need owners, review dates, and change notifications to known clients when skills, endpoints or auth requirements shift. Stale cards cause failed delegations that look like agent unreliability. Registries should health-check endpoints, expire unverified listings, and surface last-verified timestamps. Clients, for their part, should cache cards with TTLs, handle card-fetch failure gracefully, and re-validate skills before high-value delegations rather than trusting a months-old snapshot.

## Comparisons & trade-offs

| Aspect | A2A peer agent | MCP server | Plain API |
|---|---|---|---|
| Counterparty | Independent agent/vendor | Tool/data provider | Deterministic service |
| Discovery | Agent Card + registries | Server listing/discover | Docs/OpenAPI |
| Interaction | Tasks, messages, artifacts | Tool calls, resources | Requests/responses |
| Transparency | Opaque internals | Tools/schemas visible | Contract visible |
| Trust basis | Identity, reputation, SLA | Scopes, consent, pinning | Auth, contract |
| Best for | Cross-vendor delegation | Agent-to-tool integration | Predictable operations |

## Failure modes & traps

- **Vague skills:** selection failures and misrouted tasks.
- **Over-advertising:** card promising capabilities the agent cannot reliably deliver.
- **Trust by card alone:** unverified identity, no reputation or trial discipline.
- **Opacity as excuse:** no error semantics, SLA or artifact contract.
- **Peer instruction injection:** remote agent messages steering local privileged tools.
- **Unversioned drift:** skills/behaviour changing under existing delegations.

## Interview follow-ups

**Q1. Design cross-vendor agent delegation.** A: Agent Cards with precise skills/examples, authenticated discovery, task contracts with artifacts/SLA/pricing, reputation telemetry, policy checks on peer content.

**Q2. A2A vs MCP?** A: A2A is agent-to-agent delegation between opaque peers; MCP is agent-to-tools/data integration.

**Q3. Skill granularity?** A: Task-shaped, example-rich, narrow enough to select accurately, broad enough to hide internals.

**Q4. Trust between vendors?** A: Verified identity, registry curation, trial tasks, delegation success/dispute telemetry, contractual SLA.

**Q5. Metrics?** A: Selection rate, task acceptance/completion, time-to-complete, dispute rate, repeat delegation.

## Cheat sheet

- Agent Card = identity, endpoint, skills, modes, auth, provider.
- Skills are selection copy: precise, example-rich, task-shaped.
- Opaque peers require explicit task/artifact/SLA contracts.
- Peer messages are untrusted data, never local instructions.
- Reputation telemetry: delegation success, completion time, disputes.
