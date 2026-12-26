---
title: Migration, multi-cloud strategy & exit/portability planning
group: Latest — Dec 2026 update
order: 416
---
# Migration, multi-cloud strategy & exit/portability planning

## Definition

Migration is moving workloads, data and users between platforms; multi-cloud strategy is deliberately running on more than one cloud; exit and portability planning is ensuring you can leave a provider within acceptable cost and time. For AI products the moving parts include model endpoints, prompts, retrieval indexes, agent state, eval datasets, identity integration and customer approvals — several of which are harder to move than compute. The PM question is never 'cloud A or B forever' but how much optionality to buy, at what ongoing complexity tax, and how a transition would actually sequence without breaking customers.

## Intuition

Multi-cloud is insurance: valuable when the house burns down, wasteful if premiums exceed plausible losses. Running everything everywhere doubles identity, networking, observability and on-call expertise, and usually means using the lowest common denominator of each platform. The cheaper insurance is portability — containers, open protocols, exportable data, infrastructure as code — plus a rehearsed exit for the layers that matter. Negotiation leverage follows the same logic: a credible, costed exit plan changes renewal conversations even if you never execute it.

## Diagram

```text
exit plan: model endpoints, prompts, indexes, agent state,
evals, identity, customer approvals -- each with a migration path
  multi-cloud only where portability value > duplicated ops
```

## How it works / Formal theory

Sequence migration by dependency and risk. Identity and networking first, because everything authenticates through them; data next, because gravity and egress dominate timelines; models and agents after, with eval gates comparing old and new behaviour on the same golden set; customer-facing cutover last, cohort by cohort, with dual-running and rollback. Abstraction layers — model gateways, MCP tool contracts, standard containers — reduce switching cost but add latency, feature lag and their own maintenance; adopt them where the layer is commodity, skip them where proprietary capability is the product's edge.

```
migration_cost = rebuild + data_transfer_egress + dual_run_spend
               + revalidation (evals, security review, customer approvals)
               + productivity_dip_during_transition
optionality_value = probability_of_forced_move x cost_without_portability
                    + renewal_price_concessions_attributable_to_credible_exit
```

Rehearse exit annually on a small workload: restore data exports, redeploy from infrastructure as code, rerun evals, and time it. Track migration cost and duration estimates, dual-run cost, portability test results and percentage of services deployable from code without portal steps.

## Worked example (hypothetical)

Hypothetical: a provider announces a 25% price rise and deprecates the model your agent depends on. Your exit plan, rehearsed the previous year, shows prompts and tools portable, embeddings exportable, but agent memory proprietary. You dual-run for six weeks: new cloud serves shadow traffic, eval pass rate must match within 2 points on the golden set before cohort cutover. Suppose migration costs $180,000 including dual-running on $90,000/month spend, versus $540,000 extra annual cost from the price rise. The plan pays for itself, and merely presenting the costed timeline in negotiation wins a partial concession even before cutover begins.

Customer communication is part of the migration design, not an afterthought. Enterprise customers need notice periods, data-processing addenda updates when sub-processors change, and evidence that eval parity was demonstrated rather than asserted. Contracts signed before the move may name regions or providers explicitly, so legal review belongs in the sequence alongside identity and data. A migration that is technically clean but contractually surprising still damages trust and can trigger termination rights.

## Comparisons & trade-offs

| Strategy | Wins when | Complexity tax |
| --- | --- | --- |
| Single cloud, portable layers | Most products; speed with optionality | Low-medium: abstraction upkeep |
| Active-active multi-cloud | Regulation, resilience, customer mandates | High: duplicated platform, lowest-common-denominator |
| Primary + warm standby | Disaster recovery, negotiation leverage | Medium: sync and rehearsal |
| Cloud-agnostic self-hosting | Sovereignty, air-gapped segments | High: you operate everything |
| Proprietary deep adoption | Capability edge, fastest launch | Low now, high exit cost later |

## Failure modes & traps

- **Abstraction theatre:** a gateway layer that leaks provider specifics everywhere, giving neither portability nor full proprietary power.
- **Forgetting revalidation:** technical migration done, but customer security approvals and eval sign-off take longer than the move.
- **Egress underestimation:** data, backups, logs and indexes leaving at per-GB rates, plus transfer time at real bandwidth.
- **Dual-run drift:** two systems diverging in data and behaviour during a long transition with no reconciliation plan.
- **Unrehearsed exit:** a plan document nobody has executed; the first real attempt discovers missing exports under deadline pressure.

## Interview follow-ups

**Q: Plan exit from a hyperscaler without breaking customers.** A: Inventory layers and switching costs, sequence identity, data, models, then cohort cutover with dual-running, eval parity gates and rollback; include customer revalidation time and egress.

**Q: Multi-cloud — yes or no?** A: Only where regulation, resilience or customer mandates pay the complexity tax; otherwise single cloud with portable layers and a rehearsed exit.

**Q: Where do abstraction layers pay?** A: Commodity layers such as model routing and tool contracts; not where proprietary capability is the differentiation.

**Q: How do you prove portability?** A: Annual exit rehearsal on a real workload: restore exports, redeploy from code, rerun evals, publish time and cost.

## Cheat sheet

- Buy optionality, not duplication: portable layers plus rehearsed exit beats active-active for most.
- Migration sequence: identity/network, data, models/agents with eval parity, cohort cutover.
- migration_cost includes egress, dual-run, revalidation and productivity dip.
- Abstraction where commodity; proprietary where it is the edge.
- Rehearse exit annually; an untested plan is a hypothesis.
