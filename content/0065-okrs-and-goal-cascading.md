---
title: OKRs and goal cascading
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 65
---
# OKRs and goal cascading

## Definition

OKRs — Objectives and Key Results — are a goal-setting system popularised by Intel's Andy Grove and Google: an Objective states a qualitative, inspiring direction; Key Results are three to five measurable outcomes that prove the objective was achieved. Goal cascading aligns team and individual goals to company objectives, ideally through negotiation rather than pure top-down assignment, so alignment and local knowledge both survive.

## Intuition — why this decides outcomes

OKRs exist to solve focus and alignment at scale: everyone can state the few outcomes that matter this quarter and how their work connects. The system's power is subtraction — choosing three objectives means declining thirty other worthy things. When everything is an OKR, the system has failed at its only job.

OKRs are a goal-setting operating system, not a form. Done well, they align autonomous teams on outcomes; done badly, they become cascading task lists with percentages. For AI teams, OKRs must include quality and trust outcomes, or growth targets will be hit by degrading the model experience.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. Objectives and key results

Objective: qualitative, inspiring direction. Key results: quantitative, outcome-based measures with baselines and targets. If a key result is a task (launch X), it is not a key result; the outcome X was for is.

### 2. Cascading versus alignment

Top-down cascade creates coherence and kills ownership; bottom-up alignment creates ownership and risks incoherence. Mature systems publish company OKRs, let teams propose aligned OKRs, and negotiate the joins.

### 3. Scoring and stretch

OKRs scored 0-1, with 0.7 often signalling good stretch calibration in Google's practice. Scoring must be separated from compensation or sandbagging follows immediately.

### 4. OKRs for AI products

Include quality key results: eval accuracy on golden sets, slice minimums, escalation rate, cost per successful task. Growth-only OKRs incentivise shipping degrading AI; quality-only OKRs incentivise never shipping.

### 5. Cadence and check-ins

Quarterly setting, weekly or biweekly confidence check-ins, end-of-quarter scoring and retrospective. OKRs reviewed only at quarter-end are archaeology.

## Formal model and formulas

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

The governing relationship, in KaTeX form, is:

$$
\text{KR score} = \frac{\text{actual} - \text{baseline}}{\text{target} - \text{baseline}}, \qquad \text{confidence tracked weekly}
$$

Scoring against baseline prevents credit for pre-existing levels. Weekly confidence (expected score) is the management signal; final score is the learning signal.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="OKRs as outcome alignment, not task cascade" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Set objective</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Define outcome</tspan><tspan x="241" dy="15">KRs</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Check confidence</tspan><tspan x="398" dy="15">weekly</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Score and learn</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">OKRs as outcome alignment, not task cascade</text></svg>

*Figure: OKRs as outcome alignment, not task cascade. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: a company objective is "become the default checkout for mid-market retailers". Product, engineering, and partnerships teams each propose KRs: product owns checkout conversion from 68% to 74% and payment-method coverage; engineering owns p95 latency under 300ms and uptime 99.95%; partnerships owns three platform integrations live with volume thresholds. Mid-quarter, conversion tracks at 71% with confidence falling; the team reallocates from a reporting feature to wallet support, the identified conversion lever. Quarter ends scoring 0.7 overall — a stretch miss that still moved the business materially, reviewed for learning rather than blame.

## Worked example 2 — the numbers, end to end

Objective: make AI support trustworthy enough for enterprise rollout. KR1: grounded-answer rate on golden set from 91% to 97%. KR2: escalation-to-human rate from 18% to 12% at constant CSAT. KR3: cost per resolved ticket from USD 1.90 to USD 1.40. KR4: two enterprise pilots converted. Note the tension deliberately built in: automation up, quality up, cost down — hitting all three requires real improvement, not gaming one metric.

## Comparisons and trade-offs

| System | Strength | Weakness |
|---|---|---|
| OKRs | Focus, alignment, stretch | Ceremony, sandbagging if tied to pay |
| KPIs/dashboards | Health monitoring | No prioritisation force |
| Balanced scorecard | Multi-perspective completeness | Heavy, slow |
| Annual targets/budgets | Financial planning fit | Too rigid for product learning |
| North-star metric alone | Single focus | Neglects guardrails and inputs |

Stretch versus commitment: OKRs should stretch; roadmaps and customer commitments must be reliable. Confusing the two — committing externally to stretch targets — destroys both systems.

## Failure modes and traps

- Key results that are tasks ("launch X") rather than measurable outcomes.

- Twelve objectives, guaranteeing diluted effort and meaningless scoring.

- Cascading by dictation, so teams own numbers they never believed.

- OKRs tied directly to bonuses, converting stretch goals into negotiated sandbags.

- Setting quarterly and never checking confidence until the quarter ends.

- Vanity KRs chosen because they will move, not because they matter.

