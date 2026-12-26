---
title: A2A deep dive: Agent Cards, skills, opaque agents, discovery
group: Latest — Dec 2026 update
order: 330
---

# A2A deep dive: Agent Cards, skills, opaque agents, discovery

Agent2Agent (A2A) is a protocol for independent agents — potentially from different vendors, frameworks and organisations — to discover each other and collaborate on tasks without sharing internal implementation. Its discovery artefact is the Agent Card: a machine-readable description of an agent's identity, endpoint, capabilities, skills, input/output modes, authentication requirements and provider. Skills declare what the agent can do; opacity means collaborators interact through tasks and messages, not by inspecting prompts, memory or tools. Source: A2A Protocol Specification, latest released 1.0.0 (accessed Dec 2026), https://a2a-protocol.org/dev/specification/

**Version check (December 2026).** A2A 1.0: Agent Card at /.well-known/agent-card.json; required name, description, version and supportedInterfaces (url, protocolBinding, protocolVersion); capabilities include streaming, pushNotifications and extendedAgentCard; skills require id, name, description and tags; cards may be JWS-signed; clients send A2A-Version: 1.0.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="A2A deep dive: Agent Cards, skills, opaque agents, discovery flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Fetch Agent</tspan><tspan x="85" dy="15">Card</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Evaluate skills</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Authenticate</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Delegate task</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Split A2A discovery: Agent Cards, skills, opaque agents and trust evaluation before delegation. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

MCP connects an agent downward to tools and data; A2A connects agents sideways to peers. The peer relationship changes the trust model: the other agent is a counterparty with its own incentives, pricing and failure modes, more like a vendor API with judgement than a function call. The Agent Card is its storefront and contract summary — what it claims to do, how to authenticate, what it accepts and returns — while opacity protects its internals and forces collaboration through explicit task artefacts.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Agent Card anatomy

Identity, provider, interfaces, capabilities, skills, auth schemes and optional signatures. The card is both marketing surface and security contract.

### Skills as routing signals

Skill descriptions and tags decide whether client agents delegate to you. Write them for machine routing plus human evaluation, with examples where supported.

### Opaque agent principle

Internals stay private; accountability comes from identity, contracts, task audit and outcomes. Opacity is a feature with a trust price.

### Discovery modes

Well-known URL, curated registries and direct configuration carry different trust assumptions. Enterprise deployments favour curated or direct with allow-lists.

### Extended cards

Authenticated detailed cards for trusted clients, keeping public cards minimal. Information disclosure is a security decision.

### Card lifecycle

Versioning, caching headers, signing key rotation and change notification. Stale cards route work to dead endpoints and old skills.

## 3. How it works, formally

Discovery: Agent Cards are published at well-known locations or via registries/directories, fetched and cached by client agents, and used to select a suitable peer for a task. A card typically declares name, description, version, endpoint URL, capabilities (streaming, push notifications), skills (id, name, description, tags, examples, input/output modes), authentication schemes, and provider identity. Skill granularity is a product decision: too broad ("finance") gives no selection signal; too narrow fragments the catalogue and leaks internal structure. Examples in skill declarations materially improve client-agent selection accuracy.

Opacity implications: clients cannot see the remote agent's reasoning, tools or memory, so contracts must specify inputs, outputs, artifacts, error semantics, SLAs and pricing explicitly. Trust is established through identity verification, signed cards where supported, registry curation, trial tasks, and reputation telemetry — delegation success rate, time-to-complete, dispute rate. Versioning matters: card or skill changes alter selection and behaviour; clients should pin expectations and monitor drift. Security: authenticate clients, authorise per skill, validate inputs as untrusted, and never let a peer agent's messages become instructions to your privileged tools without policy checks — peer content is data, not authority.

Commercial design follows. What to advertise versus hide balances discoverability against competitive leakage and abuse surface; public cards suit marketplaces, authenticated cards suit enterprise partnerships. Pricing can attach per task, per skill invocation, or subscription, with metering tied to task lifecycle events. Discovery channels — public registries, enterprise directories, direct card exchange — determine distribution strategy much as app stores did for mobile. PMs should instrument selection funnel metrics: card impressions, selection rate, task acceptance, completion, repeat delegation; a skill nobody selects has a description or trust problem, not necessarily a capability problem.

The quantitative core can be written compactly:

$$
\text{Routing quality} = f(\text{skill description precision}, \text{card freshness}, \text{trust signals})
$$

Client agents route on card content; vague skills attract wrong tasks and input-required churn, stale cards break delegation entirely. Measure misrouted task rate per skill and treat card edits as releases with evals.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a travel platform exposes a "disruption rebooking" agent via A2A to airline and corporate-travel agents. Its Agent Card declares skills for rebooking, hotel arrangement and compensation claims, with examples, supported languages, streaming capability and OAuth requirements. Client agents select it when flights cancel; tasks carry passenger constraints, artifacts return new itineraries. Early card describes skills vaguely ("travel help"); selection rate is low and misrouted tasks high. Rewriting skills with precise scope, examples and input modes doubles qualified delegations and cuts disputes (hypothetical). Internals — pricing logic, supplier contracts — remain opaque; the card sells outcomes, not implementation.

Card lifecycle management is unglamorous and essential. Cards need owners, review dates, and change notifications to known clients when skills, endpoints or auth requirements shift. Stale cards cause failed delegations that look like agent unreliability. Registries should health-check endpoints, expire unverified listings, and surface last-verified timestamps. Clients, for their part, should cache cards with TTLs, handle card-fetch failure gracefully, and re-validate skills before high-value delegations rather than trusting a months-old snapshot.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: an agent's vague 'data analysis' skill attracts 40% misrouted tasks, most ending input-required or failed. Splitting into three precise skills with tags and examples cuts misrouting to 12% and lifts completion (teaching numbers). Card copy is product copy for machine readers; test it like ranking.

