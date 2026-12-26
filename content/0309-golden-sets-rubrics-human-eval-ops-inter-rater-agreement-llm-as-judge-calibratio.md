---
title: Golden sets, rubrics, human eval ops, inter-rater agreement, LLM-as-judge calibration and biases
group: Latest — Dec 2026 update
order: 309
---
# Golden sets, rubrics, human eval ops, inter-rater agreement, LLM-as-judge calibration and biases

> L3. Evals, quality & AI operations for PMs (2026)

## Definition

A golden set is a curated, labelled collection of representative tasks with expected outcomes or scoring criteria, used to measure AI quality consistently across versions. Rubrics define what good means per dimension; human eval operations produce trustworthy labels; inter-rater agreement measures whether humans applying the rubric actually agree; and LLM-as-judge uses a model to score at scale, calibrated against those human labels with known biases. Together they are the measurement system every other AI claim depends on.

## Intuition

Without a golden set, every model change is an opinion contest. With a bad one — too easy, stale, leaked into training, labelled inconsistently — it is worse: false confidence with charts. Think of it as your product's weighing scale: it must cover the real distribution including hard and high-risk cases, be recalibrated as the product evolves, and never be quietly adjusted to make the current release look good.

## Diagram

```text
golden set (tasks + expected outcomes)
        |
        v
rubric --> human labels (agreement checked) --> calibrate LLM judge
        |                                              |
        +---------------- score every version ---------+
```

Primary source: Zheng et al., Judging LLM-as-a-Judge, https://arxiv.org/html/2306.05685

## How it works / Formal theory

Build the set from production sampling (stratified by task, segment, difficulty, risk), known failure cases, adversarial/red-team cases, and synthetic edge cases validated by humans. Size follows statistics: to detect a 3-point quality change around 85% with reasonable confidence you need several hundred cases per slice, not thirty demos. Rubrics score dimensions separately — correctness, groundedness, tone, policy compliance, completeness — with anchored examples per score level; binary pass/fail per dimension often beats vague 1–5 scales.

Human ops: trained raters, blind double-labelling on a sample, adjudication of disagreements, rater drift checks. Inter-rater agreement via Cohen's kappa:

```
kappa = (observed_agreement - chance_agreement) / (1 - chance_agreement)
kappa > 0.8 strong; 0.6-0.8 usable; < 0.4 rubric or training is broken
```

LLM-as-judge: prompt a strong model with rubric and reference where available; calibrate on human-labelled data, reporting judge-human agreement per dimension; use pairwise comparisons for relative quality and pointwise for gates. Known judge biases: position bias (prefers first/last answer), verbosity bias (longer = better), self-preference (favours its own model family's outputs), style-over-substance, and leniency drift across judge versions. Mitigations: randomise order, length controls, judge from a different family, anchored rubrics, periodic recalibration, and human audit of judge-passed samples. Version everything: golden set, rubric, judge model/prompt — a score change must be attributable to the product, not the ruler.

Operating cadence keeps the system honest. Refresh a portion of the golden set monthly from recent production so it tracks distribution shift, while keeping a frozen core for longitudinal comparison; report both. Quarantine any case that enters training or prompt examples — leaked cases must be retired from measurement. Budget for labelling as a permanent cost of goods, roughly proportional to release velocity and risk: high-risk domains need expert raters, not generic crowd labels. Publish an internal eval card per release: set version, slice sizes, kappa, judge calibration, known blind spots. When stakeholders dispute a score, the eval card turns the argument into a checkable claim about cases, not taste.

## Worked example

Hypothetical: a team claims quality rose from 81% to 88% after a model swap. Audit finds the golden set had 120 easy cases, judge was the same model family as the product, and answers got 40% longer — verbosity bias. Rebuilt system: 900 stratified cases including 150 hard/risk cases, rubric with five binary dimensions, double-labelled sample with kappa 0.74, judge from a different family calibrated to 89% human agreement, order randomised. True quality: 84% → 85.5%, with groundedness down 2 points on finance cases. The launch decision changes from celebrate to fix groundedness first. Measurement quality, not model quality, was the bottleneck.

## Comparisons & trade-offs

| Method | Scale | Trust | Cost | Blind spot |
|---|---|---|---|---|
| Human expert labels | Low | Highest | High | Slow, drift without ops |
| Crowd raters + rubric | Medium | Medium if kappa tracked | Medium | Domain nuance |
| LLM-as-judge calibrated | High | Medium-high per dimension | Low | Biases, judge version drift |
| Deterministic checks | High | High for checkable facts | Low | Only what is formalisable |
| User feedback signals | Very high | Low-medium | Low | Selection and effort bias |

## Failure modes & traps

- **Golden-set leakage:** eval cases in training/prompts; scores inflate silently.
- **Easy-set complacency:** demos and happy paths only; hard slices unmeasured.
- **Rubric mush:** "rate quality 1–5" with no anchors; kappa near zero.
- **Judge self-preference and verbosity bias** mistaken for product improvement.
- **Stale set:** last year's distribution judging this year's product.
- **Single-number reporting:** mean hiding a failing high-risk slice.

## Interview follow-ups

**Q1. How do you build a golden set?** A: Stratified production sample plus failures, adversarial and risk slices; sized for the delta I need to detect; versioned and refreshed.

**Q2. Raters disagree constantly. Fix?** A: Measure kappa per dimension, tighten rubric anchors with examples, retrain, adjudicate; low kappa means the definition of good is unclear.

**Q3. Can we just use LLM-as-judge?** A: Yes with calibration against humans, bias controls (order, length, different family), and ongoing audit; report judge-human agreement.

**Q4. Score jumped 7 points overnight?** A: Suspect the ruler first: set, rubric, judge version, leakage, verbosity shift; then believe the product improved.

**Q5. How often refresh?** A: Frozen core for trend plus rotating fresh production slice; retire leaked cases immediately.

## Cheat sheet

- Golden set: stratified, hard cases included, versioned, leak-free.
- Rubric: separate dimensions, anchored examples, binary where possible.
- Kappa >0.8 strong, <0.4 fix rubric/training.
- Judge biases: position, verbosity, self-preference — control and calibrate.
- Report slices, not just the mean; version the ruler with the product.
