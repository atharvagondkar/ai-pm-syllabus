---
title: surveys and their limits
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 9
---
# surveys and their limits

> A1. Product fundamentals and discovery [P0/L2]

## Definition

A survey is a standardised questionnaire administered to a sample to estimate how common a behaviour, attitude or characteristic is in a population. Surveys answer "how many / how much" questions that interviews cannot: segment sizes, satisfaction trends, feature-usage prevalence, price sensitivity ranges. Their limits are fundamental: they measure stated responses, not behaviour; they inherit sampling and non-response bias; and small wording changes move results. A survey is a measuring instrument that must be designed, piloted and interpreted with its error bars visible.

Common product surveys include NPS (recommendation intent), CSAT (satisfaction after an interaction), CES (customer effort score), the Sean Ellis PMF question, and in-product micro-surveys triggered after a task.

## Intuition

Interviews are a microscope; surveys are a census form. A census tells you how many households have a car, not why they drive or whether they will buy yours. Asking people to predict their own future behaviour ("would you pay ₹499?") is like asking the weather in their imagination — the answer reflects politeness and optimism, not the purchase they will make when money is real.

## How it works / Formal theory

Design sequence: define the decision and population; write neutral, single-idea questions with balanced scales; order from general to specific; pilot with 5–10 respondents thinking aloud; sample representatively; report margins of error.

```text
Margin of error (95% confidence, p=0.5) ≈ 1.96 x sqrt(0.25 / n)
n=100  -> ±9.8 pts | n=400 -> ±4.9 pts | n=1000 -> ±3.1 pts
NPS = % promoters (9-10) - % detractors (0-6)   [range -100..+100]
```

Question craft rules: no leading adjectives ("our fast new checkout"), no double-barrelled items ("easy and affordable?"), include "don't know / not applicable" where honest, keep scales consistent (5 or 7 points), randomise option order where order bias matters, and ask behaviour recall with bounded windows ("in the last 7 days, how many times…") rather than vague frequency ("often"). Response rates for email surveys commonly run 5–20%; in-product intercepts do better but oversample engaged users. Non-response bias means the angry and the delighted reply more than the indifferent middle — exactly the group whose churn you most need to understand.

Analysis discipline: segment before concluding, show n and confidence intervals, distrust differences smaller than the margin of error, and never compare NPS across industries or survey modes as if it were a physical constant.

## Diagram

```text
        [Define population + question]
            |
            v
        [Sample (watch bias)]
            |
            v
        [Field survey, track n]
            |
            v
        [CI + segment cuts]
            |
            v
        [Decision within margin of error]
```

## Worked example

Hypothetical: a team surveys 2,000 users about a proposed premium tier at ₹299/month; 640 respond (32%), and 41% say they would "definitely or probably" pay. Naive maths projects 820 subscribers per 2,000 users. The PM discounts stated intent heavily — research on purchase-intent translation suggests only a fraction of "probably" converts — and instead runs a fake-door test: 5,000 users see the premium page, 310 click "upgrade" (6.2%), and of those offered a real checkout in a follow-up pilot, 38% complete payment (all hypothetical). Realistic conversion is nearer 2–3%, an order of magnitude below the survey headline. The survey was still useful: it ranked which premium features mattered (priority support first, reports last), a relative judgement surveys handle better than absolute demand prediction.

## Comparisons & trade-offs

| Instrument | Measures | Strength | Limit |
|---|---|---|---|
| NPS | Recommendation intent | Trend, benchmarking within own product | Weak diagnosis; gameable timing |
| CSAT | Satisfaction with an interaction | Fast, actionable per touchpoint | Only respondents, momentary mood |
| CES | Effort to complete a task | Predicts loyalty in service contexts | Narrow, single-episode |
| Ellis PMF question | Disappointment if product vanished | Segment-level fit signal | Needs active-user sample |
| MaxDiff / conjoint | Relative feature/price trade-offs | Forces prioritisation | Complex, hypothetical choices |
| Behavioural analytics | Actual actions | Ground truth at scale | No reasons or attitudes |

Trade-off: longer surveys get richer data and worse completion; every extra question taxes data quality. Five good questions answered by the right 400 people beat forty answered by 60 fans.

## Failure modes & traps

- Stated-preference trap: treating "would you use/pay" answers as demand forecasts.
- Leading wording and loaded scales that manufacture agreement.
- Sampling only happy, active users, then generalising to the market.
- Tiny samples with big claims: n=38, "62% of users want…" with a ±16-point margin.
- Surveying instead of deciding: repeated polls while a testable prototype would settle it in a week.
- Incentive distortion: rewards that attract professional respondents or rushed, straight-lined answers; include attention checks.
- NPS theatre: begging for 10s, surveying after delightful moments only, tying bonuses to the score — Goodhart's law in action.

## Interview follow-ups

**Q1: When do you use a survey vs interviews?** A: Interviews to discover jobs, language and hypotheses; surveys to size how common they are and track trends. Sequence matters: qualitative first, then quantify.

**Q2: NPS dropped 6 points. What do you do?** A: Check sample composition and n first — is the drop beyond margin of error? Then segment by cohort, plan and recent changes, read verbatims, and correlate with behaviour (churn, tickets) before launching fixes.

**Q3: How do you estimate willingness to pay?** A: Surveys (Van Westendorp, Gabor-Granger) give ranges and relative sensitivity; real price tests and win/loss data give truth. Never price solely on stated intent.

**Q4: Response rate is 4%. Usable?** A: Possibly for directional signals if respondents resemble the population on known variables; weight or segment, disclose the bias, and avoid absolute claims.

**Q5: How do you write a non-leading question?** A: Neutral wording, balanced scale with equal positive/negative options, one idea per question, behavioural recall windows, and a pilot where respondents paraphrase what they think I asked.

## Cheat sheet

- Surveys estimate prevalence; they do not prove demand or explain why.
- MoE ≈ 1.96·√(0.25/n): n=400 → ±4.9 points.
- Discount stated purchase intent heavily; validate with behaviour.
- Segment, show n, respect error bars, beware non-response bias.
