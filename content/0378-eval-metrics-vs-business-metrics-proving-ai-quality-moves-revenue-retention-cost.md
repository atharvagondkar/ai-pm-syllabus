---
title: Eval metrics vs business metrics: proving AI quality moves revenue/retention/cost
group: Latest — Dec 2026 update
order: 378
---

# Eval metrics vs business metrics: proving AI quality moves revenue/retention/cost

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Eval metrics measure whether the AI does the task well — task success, groundedness, acceptance rate. Business metrics measure whether the company benefits — revenue, retention, cost-to-serve, conversion. The discipline connecting them is proving, with honest attribution, that a quality improvement causes business movement, and knowing what to do when quality rises but revenue does not. Without this link, eval scores are engineering vanity; with a sloppy link, every revenue wiggle gets claimed as AI impact.

## 2. Intuition
A sharper knife is not a better restaurant. Quality is an intermediate good: it pays only through user behaviour — tasks completed without help, users returning, support tickets avoided, willingness to pay. The PM's job is to trace that causal chain and find where it breaks.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Causal chain | Quality metric to user behaviour to business outcome, with each link measured, not assumed. | See failure table in section 9 |
| Experiment design | A/B or holdout designs that isolate AI quality changes from seasonality and marketing. | See failure table in section 9 |
| Value translation | Revenue, retention, cost-to-serve and risk expressed per quality point, with uncertainty ranges. | See failure table in section 9 |

### 3.1 Causal chain
Quality metric to user behaviour to business outcome, with each link measured, not assumed. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Experiment design
A/B or holdout designs that isolate AI quality changes from seasonality and marketing. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Value translation
Revenue, retention, cost-to-serve and risk expressed per quality point, with uncertainty ranges. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Eval metrics vs business metrics: proving AI quality moves revenue/retention/cost diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Causal chain</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Experiment design</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Value translation</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Draw the chain explicitly: quality metric → user behaviour → business outcome. Example: answer groundedness ↑ → users trust and accept answers → fewer escalations to human agents → cost per resolved contact ↓. Each arrow is a hypothesis needing evidence. The gold standard is a randomised experiment: holdout group gets the old quality level, treatment gets the improvement, compare business outcomes with pre-registered primary metric and minimum detectable effect. Sample-size reality: detecting a 1-point retention lift needs tens of thousands of users; if traffic cannot support it, use a more sensitive proximal metric (acceptance, escalation) and validate its link to retention on historical cohorts. When randomisation is impossible, use cohort analysis (users exposed to high vs low quality, matched on confounders), interrupted time series around launches, or dose–response checks (slices with bigger quality gains should show bigger business gains). Unit economics keep the story honest:

```
value per successful task = (avoided cost or revenue per success)
cost per successful task  = total AI spend / successful tasks
net = successes × value − spend − human-review cost
```

Quality gains that cost more per success than the value they create destroy margin even as eval scores climb. Beware attribution traps: seasonality, marketing campaigns, pricing changes, and selection effects (power users both succeed more and retain more) all masquerade as quality impact. Also define quality from the user's seat: an eval rubric rewarding completeness may diverge from users rewarding speed, so validate rubric dimensions against acceptance and retention before optimising them.

## 6. Deep mechanism: what experts actually manage
Proving AI quality moves business metrics requires a causal chain with measured links: eval score improvement, to task success in production, to user behaviour (completion, repeat use, escalation avoided), to money (revenue, retention, support cost). Each link attenuates; a 5-point eval gain might be a 1.5-point task-success gain and a 0.3-point retention gain — still valuable, but only honest arithmetic survives finance review. Use experiments where possible (randomised rollout, geo or tenant holdouts), quasi-experiments where not, and pre-register the metric and window. Beware Goodhart effects: optimising acceptance rate can mean making the model agreeable rather than correct.

Evaluation is measurement engineering: define the construct, build an instrument, calibrate it, report uncertainty, and pre-commit decisions. Most eval failures are not statistical but definitional — the team never agreed what quality means, for whom, at what stakes. Expert practice separates representative measurement from challenge testing, keeps human judgement in the loop where consequences are severe, and treats every judge, rubric and dataset as a versioned artefact with known error.

