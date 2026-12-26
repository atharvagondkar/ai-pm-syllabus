---
title: inter-rater agreement
group: TRACK B — AI Product Management (core to frontier)
order: 168
---

# Inter-rater agreement

## Definition
Inter-rater agreement measures how consistently independent human labellers assign the same labels to the same items. It tells you whether your rubric and taxonomy describe something real and communicable, or whether labels are one rater's opinion. Common measures: raw percent agreement, Cohen's kappa for two raters, Fleiss' kappa for many, and Krippendorff's alpha for varied data types and missing labels.

## Intuition
If two referees watching the same match cannot agree on what counts as a foul, the problem is the rulebook, not the referees — and any league table built on their calls is fiction. Agreement statistics are how you find out whether your quality rubric is a rulebook or a Rorschach test, before you build launch decisions on it.

## Diagram

```text
Same items -> Rater A labels + Rater B labels -> agreement matrix
kappa = (observed - chance) / (1 - chance); adjudicate disagreements
Low kappa -> fix rubric/examples before trusting the labels
```

## How it works / Formal theory
Raw agreement overstates reliability when one label dominates: if 90% of outputs are "acceptable", two lazy raters agree 82% by chance alone. Kappa corrects for chance agreement:

```
kappa = (observed agreement - chance agreement) / (1 - chance agreement)
kappa 1.0 = perfect, 0 = chance-level
rough convention only (bands are context-dependent, not universal thresholds): <0.4 poor, 0.4-0.6 moderate, 0.6-0.8 substantial, >0.8 strong
```

The guide is convention, not law; what matters is fitness for the decision. Launch gating on a rubric with kappa 0.35 is coin-flipping with extra steps. Diagnose disagreement before averaging it away: read the disagreed items. Patterns reveal rubric gaps (undefined boundary), taxonomy overlap (two categories fit), rater drift (one rater systematically harsher), or genuinely ambiguous items that need an adjudication rule.

Process: train raters on anchored examples, double-label a sample (10-20% is common), compute agreement per category — overall kappa hides one broken category — adjudicate disagreements into rubric clarifications, and re-measure. For model judges, the same logic applies: judge-human agreement is the calibration target, and human-human agreement is its ceiling; a judge cannot meaningfully agree with humans more than humans agree with each other.

## Worked example
Hypothetical: two raters label 200 assistant responses as acceptable or failure. They agree on 170 (85%). But 80% of items are acceptable, so chance agreement is about 0.8^2 + 0.2^2 = 68%. Kappa = (0.85 - 0.68) / (1 - 0.68) = 0.53 — moderate, not the strong reliability 85% suggested. Reviewing the 30 disagreements shows most involve "missing disclosure" cases one rater counts as failure and the other as acceptable. The rubric is clarified: missing required disclosure is always failure. Re-labelling a fresh sample gives kappa 0.78. The fix was a sentence in the rubric, found only because agreement was measured honestly.

Agreement should also be tracked over time, not measured once at programme launch. Raters drift, rubrics get informal amendments in chat threads, and new raters absorb local habits. A monthly agreement sample — a fixed set of items re-labelled blind — catches drift while it is still a training conversation rather than a data-quality incident. Plot agreement per category on the same dashboard as quality itself; when the instrument wobbles, every number downstream wobbles with it, and the team should see that connection routinely.

## Comparisons & trade-offs
| Measure | Handles | Strength | Weakness |
|---|---|---|---|
| Percent agreement | Any | Intuitive | Inflated by dominant labels |
| Cohen's kappa | Two raters, categorical | Chance-corrected | Sensitive to prevalence |
| Fleiss' kappa | Many raters | Chance-corrected | Assumes same raters per item |
| Krippendorff's alpha | Many raters, missing data, ordinal | Most general | Less intuitive to stakeholders |
| Per-category agreement | Diagnosis | Finds broken categories | Needs enough items per category |

## Failure modes & traps
- **Reporting raw agreement only:** 90% agreement that is mostly chance.
- **Overall kappa hiding a broken category:** one label nobody can apply consistently.
- **Blaming raters for rubric gaps:** disagreement is usually a definition problem; read the items.
- **Adjudicating without updating the rubric:** same disagreement returns next batch.
- **Chasing kappa by collapsing categories:** merging labels raises agreement and destroys diagnostic value.
- **Expecting judge-human agreement above human-human:** the ceiling is set by your own rubric clarity.

## Interview follow-ups
**Q: Why not just percent agreement?**
A: Dominant labels inflate it; kappa corrects for chance. With 80% acceptable, 85% raw agreement is kappa 0.53 — moderate, a very different conclusion.

**Q: Kappa is 0.45. What do you do?**
A: Read disagreed items, find whether it is rubric ambiguity, category overlap or rater drift, clarify with anchored examples, retrain, re-measure per category.

**Q: What kappa do you need to ship decisions on labels?**
A: Depends on stakes; substantial (0.6+) for launch gating is a reasonable bar, higher for safety labels. Below that, fix the rubric before trusting the metric.

**Q: How does agreement relate to LLM judges?**
A: Human-human agreement is the ceiling; calibrate judge-human agreement against it, per category, and investigate where the judge diverges systematically.

**Q: Raters disagree because items are genuinely ambiguous. Then?**
A: Add an adjudication rule or an explicit "borderline" label with defined handling; do not force false precision into the data.

## Cheat sheet
- Agreement measures whether the rubric is a rulebook or an opinion.
- Kappa corrects for chance: (observed - chance) / (1 - chance).
- Read disagreed items; disagreement usually indicts definitions.
- Report per category; overall figures hide broken labels.
- Human-human agreement caps meaningful judge-human agreement.
- Clarify rubric, retrain, re-measure — in that loop.
