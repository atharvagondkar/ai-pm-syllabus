---
title: AI moats after model commoditisation
group: Latest — Dec 2026 update
order: 318
---
# AI moats after model commoditisation

> L4. AI economics, strategy & governance (2026)

## Definition

As foundation-model capability commoditises — frontier quality available to all via API, prices falling, open-weight models closing gaps — durable AI moats shift to assets models cannot copy: proprietary data and feedback loops, workflow embedding and switching costs, distribution, trust and regulatory position, and unit-cost advantage. An AI moat analysis asks, for each claimed advantage, whether a competitor with the same models and enough capital could replicate it within a year, and what compounds with scale.

## Intuition

If your product is a prompt wrapped around a rented model, your competitor is one weekend and the same API key away. Features demo well and defend badly. What defends is accumulation: outcome-labelled data from real usage, deep integration into how a customer's team actually works, being the default in a channel, licences and audit history that take years, and a cost structure that lets you price profitably where others bleed. Moats are stocks that build over time, not flows you can buy this quarter.

## Diagram

```text
commodity model (anyone can call it)
        +
proprietary data + workflow embedding + distribution + trust
        =
defensible product (moat is around the model, not in it)
```

## How it works / Formal theory

Evaluate five moat sources. (1) Proprietary data/feedback: consented, outcome-labelled, refreshed by usage; value depends on exclusivity, relevance and loop speed, not raw volume. (2) Workflow embedding: integrations, stored state, team habits, approvals and records inside your system; switching means migrating process, not just data. (3) Distribution: default placement, partnerships, marketplace/agent-registry presence, brand search demand. (4) Trust/regulatory: licences, certifications, audit trails, safety record, enterprise procurement approval — slow to earn, slow to lose. (5) Unit-cost edge: routing, caching, small-model specialisation and infrastructure that sustain margin at prices rivals cannot match.

Test each claim:

```
moat_strength ≈ exclusivity x compounding_rate x relevance_to_buying_decision
                / replication_cost_and_time
```

Network effects exist in some AI products (shared templates, community evals, multi-sided agent marketplaces) but are rarer than claimed; data flywheels similarly need proof of measured quality gain per loop. Model access itself is a moat only with exclusive rights or capability leads that persist — historically brief. Strategy follows: invest engineering in data capture, workflow depth and distribution; rent model capability through abstraction layers; price to capture value while funding the compounding assets.

Defensibility also has a time dimension. Ask how the moat behaves under three shocks: the model layer gets ten times cheaper, a platform giant bundles your feature free, and regulation raises compliance bars. Data and workflow moats strengthen under the first, distribution and trust under the second and third; feature and prompt moats die under all three. Capital allocation should follow that stress test. Equally, moats can be bought only slowly: acquiring data assets, licences or distribution takes time and integration care, which is precisely why they defend. PMs should report moat metrics alongside growth — feedback-labelled volume, workflow depth per account, default-channel share, audit pass rate, cost-per-success gap versus market — so strategy reviews see accumulation, not just revenue.

## Worked example

Hypothetical: two AI contract-review startups use identical frontier models. Startup A competes on interface polish; churn is high, pricing pressured. Startup B embeds into law firms' document systems, accumulates 400k outcome-labelled clause decisions under client consent (accepted, edited, rejected with reasons), passes enterprise security reviews, and routes routine clauses to a specialised small model at one-fifth the cost. B's accuracy on firm-specific playbooks measurably improves each quarter, switching would mean losing playbook history and re-auditing a vendor, and B can price 20% below A at better margin (hypothetical). Same models; entirely different defensibility. B's moat is data plus workflow plus trust plus cost — none purchasable off the shelf.

## Comparisons & trade-offs

| Claimed moat | Replication difficulty | Compounds? | Failure mode |
|---|---|---|---|
| Prompt/feature wrapper | Trivial | No | Copied in a release cycle |
| Proprietary outcome data | High if consented/exclusive | Yes, with usage | Consent gaps, stale data |
| Workflow embedding | High | Yes, with depth | Shallow integration, export ease |
| Distribution/default | Medium-high | Yes | Platform bundling |
| Trust/regulatory | High, time-based | Slowly | Single incident can crack it |
| Unit-cost edge | Medium | With scale/optimisation | Rivals optimise too |

## Failure modes & traps

- **Wrapper delusion:** interface and prompts mistaken for defensibility.
- **Data-volume vanity:** terabytes of unlabelled, unconsented, irrelevant data.
- **Flywheel without proof:** loop claimed, quality gain never measured.
- **Model-exclusivity dependence:** moat expiring with the next model release.
- **Distribution rented, not owned:** single channel partner can reprice or compete.
- **Trust as slogan:** no audit, certification or incident record behind the claim.

## Interview follow-ups

**Q1. Models commoditise — where is your moat?** A: Proprietary outcome data, workflow embedding, distribution, trust/regulatory position, unit-cost edge; evidence and compounding rate for each.

**Q2. Is a data flywheel automatically a moat?** A: No — needs exclusivity, consent, outcome labels, measured quality gain and loop speed rivals cannot match.

**Q3. Platform giant bundles your feature free. Response?** A: Deepen workflow/data/trust where bundling is shallow, own a segment, integrate rather than fight on feature parity.

**Q4. How do you measure moat building?** A: Labelled feedback volume, workflow depth per account, default-channel share, audit/certification status, cost-per-success gap.

**Q5. Where invest next engineering rupee?** A: In compounding assets — capture, embedding, distribution — while renting model capability behind abstraction.

## Cheat sheet

- Rented models defend nothing; accumulation defends.
- Five moats: data/feedback, workflow, distribution, trust/regulatory, unit cost.
- Stress-test: 10× cheaper models, free bundling, higher regulation.
- Prove flywheel gain on held-out quality, or it is a slogan.
- Report moat metrics beside growth metrics.
