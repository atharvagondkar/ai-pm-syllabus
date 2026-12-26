---
title: Build/buy/partner and platform strategy
group: Latest — Dec 2026 update
order: 317
---
# Build/buy/partner and platform strategy

> L4. AI economics, strategy & governance (2026)

## Definition

Build/buy/partner strategy decides which AI capabilities a company creates itself, purchases as products or APIs, or accesses through partnerships and ecosystems — including gateways, MCP tool ecosystems, model providers and data partners. Platform strategy is the adjacent choice: whether to expose your own capabilities as a platform others build on, and on what terms. Both decisions trade speed, differentiation, lock-in and exit costs, vendor risk, and control over data, quality and roadmap.

## Intuition

In AI, the layers commoditise at different speeds. Foundation models improve monthly and are rentable by anyone; your proprietary data, workflow embedding, distribution and trust are not. Building what vendors will give away next quarter wastes scarce talent; buying the layer that differentiates you rents your moat from a landlord who can raise rent or compete. The PM skill is placing each capability on the right side of that line and keeping the exit door unlocked.

## Diagram

```text
layer by layer:  model | runtime | retrieval | evals | gateway
                    |        |          |         |        |
                 build / buy / partner  (decide per layer, not once)
```

## How it works / Formal theory

Assess each capability on: differentiation (does it win customers?), data sensitivity, rate of external improvement, total cost at scale, switching cost, and organisational capability. A working rule:

```
build if differentiation x data_advantage is high AND external pace is manageable
buy if commodity, fast-moving externally, or compliance-heavy
partner if ecosystem access/distribution matters more than ownership
```

Architecture for optionality: an internal AI gateway abstracting model providers (routing, policy, metering, audit), standard interfaces such as MCP for tools, portable prompts/evals, and data stored in your formats. Lock-in hides in fine-tunes on vendor formats, proprietary agent frameworks, embeddings that cannot be exported, and pricing tiers that punish exit. Vendor-risk review covers viability, security posture, data terms (training use, retention, residency), deprecation policy, rate limits, and roadmap conflicts — including the vendor building your product. Contracts should secure version pinning, notice periods, data export/deletion, price protections, and termination assistance.

Platform strategy: exposing APIs/MCP servers can turn your product into infrastructure others depend on — distribution and switching costs in your favour — but commits you to versioning discipline, developer support, abuse prevention and pricing that shares value with builders. Decide what to open (commodity capabilities, integrations) versus keep proprietary (core workflow, data). Ecosystem participation — being present in marketplaces, agent registries and partner directories — is increasingly where AI distribution happens, as agents rather than humans do the discovering.

Governance keeps the strategy alive after the decision memo. Maintain a capability register: owner, vendor, data shared, contract renewal, exit plan status, and measured quality/cost versus alternatives. Review it quarterly because AI vendor quality, pricing and viability move faster than annual procurement cycles. Pilot discipline helps: time-boxed evaluations on real tasks with pre-agreed success criteria and exit criteria, rather than open-ended proofs of concept that drift into production by inertia. For partnerships, define data-sharing boundaries, co-marketing, support responsibilities and what happens to shared customers if the partnership ends — before launch, while goodwill is high.

## Worked example

Hypothetical: a fintech considers its AI stack. Models: buy via gateway with two providers routed by task, avoiding single-vendor dependence. Fraud-signal features from proprietary transaction data: build, because data advantage is the moat. Document OCR: buy, commodity and fast-improving. Customer-facing agent tools: expose an MCP server so enterprise clients' agents can check payment status — platform distribution — while keeping risk decisioning proprietary. Contract terms secured: no training on customer data, 12-month deprecation notice, export of prompts/evals/logs, price cap on renewal. When one model provider raises prices 35% (hypothetical), routing shifts volume within a week; the exit plan is exercised as a negotiation, not a crisis.

## Comparisons & trade-offs

| Choice | Speed | Differentiation | Lock-in risk | Best for |
|---|---|---|---|---|
| Build | Slow | High if data/workflow unique | Low vendor, high maintenance | Core moat capabilities |
| Buy API/product | Fast | Low-medium | Medium-high without abstraction | Commodity, fast-moving layers |
| Partner/ecosystem | Medium | Distribution-led | Shared roadmap risk | Reach, integrations, data access |
| Open-source self-host | Medium | Medium, customisable | Low vendor, ops burden | Data control, unit cost at scale |
| Platform (expose yours) | Slow to mature | Ecosystem moat | Commitment to builders | Infrastructure plays |

## Failure modes & traps

- **Building commodities:** a year replicating what vendors ship quarterly.
- **Renting the moat:** core differentiation dependent on one vendor's roadmap/pricing.
- **Lock-in by format:** fine-tunes, embeddings, frameworks that cannot leave.
- **Data-terms surprise:** vendor training on your/customer data by default.
- **Platform without discipline:** public APIs/MCP with no versioning, support or abuse controls.
- **No exit plan:** renewal shock with no tested alternative.

## Interview follow-ups

**Q1. Build or buy an AI support agent?** A: Buy commodity model/agent plumbing, build on proprietary data, workflows and evals; gateway abstraction for provider optionality.

**Q2. How do you manage vendor lock-in?** A: Standard interfaces (MCP, portable prompts/evals), data in our formats, dual-provider routing, contractual export/deprecation terms, tested exit.

**Q3. When become a platform?** A: When others building on us creates distribution and switching costs exceeding support/versioning burden; open commodity layers, keep core proprietary.

**Q4. Vendor-risk checklist?** A: Viability, security, data terms, residency, deprecation, capacity, roadmap conflict, exit assistance.

**Q5. Partner versus build for distribution?** A: Partner where ecosystem access beats ownership; define data boundaries and end-of-partnership terms upfront.

## Cheat sheet

- Build differentiation + data advantage; buy commodities; partner for distribution.
- Gateway + standard interfaces (MCP) keep providers interchangeable.
- Lock-in hides in formats: fine-tunes, embeddings, frameworks.
- Contract for no-training, export, deprecation notice, price protection.
- Capability register reviewed quarterly; exit plans tested, not filed.