## 7. Formal model (KaTeX)
$$
\Delta \text{Value}=N\times \Delta P(\text{success})\times V_{success}- \Delta \text{Cost}_{serve}
$$

Value equals volume times success-probability change times value per success, minus serving-cost change. Estimate each term with ranges.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a support copilot's task success rises from 78% to 84% after a retrieval upgrade. Finance asks what it bought. An A/B test on 40,000 conversations shows escalation rate falls from 22% to 18.5% in treatment; at a hypothetical USD 6 fully loaded cost per human-handled escalation, that is 3.5 points × 20,000 treatment conversations × USD 6 ≈ USD 4,200 saved in the test window, against USD 1,900 extra inference and review cost. Retention of end customers does not move detectably — the honest claim is cost avoidance, not revenue. The team reports exactly that, and the next quality investment targets the failure cluster driving escalations rather than the rubric dimension easiest to raise.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical support agent: quality programme lifts resolution-without-escalation from 41% to 47% on 300,000 chats/quarter. Each avoided escalation saves USD 6.80 fully loaded. Gross value = 300,000 x 0.06 x 6.80 = USD 122,400/quarter. Added judge/eval and model cost USD 31,000/quarter. Net USD 91,400/quarter, with sensitivity: if true lift is 4 points not 6, net is USD 50,600 — still positive, and the range is what you present. Retention effect claimed separately only after a holdout shows it; do not double-count.

## 9. Comparisons, trade-offs and failure modes
| Attribution method | Causal strength | Cost/speed | Weakness |
|---|---|---|---|
| Randomised holdout/A-B | Strongest | Needs traffic; weeks | Underpowered for small retention effects |
| Cohort/matched analysis | Moderate | Fast, uses existing data | Confounding by user type |
| Interrupted time series | Moderate | Fast | Coincident launches/seasonality |
| Dose–response across slices | Supportive | Fast | Ecological fallacy risk |
| User surveys/self-report | Weak for behaviour | Cheap | Stated ≠ revealed preference |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Quality up, revenue flat, panic or denial | **Quality up, revenue flat, panic or denial:** check the chain — maybe quality rose on tasks users do not value, or a bottleneck elsewhere (pricing, onboarding) caps conversion. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Rubric–user mismatch | **Rubric–user mismatch:** optimising dimensions users do not reward; validate rubric against acceptance/retention. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Selection-effect claims | **Selection-effect claims:** comparing successful-task users' retention with failed-task users' and calling the gap AI impact. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Cost-blind quality | **Cost-blind quality:** success bought with frontier-model spend exceeding value per success. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Metric shopping | **Metric shopping:** reporting whichever business metric moved; pre-register the primary outcome. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Quality up, revenue flat, panic or denial:** check the chain — maybe quality rose on tasks users do not value, or a bottleneck elsewhere (pricing, onboarding) caps conversion.
- **Rubric–user mismatch:** optimising dimensions users do not reward; validate rubric against acceptance/retention.
- **Selection-effect claims:** comparing successful-task users' retention with failed-task users' and calling the gap AI impact.
- **Cost-blind quality:** success bought with frontier-model spend exceeding value per success.
- **Metric shopping:** reporting whichever business metric moved; pre-register the primary outcome.

Leading indicators bridge the attribution gap: acceptance, escalation, and repeat-use metrics move weeks before retention or revenue, giving teams a steering signal while experiments mature. The discipline is validating those indicators against business outcomes periodically, because a proximal metric that once predicted retention can decouple as the product changes. Executive reporting should show the whole chain with confidence levels per link, so investment decisions price uncertainty instead of pretending the chain is proven end to end.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Threshold near observed score | Expand n or accept delay; do not move threshold | Launching on noise |
| Judge disagrees with humans on severe class | Humans decide severe class; judge for ranking | Automated blindness where it matters most |
| Aggregate passes, slice fails | Block or limited rollout excluding slice | Harming a segment invisibly |
| Score jumps suddenly | Suspect contamination or instrument change | Celebrating an artefact |

