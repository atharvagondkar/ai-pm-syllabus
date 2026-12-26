---
title: defining quality and failure taxonomies
group: TRACK B — AI Product Management (core to frontier)
order: 165
---

# Defining quality and failure taxonomies

## Definition
Defining quality means stating, for a specific user and task, what a good output is, what failures matter and how much each matters. A failure taxonomy is the structured catalogue of ways outputs can go wrong — categories with definitions, examples and severity — used to label eval cases, cluster production errors and prioritise fixes. Together they convert "quality feels off" into countable, arguable facts.

## Intuition
A hospital does not track "bad outcomes" as one number; it distinguishes infection, medication error, delayed diagnosis and communication failure, because each has different causes, severity and fixes. AI quality needs the same discipline. Until failures have names, every review meeting relitigates impressions; once they have names and counts, the roadmap writes itself.

## Diagram

```text
Raw failures -> taxonomy (type x severity x slice) -> label cases
  -> count harm-weighted failures -> fix biggest class -> re-measure
```

## How it works / Formal theory
Start from the task and its stakes. For a support assistant: correctness (factually right), groundedness (supported by retrieved sources), completeness (all parts answered), tone, policy compliance, and action correctness if tools are involved. Each dimension needs a rubric with anchored levels — what a 1, 3 and 5 look like, with examples — because unanchored scales drift between raters and over time.

The taxonomy is built bottom-up from real failures, not invented top-down in a workshop. Sample outputs, label what went wrong in plain language, cluster into categories, then formalise: each category gets a definition, inclusion and exclusion rules, examples and counterexamples, and a severity weight reflecting user harm.

```
quality score = sum over dimensions (weight x dimension score)
harm-weighted failure rate = sum(severity_i x count_i) / total outputs
```

Severity weighting is the PM's key judgement: a wrong refund amount and a slightly stiff tone are both "failures" but must never count equally. Taxonomies also need an "other" bucket whose size you monitor; when "other" exceeds roughly 10% of failures, the taxonomy no longer describes reality and needs revision. Version the taxonomy, because changing categories breaks trend lines — keep mappings from old to new.

Slices matter as much as categories: quality by language, user segment, intent and input difficulty. A taxonomy without slicing hides concentrated harm inside acceptable averages.

## Worked example
Hypothetical: a loan-eligibility assistant's outputs are sampled: 400 responses labelled. Failure clusters: invented policy details 11%, correct policy but missing a required disclosure 8%, arithmetic errors in EMI calculation 6%, tone too casual for a rejection 4%, other 3%. Severity weights: invented policy and missing disclosure are compliance-grade (weight 5), arithmetic weight 3, tone weight 1. Harm-weighted, invented policy dominates despite similar counts. Fixes follow the weighted ranking: retrieval grounding and disclosure templates first, calculator tool second, tone prompt last. Without the taxonomy, the team would have polished tone because it was most visible in demos.

Quality definitions also need an owner and a review rhythm, because they encode policy that changes. When regulation, pricing or product scope shifts, yesterday's rubric silently grades against yesterday's rules, and teams optimise toward compliance with a ghost. Put the quality definition under the same change control as the product spec: versioned, reviewed when policy moves, and communicated to everyone labelling or judging. The taxonomy is a living document or it is a historical artefact; there is no third state.

## Comparisons & trade-offs
| Approach | Signal | Cost | Weakness |
|---|---|---|---|
| Single satisfaction score | Overall trend | Low | No diagnosis, hides severity |
| Dimension rubrics | Where quality is weak | Rubric design, rater training | Drift without anchors |
| Failure taxonomy with counts | What to fix first | Labelling effort | Needs maintenance as product changes |
| Severity-weighted harm rate | Risk-aligned priority | Judgement calls on weights | Weights can be gamed or disputed |

## Failure modes & traps
- **Taxonomy from imagination:** categories invented in a workshop that match no real failure; build from sampled outputs.
- **Overlapping categories:** raters cannot choose consistently, counts become noise. Test with inter-rater agreement.
- **Equal weighting:** cosmetic and compliance failures averaged together.
- **"Other" bucket ignored:** taxonomy silently stops describing the product.
- **No severity or slice view:** concentrated harm to a small segment invisible in the average.
- **Unversioned changes:** category edits break every trend chart and launch comparison.

## Interview follow-ups
**Q: How do you define quality for a new AI feature?**
A: From task and stakes: dimensions that matter, anchored rubrics with examples, severity weights for failures, and slices where harm could concentrate. Then validate against real outputs.

**Q: How is a failure taxonomy built?**
A: Bottom-up: sample outputs, label failures in plain language, cluster, formalise with definitions and examples, check rater agreement, version it.

**Q: Why severity-weight failures?**
A: Because counts alone mislead: ten tone slips matter less than one invented policy. Weighting aligns the roadmap with user harm and regulatory risk.

**Q: When do you revise the taxonomy?**
A: When "other" grows beyond about 10% of failures, when the product gains new capabilities or users, or when raters consistently disagree on a boundary.

**Q: Quality definition versus eval set — which first?**
A: Definition first, briefly; then the eval set tests whether the definition survives contact with real cases. Iterate both together.

## Cheat sheet
- Quality = dimensions, anchored rubrics, severity weights, slices.
- Build taxonomies bottom-up from sampled real failures.
- Harm-weighted failure rate beats raw counts for prioritisation.
- Monitor the "other" bucket; over ~10% means revise.
- Version the taxonomy; map old categories to new.
- Averages hide concentrated harm; always slice.
