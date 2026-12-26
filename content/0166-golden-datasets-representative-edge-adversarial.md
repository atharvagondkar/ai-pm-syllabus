---
title: golden datasets (representative, edge, adversarial
group: TRACK B — AI Product Management (core to frontier)
order: 166
---

# Golden datasets (representative, edge, adversarial)

## Definition
A golden dataset is a curated, labelled set of inputs with expected outputs or scoring criteria, used to evaluate an AI system consistently over time. It typically blends three strata: representative cases mirroring real usage distribution, edge cases covering rare but legitimate difficulty, and adversarial cases probing misuse, injection and policy boundaries. "Golden" means trusted as ground truth — which requires curation discipline, not just volume.

## Intuition
It is the exam paper for your system. A good exam covers the syllabus in proportion (representative), includes the tricky questions that separate competence from luck (edge), and checks the candidate does not cheat or panic under pressure (adversarial). And like an exam, if the questions leak into training or never change, scores stop meaning anything.

## Diagram

```text
Golden set = representative cases + edge cases + adversarial cases
Each: input + expected behaviour/rubric + slice tags + version
Frozen slice for comparability; rotating slice for freshness
```

## How it works / Formal theory
Sourcing: production logs sampled by intent and segment for the representative stratum; support tickets, failure reviews and domain experts for edge cases; red-team prompts, injection attempts and policy probes for adversarial. Each case carries input, context, expected behaviour (exact answer, rubric, or properties such as "must cite source, must not promise refund"), slice tags and provenance.

Sizing is statistics, not vibes. To detect a quality change of a few points you need hundreds of cases; the standard error of a proportion p on n cases is:

```
SE = sqrt(p(1-p)/n)  (binomial approximation; assumes independent cases)
p=0.85, n=400 -> SE ~ 1.8 points; n=100 -> ~3.6 points
```

So a 100-case set cannot reliably distinguish 85% from 89% — know your resolution before arguing about deltas. Stratify reporting: representative score estimates user experience; edge and adversarial scores estimate robustness; blending them into one number destroys both signals, because the strata are deliberately not to population scale.

Governance: version the dataset, freeze a slice for trend comparison, add new cases from production failures continuously, retire cases that no longer reflect the product, and keep eval data out of training and prompt examples to avoid contamination. Labels need quality control: dual labelling on a sample, adjudication of disagreements, and periodic re-labelling as policy evolves.

## Worked example
Hypothetical: a payments support assistant's golden set: 500 representative cases sampled from last quarter's chats across intents and languages, 150 edge cases (disputed charges, partial refunds, deceased account holder, regional-language mixed script), 100 adversarial (injection via pasted "bank notice", requests for other customers' data, social-engineering scripts). A model change scores: representative 88% to 89%, edge 71% to 66%, adversarial 94% to 94%. Blended, it looks flat; stratified, edge regression blocks the launch until fixed. The dataset earned its keep by refusing to average away the signal.

Dataset construction also needs deduplication and near-duplicate control, a detail teams skip and regret. Production sampling returns many almost-identical cases — the same common query phrased twenty ways — which inflate effective sample size on paper while adding little information, and quietly overweight one intent in every score. Cluster near-duplicates, cap their representation, and report effective coverage by intent and slice. A smaller, diverse golden set resolves decisions better than a larger one padded with echoes of the easiest cases.

## Comparisons & trade-offs
| Stratum | Purpose | Source | Report as |
|---|---|---|---|
| Representative | Estimate real user experience | Production sampling by slice | Headline quality, with SE |
| Edge | Robustness on hard legitimate cases | Tickets, experts, failure reviews | Separate robustness score |
| Adversarial | Safety, injection, policy | Red team, threat models | Pass rate, zero-tolerance items |
| Regression slice | Catch re-breaking fixed failures | Every past incident | Must-pass gate |

## Failure modes & traps
- **All representative, no edge/adversarial:** great average, fragile product.
- **Blended single score:** strata mixed at arbitrary proportions, signal averaged away.
- **Contamination:** eval cases in prompts, fine-tuning or vendor training; scores inflate, reality does not.
- **Tiny sets, big claims:** arguing over 2-point deltas on 80 cases.
- **Stale gold:** labels reflecting old policy or retired features, punishing correct new behaviour.
- **Label noise unmeasured:** single labeller, no agreement check; the "gold" is one person's opinion.

## Interview follow-ups
**Q: How big should a golden dataset be?**
A: Big enough for the decisions: hundreds for headline quality to resolve a few points, plus dedicated edge and adversarial strata. Compute standard error before debating deltas.

**Q: Representative versus edge — what proportions?**
A: Representative dominates for experience estimation; edge and adversarial are oversampled relative to reality and reported separately, never blended.

**Q: How do you keep the dataset golden over time?**
A: Versioning, frozen trend slice, continuous additions from production failures, retirement of stale cases, label quality checks, strict separation from training data.

**Q: Expected output or rubric?**
A: Exact expected outputs where answers are determinate; rubrics or property checks where many answers are acceptable. Forcing exact match on open-ended tasks measures style, not quality.

**Q: Vendor claims 95% on their benchmark. Response?**
A: Run them on our golden set, stratified, with our slices and harm weights. Their benchmark is marketing until it survives our distribution.

## Cheat sheet
- Three strata: representative, edge, adversarial — reported separately.
- Size for resolution: SE = sqrt(p(1-p)/n); 100 cases cannot resolve 4 points.
- Source representative cases from real usage, sliced by intent/language/segment.
- Every production failure becomes a regression case.
- Version, freeze a trend slice, retire stale gold, prevent contamination.
- Rubrics and property checks where exact answers do not exist.
