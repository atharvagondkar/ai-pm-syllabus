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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="surveys and their limits diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Question</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">design</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Sample</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">who replies</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Bias</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">checks</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Triangulate</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">behaviour</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Decide</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">with limits</text>
</svg>

*Figure: surveys and their limits — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Surveys quantify attitudes and self-reported behaviour at scale, cheaply — and mislead at scale when designed carelessly. Their limits are structural. **Sampling bias:** respondents differ from non-respondents; an in-app survey reaches engaged users, so satisfaction and feature demand are overstated. **Question bias:** leading wording, double-barrelled questions, forced choices without a don't-know option, and order effects manufacture results. **Hypothetical bias:** stated intent (I would pay ₹499) systematically exceeds real behaviour. **Recall bias:** people misremember frequency and spend. None of this makes surveys useless; it defines their jobs: measuring satisfaction trends (CSAT, NPS with caveats), prioritising among known problems, screening for interview recruits, and Ellis-style fit checks — always triangulated with behavioural data.

Design craft: one idea per question, neutral wording, balanced scales, behaviourally anchored options (in the last 30 days, how many times…), randomised option order where sensible, pilot with five respondents thinking aloud, and predefine what decision each question informs — if no decision, cut the question. Report margins of error and response rates; a 62% approval from 3% response rate is a statement about enthusiasts, not the market.

In fintech, surveys also face social-desirability bias on borrowing, fraud victimhood and income; indirect and range-based questions, plus anonymity assurances, improve honesty. For AI features, survey trust separately from observed override behaviour — people say they distrust automation while accepting its defaults.

## Second worked example (numerical)

Sample-size arithmetic: margin of error at 95% confidence for a proportion is $$MoE \approx 1.96\sqrt{\frac{p(1-p)}{n}}$$ At p = 0.5, n = 100 gives ±9.8 points; n = 400 gives ±4.9; n = 1,000 gives ±3.1. So a survey of 120 users reporting 58% vs 52% preference between two options has not distinguished them. PMs who quote survey percentages without n and MoE are presenting noise as signal — interviewers test this.

## PM metrics and decisions

**Metrics and decisions:** response rate and respondent-vs-population skew, completion rate, margin of error per reported figure, survey-vs-behaviour divergence (stated vs observed). Decision rule: surveys rank and screen; behavioural tests (pricing pages, pilots, A/B) commit resources.

## Practice questions with solutions

**P1. NPS rose 8 points after you surveyed only power users. Claim victory?**

Solution: No — the sampling frame changed the meaning. Keep the frame constant, report who was surveyed, and pair NPS with retention behaviour.

**P2. Design a willingness-to-pay survey question.**

Solution: Avoid direct how much would you pay; use price-ladder or Van Westendorp style ranges, anchor on current spend, and validate with a real pricing test before committing.

**P3. When is a survey the wrong tool entirely?**

Solution: For discovering unknown problems, understanding workflow sequence, or predicting behaviour for a novel product — use interviews, observation and behavioural tests respectively.

## Advanced nuance and decision checklist

Advanced nuance: combine surveys with behavioural triggers — survey users immediately after a failed payment or a support resolution, when context is fresh, rather than blasting the base quarterly. Keep instruments short; every additional question taxes completion and data quality. Validate scales before trending them: a CSAT question whose wording or audience changed cannot be trended. For prioritisation surveys (MaxDiff, Kano), invest in design and analysis competence or the output is numerology. Checklist: decision attached to each question, sampling frame stated, neutral wording piloted, response rate and margin of error reported, behavioural triangulation planned. Present survey results with their limits attached; credibility compounds.

## Worked decision scenario

Scenario: a survey says 68% of users want budgeting tools. Behavioural data shows 4% use the existing spending breakdown monthly. The survey measured aspiration and politeness; behaviour measures priority. The PM tests demand with a fake-door or concierge budgeting summary to a sample, measuring open and repeat rates, before building. Surveys rank stated preferences; only behaviour commits roadmap quarters.

## Cheat sheet

- Surveys estimate prevalence; they do not prove demand or explain why.
- MoE ≈ 1.96·√(0.25/n): n=400 → ±4.9 points.
- Discount stated purchase intent heavily; validate with behaviour.
- Segment, show n, respect error bars, beware non-response bias.

## Sources

- [Nielsen Norman Group — survey methods and bias](https://www.nngroup.com/)
- [Pew Research Center — survey methodology and sampling](https://www.pewresearch.org/methods/)
- [SVPG — discovery techniques and their limits](https://www.svpg.com/)
