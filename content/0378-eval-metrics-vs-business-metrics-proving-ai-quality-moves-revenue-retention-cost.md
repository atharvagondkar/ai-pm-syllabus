---
title: Eval metrics vs business metrics: proving AI quality moves revenue/retention/cost
group: Latest — Dec 2026 update
order: 378
---
# Eval metrics vs business metrics: proving AI quality moves revenue/retention/cost

> L9. Evals as product specification (2026)

## Definition
Eval metrics measure whether the AI does the task well — task success, groundedness, acceptance rate. Business metrics measure whether the company benefits — revenue, retention, cost-to-serve, conversion. The discipline connecting them is proving, with honest attribution, that a quality improvement causes business movement, and knowing what to do when quality rises but revenue does not. Without this link, eval scores are engineering vanity; with a sloppy link, every revenue wiggle gets claimed as AI impact.

## Intuition
A sharper knife is not a better restaurant. Quality is an intermediate good: it pays only through user behaviour — tasks completed without help, users returning, support tickets avoided, willingness to pay. The PM's job is to trace that causal chain and find where it breaks.

## Diagram

```text
eval metrics (task success, groundedness)
        |  causal link? experiment / attribution
        v
business metrics (revenue, retention, cost-to-serve)
```

## How it works / Formal theory
Draw the chain explicitly: quality metric → user behaviour → business outcome. Example: answer groundedness ↑ → users trust and accept answers → fewer escalations to human agents → cost per resolved contact ↓. Each arrow is a hypothesis needing evidence. The gold standard is a randomised experiment: holdout group gets the old quality level, treatment gets the improvement, compare business outcomes with pre-registered primary metric and minimum detectable effect. Sample-size reality: detecting a 1-point retention lift needs tens of thousands of users; if traffic cannot support it, use a more sensitive proximal metric (acceptance, escalation) and validate its link to retention on historical cohorts. When randomisation is impossible, use cohort analysis (users exposed to high vs low quality, matched on confounders), interrupted time series around launches, or dose–response checks (slices with bigger quality gains should show bigger business gains). Unit economics keep the story honest:

```
value per successful task = (avoided cost or revenue per success)
cost per successful task  = total AI spend / successful tasks
net = successes × value − spend − human-review cost
```

Quality gains that cost more per success than the value they create destroy margin even as eval scores climb. Beware attribution traps: seasonality, marketing campaigns, pricing changes, and selection effects (power users both succeed more and retain more) all masquerade as quality impact. Also define quality from the user's seat: an eval rubric rewarding completeness may diverge from users rewarding speed, so validate rubric dimensions against acceptance and retention before optimising them.

## Worked example
Hypothetical: a support copilot's task success rises from 78% to 84% after a retrieval upgrade. Finance asks what it bought. An A/B test on 40,000 conversations shows escalation rate falls from 22% to 18.5% in treatment; at a hypothetical $6 fully loaded cost per human-handled escalation, that is 3.5 points × 20,000 treatment conversations × $6 ≈ $4,200 saved in the test window, against $1,900 extra inference and review cost. Retention of end customers does not move detectably — the honest claim is cost avoidance, not revenue. The team reports exactly that, and the next quality investment targets the failure cluster driving escalations rather than the rubric dimension easiest to raise.

## Comparisons & trade-offs
| Attribution method | Causal strength | Cost/speed | Weakness |
|---|---|---|---|
| Randomised holdout/A-B | Strongest | Needs traffic; weeks | Underpowered for small retention effects |
| Cohort/matched analysis | Moderate | Fast, uses existing data | Confounding by user type |
| Interrupted time series | Moderate | Fast | Coincident launches/seasonality |
| Dose–response across slices | Supportive | Fast | Ecological fallacy risk |
| User surveys/self-report | Weak for behaviour | Cheap | Stated ≠ revealed preference |

## Failure modes & traps
- **Quality up, revenue flat, panic or denial:** check the chain — maybe quality rose on tasks users do not value, or a bottleneck elsewhere (pricing, onboarding) caps conversion.
- **Rubric–user mismatch:** optimising dimensions users do not reward; validate rubric against acceptance/retention.
- **Selection-effect claims:** comparing successful-task users' retention with failed-task users' and calling the gap AI impact.
- **Cost-blind quality:** success bought with frontier-model spend exceeding value per success.
- **Metric shopping:** reporting whichever business metric moved; pre-register the primary outcome.

Leading indicators bridge the attribution gap: acceptance, escalation, and repeat-use metrics move weeks before retention or revenue, giving teams a steering signal while experiments mature. The discipline is validating those indicators against business outcomes periodically, because a proximal metric that once predicted retention can decouple as the product changes. Executive reporting should show the whole chain with confidence levels per link, so investment decisions price uncertainty instead of pretending the chain is proven end to end.

## Interview follow-ups
**Q: Quality is up 5%, revenue flat. What do you do?** A: Verify the quality gain is real and on valued tasks, check proximal behaviour (acceptance, escalation, repeat use), look for downstream bottlenecks, and check whether the gain was concentrated in low-value segments before concluding quality does not pay.
**Q: How do you prove AI quality drives retention?** A: Randomised holdout if traffic allows; otherwise proximal-metric experiments plus cohort validation of the proximal-to-retention link, with confounders named.
**Q: Which metric do you put in front of executives?** A: Cost or revenue per successful task alongside success rate — quality and its price in one view.
**Q: The eval rubric and users disagree. Who wins?** A: Users, for business decisions; then fix the rubric so the eval predicts user behaviour, or it will mislead every future launch call.
**Q: When is more quality not worth it?** A: When marginal cost per additional success exceeds value per success, or when the remaining failures are low-severity while another bottleneck limits growth.

## Cheat sheet
- Chain: quality → user behaviour → business outcome; evidence per arrow.
- Randomised holdout first; proximal metrics when retention is underpowered.
- Value per success vs cost per success decides if quality pays.
- Pre-register primary business metric; beware selection effects and seasonality.
- Validate rubric dimensions against what users actually reward.
