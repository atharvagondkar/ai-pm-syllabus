---
title: Why evals are now a core PM skill
group: TRACK B — AI Product Management (core to frontier)
order: 164
---

# Why evals are now a core PM skill

## Definition
Evals are systematic measurements of AI system quality: curated test sets, scoring rubrics, human and model judges, and production quality monitoring, used to decide what to build, whether a change helped, and whether to ship. They are now a core PM skill because AI products are probabilistic: behaviour cannot be fully specified in advance, so defining and measuring "good" becomes the product definition itself.

## Intuition
Traditional software PMs write requirements and engineering verifies them deterministically: the button either works or it does not. An AI feature is more like hiring and training a team member whose judgement you shape but never fully script. Evals are the performance-management system: what good looks like, how you sample the work, how you know training helped. A PM who cannot run that system is managing by anecdote.

## Diagram

```text
Model/prompt change -> golden set -> eval scores by slice
  -> ship / no-ship decision -> production feedback -> new eval cases
Evals turn 'feels better' into a repeatable PM decision
```

## How it works / Formal theory
The shift has four causes. First, specification moved: prompts and models do not encode behaviour the way code does, so the eval set is the closest thing to a spec — it says what quality means on cases that matter. Second, change is constant and risky: model swaps, prompt edits and retrieval changes can improve one slice and regress another silently; only regression evals catch this before users do. Third, demos lie: a feature that dazzles on ten hand-picked examples can fail on the long tail of real inputs, and evals are how you see the tail before launch. Fourth, trade-offs are quantitative: quality versus cost versus latency decisions need numbers per segment, not opinions.

The PM's specific contribution is not writing judge code; it is defining quality. What counts as a failure for this user and task? Which slices matter (new users, regional languages, high-value accounts)? What threshold blocks launch? Those are product decisions that engineers cannot make alone, and if the PM does not make them, they get made by default — by whatever the benchmark or the loudest stakeholder rewards.

```
PM owns:  quality definition, slices, thresholds, launch call
Eng owns: eval infrastructure, judges, pipelines
Shared:   error analysis, failure taxonomy, fix prioritisation
```

Career-wise, eval fluency is also a differentiator: it signals you can ship probabilistic products responsibly, which is precisely what hiring managers for AI PM roles probe. The skill stack is learnable: failure taxonomies, golden datasets, judge calibration, error analysis and online metrics — the topics that follow in this syllabus.

## Worked example
Hypothetical: a team swaps to a cheaper model for a support assistant. Demo conversations look identical; the PM without evals ships and saves 30% on inference. The PM with evals runs 600 golden cases first: overall quality drops 1 point, but refund-related answers drop 9 points and Hindi-language quality drops 12. Decision: route refund and Hindi traffic to the stronger model, cheap model elsewhere — capturing most of the saving without the hidden regressions. Same model swap, opposite outcomes, decided entirely by measurement the PM insisted on.

## Comparisons & trade-offs
| Practice | Traditional PM | AI PM with evals | AI PM without |
|---|---|---|---|
| Spec | Requirements doc | Eval set plus rubric as living spec | Prompt tweaks and hope |
| Change safety | QA pass/fail | Regression suites per slice | Users find regressions |
| Launch call | Feature complete | Thresholds on quality, harm, cost | Demo looked good |
| Prioritisation | Roadmap opinion | Largest failure cluster first | Loudest anecdote first |
| Vendor/model choice | Feature checklist | Bake-off on own eval set | Benchmark marketing |

## Failure modes & traps
- **Evals as engineering's problem:** quality definition defaults to generic benchmarks that do not reflect your users.
- **Demo-driven shipping:** hand-picked examples substituting for representative measurement.
- **One blended score:** slice regressions hidden inside a stable average.
- **Eval set built once:** frozen while users, data and product move; scores become fiction.
- **Measuring what is easy:** exact-match on tasks where judgement matters, because rubrics take effort.
- **No threshold, no decision:** dashboards nobody acts on; evals must gate launches and prioritise fixes or they are decoration.

## Interview follow-ups
**Q: Why must PMs own evals rather than delegate to engineering?**
A: Defining quality — failures, slices, thresholds, launch criteria — is product judgement. Engineering owns infrastructure; if PMs abdicate the definition, benchmarks and anecdotes define the product.

**Q: How do evals change your roadmap process?**
A: Failure-cluster sizes prioritise fixes, regression suites gate changes, and model or vendor decisions become bake-offs on our own cases with cost and latency attached.

**Q: A stakeholder wants to ship based on a great demo. Response?**
A: Show the eval results on representative and adversarial slices, name the known failure rate and its cost, and agree the threshold explicitly — ship if the numbers clear it, with monitoring and rollback if not.

**Q: What eval skills should an AI PM build first?**
A: Error analysis and failure taxonomies, golden dataset design, rubric writing, judge calibration basics, and reading online quality metrics by slice.

**Q: How do evals relate to product sense?**
A: They operationalise it. Product sense says what good means for this user; evals make that definition testable, trackable and arguable with evidence.

## Cheat sheet
- Probabilistic products cannot be fully specced; evals are the living spec.
- PM owns quality definition, slices, thresholds and the launch call.
- Model/prompt changes regress silently; regression evals catch it first.
- Demos hide the long tail; representative eval sets reveal it.
- Quality-cost-latency trade-offs need numbers per slice.
- Eval fluency is a hiring differentiator for AI PM roles.
