---
title: partnerships and ecosystem strategy (schemes, issuers, processors, platforms)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 63
---
# partnerships and ecosystem strategy (schemes, issuers, processors, platforms)

> A5. Strategy, business and growth [P0/L2]

## Definition
Partnerships and ecosystem strategy concern building value through other firms' distribution, infrastructure, licences, and customer relationships rather than owning every layer. In payments the ecosystem is explicit: card schemes set rules and interchange, issuing banks provide cards and credit, acquirers and processors move transactions, gateways and platforms embed acceptance, and software providers own merchant workflow. Each participant captures a slice of economics and controls a gate others must pass.

## Intuition
No payments product is standalone; it is a negotiated position inside a chain of regulated, incentivised actors. Strategy means choosing which layers to own, which to rent, and how to remain valuable to partners who could bypass you. The same logic generalises: app stores, cloud marketplaces, accounting platforms, and identity providers are all ecosystem gates with rules, fees, and shifting power.

## How it works / Formal theory
Map the value chain and each actor's incentives:

```
Consumer <- issuer (credit, rewards, interchange income)
Scheme (rules, brand, network fees) connects issuers and acquirers
Merchant <- acquirer/processor (acceptance, risk, settlement)
Platform/software (workflow, distribution, data) embeds payments
Economics per $100 transaction (illustrative): interchange ~$1.80 to issuer,
scheme fees ~$0.20, acquirer margin ~$0.30-0.80, software take varies
```

Partnership types: distribution (reseller, marketplace listing, embedded offering), infrastructure (processing, issuing-as-a-service, banking-as-a-service), capability (fraud, identity, compliance tooling), and co-marketing. Evaluate partners on reach, integration depth, economics, exclusivity, data sharing, roadmap alignment, and exit cost. Power dynamics matter: partners who own the customer relationship can compress your margin over time, so differentiation must live in workflow, data, or risk capability they cannot trivially replicate. Contracts should cover service levels, liability for fraud and chargebacks, data ownership, termination assistance, and change-of-control — the clauses that matter when things go wrong.

## Diagram

```text
[Scheme: rules + interchange]
  +-- [Issuer: cards + credit]
  +-- [Acquirer/processor: acceptance]
  +-- [Platform/gateway: embedding]
  +-- [Merchant workflow + economics]
```

## Worked example
Hypothetical: vertical software for veterinary clinics embeds payments through a processor partner rather than becoming an acquirer. The partner handles underwriting, PCI scope, and settlement; the software earns a revenue share of 40 basis points on volume and owns the clinic workflow. Clinics processing $60,000 monthly generate $240 monthly share per clinic, exceeding the $180 subscription. Two years in, the partner launches its own clinic software; because contracts secured data portability and twelve months' termination assistance, the company migrates volume to a second processor without clinic disruption. The partnership created the business; the exit clauses protected it.

## Comparisons & trade-offs
| Posture | Control/margin | Cost/risk |
|---|---|---|
| Own the layer (licence, infra) | Highest margin and control | Capital, compliance, years |
| Partner for infrastructure | Fast, focused | Margin share, dependence |
| Distribution partnership | Borrowed reach | Partner owns customer |
| Marketplace listing | Discovery, trust | Fees, ranking dependence |
| Strategic alliance/co-build | Deep integration | Slow, exclusivity constraints |
| Multi-partner redundancy | Negotiating power, resilience | Integration overhead |

## Failure modes & traps
- Single-partner dependence with no portability, discovered when terms change or the partner competes.
- Partnerships signed for logo value with no integration depth, producing press releases and no volume.
- Economics modelled on gross flows while liability for fraud, chargebacks, or compliance sits unpriced.
- Exclusivity granted cheaply, foreclosing better partners for years.
- Ignoring the partner's incentives: if your growth cannibalises their core product, support will quietly fade.

## Interview follow-ups
**Q1. Build, buy, or partner for payments capability?** Partner for regulated infrastructure unless volume and differentiation justify licences; own workflow and customer relationship.
**Q2. How do you choose an ecosystem partner?** Reach, integration depth, economics, alignment, data and exit terms — weighted by dependence created.
**Q3. Partner starts competing with you. Response?** Invoke portability and notice clauses, migrate volume, and accelerate differentiation they cannot copy.
**Q4. Who holds power in card payments?** Schemes set rules, issuers own cardholders, platforms increasingly own merchant workflow; processors compete on margin.
**Q5. When is exclusivity worth granting?** Only for committed volume, marketing investment, or economics that compensate foreclosed options, with performance clauses.

## Signals & measurement
Track partnership health like a product: volume and revenue per partner, attach rate in the partner's customer base, integration uptime and incident share, support tickets attributable to the seam between products, and concentration risk — the percentage of revenue flowing through the largest partner. A partner exceeding roughly a third of revenue deserves a redundancy plan regardless of relationship warmth. Review contracts annually against actual economics, because revenue shares negotiated at low volume often misprice success. Leading indicators of partner drift include slower roadmap responses, hiring in your category, and changed data-sharing behaviour; each warrants a quiet contingency review.

## PM practice notes
Staff partnerships as product work: joint roadmap, shared metrics, named owners on both sides, and integration quality treated as your own user experience, because customers will blame you for partner failures. Negotiate exit and data terms while relations are warm; they are nearly impossible to improve later. Build multi-partner capability where dependence is existential, even at integration cost. Finally, keep a clear account of what you uniquely contribute to each partner — distribution, workflow, data, risk skill — and invest there, since ecosystem position is rented with continuing value, never owned outright.

## Cheat sheet
- Map the value chain: who owns customer, licence, risk, economics.
- Partner for regulated infrastructure; own workflow and relationship.
- Contracts: liability, data ownership, portability, termination help.
- Concentration above ~1/3 of revenue needs a redundancy plan.
- Ecosystem position is rented with continuing value.
