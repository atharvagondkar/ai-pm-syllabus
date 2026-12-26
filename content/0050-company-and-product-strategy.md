---
title: Company and product strategy
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 50
---
# Company and product strategy

> A5. Strategy, business and growth [P0/L2]

## Definition
Company strategy is the set of choices about where to compete, how to win, and what to refuse, made under resource constraints. Product strategy translates it for a product or portfolio: target customer and problem, value proposition, differentiation, sequencing of bets, and the metrics that prove the thesis. Richard Rumelt's kernel — diagnosis, guiding policy, coherent actions — and Roger Martin's choice cascade (winning aspiration, where to play, how to win, capabilities, management systems) are the two most usable frames.

## Intuition
Strategy is what makes prioritisation possible. Without it, every customer request and competitor feature is equally urgent, and the roadmap becomes a negotiated list rather than a bet. A real strategy excludes: segments not served, features not built, geographies deferred. If a strategy document offends nobody and forbids nothing, it is a wish list wearing strategy vocabulary.

## How it works / Formal theory
Rumelt's kernel disciplines the work:

```
Diagnosis:     what is actually going on (market, customer, our position)
Guiding policy: the approach chosen to deal with the diagnosis
Coherent actions: resourced steps that reinforce each other
Test: if actions do not follow from policy, or policy from diagnosis,
      it is not strategy yet
```

Martin's cascade forces consistency between where-to-play (segments, geographies, channels) and how-to-win (cost, differentiation, network effects, service). Product strategy adds a time dimension: sequence bets so early wins fund or de-risk later ones, and state the assumptions whose failure would invalidate the thesis, with signals to watch. Good strategy also names the trade-off explicitly — serving enterprise compliance depth means slower consumer feature velocity — because unacknowledged trade-offs get relitigated at every roadmap review. Strategy is revised on evidence cadence (quarterly signals, annual reset), not rewritten whenever a competitor ships.

## Diagram

```text
        [Where to play: segment/market]
            |
            v
        [How to win: advantage]
            |
            v
        [Capabilities + systems needed]
            |
            v
        [Roadmap bets aligned]
            |
            v
        [Metrics prove / refute thesis]
```

## Worked example
Hypothetical: a payments company diagnoses that mid-market merchants churn over reconciliation pain, not checkout conversion, where it already matches rivals. Guiding policy: win on finance-operations depth for merchants doing $1–50M volume, refusing enterprise customisation and consumer wallets. Coherent actions: automated reconciliation, accounting integrations, a finance-ops support pod, pricing tied to reconciled volume. Metric thesis: churn falls from 2.1% to 1.4% monthly within a year and expansion revenue rises. When a large prospect demands bespoke enterprise features, the strategy supplies the no — and the reason — in one sentence.

## Comparisons & trade-offs
| Frame | Strength | Weakness |
|---|---|---|
| Rumelt kernel | Diagnosis discipline, coherence test | Less guidance on market choice |
| Martin choice cascade | Where/how consistency | Can become workshop theatre |
| Vision/mission statements | Motivation, hiring signal | No choices, no exclusions |
| OKRs alone | Measurable goals | Goals without a theory of winning |
| Roadmap as strategy | Concrete, visible | Sequence without rationale |
| Blue Ocean canvas | Differentiation visualisation | Weak on capabilities and cost |

## Failure modes & traps
- Strategy as ambition: "be the leading platform" with no diagnosis or exclusions.
- Copying a competitor's roadmap, which guarantees arriving second at their chosen game.
- Incoherent actions: premium positioning funded like a cost-leadership play.
- Strategy written once and never connected to roadmap, hiring, or budget decisions.
- Confusing a goal (grow 30%) with a strategy (the choices that make growth plausible).
- Refusing to revise when diagnosis evidence changes, defending sunk cost as conviction.

## Interview follow-ups
**Q1. How do you build product strategy for a new area?** Diagnose customer pain and market structure, choose where to play and how to win, sequence bets, state assumptions and kill signals.
**Q2. Strategy versus roadmap?** Strategy is choices and rationale; roadmap is the sequenced expression of those choices over time.
**Q3. Leadership wants to serve every segment. Response?** Price the dilution: show capacity maths and what quality or speed each segment loses; force an explicit ranking.
**Q4. How do you know strategy is working?** Leading signals tied to the thesis — win rate in target segment, churn cause mix — not only lagging revenue.
**Q5. When do you change strategy?** When diagnosis facts change materially, not when execution gets hard; distinguish thesis failure from execution failure.

## Signals & measurement
Test strategy against allocation: percentage of roadmap capacity serving each strategic bet, hiring aligned to required capabilities, and deals declined for fit. A strategy that never causes a no is not operating. Review assumption signals quarterly — segment win rates, churn causes, competitor moves — and distinguish thesis failure from execution failure before revising direction.

## PM practice notes
Write strategy in a short document the team can actually cite in prioritisation arguments; if nobody quotes it, it is decoration. Link every roadmap item to a strategic bet or label it maintenance, and review the ratio quarterly — drift toward unlabelled work is the earliest sign strategy is decaying. Communicate exclusions as proudly as inclusions, especially to sales, who need the no with its reason before they are in front of a customer. Revisit assumptions on a fixed cadence with fresh customer and market evidence, and record what changed and why, so revisions look like learning rather than whiplash.

## Cheat sheet
- Rumelt: diagnosis, guiding policy, coherent actions.
- Martin: where to play and how to win must be consistent.
- Strategy excludes; a document forbidding nothing is a wish list.
- State assumptions and the signals that would invalidate them.
- Roadmap expresses strategy; it is not a substitute for it.
