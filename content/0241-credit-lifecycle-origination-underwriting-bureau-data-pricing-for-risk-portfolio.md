---
title: credit lifecycle (origination, underwriting, bureau data, pricing for risk, portfolio monitoring, collections)
group: TRACK D — Fintech Domain and Regional Depth
order: 241
---
# credit lifecycle (origination, underwriting, bureau data, pricing for risk, portfolio monitoring, collections)

## Definition

The credit lifecycle is the end-to-end management of lending: origination (application and identity verification), underwriting (assessing creditworthiness and setting limit and price), bureau data usage (credit history from reporting agencies), pricing for risk (charging rates that cover expected loss and costs per risk segment), portfolio monitoring (watching performance, early-warning signals, limit management), and collections (recovering arrears through reminders, restructuring, and ultimately write-off). Each stage feeds the next: underwriting quality determines collections workload, and collections outcomes recalibrate underwriting.

## Intuition

Lending is selling money today for a promise tomorrow, and profit lives in the gap between price charged and losses realised. Every applicant approved is a small bet; the portfolio is thousands of bets whose collective behaviour is predictable even when individuals are not. The craft is segmentation — telling apart applicants who look similar but default at different rates — and lifecycle discipline: cheap, respectful early collections recover more than aggressive late collections, and a limit increase to a proven borrower is usually safer than a new acquisition.

## Diagram

```text
Origination -> underwriting (bureau + cash-flow) -> risk-based price
  -> portfolio monitoring -> collections; EL = PD x LGD x EAD
```

## How it works / Formal theory

Underwriting combines bureau scores, verified income and affordability checks, internal data (existing relationship behaviour), and policy rules (minimum income, maximum debt-service ratio, fraud checks). Expected loss decomposes as:

```
Expected loss = PD x LGD x EAD
  PD  = probability of default over horizon
  LGD = loss given default (after recoveries/collateral)
  EAD = exposure at default (balance/limit drawn)
Risk-based price = funding cost + operating cost + expected loss + capital charge + margin
```

Bureau data contributes repayment history, utilisation, enquiries, and delinquencies across lenders; thin-file applicants need alternative data (rent, utilities, cash-flow/bank-transaction analysis) handled with fairness care. Portfolio monitoring tracks vintage curves (delinquency by origination cohort), roll rates between delinquency buckets (current → 30 → 60 → 90+ days past due), and utilisation spikes as early warnings. Collections escalates from automated reminders and payment links, through agent contact and hardship arrangements, to settlement, legal action, and write-off with bureau reporting — under consumer-protection rules governing contact frequency, hardship, and disclosure. Adverse-action requirements in many regimes oblige lenders to give specific reasons for decline, constraining black-box models.

## Worked example

Hypothetical: a lender offers personal loans averaging $10,000. Segment A (strong bureau, stable income) has PD 1.5%, LGD 60%: expected loss $90 per loan. Segment B (thin file, higher utilisation) has PD 6%, LGD 65%: expected loss $390. With funding at 5%, operating cost 2%, and capital/margin 3% of balance, break-even pricing is roughly 10.9% for A and 13.9% for B before fees — so a single 12% price overcharges A (who leaves for competitors) and undercharges B (who stays), the classic adverse-selection trap. Risk-based pricing, smaller initial limits for B with graduation on performance, and affordability caps keep both segments viable.

Data strategy increasingly differentiates lenders within this lifecycle. Bureau data remains foundational, but consented bank-transaction data reveals income stability, existing commitments, and spending shocks that bureau files miss; employer and payroll data can verify income directly; and internal behavioural data from deposit or payments relationships predicts stress early. Each new data source must pass three tests: predictive lift on out-of-sample vintages, fairness across protected groups, and explainability sufficient for adverse-action reasons. Lenders should also plan for bureau reporting of their own lending — reporting complete, accurate tradelines improves the ecosystem data everyone underwrites on and is often a regulatory or bureau-membership expectation, not an optional courtesy.

## Comparisons & trade-offs

| Stage | Key decision | Data used | Failure if weak |
|---|---|---|---|
| Origination | Who may apply, friction level | Identity, fraud signals | Fraud, synthetic identities |
| Underwriting | Approve/decline, limit | Bureau, income, cash flow | Adverse selection, losses |
| Pricing | Rate/fees per segment | PD/LGD/EAD, funding cost | Good borrowers leave, bad stay |
| Monitoring | Limit changes, early intervention | Vintage, roll rates, utilisation | Surprise delinquency waves |
| Collections | Contact strategy, hardship offers | Arrears age, responsiveness | Low recovery, complaints, harm |

## Failure modes & traps

- Approving on bureau score alone without affordability assessment; borrowers can be score-good and cash-flow-fragile.
- Growth targets loosening cut-offs, with losses arriving 6-12 months later under a different team's watch.
- Vintage blindness: portfolio averages look fine while recent cohorts deteriorate.
- Collections aggression that breaches conduct rules and destroys recovery from borrowers who would pay with a plan.
- Alternative data that proxies for protected characteristics, creating fair-lending exposure.
- Limit increases granted on utilisation alone, feeding borrowers sliding toward default.

## Interview follow-ups

**Q: How do you price a loan for a new segment with no loss history?**
A: Start from bureau/PD proxies and comparable segments, price expected loss conservatively, cap initial limits, and treat early vintages as priced experiments with tight monitoring and pre-set cut-off review triggers.

**Q: What early-warning metrics matter in portfolio monitoring?**
A: First-payment default, roll rates, vintage delinquency at equal months-on-book, utilisation jumps, and minimum-payment behaviour — all leading indicators versus charge-off lag.

**Q: Thin-file applicants: approve or decline?**
A: Use cash-flow and alternative data with fairness testing, start with small limits and secured/starter products, and graduate on observed performance rather than demanding history they cannot have.

**Q: How do collections strategy and brand interact?**
A: Early, respectful, digital-first contact with hardship options recovers more and preserves the relationship; conduct breaches create regulatory and reputational cost exceeding recovery gains.

## Cheat sheet

- Lifecycle: origination → underwriting → pricing → monitoring → collections → write-off.
- Expected loss = PD x LGD x EAD; price = funding + opex + expected loss + capital + margin.
- Single pricing causes adverse selection; segment by risk, graduate limits on performance.
- Watch vintages and roll rates, not just portfolio averages.
- Affordability and adverse-action reasons constrain model design.
- Early humane collections recover more than late aggression.
