---
title: moats (network effects, data, distribution, switching costs, brand/trust, regulatory, cost)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 54
---
# moats (network effects, data, distribution, switching costs, brand/trust, regulatory, cost)

> A5. Strategy, business and growth [P0/L2]

## Definition
A moat is a durable competitive advantage that lets a business sustain returns above its cost of capital despite rivals trying to copy it — Warren Buffett's term, systematised by Morningstar into intangible assets, switching costs, network effects, cost advantages, and efficient scale. In product terms: network effects, proprietary data, distribution, switching costs, brand and trust, regulatory licences, and structural cost advantage. A feature is not a moat; a moat is why copying the feature does not copy the position.

## Intuition
Ask of any advantage: if a well-funded rival copies our product exactly, what do we still have in two years? Answers that survive — users who would lose their network by leaving, data that improves the product with scale, distribution rivals cannot buy, licences that take years — are moats. Answers that evaporate — a nicer interface, a feature lead of one quarter — are execution, valuable but temporary.

## How it works / Formal theory
Network effects: value per user rises with users, directly (messaging), indirectly (marketplace liquidity), or via data (more transactions, better fraud models). Metcalfe's law overstates; realistic value grows with relevant connections, and negative effects (congestion, spam, fraud) can reverse it.

```
Switching cost test: migration effort + data loss + retraining + risk
                     versus rival's price/performance gain
Data moat test:      does more data measurably improve outcomes, and
                     is the data proprietary and refreshed?
Cost moat test:      unit cost gap at scale that rivals cannot close
                     without matching volume
```

Moats compound or decay. Distribution moats (default placement, partnerships, embedded presence in workflows) often beat product superiority, as platform history shows. Regulatory moats — licences, compliance capability — protect incumbents but also cap their speed. Brand and trust matter most where failure is costly: payments, health, security; trust is built by reliability over years and can be spent in one incident. Efficient scale: markets that naturally support few players because demand is limited relative to fixed costs.

## Diagram

```text
+------------------------+
| Network effects / data |
  +------------------------+
  | Distribution advantage |
    +-----------------+
    | Switching costs |
      +--------------------------+
      | Brand, trust, regulatory |
        +---------------------+
        | Cost structure edge |
        +---------------------+
```

## Worked example
Hypothetical: a B2B payments platform processes for 40,000 merchants. Its fraud model trains on transaction outcomes rivals cannot see, cutting chargebacks 20% below market — a data moat, provided accuracy keeps improving with volume. Merchants' reconciliation history, saved payment tokens, and accounting integrations create switching costs measured in weeks of migration risk. Distribution through accounting-software marketplaces brings merchants at a third of direct acquisition cost. A rival copying the checkout UI gains none of these three, which is the point: the product surface is the least defensible layer.

## Comparisons & trade-offs
| Moat | Strength signal | Decay risk |
|---|---|---|
| Network effects | Retention rises with density | Multi-homing, congestion |
| Proprietary data | Outcome gap widens with scale | Data commoditisation, privacy rules |
| Switching costs | Low churn despite price rises | Migration tools, standards |
| Distribution | CAC far below rivals | Channel owner changes terms |
| Brand/trust | Premium pricing, default choice | One visible failure |
| Regulatory licence | Years to replicate | Rule changes open the market |
| Cost advantage | Margin gap at equal price | Technology resets cost curves |

## Failure modes & traps
- Claiming a data moat when data does not measurably improve outcomes, or rivals can buy equivalent data.
- Network effects asserted for a product where users never interact or benefit from each other's presence.
- Switching costs built on hostage tactics — data export blocked — which invite regulation and resentment.
- Moat talk used to excuse weak product: moats protect good economics, they do not create demand.
- Ignoring multi-homing: if users happily use three rivals, network effects are weaker than claimed.

## Interview follow-ups
**Q1. What is our moat, honestly?** Name the mechanism, evidence (churn, CAC gap, outcome gap), and what would erode it; concede weak layers.
**Q2. How do you build a moat as a PM?** Embed in workflows, accumulate proprietary outcome data, deepen integrations, secure distribution partnerships — roadmap items chosen for compounding.
**Q3. Network effects in payments?** Two-sided acceptance: merchants accept what consumers carry, consumers carry what merchants accept; plus data effects in risk.
**Q4. Can AI features be a moat?** Only via proprietary data, workflow embedding, or distribution; model access alone is rented.
**Q5. When does a moat become a trap?** When protecting it blocks adaptation — licence-dependent models facing rule changes, or switching-cost reliance breeding complacency.

## PM practice notes
Audit moats annually with evidence: churn by cohort and integration depth, acquisition cost by channel versus rivals, outcome metrics versus market, and the copy test applied feature by feature. Allocate roadmap capacity deliberately between winning demand now and compounding advantage later; a portfolio of pure feature parity guarantees margin compression. Watch erosion signals — multi-homing rates, migration-tool adoption, channel term changes — with the same seriousness as growth metrics. Communicate moats to the team so everyday choices, like making export painful or data collection sloppy, are recognised as strategic decisions.

## Cheat sheet
- Moat test: rival copies the product — what remains in two years?
- Types: network, data, switching, distribution, brand/trust, regulatory, cost.
- Data moats need measured outcome improvement from proprietary data.
- Distribution and workflow embedding often beat feature leads.
- Moats decay; audit with churn, CAC, and multi-homing evidence.
