---
title: LLM-as-judge calibration: agreement with humans, biases, judge model selection
group: Latest — Dec 2026 update
order: 371
---
# LLM-as-judge calibration: agreement with humans, biases, judge model selection

> L9. Evals as product specification (2026)

## Definition
LLM-as-judge calibration is the process of validating an automated model grader against trusted human labels before its scores are allowed to gate launches, rank prompts, or trigger alerts. A judge receives an input, a candidate output (sometimes two), and a rubric, then emits a score, a preference, or a pass/fail verdict with a rationale. Calibration measures how often that verdict matches adjudicated human judgement, overall and per slice, and quantifies systematic biases: position bias (favouring the first or second answer), verbosity bias (rewarding length), self-preference (favouring outputs from its own model family), and style bias (rewarding confident formatting over correctness). An uncalibrated judge is not a metric; it is an opinion with an API.

## Intuition
Think of the judge as a new analyst hired to grade thousands of answers a day. You would not trust their grades on day one. You give them a marked answer key, watch where they disagree with senior reviewers, discover they reward long answers, retrain them, and only then let them grade unsupervised — with spot checks forever. Calibration is that onboarding, repeated every time the judge model, rubric, or task distribution changes.

## Diagram

```text
human labels (adjudicated) --> measure judge agreement
        |  biases: position, verbosity, self-preference
        v
calibrated LLM judge --> scores at scale (recalibrate on drift)
```

Primary source: Zheng et al., Judging LLM-as-a-Judge (position/verbosity/self-enhancement biases), https://arxiv.org/html/2306.05685

## How it works / Formal theory
Build a calibration set of 200–500 items with double human labels and adjudication, stratified by task type, difficulty, language, and known failure modes. Run the judge blind to which system produced each output. Report agreement beyond chance, not raw accuracy:

```
Cohen's kappa = (p_observed - p_chance) / (1 - p_chance)
pairwise accuracy = correct preferences / total pairs (ties excluded or half-counted)
position-flip rate = verdicts that change when A/B order is swapped / total pairs
```

Rules of thumb: kappa above 0.6 is usable for trend tracking, above 0.75 for launch gating on low-risk surfaces; below 0.4 the rubric or judge is broken. Audit bias directly: swap answer order and require flip rate under ~5%; pad a correct answer with filler and check the score does not rise; test outputs from the judge's own family against equally good rivals. Prefer pairwise comparison for ranking (humans and judges are both more reliable choosing than scoring absolutely) and rubric-based pointwise scoring for pass/fail gates, with each rubric criterion scored separately — groundedness, correctness, tone — rather than one blended 1–5. Decompose: a single score hides which dimension regressed. Pin judge model version, temperature (0 where supported), and rubric version on every score; a silent judge upgrade invalidates trend lines. Cost per judgement matters: a frontier judge at a few cents per call is fine for 500-item regression suites and ruinous for grading every production trace, so tier judges — cheap judge for volume, strong judge for calibration audits.

## Worked example
Hypothetical: a support-answer feature grades 400 calibration items. Humans pass 72%. The judge passes 84%, agreeing on 82% of items. Chance agreement given those base rates is about 0.72×0.84 + 0.28×0.16 ≈ 0.65, so kappa = (0.82−0.65)/(1−0.65) ≈ 0.49 — too weak to gate. Slice analysis shows the judge passes long answers at 93% versus humans' 70%, a verbosity gap. After rewriting the rubric to score correctness and completeness separately, adding length-matched exemplars, and switching to a stronger judge, agreement rises to 90% and kappa to ~0.71. Order-swap flip rate is 4%. The team now gates launches on judge pass rate but keeps a weekly 100-item human audit; if kappa on the audit drops below 0.6, gating reverts to humans until recalibrated.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| Pairwise judge | Reliable ranking, less scale drift | No absolute quality bar; O(n²) for many candidates | Prompt/model A-vs-B decisions |
| Rubric pointwise | Pass/fail gates, per-dimension diagnosis | Score inflation, rubric gaming | Regression suites, launch gates |
| Human grading | Ground truth, catches novel failures | Slow, costly, inter-rater variance | Calibration sets, high-risk slices |
| Deterministic checks | Exact for format, citations, tool args | Blind to semantics | Schema, policy, numeric correctness |

## Failure modes & traps
- **Judge–generator collusion:** the same model family generating and grading inflates scores; use a different family or prove parity on the calibration set.
- **Rubric leakage into training:** optimising prompts against one judge overfits its quirks (Goodhart); rotate held-out human audits.
- **Base-rate illusion:** 90% agreement means little when 90% of items pass; always report kappa or per-class agreement.
- **Calibration decay:** product or user mix shifts, judge agreement silently rots; recalibrate on fresh production samples quarterly or after major launches.
- **Rationale theatre:** fluent judge explanations are post-hoc and can contradict the score; trust the verdict statistics, not the prose.

## Interview follow-ups
**Q: Would you trust a judge score to block a launch?** A: Only with a current calibration: kappa ≥0.7 on a stratified, adjudicated set, flip rate under 5%, per-slice agreement checked, judge version pinned — plus a human appeal path for borderline blocks.
**Q: Judge says quality rose 6 points after a prompt change. Real?** A: Check whether outputs got longer or more formatted (verbosity/style bias), rerun order-swapped, and confirm on a human-labelled subsample before claiming the gain.
**Q: How many calibration items do you need?** A: Enough for the decision: ~200 gives roughly ±7-point confidence on agreement; high-stakes gates or many slices push toward 500+ with at least 30–50 items per critical slice.
**Q: Cheap judge or frontier judge?** A: Calibrate both. If the cheap judge holds kappa within ~0.05 of the frontier one on your task, use it for volume and reserve the frontier judge for audits and disputed items.
**Q: The judge and humans disagree mainly on tone. What now?** A: That is a rubric-definition problem, not a model problem: tighten tone criteria with exemplars, or drop tone from the gate and measure it separately.

## Cheat sheet
- Kappa: >0.75 gate-worthy, 0.6–0.75 trend-only, <0.4 broken.
- Always audit: order-swap flips, verbosity padding, self-preference.
- Pairwise for ranking; decomposed rubric scores for gates.
- Pin judge model + rubric version on every score; recalibrate after any change.
- 200–500 adjudicated, stratified items; weekly human spot audit in production.
