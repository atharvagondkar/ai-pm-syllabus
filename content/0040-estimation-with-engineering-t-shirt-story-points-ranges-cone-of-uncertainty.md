---
title: estimation with engineering (t-shirt, story points, ranges, cone of uncertainty)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 40
---
# estimation with engineering (t-shirt, story points, ranges, cone of uncertainty)

## Definition
Estimation with engineering is forecasting effort and duration under uncertainty. T-shirt sizes (XS–XL) give coarse relative buckets for roadmap horizons. Story points estimate relative complexity, effort, and risk against a reference story, using a non-linear scale such as Fibonacci (1, 2, 3, 5, 8, 13). Ranges express forecasts as intervals with confidence, for example "6–10 weeks, 80% confident". The cone of uncertainty (Boehm, later McConnell) shows estimate error shrinking as a project is defined: roughly 0.25x–4x at initial concept, narrowing toward 0.9x–1.1x near completion.

## Intuition
Early estimates are not imprecise because engineers are lazy; the work itself is undefined — integrations unknown, edge cases undiscovered, approvals unscoped. Demanding a single date early forces false precision, and the organisation then plans launches, contracts, and marketing around a number nobody believed. Honest ranges let stakeholders choose how much certainty to buy with discovery work.

## How it works / Formal theory
Three-point (PERT) estimation combines optimistic (O), most likely (M), and pessimistic (P) values:

```
Expected = (O + 4M + P) / 6
Std dev  ≈ (P - O) / 6
Example: O=4, M=7, P=16 weeks -> (4+28+16)/6 = 8 weeks, sd = 2 weeks
```

Reference-class forecasting (Kahneman) corrects optimism bias: instead of estimating this migration from its insides, ask how long the last five similar migrations actually took. Monte Carlo simulation over throughput history turns "when will 40 items finish?" into a probability distribution. Story points work only with stable team composition and consistent sizing; converting points to hours destroys the relativity that made them safe. Estimation techniques include planning poker (independent votes, discuss outliers), affinity grouping for large backlogs, and splitting any item larger than about a third of a Sprint, because big items dominate forecast variance.

PM duties: supply the "why" and acceptance scope so engineers estimate the same thing, record assumptions beside the estimate, and re-estimate when scope or dependencies change rather than defending the first number.

## Diagram

```text
        [Slice work smaller]
            |
            v
        [T-shirt / points / ranges]
            |
            v
        [PERT: O, M, P estimate]
            |
            v
        [Cone narrows over time]
            |
            v
        [Commit with buffer + scope flex]
```

## Worked example
Hypothetical: a card-tokenisation migration is T-shirt L at roadmap stage. Reference class: three past migrations took 9, 13, and 17 weeks. Three-point estimate from engineers: O=8, M=12, P=20, giving (8+48+20)/6 ≈ 12.7 weeks, sd 2. The PM communicates "about 13 weeks, plausibly 11–17", and schedules the scheme certification slot with a fallback date. After a two-week spike proves the vault API, P drops to 15 and the range tightens — discovery bought certainty cheaper than padding would have.

## Comparisons & trade-offs
| Method | Horizon | Output | Weakness |
|---|---|---|---|
| T-shirt | Quarters | Relative bucket | Too coarse for dates |
| Story points | Sprints | Velocity forecast | Inflates under pressure |
| Three-point/PERT | Project | Expected value + spread | Needs honest pessimistic case |
| Reference class | Any | Outside-view distribution | Needs comparable history |
| Monte Carlo throughput | Backlog | Probability by date | Assumes item mix stays similar |
| Single date | — | False certainty | Hides all risk in one number |

## Failure modes & traps
- Anchoring: a senior voice says "two weeks" first and every later estimate orbits it; poker exists to prevent this.
- Estimating only coding, forgetting review, QA, security sign-off, data migration, and app-store review.
- Hofstadter effects on integrations: third-party sandboxes, certificates, and compliance queues dominate elapsed time.
- Using estimates as performance targets, which teaches padding and destroys the signal.
- Never comparing estimate to actual, so calibration never improves.

## Interview follow-ups
**Q1. An executive demands one date for a six-month programme. What do you give?** A date with its confidence and the scope-flex alternative: "80% confident by 1 November at full scope; 95% if reporting moves to phase two."
**Q2. Why not estimate in hours?** Hours invite individual comparison and ignore interruption; relative sizing plus throughput forecasts the team system.
**Q3. Estimates keep doubling. Fix?** Reference-class data, smaller items, explicit dependency and approval time, and calibration reviews after delivery.
**Q4. When is a spike worth it?** When uncertainty is reducible and the decision it informs is expensive — a one-week prototype to collapse a 4x cone.
**Q5. How do you estimate AI features?** Wider ranges: data quality, evaluation design, and model behaviour add variance; estimate the evaluation harness as its own item.

## PM practice notes
Keep an estimation log: item, estimate, assumptions, actual, and reason for variance. Within a quarter it reveals systematic patterns — approvals always add two weeks, data work is underestimated by half, vendor sandboxes are never ready — that no generic buffer captures. Communicate estimates in the unit the audience decides in: executives need dates with confidence, engineers need scope boundaries, finance needs cost ranges tied to team-months. When scope grows after an estimate, re-estimate visibly and show the delta as a scope decision, not an engineering miss. Finally, separate estimation from commitment in language: "the forecast is 11–15 weeks; we commit to the 1 November slot by cutting reporting" preserves both honesty and decisiveness.

## Cheat sheet
- Cone: 0.25x–4x early, narrows with definition; buy certainty with discovery.
- PERT: (O+4M+P)/6, sd ≈ (P−O)/6.
- Points are relative, team-local; never convert to hours or compare teams.
- Split items bigger than ~1/3 Sprint.
- Always state range, confidence, and assumptions together.
