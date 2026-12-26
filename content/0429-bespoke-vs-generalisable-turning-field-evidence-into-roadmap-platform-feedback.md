---
title: Bespoke vs generalisable: turning field evidence into roadmap & platform feedback
group: Latest — Dec 2026 update
order: 429
---
# Bespoke vs generalisable: turning field evidence into roadmap & platform feedback

## Definition

The bespoke-versus-generalisable judgement decides which customer needs become product capability for everyone, which become configuration, and which stay one-off services work. Forward deployed PMs sit on the evidence stream: every deployment surfaces requests, workarounds and integration patterns. Turning that stream into roadmap input requires synthesis — frequency across customers, value, build and maintenance cost, strategic fit — rather than forwarding the loudest request. Done well, field evidence is the product team's highest-quality discovery source; done badly, the roadmap becomes a patchwork of single-customer features.

## Intuition

Each customer believes their workflow is unique, and each is partly right. The FDPM's job is finding the shared skeleton under local variation: three insurers asking for different approval chains may all need configurable confidence-based routing. Building each chain bespoke triples maintenance; building the routing primitive once serves all three and the next ten. The discipline is distinguishing surface variation, which configuration should absorb, from structural patterns, which deserve platform investment, and true one-offs, which should be priced as services or declined.

## Diagram

```text
field evidence (one customer) --> pattern across customers?
        |  bespoke fix vs generalisable product capability
        v
roadmap / platform feedback with evidence attached
```

## How it works / Formal theory

Classify every field request. Configuration: variation expressible in settings, prompts, thresholds or workflow rules — no code. Platform capability: pattern recurring across customers or segments with clear value. Bespoke: unique to one customer, justified only by contract value and priced accordingly. Decline: conflicts with product direction or economics. Evidence for promotion to platform: independent requests from multiple customers, quantified value, workaround cost in the field, and strategic alignment.

```
generalisability_score = customers_affected x avg_value_per_customer
                         / (build_cost + annual_maintenance_cost x years)
bespoke_burden         = maintenance_hours_on_customer_specific_code / total_engineering_hours
field_to_roadmap_rate  = platform_features_sourced_from_field / total_platform_features
```

Bring patterns to core PM and platform teams as evidence packs: customer quotes, frequency, measured workaround cost, proposed primitive, and what stays configuration. Track percentage of field requests generalised, bespoke maintenance burden and roadmap influence. Review bespoke inventory quarterly with sunset or productisation plans.

## Worked example (hypothetical)

Hypothetical: three customers request variants of document-approval logic. Customer A wants dual approval above a value threshold, B wants approval by document type, C wants escalation after 48 hours. Built separately, each is a small feature with permanent maintenance. Synthesised, they are one configurable routing-rules engine: conditions on value, type and age, actions approve, escalate or dual-approve. Suppose the engine costs six engineer-weeks versus two weeks each bespoke — equal build cost, but one maintenance surface and a sellable capability for future customers. The FDPM's evidence pack shows request frequency, workaround hours in each deployment and the primitive design; core PM prioritises it next quarter.

Timing is part of the judgement. A pattern seen twice may warrant a configurable workaround now and platform investment when a third customer confirms it; building the full primitive on first sighting wastes capacity, while waiting for perfect evidence leaves field teams maintaining hacks. Set explicit promotion triggers — number of independent requests, workaround hours per month, revenue attached — so the decision is revisited on evidence rather than re-argued from preference each quarter.

Communication back to customers closes the loop. When a field request becomes platform capability, tell the originating customers; when it stays bespoke or is declined, explain the reasoning and alternatives. Customers who see their evidence shape the product invest more in the relationship, share better data and tolerate honest refusals. Silence, by contrast, teaches them that requests disappear into a void and encourages escalation through commercial channels.

## Comparisons & trade-offs

| Category | Signal | Treatment |
| --- | --- | --- |
| Configuration | Variation in thresholds, prompts, rules | Settings, no code, customer-owned |
| Platform capability | Recurring pattern, multiple customers | Roadmap feature, evidence pack |
| Bespoke | Unique, high contract value | Services-priced, sunset plan |
| Decline | Off-strategy or uneconomic | Honest no with alternatives |
| Workaround pattern | Field teams hacking around a gap | Investigate: often hidden platform need |

## Failure modes & traps

- **Loudest-customer roadmap:** single-account requests promoted without frequency or value evidence.
- **Bespoke accumulation:** one-offs never reviewed, maintenance burden quietly consuming platform capacity.
- **Over-generalising early:** building a flexible platform for a pattern seen once.
- **Configuration sprawl:** settings so complex that configuration becomes untested code.
- **Evidence-free forwarding:** passing raw requests to core PM without synthesis or quantification.

## Interview follow-ups

**Q: Three customers ask for variants of one feature — decide.** A: Synthesise the shared primitive, check frequency and value, propose configurable platform capability with an evidence pack, and keep true variation in configuration.

**Q: When is bespoke acceptable?** A: When contract value covers build plus maintenance, it does not distort architecture, and a sunset or productisation review is scheduled.

**Q: How do you influence core roadmap from the field?** A: Evidence packs — frequency, quantified workaround cost, customer voices, proposed primitive — not anecdote forwarding.

**Q: Metrics for this judgement?** A: Percentage of requests generalised, bespoke maintenance burden, field-to-roadmap rate and reuse across deployments.

## Cheat sheet

- Classify: configuration, platform capability, bespoke, decline.
- Surface variation goes to configuration; structural patterns to platform.
- generalisability_score weighs customers x value against build plus maintenance.
- Evidence packs, not anecdotes, move core roadmap.
- Review bespoke inventory quarterly; sunset or productise.
