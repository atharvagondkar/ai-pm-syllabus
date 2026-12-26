---
title: portfolio management
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 66
---
# portfolio management

> A5. Strategy, business and growth [P0/L2]

## Definition
Portfolio management is allocating finite resources — engineering capacity, capital, leadership attention — across a set of products, initiatives, and bets at different stages and risk levels, to maximise total value rather than each project's local case. It spans new bets, growth products, mature cash generators, and declining assets needing harvest or exit. Frameworks include horizon models (McKinsey's three horizons), BCG growth-share matrix, and stage-gate funding.

## Intuition
Every individual project can argue its case; the portfolio question is comparative — is this the best use of the next team-quarter across all options, including doing more of what already works? Without portfolio discipline, resources spread by political weight and historical entitlement, starving both the core that funds the company and the bets that replace it.

## How it works / Formal theory
Three horizons allocation, a common starting heuristic:

```
Horizon 1 (core, defend/extend):        ~70% of resources
Horizon 2 (emerging, scaling):          ~20%
Horizon 3 (options, experiments):       ~10%
Adjust by industry clock speed and core health; review quarterly
Stage-gate: fund bets in tranches against evidence milestones;
            kill or pivot when milestones miss, recycle resources
```

Evaluation criteria per initiative: expected value (impact x probability), strategic fit, time to value, reversibility, resource contention on scarce skills, and correlation of risks across bets. BCG's matrix (market growth versus relative share: stars, cash cows, question marks, dogs) is crude but forces the harvest/exit conversation organisations avoid. Real-options thinking values small experiments that buy information before large commitments. Portfolio reviews compare forecast versus actual for past allocations, calibrating optimism. The scarcest resource is often not money but specific teams — platform, data, compliance — whose queues determine real sequencing.

## Diagram

```text
[Portfolio of bets]
  +-- [Core / growth / explore mix]
  +-- [Resource allocation by stage]
  +-- [Kill / scale stage gates]
  +-- [Rebalance quarterly]
```

## Worked example
Hypothetical: a fintech with a mature payments core (H1), a growing lending product (H2), and experiments in embedded insurance (H3) finds engineering split 45/35/20 because lending and insurance argue loudest. Core reliability and conversion work is starved; churn ticks up. Portfolio review rebalances toward 65/25/10, gates insurance funding on a partner-signed pilot milestone, and explicitly harvests a legacy reporting product, freeing a team. Two quarters later core conversion recovers, lending still grows on focused scope, and insurance either earns its next tranche or releases resources — each decision comparative, none by entitlement.

## Comparisons & trade-offs
| Framework | Strength | Weakness |
|---|---|---|
| Three horizons | Balances present and future | Percentages become ritual |
| BCG matrix | Forces harvest/exit choices | Share/growth too crude |
| Stage-gate funding | Evidence-based commitment | Bureaucracy if gates multiply |
| Expected-value ranking | Comparable across bets | Probability estimates gamed |
| Real options | Values learning cheaply | Hard to quantify for finance |
| Annual budgeting | Predictability | Locks in stale assumptions |

## Failure modes & traps
- Peanut-buttering resources thinly across everything, finishing nothing decisive.
- Zombie projects: too small to matter, too political to kill, consuming scarce specialists.
- Horizon 3 theatre — innovation labs disconnected from core distribution and customers.
- Evaluating bets in isolation without correlation: three bets all failing on the same regulatory outcome.
- Never harvesting mature products, whose maintenance quietly eats the future's budget.

## Interview follow-ups
**Q1. How do you allocate between core and new bets?** Start from horizon heuristics, adjust by core health and market clock speed, review evidence quarterly.
**Q2. When do you kill a product?** When expected value of continued investment trails alternatives, milestones miss repeatedly, or strategic fit has gone.
**Q3. Two teams want the same scarce specialists. Resolution?** Portfolio comparison of value, timing, and reversibility, decided at the level owning both.
**Q4. How do you prevent sandbagged business cases?** Stage-gate tranches, forecast-versus-actual reviews, and reference-class estimates.
**Q5. Portfolio view for a single product team?** Same logic smaller: core quality, growth features, experiments, debt — explicit percentages, reviewed.

## Signals & measurement
Portfolio health signals: resource split versus intended horizons, percentage of initiatives with current evidence milestones, kill/pivot rate (zero kills means gates are decorative), forecast accuracy of past business cases, and queue time for scarce specialist teams. Track value concentration — how much growth comes from the top two bets — and risk correlation across the portfolio. Review cadence quarterly with authority to move real resources; a portfolio review that cannot reallocate is a status meeting. Publish allocation decisions and rationale so teams understand comparative logic rather than suspecting politics.

## PM practice notes
Bring portfolio thinking to your own roadmap even without formal authority: label work by horizon, state percentages, and force comparative arguments. Prepare kill criteria when funding starts, while objectivity is cheap. Protect core health metrics in every allocation debate, since the core funds all horizons. Document decisions and revisit forecasts; calibration over time is the portfolio manager's real edge. Finally, communicate exits and harvests with respect for teams involved — how endings are handled determines whether people volunteer for the next uncertain bet.

## Scenario drill
A mature product requests a full team for maintenance features while a growth bet starves. Compare marginal returns explicitly: churn prevented and revenue protected in the core versus expected value of the bet, with confidence stated. Portfolio language makes the trade decidable instead of political.

## Cheat sheet
- Portfolio question is comparative: best use of the next team-quarter.
- Horizons heuristic: roughly 70/20/10 core/emerging/options.
- Stage-gate funding against evidence; kill and recycle.
- Watch scarce-skill queues and correlated risks.
- Zero kills means gates are decoration.
