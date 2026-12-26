---
title: OKRs and goal cascading
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 65
---
# OKRs and goal cascading

> A5. Strategy, business and growth [P0/L2]

## Definition
OKRs — Objectives and Key Results — are a goal-setting system popularised by Intel's Andy Grove and Google: an Objective states a qualitative, inspiring direction; Key Results are three to five measurable outcomes that prove the objective was achieved. Goal cascading aligns team and individual goals to company objectives, ideally through negotiation rather than pure top-down assignment, so alignment and local knowledge both survive.

## Intuition
OKRs exist to solve focus and alignment at scale: everyone can state the few outcomes that matter this quarter and how their work connects. The system's power is subtraction — choosing three objectives means declining thirty other worthy things. When everything is an OKR, the system has failed at its only job.

## How it works / Formal theory
Well-formed OKRs separate outcomes from outputs:

```
Objective: Merchants get paid faster with less effort (qualitative)
KR1: Median settlement time 2 days -> same day for 70% of volume
KR2: Payout-related support tickets down 40%
KR3: Instant-payout adoption 15% -> 45% of active merchants
Scoring: 0.0-1.0 per KR; 0.6-0.7 on stretch goals is healthy
         (Google convention); committed goals should score ~1.0
```

Cascading styles: strict cascade (each level's KRs become the next level's objectives) risks distortion and sandbagging; aligned autonomy sets company objectives and lets teams propose their contributing KRs, reviewed for coverage and overlap. Cadence is typically quarterly for teams under annual company objectives, with mid-quarter check-ins scoring confidence, not just progress. OKRs are deliberately separated from performance reviews in the Google model to preserve stretch honesty; tying bonuses directly to KR scores teaches conservative targets. Initiatives and projects are listed as the means, never as key results — shipping a feature is an output, the metric movement is the result.

## Diagram

```text
[Company objective]
  +-- [Key results (measurable)]
  +-- [Team OKRs cascade]
  +-- [Weekly check-ins + confidence]
  +-- [Grade + learn, not punish]
```

## Worked example
Hypothetical: a company objective is "become the default checkout for mid-market retailers". Product, engineering, and partnerships teams each propose KRs: product owns checkout conversion from 68% to 74% and payment-method coverage; engineering owns p95 latency under 300ms and uptime 99.95%; partnerships owns three platform integrations live with volume thresholds. Mid-quarter, conversion tracks at 71% with confidence falling; the team reallocates from a reporting feature to wallet support, the identified conversion lever. Quarter ends scoring 0.7 overall — a stretch miss that still moved the business materially, reviewed for learning rather than blame.

## Comparisons & trade-offs
| System | Strength | Weakness |
|---|---|---|
| OKRs | Focus, alignment, stretch | Ceremony, sandbagging if tied to pay |
| KPIs/dashboards | Health monitoring | No prioritisation force |
| Balanced scorecard | Multi-perspective completeness | Heavy, slow |
| Annual targets/budgets | Financial planning fit | Too rigid for product learning |
| North-star metric alone | Single focus | Neglects guardrails and inputs |

## Failure modes & traps
- Key results that are tasks ("launch X") rather than measurable outcomes.
- Twelve objectives, guaranteeing diluted effort and meaningless scoring.
- Cascading by dictation, so teams own numbers they never believed.
- OKRs tied directly to bonuses, converting stretch goals into negotiated sandbags.
- Setting quarterly and never checking confidence until the quarter ends.
- Vanity KRs chosen because they will move, not because they matter.

## Interview follow-ups
**Q1. Write an OKR for improving onboarding.** Objective qualitative; KRs on activation rate, time-to-value, and early churn — outcomes, not features shipped.
**Q2. Team scores 0.4 repeatedly. Interpretation?** Either goals are unrealistic, execution is blocked, or measurement is wrong; diagnose before judging people.
**Q3. OKRs versus KPIs?** KPIs monitor health continuously; OKRs choose improvement priorities for a period.
**Q4. How do you cascade without dictating?** Publish company objectives, teams propose contributing KRs, negotiate coverage and ambition.
**Q5. Should OKRs affect performance reviews?** Indirectly as context; direct formula linkage destroys stretch honesty.

## Signals & measurement
Healthy OKR practice shows measurable signals: percentage of KRs that are true outcomes, mid-quarter confidence updates actually happening, score distribution clustering around 0.6–0.8 rather than all 1.0 (sandbagging) or all 0.2 (fantasy), and roadmap items traceable to objectives. Audit quarterly: which objectives changed decisions, which were decoration. Watch for KR gaming — metric definitions quietly shifting, baselines chosen flatteringly. The meta-metric is focus: can every team member name the quarter's top objective and their contribution without looking it up?

## PM practice notes
Draft OKRs with the team, not for them; commitment follows authorship. Limit to three objectives and negotiate what stops to make room, recording the declined work explicitly. Review confidence fortnightly in existing rituals rather than adding meetings. At quarter end, score honestly, write what was learned, and carry forward only objectives still worth their opportunity cost. As PM, guard the outcome-output distinction relentlessly — it is the difference between a goal system and a task list with percentages.

## Scenario drill
Mid-quarter, a key result is clearly unreachable because a dependency slipped. Renegotiate transparently: keep the objective, revise the key result with rationale recorded, or replace it with the best achievable outcome measure. Quietly lowering targets at scoring time teaches sandbagging; explicit mid-course correction, approved by the same forum that set the goal, teaches honest forecasting.

## Cheat sheet
- Objective qualitative; 3–5 key results measurable outcomes.
- Shipping is an output; metric movement is the result.
- Stretch scores of 0.6–0.7 are healthy; committed goals near 1.0.
- Aligned autonomy beats strict cascade dictation.
- Keep OKRs out of direct bonus formulas.
