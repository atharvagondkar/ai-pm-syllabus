---
title: Golden dataset design & refresh: representativeness, edge/adversarial slices, contamination
group: Latest — Dec 2026 update
order: 370
---
# Golden dataset design & refresh: representativeness, edge/adversarial slices, contamination

## Definition

A golden dataset is a curated, labelled set of representative and edge-case inputs with expected outputs or grading criteria, used to evaluate AI systems before launch and on every change. Designing one well means sampling the real distribution of users, tasks and risks; deliberately over-weighting edge and adversarial slices; maintaining label quality through reviewer agreement; refreshing as usage and products drift; and guarding against contamination — evaluation data leaking into training or tuning, which inflates scores while real quality stagnates.

## Intuition

A golden set is the exam the system must pass. If the exam only contains questions from last year's textbook, easy questions, or questions the student has already seen with answers, a high score proves nothing. Good exam design is unglamorous and decisive: representative sampling, hard sections weighted by consequence, marking schemes markers agree on, fresh questions each term, and strict separation between teaching material and test material.

## Diagram

```text
real distribution + edge/adversarial slices (over-weighted)
        |
        v
labelled golden set --> version, refresh, check contamination
```

## How it works / Formal theory

Sourcing: production logs (sampled, privacy-reviewed), support tickets, expert-written cases, synthetic generation for rare slices, adversarial/red-team cases. Slicing: by user segment, task type, difficulty, risk/severity, language, and known failure classes — each slice large enough for meaningful measurement. Labelling: expected outputs where deterministic, rubrics where judgement-based, multiple raters with adjudication for ambiguous cases. Refresh: scheduled rotation, new production failures added continuously, stale cases retired as product behaviour intentionally changes.

```
slice size for detecting delta d at rate p:
  n approx (z^2 x p(1-p)) / d^2   (per slice, rough planning)
inter-rater agreement: Cohen's kappa; investigate slices below ~0.6
eval-production correlation: do golden-set gains predict live gains?
contamination checks: overlap tests vs training/tuning corpora,
  canary strings, held-out private slices never shared with builders
coverage = production task types represented / total task types
```

Contamination is the silent killer: golden cases pasted into prompts as examples, fine-tuning data overlapping eval, or teams iterating against the test set until it is memorised by the system design. Defences: held-out private slices, access controls, rotation, and periodic fresh-case audits where performance on new cases is compared with the standing set — a widening gap signals overfitting. Dataset versioning ties every eval result to the exact set version, so score changes are attributable to system or dataset, never ambiguous.

## Worked example

Hypothetical: a support-agent golden set grows from 200 hand-written happy-path cases to 1,500 cases: 60% sampled from production (stratified by intent/segment), 20% edge cases from tickets and incidents, 10% adversarial, 10% expert-written for rare high-severity intents. Labelling uses rubrics with dual rating on judgement slices; kappa rises from 0.52 to 0.78 after rubric clarification workshops. Quarterly refresh replaces 25% of cases and adds every severe production failure. A contamination audit finds 40 cases had leaked into a few-shot prompt; removing them drops reported score 3 points — an honest number the team prefers. Eval gains now correlate with production CSAT movement, which the old set never predicted.

## Comparisons & trade-offs

| Dataset style | Representativeness | Edge coverage | Maintenance | Risk |
|---|---|---|---|---|
| Hand-written happy path | Low | Low | Low | False confidence |
| Production-sampled | High | Natural frequency only | Privacy review | Rare risks under-sampled |
| Stratified + edge/adversarial | High, weighted | Deliberate | Ongoing curation | Weighting disputes |
| Synthetic only | Model-biased | Broad but shallow | Cheap | Tests the generator's imagination |
| Live A/B as eval | Perfect | Real | Experiment infra | Users absorb failures |

## Failure modes & traps

- **Contamination:** eval cases in training/prompts; scores inflate, production disappoints.
- **Happy-path bias:** easy representative cases crowd out rare catastrophic ones.
- **Label noise:** raters disagree, rubric vague; system optimised against noise.
- **Stale set:** product and usage drifted; exam tests last year's job.
- **Slice starvation:** critical segment has 12 cases; its score is statistical noise treated as signal.

## Interview follow-ups

**Q: Present an eval plan with dataset design.** A: Source mix, slice taxonomy with sizes, labelling process and agreement targets, refresh cadence, contamination defences, thresholds and go/no-go rule.

**Q: How large should slices be?** A: Sized to detect decision-relevant deltas at the slice's base rate; tiny slices get pooled, oversampled, or explicitly labelled directional.

**Q: How do you prevent contamination?** A: Held-out private slices, access control, overlap checks, canaries, rotation, and fresh-case audits comparing new versus standing performance.

**Q: Production data in golden sets — privacy?** A: Consent/policy review, PII redaction, access controls, retention limits; synthetic substitutes where real data cannot be used.

**Q: When do you retire cases?** A: When intended behaviour changes, cases stop representing usage, or labels are disputed beyond repair — versioned, never silently.

## Operating notes

Govern the golden set like a regulated asset: access controls, version history, labelling guidelines, refresh calendar and contamination audits with named owners. Track slice sizes and agreement rates on a dashboard, and retire or repair slices whose labels raters cannot apply consistently. Compare standing-set performance with fresh-case performance quarterly; divergence is the overfitting alarm. Budget curation time explicitly in roadmaps — dataset maintenance deferred is eval credibility spent. When scores are reported to leadership, report dataset version and slice composition alongside, so a number never travels without its provenance.

## Cheat sheet

- Golden set = representative core + deliberate edge/adversarial slices, labelled with agreement.
- Slice by segment, task, difficulty, risk; size slices for detectable deltas.
- Refresh continuously; production failures become permanent cases.
- Contamination defences: held-out slices, access control, rotation, fresh-case audits.
- Version the dataset; every score cites its set version.
