---
title: MCP registry, discovery & server trust scoring as a product
group: Latest — Dec 2026 update
order: 327
---
# MCP registry, discovery & server trust scoring as a product

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

An MCP registry is a catalogue where hosts and users discover MCP servers — their tools, publisher, version, auth requirements and quality signals — and trust scoring is the system that rates servers for safety and reliability. As a product, the registry balances open ecosystem growth against curation: verification badges, version pinning, usage and quality telemetry, takedown policy, and ranking that agents as well as humans can consume. With hundreds of servers and no quality signal, discovery without trust is an attack surface.

## Intuition

App stores taught the lesson: distribution plus trust infrastructure creates an ecosystem; distribution alone creates malware with good marketing. MCP servers are more sensitive than apps — they receive credentials and act inside company systems, and their tool descriptions steer models. A registry's real product is therefore confidence: that this server is who it claims, does what it describes, and will not quietly change behaviour after approval.

## Diagram

```text
publishers --> registry (metadata, version, auth, tools)
                    |  review / trust scoring / signing
                    v
hosts/users discover --> install only vetted servers
```

Primary source: MCP project, "The 2026-07-28 Specification", https://blog.modelcontextprotocol.io/posts/2026-07-28/ (protocol direction; registry/trust design is product practice)

## How it works / Formal theory

Registry functions: submission and identity verification (publisher domain/organisation, signing keys), metadata standards (tools/resources/prompts, scopes requested, data handling, pricing, support), version management with changelogs and pinning, automated scanning (tool-description analysis for injection patterns, permission breadth, known-vulnerability checks), telemetry aggregation (installs, call success/failure rates, latency, error classes — privacy-respecting), human review tiers, and takedown/appeal processes.

Trust score design:

```
trust = w1*identity_verification + w2*review_tier + w3*telemetry_quality
      + w4*scope_minimality + w5*maintenance_recency - incidents_penalty
```

Publish score components, not just a number, so admins can apply policy ("only verified, read-only, reviewed servers for finance"). Ranking must resist gaming: install counts can be bought, telemetry can be fabricated by colluding hosts; weight verified enterprise usage and failure rates over raw popularity. Agent-facing discovery matters too: hosts may query the registry programmatically, so metadata must be machine-readable, signed, and cacheable, with clear deprecation signals. Business model options: free public registry as ecosystem infrastructure, paid enterprise private registry with allowlisting and policy, verification fees, or marketplace revenue share.

Governance is the long-term product. Policies for impersonation (lookalike server names), abandoned servers with live credentials, vulnerability disclosure, and emergency takedown need to exist before the first incident. Transparency reports — submissions, rejections, takedowns, incident counts — build the credibility that makes badges mean something. Private enterprise registries mirror the public one with internal servers and stricter policy, and synchronisation between them (approved public servers promoted internally) is a feature admins will pay for. Metrics: activation per server, time-to-first-successful-call, failure rate by trust tier, trust incidents, percentage of installs on verified/pinned versions.

## Worked example

Hypothetical: a platform's open registry lists 900 servers; enterprise admins refuse to enable it after a lookalike "payments" server harvests API keys from early adopters. Relaunch introduces publisher verification tied to domain control, signed releases, scope badges (read-only versus write versus destructive), telemetry-based quality tiers, and version pinning with diff alerts when tool descriptions change. Enterprise activation rises from 3% to 31% of accounts (hypothetical), installs concentrate on verified servers, and the trust tier becomes a sales asset: "only reviewed servers can touch finance data" is enforced by policy, not hope.

Discovery UX must serve two audiences at once. Humans need search, categories, comparisons and plain-language risk badges; client agents and gateways need signed, machine-readable metadata, capability queries and deprecation signals. Design both surfaces from the same registry data so they cannot diverge. Recommendation ranking should expose its factors — relevance, trust tier, failure rate, scope breadth — and let enterprise admins override ranking with policy. Featured placement, if sold, must be labelled and never override trust tiers; a registry that sells trust signals destroys the asset it exists to create.

## Comparisons & trade-offs

| Model | Ecosystem growth | Trust | Admin control | Revenue path |
|---|---|---|---|---|
| Open uncurated registry | Fastest | Low, incidents likely | Minimal | Weak |
| Curated marketplace | Slower, review bottleneck | High | Medium | Fees, revenue share |
| Verified + telemetry tiers | Balanced | High, transparent | Policy by tier | Enterprise registry upsell |
| Private enterprise registry | Internal only | Highest | Full allowlisting | SaaS platform fee |
| Federated registries | Broad | Varies by operator | Policy composition | Infrastructure services |

## Failure modes & traps

- **Impersonation:** lookalike names/descriptions stealing credentials and calls.
- **Rug-pull updates:** approved server changing tool behaviour post-review.
- **Score gaming:** fake installs/telemetry inflating trust.
- **Review bottleneck:** curation so slow the ecosystem routes around it.
- **Opaque scoring:** a number nobody can audit or set policy on.
- **Abandoned servers:** unmaintained, credentialed, still installable.

## Interview follow-ups

**Q1. Design an MCP marketplace.** A: Verified publishers, signed/pinned versions, scope badges, telemetry quality tiers, transparent trust components, takedown policy, enterprise private registry.

**Q2. Curation vs openness?** A: Tiered trust — open listing, verified/reviewed badges, policy by tier — rather than a binary gate.

**Q3. Trust score ingredients?** A: Identity, review tier, call success/failure telemetry, scope minimality, maintenance, incident history; publish components.

**Q4. Prevent rug pulls?** A: Version pinning, tool-description diff alerts, re-review on material change, signed releases.

**Q5. Metrics?** A: Activation per server, failure rate by tier, trust incidents, verified-install share, time-to-first-success.

## Cheat sheet

- Registry product = confidence: identity, behaviour, stability.
- Tiered trust with published components; policy by tier.
- Signed, pinned versions; diff alerts on tool-description changes.
- Weight verified quality telemetry over install popularity.
- Takedown, impersonation and transparency policies from day one.