## 5. Code and artefacts

```json
{
  "name": "Invoice Reconciliation Agent",
  "description": "Matches invoices to purchase orders and flags exceptions",
  "version": "1.8.0",
  "supportedInterfaces": [{"url": "https://agents.example.com/a2a",
    "protocolBinding": "JSONRPC", "protocolVersion": "1.0"}],
  "capabilities": {"streaming": true, "pushNotifications": true,
                   "extendedAgentCard": true},
  "skills": [{"id": "po-matching", "name": "PO matching",
    "description": "Three-way match of invoice, PO and goods receipt",
    "tags": ["finance", "invoices", "reconciliation"]}]
}
```

Serve the card with cache headers and an ETag, sign it where supported, and keep public skills precise without leaking sensitive internals. Authenticated extended cards carry detail for contracted clients.

## 6. Options, comparisons and trade-offs

| Aspect | A2A peer agent | MCP server | Plain API |
|---|---|---|---|
| Counterparty | Independent agent/vendor | Tool/data provider | Deterministic service |
| Discovery | Agent Card + registries | Server listing/discover | Docs/OpenAPI |
| Interaction | Tasks, messages, artifacts | Tool calls, resources | Requests/responses |
| Transparency | Opaque internals | Tools/schemas visible | Contract visible |
| Trust basis | Identity, reputation, SLA | Scopes, consent, pinning | Auth, contract |
| Best for | Cross-vendor delegation | Agent-to-tool integration | Predictable operations |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Vague skills:** selection failures and misrouted tasks.
- **Over-advertising:** card promising capabilities the agent cannot reliably deliver.
- **Trust by card alone:** unverified identity, no reputation or trial discipline.
- **Opacity as excuse:** no error semantics, SLA or artifact contract.
- **Peer instruction injection:** remote agent messages steering local privileged tools.
- **Unversioned drift:** skills/behaviour changing under existing delegations.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Own skill taxonomy and card copy, discovery channel strategy and trust evidence. For consuming agents, require card verification, sandbox tasks and partner scorecards before production routing.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Misrouted task rate per skill | Card precision | Rewrite skills where misrouting concentrates |
| Card freshness and fetch success | Discovery reliability | Stale cards alert like downtime |
| Delegation acceptance rate | Fit quality | Low acceptance means skill mismatch |
| Signed-card verification rate | Trust hygiene | Unsigned cards restricted by policy |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify misrouted task rate per skill — card precision; enforce: rewrite skills where misrouting concentrates.
- Verify card freshness and fetch success — discovery reliability; enforce: stale cards alert like downtime.
- Verify delegation acceptance rate — fit quality; enforce: low acceptance means skill mismatch.
- Verify signed-card verification rate — trust hygiene; enforce: unsigned cards restricted by policy.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. How does a client choose among similar agents?**

Model answer: Skill fit from cards, trust signals, auth compatibility, measured completion and artifact quality from scorecards, plus cost and latency terms. Cards start the decision; evidence finishes it.

Follow-up to expect: Cold start? Sandbox tasks and limited trial routing with caps.

**Q2. What should never go in a public Agent Card?**

Model answer: Sensitive internal endpoints, detailed capability limits that aid abuse, customer information and anything requiring authentication — that belongs in extended cards.

Follow-up to expect: Balance? Enough precision for routing, minimal disclosure for safety.

### Rapid-fire follow-ups

**Q1. Design cross-vendor agent delegation.** A: Agent Cards with precise skills/examples, authenticated discovery, task contracts with artifacts/SLA/pricing, reputation telemetry, policy checks on peer content.

**Q2. A2A vs MCP?** A: A2A is agent-to-agent delegation between opaque peers; MCP is agent-to-tools/data integration.

**Q3. Skill granularity?** A: Task-shaped, example-rich, narrow enough to select accurately, broad enough to hide internals.

**Q4. Trust between vendors?** A: Verified identity, registry curation, trial tasks, delegation success/dispute telemetry, contractual SLA.

**Q5. Metrics?** A: Selection rate, task acceptance/completion, time-to-complete, dispute rate, repeat delegation.

## 10. Practice problems with solutions

**Problem 1.** Skill attracts wrong tasks. Fixes?

Solution: Narrow description, tags, examples, split skill, negative scope statements.

**Problem 2.** Card endpoint returns stale version. Controls?

Solution: Cache headers, ETag, version monitoring, change alerts to known clients.

**Problem 3.** Unsigned card from unknown domain requests sensitive tasks. Policy?

Solution: Deny or sandbox-only until identity and trust evidence established.

## 11. Cheat sheet

- Agent Card = identity, endpoint, skills, modes, auth, provider.
- Skills are selection copy: precise, example-rich, task-shaped.
- Opaque peers require explicit task/artifact/SLA contracts.
- Peer messages are untrusted data, never local instructions.
- Reputation telemetry: delegation success, completion time, disputes.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Agent Card anatomy, Skills as routing signals, Opaque agent principle, Discovery modes, Extended cards, Card lifecycle); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- A2A Protocol specification: [https://a2a-protocol.org/latest/specification/](https://a2a-protocol.org/latest/specification/)
- A2A, Agent Discovery: [https://a2a-protocol.org/latest/topics/agent-discovery/](https://a2a-protocol.org/latest/topics/agent-discovery/)
- A2A, What's new in v1.0: [https://a2a-protocol.org/latest/whats-new-v1/](https://a2a-protocol.org/latest/whats-new-v1/)
