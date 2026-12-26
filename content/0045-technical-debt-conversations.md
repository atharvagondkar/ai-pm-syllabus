---
title: technical debt conversations
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 45
---
# technical debt conversations

> A4. Execution and delivery [P0/L2]

## Definition
Technical debt is the implied future cost of choosing an expedient implementation over a better one. In Ward Cunningham's metaphor, like financial debt it carries interest: extra effort on every subsequent change in that area. Forms include code, architecture, test, documentation, dependency, and data debt. The technical-debt conversation is the PM–engineering negotiation over how much capacity repays interest-bearing areas versus building features.

## Intuition
Debt is not a synonym for bad code. Deliberate debt — hardcoding one partner integration to hit a launch window, with a repayment ticket — can be excellent business. The danger is invisible debt: interest paid silently as slower delivery, more incidents, and engineers routing around fragile modules, while roadmaps assume velocity that no longer exists. The PM's contribution is making interest visible in business terms executives and stakeholders can weigh.

## How it works / Formal theory
Quantify where possible:

```
Interest per quarter ≈ extra engineer-days on changes touching the area
                     + incident cost attributable to the area
                     + onboarding cost of working in it
Payback: refactor 6 engineer-weeks vs interest 2 days/week team-wide
         (~4 engineer-weeks/quarter) -> pays back in ~1.5 quarters
```

Fowler's quadrant separates deliberate/inadvertent and prudent/reckless; only prudent-deliberate debt is strategy. Mechanisms: a debt register (area, symptom, interest estimate, repayment cost), a standing engineering-health allocation commonly 15–25% of capacity tuned by incident and lead-time data, the boy-scout rule for touched code, and strangler-fig migration for large replacements. Leading indicators include change lead time by module, defect density, build and test duration, and areas only one senior engineer dares modify. Deliberate debt gets a repayment trigger — a date, a scale threshold, or the second partner integration, whichever arrives first.

## Diagram

```text
        [Debt slows change / risk?]
            |
            v
        [Quantify interest per quarter]
            |
            v
        [Pay down vs feature value]
            |
            v
        < Budget % capacity >
            |
            v
        [Re-measure velocity/defects]
```

## Worked example
Hypothetical: a billing module hardcodes pricing rules per merchant. Each pricing change takes five days including manual regression; four changes are planned this year, totalling twenty days plus incident risk. Extracting a rules engine costs fifteen engineer-days and cuts each change to one day. Interest saved is about sixteen days in year one, so payback arrives within two changes — before counting pricing experiments the team currently cannot run at all. Framed this way the refactor wins roadmap space on business merit rather than engineering preference.

## Comparisons & trade-offs
| Strategy | When it wins | Risk |
|---|---|---|
| Standing 15–25% allocation | Steady interest reduction | Becomes unaccountable slack |
| Big-bang rewrite | Architecture truly blocking | Months without user value |
| Strangler-fig migration | Large, risky replacement | Long dual-running period |
| Register plus triggers | Deliberate borrowing | Register rots without review |
| Ignore until incident | Short-lived product | Interest compounds invisibly |
| Boy-scout rule | Cheap and continuous | Insufficient for structural debt |

## Failure modes & traps
- Labelling every engineering preference as debt; demand the interest calculation.
- Refusing all repayment until velocity collapses, then funding a panic rewrite.
- Rewrites justified by aesthetics with no measured interest, shipping the same features later.
- A debt register with no owners or review cadence — a museum of complaints.
- Borrowing without recording it, so the repayment trigger never fires.

## Interview follow-ups
**Q1. How much capacity for debt?** Start near 20%, tune by incident rate, lead-time trend, and error budget; state and defend the number with data.
**Q2. Engineering wants a three-month rewrite?** Ask for interest quantification and an incremental alternative; usually negotiate strangler-fig milestones.
**Q3. When is borrowing right?** A time-sensitive window or uncertain feature survival, with a recorded repayment trigger.
**Q4. Explaining debt to executives?** In delivery terms: pricing changes take five days instead of one, and four are planned.
**Q5. AI-generated code and debt?** Faster production can accumulate debt faster; tests, review, and ownership matter more, not less.

## Signals & measurement
Track debt interest with proxies the whole team can see: lead time for changes in the worst modules, defect escape rate by area, build and test duration, onboarding time to first merged change, and the share of incidents whose postmortem cites fragility or missing tests. Plot these quarterly beside feature throughput; the correlation usually persuades better than any single estimate. Set explicit thresholds that trigger repayment investment — for example, a module whose change lead time doubles the codebase median, or test suite duration past fifteen minutes — so the conversation starts from agreed signals rather than competing anecdotes in planning week.

## PM practice notes
Score debt items in the same backlog as features, with interest estimates as the value input, so trade-offs are explicit rather than theological. Review the register monthly with tech leads: new debt taken, interest observed, repayments completed. Protect repayment time in Sprint planning as firmly as feature commitments, or it always loses to the urgent. Report interest reduction as a product outcome — lead time in a module halving is visible progress. Over quarters the payoff executives feel is forecast reliability: teams with managed debt predict delivery better.

## Scenario drill
Engineering requests a month to rebuild a fragile reporting module. Ask for interest evidence — change lead time, incident share, blocked requests — and an incremental plan with a usable milestone at two weeks. Funded on evidence, the work stops being a faith argument.

## Cheat sheet
- Debt = principal (fix cost) + interest (ongoing drag); manage the interest.
- Prudent, deliberate debt with a repayment trigger is legitimate strategy.
- Quantify extra days per change, incidents, and blocked experiments.
- Standing allocation 15–25%, tuned by reliability and lead-time data.
- Prefer incremental strangler-fig over big-bang rewrites.
