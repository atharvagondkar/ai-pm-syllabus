---
title: eval cost management
group: TRACK B — AI Product Management (core to frontier)
order: 183
---

# Eval cost management

## Definition
Eval cost management is controlling what measurement itself costs — human labelling, judge inference, eval infrastructure, engineering time — while preserving decision quality. Evals consume real budget: a nightly suite of 5,000 cases with a frontier judge model, plus human labelling, can rival the product's own inference bill. The discipline is spending measurement money where it changes decisions.

## Intuition
A hospital that ran every test on every patient would bankrupt itself and still miss diagnoses; good medicine orders tests whose results change treatment. Eval programmes fail the same way in both directions: gold-plated measurement of things nobody decides on, and starved measurement of the launch gate. Cost management is clinical judgement applied to your own instrumentation.

## Diagram

```text
Eval spend -> decisions informed (launches gated, fixes prioritised)
Value = bad launches avoided + quality gained, per rupee/dollar spent
Cut: evals nobody reads; protect: gates on irreversible launches
```

## How it works / Formal theory
Cost drivers: cases x labels per case x cost per label (human or judge), run frequency, judge model tier, trace storage, and engineering maintenance. Levers, in rough order of safety: tier suites by purpose (smoke on commit, full nightly, human-labelled on release); sample intelligently (stratified, failure-focused) instead of labelling everything; use cheaper judge models calibrated for the task, reserving frontier judges for hard categories; cache deterministic components; run pairwise only where relative decisions pending; shrink golden sets by removing redundant cases that never change outcomes.

```
eval spend per decision = total eval cost / decisions it informs
a Rs 2,00,000/month programme gating 20 launches and 100 fixes
is cheap; the same spend producing unread dashboards is waste
```

Statistical efficiency is the deepest lever: sequential testing, adequate-but-not-excessive sample sizes computed from the effect size worth detecting, and reuse of labelled data across questions. Human labelling concentrates where judgement is irreplaceable — calibration, adjudication, novel failures — while judges and programmatic checks carry volume.

Budget explicitly: eval spend as a line item with an owner, reported beside quality outcomes. When cuts come, cut by decision value: which measurement, if removed, changes nothing? That one goes first, whatever its pedigree.

## Worked example
Hypothetical: a team runs 8,000 judge-scored cases nightly on a frontier model, costing about Rs 3.6 lakh a month, plus ad-hoc human labelling. Audit: most cases never flip a decision; the smoke suite duplicates the nightly; pairwise comparisons run weekly with no pending choice. Redesign: 800-case smoke on merge with a mid-tier calibrated judge, 3,000-case full suite nightly, human labelling focused on 600 calibration and failure cases monthly, pairwise only during model decisions. Monthly cost falls to about Rs 1.1 lakh; launch decisions unchanged in back-testing, and freed budget funds the production quality sampling that was previously unaffordable. Measurement got cheaper and better simultaneously, because spend followed decisions.

One more saving hides in reuse: labelled cases, rubrics and judge configurations built for one feature often serve neighbouring features with modest adaptation, yet teams rebuild from scratch because assets are not catalogued. Maintain an internal registry of eval assets with owners and calibration status. Reuse cuts cost, but more importantly it makes quality numbers comparable across features, so leadership can see where the product is strong and where it is exposed.

## Comparisons & trade-offs
| Lever | Saving | Risk | Guardrail |
|---|---|---|---|
| Tier suites by cadence | High | Slow detection between full runs | Smoke covers must-pass |
| Cheaper calibrated judge | High | Judge bias on hard cases | Per-category calibration |
| Stratified sampling | Medium | Rare-slice blindness | Minimum per-slice samples |
| Smaller golden set | Medium | Resolution loss | Power calculation first |
| Human labels only for calibration | High | Novel failures missed | Failure-focused sampling |

## Failure modes & traps
- **Measuring everything, deciding nothing:** dashboards without gates or owners.
- **Frontier judge by default:** premium inference for checks a rule or small model handles.
- **Cutting calibration first:** cheapest line item, most expensive consequence — untrusted measurement.
- **Sample sizes by habit:** 10,000 cases where 800 resolve the decision; or 80 where 800 are needed.
- **Eval cost invisible:** buried in general inference spend, unowned and unoptimised.
- **False economy on must-pass suites:** saving rupees on safety checks that gate severity-5 harm.

## Interview follow-ups
**Q: How do you control eval costs?**
A: Tier suites, sample by decision need, calibrate cheaper judges, reserve humans for calibration and novel failures, and budget eval spend explicitly against decisions informed.

**Q: Where do you cut first?**
A: Measurement that changes no decision — duplicate suites, unpending comparisons, unread dashboards. Never calibration or must-pass safety checks.

**Q: Sample size for an eval?**
A: From the effect size worth detecting and required confidence; compute it rather than defaulting to round thousands.

**Q: Judge model tier choice?**
A: Cheapest judge whose per-category agreement with humans clears the bar for that decision; frontier judges for hard or high-stakes categories.

**Q: How do you justify eval budget to leadership?**
A: Cost per decision informed, incidents prevented, regressions caught pre-launch, and quality movement per rupee — measurement as insurance with a claims record.

## Cheat sheet
- Spend measurement money where it changes decisions.
- Tier suites: smoke, nightly full, human-labelled release.
- Calibrated cheaper judges; humans for calibration and novelty.
- Sample sizes from power calculations, not habit.
- Budget evals explicitly; report cost per decision.
- Cut decision-free measurement first; protect calibration.
