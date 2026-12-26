---
title: human evaluation operations (annotation workflows, quality control, cost)
group: TRACK B — AI Product Management (core to frontier)
order: 172
---

# Human evaluation operations (annotation workflows, quality control, cost)

## Definition
Human evaluation operations is the running of human labelling as a reliable production process: recruiting and training raters, designing annotation workflows and tooling, quality control through agreement measurement and gold items, throughput and cost management, and rater welfare. It is operations, not a favour asked of colleagues when a launch looms.

## Intuition
Labelling looks like "just read and click" until you need 5,000 consistent judgements by Friday across three languages, defensible to a regulator. Then it reveals itself as a small factory: hiring, training, quality inspection, shift planning, unit costs. Teams that treat it as a factory get trustworthy labels; teams that treat it as an errand get numbers they cannot defend.

## Diagram

```text
Items -> rater pool (train + qualify) -> label -> QC checks
  -> adjudicate disagreements -> gold labels; cost = time x labels/item
```

## How it works / Formal theory
Workflow design: task definition with anchored rubric and examples; qualification test before production labelling; interface showing exactly the context raters need — no more, to avoid bias, no less, to avoid guessing; batching to manage fatigue; double-labelling a sample for agreement; adjudication path for disagreements; gold items (known-answer cases) seeded invisibly to detect drift and inattention.

Quality control metrics: inter-rater agreement per category, gold-item accuracy per rater, label distribution drift over time, time-per-item outliers in both directions (too fast suggests clicking, too slow suggests confusion or interface problems). Raters who drift get retraining or removal; rubrics that produce disagreement get revision. Distinguish rater error from rubric error by reading disagreed items — the same discipline as agreement analysis.

Cost model:

```
cost per label = (rater hourly cost / items per hour) x labels per item
               + training + tooling + adjudication overhead
e.g. Rs 400/hr, 30 items/hr, 1.2 labels/item -> ~Rs 16/item before overhead
```

Throughput planning works backwards from decisions: launch gate needs N cases by date D at agreement kappa above K; staffing follows. Domain expertise trades against cost and scale: clinicians, lawyers and native speakers of low-resource languages are scarce and expensive, so reserve them for calibration, adjudication and high-stakes slices, with trained generalists handling volume under their rubric.

Welfare is operational, not decorative: adversarial and harmful content exposure needs rotation, opt-outs, session limits and support; exhausted or distressed raters produce worse labels and churn, taking training investment with them.

## Worked example
Hypothetical: a team needs 3,000 labelled conversations in two weeks for a launch gate, across English and Hindi, kappa at least 0.65. Pilot: trained raters average 25 items/hour, gold accuracy 92%, agreement 0.58 — below bar. Disagreement review shows one rubric boundary unclear; clarification plus retraining lifts agreement to 0.71. Staffing: 3,000 items x 1.2 labels = 3,600 labels; at 25/hour, 144 rater-hours; across 6 raters, 24 hours each over two weeks — feasible with buffer for adjudication. Cost at Rs 450/hour loaded: about Rs 65,000 plus tooling. The launch decision rests on labels whose quality is measured, not assumed.

Tooling choices quietly shape label quality. Interfaces that show one item at a time with the rubric anchored beside it, keyboard shortcuts for common labels, and immediate flagging of ambiguous items produce measurably better labels than spreadsheet labelling, where context is lost and errors are invisible. Invest in the annotation interface as seriously as in rater training; it is the factory floor, and factory floors determine defect rates as surely as worker skill does.

## Comparisons & trade-offs
| Rater pool | Cost | Expertise | Scale | Fits |
|---|---|---|---|---|
| In-house team | High opportunity cost | Deep product context | Low | Calibration, sensitive data |
| Trained vendor raters | Medium | Rubric-trained generalists | High | Volume labelling |
| Domain experts | Highest | Clinical/legal/linguistic | Low | High-stakes slices, adjudication |
| Crowd platforms | Low | Variable | Very high | Simple, non-sensitive tasks |
| LLM judge + human audit | Low at volume | Biased but consistent | Very high | Regression, triage |

## Failure modes & traps
- **No qualification or training:** labels reflect first impressions of the rubric.
- **Interface bias:** showing model identity, confidence or previous labels, anchoring raters.
- **Agreement unmeasured:** label quality assumed until a decision is challenged.
- **Fatigue ignored:** marathon sessions, harmful content without rotation; quality and retention collapse.
- **Expertise mismatch:** generalists labelling clinical or legal correctness beyond their competence.
- **Cost per label without overhead:** training, tooling and adjudication omitted, budgets blow up mid-programme.

## Interview follow-ups
**Q: How do you run human eval at quality?**
A: Anchored rubric, qualification, training, double-labelled sample for agreement, seeded gold items, adjudication, drift monitoring per rater and category.

**Q: How do you cost an annotation programme?**
A: Items needed, labels per item, items per hour from a pilot, loaded hourly cost, plus training, tooling and adjudication overhead. Pilot before promising dates.

**Q: Agreement below target — raters or rubric?**
A: Read disagreements first; usually rubric boundaries. Clarify, retrain, re-measure before replacing people.

**Q: When do you need domain experts?**
A: Where correctness itself requires expertise — medical, legal, financial advice — at least for calibration and adjudication, even if generalists handle volume.

**Q: How do you protect raters?**
A: Content warnings, rotation off harmful queues, session limits, opt-outs without penalty, and support access. Welfare is also label quality.

## Cheat sheet
- Labelling is a factory: training, QC, throughput, unit cost.
- Qualify raters; seed gold items; double-label a sample.
- Agreement per category; read disagreements before blaming raters.
- Cost per label includes training, tooling, adjudication overhead.
- Experts for calibration and high-stakes slices; generalists for volume.
- Rater welfare protects both people and label quality.