Traps: key results as tasks; too many OKRs (focus is the point); cascading targets without team negotiation; tying scores to bonuses; and AI quality absent from KRs while growth KRs pressure teams to ship degrading changes.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| KR outcome share | Percentage of KRs that are outcomes not tasks | OKR quality in one audit |
| Confidence accuracy | Weekly confidence versus final score | Forecasting calibration |
| Score distribution | Spread of final scores across teams | All 1.0 means sandbagging; all low means fantasy |
| Alignment coverage | Team OKRs mapped to company objectives | Coherence without cascade theatre |

Healthy OKR practice shows measurable signals: percentage of KRs that are true outcomes, mid-quarter confidence updates actually happening, score distribution clustering around 0.6–0.8 rather than all 1.0 (sandbagging) or all 0.2 (fantasy), and roadmap items traceable to objectives. Audit quarterly: which objectives changed decisions, which were decoration. Watch for KR gaming — metric definitions quietly shifting, baselines chosen flatteringly. The meta-metric is focus: can every team member name the quarter's top objective and their contribution without looking it up?

## PM practice notes — operating cadence

Draft OKRs with the team, not for them; commitment follows authorship. Limit to three objectives and negotiate what stops to make room, recording the declined work explicitly. Review confidence fortnightly in existing rituals rather than adding meetings. At quarter end, score honestly, write what was learned, and carry forward only objectives still worth their opportunity cost. As PM, guard the outcome-output distinction relentlessly — it is the difference between a goal system and a task list with percentages.

Quarterly set and score with retrospectives; weekly confidence check-ins in team rituals; mid-quarter adjustment only for genuine strategy changes, logged with reasons.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. Write an OKR for improving onboarding.** Objective qualitative; KRs on activation rate, time-to-value, and early churn — outcomes, not features shipped.

**Q2. Team scores 0.4 repeatedly. Interpretation?** Either goals are unrealistic, execution is blocked, or measurement is wrong; diagnose before judging people.

**Q3. OKRs versus KPIs?** KPIs monitor health continuously; OKRs choose improvement priorities for a period.

**Q4. How do you cascade without dictating?** Publish company objectives, teams propose contributing KRs, negotiate coverage and ambition.

**Q5. Should OKRs affect performance reviews?** Indirectly as context; direct formula linkage destroys stretch honesty.

**Hard follow-up. Your team hit 1.0 on every KR but customers are unhappy. What went wrong?**

*Model answer.* The KRs measured outputs or gameable proxies, not customer outcomes — or targets were sandbagged. I would audit each KR against customer value, add quality/CSAT guardrail KRs, and recalibrate stretch. Hitting every target while failing customers is a measurement design failure, owned by leadership, not the team.

## Practice problems with solutions

**Problem 1. Convert launch AI agent into an objective with three KRs.**

*Solution.* Objective: resolve routine tickets without human help, safely. KRs: resolution rate, groundedness, CSAT parity, cost per resolution.

**Problem 2. A KR depends entirely on another team. Fix it.**

*Solution.* Negotiate shared KR or dependency commitment during setting; unilateral dependent KRs manufacture failure.

**Problem 3. When should OKRs change mid-quarter?**

*Solution.* Strategy change, major market/regulatory shift, or discovered invalid assumption — logged explicitly, not quietly edited.

## Scenario drill

Mid-quarter, a key result is clearly unreachable because a dependency slipped. Renegotiate transparently: keep the objective, revise the key result with rationale recorded, or replace it with the best achievable outcome measure. Quietly lowering targets at scoring time teaches sandbagging; explicit mid-course correction, approved by the same forum that set the goal, teaches honest forecasting.


## Mastery checklist — can you do each of these without notes?

- Explain **Objectives and key results** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Cascading versus alignment** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Scoring and stretch** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **OKRs for AI products** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Cadence and check-ins** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — objectives and key results, cascading versus alignment, scoring and stretch, okrs for ai products, cadence and check-ins — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- Objective qualitative; 3–5 key results measurable outcomes.

- Shipping is an output; metric movement is the result.

- Stretch scores of 0.6–0.7 are healthy; committed goals near 1.0.

- Aligned autonomy beats strict cascade dictation.

- Keep OKRs out of direct bonus formulas.
- Formula to remember: $\text{KR score} = \frac{\text{actual} - \text{baseline}}{\text{target} - \text{baseline}}, \qquad \text{confidence tracked weekly}$
- Decision rule: Outcomes not tasks, quality KRs beside growth KRs, scores decoupled from pay.

## Sources

- [OKR — Wikipedia](https://en.wikipedia.org/wiki/Objectives_and_key_results)
- [Google re:Work — OKRs](https://rework.withgoogle.com/)
- [What Matters — John Doerr](https://www.whatmatters.com/)