## 11. Code / artefact

```python
# Gate on lower confidence bound per slice, with paired comparison
import math
def lower_bound(p, n, z=1.96):
    se = math.sqrt(p * (1 - p) / n)
    return p - z * se

def gate(results, thresholds):
    verdicts = {}
    for slice_name, r in results.items():
        lb = lower_bound(r["success_rate"], r["n"])
        verdicts[slice_name] = {
            "point": r["success_rate"], "lower_95": round(lb, 4),
            "n": r["n"], "pass": lb >= thresholds[slice_name],
            "severe_rate": r["severe_rate"],
        }
    return verdicts  # ship only if every slice passes and severe rate is in budget
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| resolution/escalation rate | Directly tied to causal chain and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost per resolved task | Directly tied to experiment design and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| retention delta in holdout | Directly tied to value translation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| value per quality point | Directly tied to causal chain and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| experiment power and window | Directly tied to experiment design and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Quality is up 5%, revenue flat. What do you do?** A: Verify the quality gain is real and on valued tasks, check proximal behaviour (acceptance, escalation, repeat use), look for downstream bottlenecks, and check whether the gain was concentrated in low-value segments before concluding quality does not pay.
**Q: How do you prove AI quality drives retention?** A: Randomised holdout if traffic allows; otherwise proximal-metric experiments plus cohort validation of the proximal-to-retention link, with confounders named.
**Q: Which metric do you put in front of executives?** A: Cost or revenue per successful task alongside success rate — quality and its price in one view.
**Q: The eval rubric and users disagree. Who wins?** A: Users, for business decisions; then fix the rubric so the eval predicts user behaviour, or it will mislead every future launch call.
**Q: When is more quality not worth it?** A: When marginal cost per additional success exceeds value per success, or when the remaining failures are low-severity while another bottleneck limits growth.

**Q: How large must your eval set be?** A: From the decision margin: to distinguish 85% from 87% needs roughly a thousand-plus items overall and adequate n per gated slice. State margins with every score.

**Q: When is LLM-as-judge sufficient?** A: For ranking, regression detection and high-volume screening after calibration (kappa, per-class recall, bias tests). Human adjudication remains for launch gates and severe failures.

**Q: How do you prevent eval gaming?** A: Frozen regression subsets, contamination canaries, rotating representative samples, and auditing sudden jumps. Optimising to the instrument is a governance failure, not a team failure.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Score 87% on n=400. Approximate 95% margin?

**Solution.** SE = sqrt(0.87x0.13/400) = 1.7 points; margin about plus/minus 3.3 points. An 85% gate is not proven passed.

**Problem 2.** Judge raw agreement 92% but failure recall 50%. Usable as launch gate?

**Solution.** No. With rare failures, raw agreement flatters. Gate on failure-class recall and kappa; use judge for screening with human review of flagged and sampled cases.

**Problem 3.** Two variants differ by 0.8 points on 600 paired items. Decide?

**Solution.** Use paired analysis (discordant pairs), check severe/slice effects and cost. A non-significant quality difference plus large cost saving can justify shipping; document the reasoning.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for eval metrics vs business metrics and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Chain: quality → user behaviour → business outcome; evidence per arrow.
- Randomised holdout first; proximal metrics when retention is underpowered.
- Value per success vs cost per success decides if quality pays.
- Pre-register primary business metric; beware selection effects and seasonality.
- Validate rubric dimensions against what users actually reward.
- Split the bundle: Causal chain; Experiment design; Value translation — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, NeurIPS 2023 Datasets and Benchmarks (arXiv:2306.05685) — position, verbosity and self-enhancement biases; agreement methodology.
- Cohen, A coefficient of agreement for nominal scales, Educational and Psychological Measurement, 1960 — kappa statistic.
- Primary practice sources to verify at use time: your model/provider evaluation documentation and internal incident/eval records; thresholds in this page are illustrative, not industry standards.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
