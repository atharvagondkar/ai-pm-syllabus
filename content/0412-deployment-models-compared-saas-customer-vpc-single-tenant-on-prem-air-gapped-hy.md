---
title: Deployment models compared: SaaS, customer VPC, single-tenant, on-prem/air-gapped, hybrid, edge
group: Latest — Dec 2026 update
order: 412
---
# Deployment models compared: SaaS, customer VPC, single-tenant, on-prem/air-gapped, hybrid, edge

## Definition

A deployment model defines where AI software runs, who operates it, where data resides and how updates arrive. The main options are multi-tenant SaaS (vendor cloud, shared infrastructure), single-tenant SaaS (dedicated instance in vendor cloud), customer VPC deployment (vendor software inside the customer's cloud account), on-premises or air-gapped installation (customer data centre, possibly no internet), hybrid splits (control plane with vendor, data plane with customer), and edge deployment (models running on devices or local gateways). Each step toward customer control buys residency and security assurance at the price of update velocity, support burden and unit cost.

## Intuition

Think of it as housing. Multi-tenant SaaS is a hotel: cheapest, instant upgrades, but you live by house rules. Single-tenant is a serviced apartment: your own space, still managed. Customer VPC is building on the customer's land with their fence and guards. On-prem air-gapped is a bunker: maximum control, and every update arrives by hand. Enterprises ask for bunkers when their risk is real, but also when procurement defaults to maximum control without pricing it. The PM job is matching the model to the customer's actual regulation and threat model, then charging honestly for the operational weight each step adds.

## Diagram

```text
multi-tenant SaaS --> single-tenant --> customer VPC
      --> on-prem / air-gapped --> hybrid
  control + residency rise; ops burden + update lag rise too
```

## How it works / Formal theory

Decide per segment using five variables: data sensitivity and residency law, network connectivity, update cadence the product needs (models and prompts change weekly in AI products), operational maturity of the customer, and willingness to pay. The hybrid control-plane/data-plane split is the common enterprise compromise: the vendor pushes configuration, model versions and monitoring from its cloud while customer data and inference stay inside the customer boundary. It preserves much of SaaS velocity but requires careful design of what telemetry leaves, and offline behaviour when the control channel drops.

Cost structure shifts with the model:

```
deployment_cost_per_customer =
  infra + support_hours x loaded_rate + upgrade_effort_per_release x releases
  + security_review_and_compliance_cost / contract_years
```

Multi-tenant SaaS spreads these across all customers; each dedicated model multiplies them. Track deployment cost per customer, upgrade lag in days behind latest release, incident ownership clarity, and time from contract to production by model. Price dedicated models as a distinct tier with minimum contract terms, because a single air-gapped customer on SaaS pricing destroys margin.

## Worked example (hypothetical)

Hypothetical: a defence-adjacent manufacturer demands air-gapped deployment for a document agent. You scope what that truly means: model weights and software delivered on physical media, no telemetry, updates quarterly after their security review, support via their staff running your diagnostics. Suppose each release costs 60 engineer-hours to package and validate for their environment versus near-zero marginal cost in SaaS, and support runs 15 hours/month. At a $150 loaded rate that is roughly $27,000/year of extra cost before infrastructure. You quote a dedicated-deployment tier at 2.5x SaaS price with a two-year minimum and quarterly update cadence written into the contract, and offer customer-VPC as the cheaper alternative if their regulator accepts cloud residency.

## Comparisons & trade-offs

| Model | Control / residency | Update velocity | Vendor cost per customer |
| --- | --- | --- | --- |
| Multi-tenant SaaS | Lowest; vendor regions | Continuous | Lowest, shared |
| Single-tenant SaaS | Isolation, region choice | Fast, per-instance | Medium |
| Customer VPC | Data in customer account | Managed pushes, customer approvals | Medium-high |
| Hybrid control/data plane | Data local, vendor orchestration | Fast config, slower data-plane | Medium-high |
| On-prem / air-gapped | Maximum, offline | Quarterly, manual | Highest |
| Edge | Data on device | Model updates constrained by bandwidth | Hardware-dependent |

## Failure modes & traps

- **Air-gapped by default:** accepting bunker requirements without testing whether regulation actually demands it; often VPC with residency satisfies the rule.
- **Version sprawl:** dedicated customers pinned to old model/prompt versions, multiplying eval and support matrices; contract maximum upgrade lag.
- **Telemetry ambiguity:** hybrid designs where logs quietly contain prompts; specify exactly what leaves the boundary.
- **Support without access:** on-prem incidents where vendor engineers cannot see the system; agree diagnostic bundles and escalation paths upfront.
- **SaaS pricing for dedicated cost:** margin collapse discovered at renewal; tier pricing by deployment model from the first quote.

## Interview follow-ups

**Q: A regulated customer demands air-gapped — what do you ship and charge?** A: Verify the regulatory basis, scope packaging/update/support costs, quote a dedicated tier with minimum term and update cadence, and offer VPC/hybrid if the rule permits.

**Q: Why is hybrid the enterprise compromise?** A: Data and inference stay in the customer boundary while the vendor retains configuration, versioning and monitoring velocity; the contract must define telemetry precisely.

**Q: What breaks with many single-tenant customers?** A: Upgrade lag and per-instance operations; automate provisioning and enforce version floors.

**Q: How do you decide deployment model by segment?** A: Score residency law, connectivity, update needs, customer ops maturity and willingness to pay; default SaaS, escalate only on evidence.

## Cheat sheet

- Spectrum: multi-tenant SaaS → single-tenant → customer VPC → hybrid → on-prem/air-gapped → edge.
- More customer control = slower updates, higher support cost, higher price floor.
- Hybrid split: vendor control plane, customer data plane; define telemetry exactly.
- Track deployment cost/customer, upgrade lag, time-to-production by model.
- Never sell dedicated deployment at SaaS prices; minimum terms protect margin.
