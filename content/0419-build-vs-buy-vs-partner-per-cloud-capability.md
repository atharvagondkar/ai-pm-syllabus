---
title: Build vs buy vs partner per cloud capability
group: Latest — Dec 2026 update
order: 419
---
# Build vs buy vs partner per cloud capability

## Definition

Build versus buy versus partner is the per-layer decision of whether a capability should be developed in-house, purchased from a cloud or vendor platform, or obtained through a partner whose product embeds in yours. For AI systems the layers include foundation models, agent runtime, memory and state, retrieval, evaluations, observability, gateway and policy, and identity. The decision is rarely uniform across the stack: differentiation argues for building, commodity maturity argues for buying, and ecosystem access argues for partnering. The PM owns the portfolio of these choices and its combined effect on speed, margin and lock-in.

## Intuition

A restaurant does not raise its own cattle, but it guards its recipes. Similarly, an AI product should build the layers customers would miss if they vanished — proprietary data, workflow logic, eval sets tuned to the domain — and rent everything that is rapidly commoditising. The trap is symmetrical: building a commodity agent runtime burns a year to reach parity, while buying the layer that contains your differentiation hands your margin and roadmap to a supplier who may become a competitor. Each layer deserves its own verdict with an exit option, revisited as the market moves.

## Diagram

```text
per layer decide: models | runtime | memory | retrieval |
                  evals | gateway/policy | identity
  build / buy / partner -- rarely the same answer for every layer
```

## How it works / Formal theory

Score each layer on five criteria: differentiation (does it win deals?), maturity of buy options, speed to market, total cost of ownership including maintenance, and lock-in or exit cost. Build when differentiation is high and the capability compounds with your data. Buy when the capability is standardised, compliance-heavy or moving faster than your team can track — identity, audit, basic observability. Partner when distribution or ecosystem access matters, such as marketplace listings or integration partners.

```
build_TCO  = build_cost + annual_maintenance x years + opportunity_cost_of_delay
buy_TCO    = licence_or_usage_fees x years + integration_cost + exit_cost x P(exit)
build only if differentiation_value + control_value > build_TCO - buy_TCO
```

Revisit annually: yesterday's build becomes today's commodity (vector search followed this path), and yesterday's buy can become a strategic dependency. Track build/buy TCO variance, time-to-market per layer, differentiation retained — measured by win/loss reasons — and percentage of stack with tested exit. Defending a build decision requires evidence customers pay for the difference.

## Worked example (hypothetical)

Hypothetical: your team debates building an agent runtime versus using a hyperscaler's managed runtime. Building takes two engineers six months (roughly $180,000 loaded) plus ongoing maintenance, delays launch by a quarter, and produces parity features. Buying costs $4,000/month at current scale and launches in six weeks. The differentiation test fails: customers buy your domain workflow and eval quality, not your runtime. You buy the runtime, build the domain eval harness and tool contracts portably, and revisit if runtime fees exceed 15% of revenue or a customer segment demands self-hosting. The saved quarter goes into the layer that actually wins deals.

Partner decisions need the same rigour as build decisions: evaluate the partner's roadmap stability, support quality, data-handling terms and what happens to customers if the partnership ends. Revenue-share and marketplace fees belong in the TCO, as does the cost of keeping integration current through partner API changes. A partner that accelerates this quarter's launch but blocks next year's deployment model is expensive at any discount.

## Comparisons & trade-offs

| Layer | Typical verdict | Rationale |
| --- | --- | --- |
| Foundation models | Buy / route across vendors | Frontier moves faster than in-house training |
| Domain evals & golden sets | Build | Encodes customer value, compounds |
| Agent runtime | Buy initially, revisit at scale | Commodity orchestration, speed matters |
| Memory/state | Buy with export rights | Convenience vs lock-in balance |
| Identity, audit, policy | Buy | Compliance maturity, deal gating |
| Workflow logic & tools | Build | The product customers pay for |
| Observability | Buy, own the data export | Mature tooling, avoid portal captivity |

## Failure modes & traps

- **Building commodity layers:** a year spent reaching parity on runtime or vector search while competitors ship domain value.
- **Buying the differentiation:** outsourcing the eval set or workflow logic that constitutes the moat.
- **Ignoring maintenance:** build cost quoted without years of patching, scaling and on-call.
- **Partner without exit:** integration partner whose roadmap or pricing can strand your customers.
- **Set-and-forget:** decisions never revisited as buy options mature or fees scale with revenue.

## Interview follow-ups

**Q: Defend building your own agent runtime versus using a managed one.** A: Only if runtime behaviour wins deals, customers require self-hosting, or fees at scale exceed build-plus-maintenance TCO — with numbers for each and an exit comparison.

**Q: How do you decide per layer?** A: Score differentiation, buy-option maturity, speed, TCO including maintenance, and exit cost; build where value compounds, buy commodity, partner for distribution.

**Q: When does buy become dangerous?** A: When fees scale faster than revenue, the vendor enters your market, or export rights are absent; monitor fee-to-revenue ratio.

**Q: What do you never outsource?** A: The golden eval set, customer outcome data and domain workflow logic — the assets that make the product worth buying.

## Cheat sheet

- Decide per layer: models, runtime, memory, evals, observability, gateway, identity.
- Build differentiation, buy commodity, partner for distribution.
- build_TCO includes maintenance and delay; buy_TCO includes exit probability.
- Revisit annually; commodities and dependencies both move.
- Own golden sets, outcome data and workflow logic always.
