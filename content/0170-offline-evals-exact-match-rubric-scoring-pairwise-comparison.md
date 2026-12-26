---
title: offline evals (exact match, rubric scoring, pairwise comparison)
group: TRACK B — AI Product Management (core to frontier)
order: 170
---

# Offline evals (exact match, rubric scoring, pairwise comparison)

## Definition
Offline evals measure system quality on fixed datasets before or outside production traffic. Three core scoring methods: exact match (output equals a reference, possibly after normalisation), rubric scoring (a human or model grades against defined criteria and levels), and pairwise comparison (a judge picks the better of two outputs, aggregated into win rates or ratings). Each answers a different question, and choosing wrongly manufactures misleading precision.

## Intuition
Exact match is a spelling test: unambiguous, narrow. Rubric scoring is a driving test: criteria, levels, examiner judgement. Pairwise comparison is a taste test between two recipes: easy to judge relatively, silent on whether either is actually good. A mature eval programme uses all three where each fits, the way a school uses spelling tests, driving tests and rankings for different purposes.

## Diagram

```text
Candidate output vs baseline -> exact match / rubric score / pairwise
  -> aggregate with uncertainty (SE) -> ship only if gap > noise
```

## How it works / Formal theory
Exact match suits determinate outputs: extracted fields, classifications, tool calls with canonical arguments, code that must pass tests. Normalise before comparing — whitespace, case, number formats, date formats — and consider semantic equivalence where formats legitimately vary. Its virtue is zero judge cost and perfect reproducibility; its vice is punishing correct answers in unexpected clothing, so it under-measures open-ended quality.

Rubric scoring suits judgement tasks. Quality hinges on rubric design: dimensions, anchored levels with examples, and severity rules. Scores can be absolute (1-5 per dimension) enabling thresholds and trend tracking, at the cost of rater or judge calibration work.

Pairwise comparison suits relative decisions — model A versus B, prompt v1 versus v2 — because judges compare more reliably than they score absolutely. Aggregate wins into win rates with confidence intervals, or fit Elo/Bradley-Terry ratings for many contenders. Control position bias by swapping order and averaging; a judge that prefers the first or longer answer will otherwise decide your roadmap.

```
win rate 54% on n=200 pairs: SE ~ 3.5 points (binomial approx., independent pairs) -> not yet a decision
win rate 58% on n=400 pairs: SE ~ 2.5 points -> probably real
```

Offline evals share limits: fixed datasets age, judges have biases, and none of it measures real user outcomes. They gate and compare; online metrics confirm.

## Worked example
Hypothetical: choosing between two models for a summarisation feature. Exact match is useless — many good summaries exist. Rubric scoring on 300 cases: model A averages 4.1, model B 4.0 on faithfulness, but raters disagree on what 4 versus 5 means, so the gap is within noise. Pairwise: judges prefer A in 57% of 400 comparisons, order-swapped, with faithfulness cited most often; A also costs 20% less. Decision: ship A, keep rubric scoring for absolute threshold monitoring in production sampling, because pairwise alone would not notice both models degrading together after a data change. Each method covered the others' blind spot.

A practical sequencing helps teams new to offline evals: begin with property checks and exact match where outputs are determinate, because they are cheap and unambiguous; add rubric scoring for the judgement dimensions users feel; introduce pairwise when a genuine model or prompt decision arrives. Building all three at once, before knowing which decisions they serve, produces infrastructure in search of a purpose. Each method should enter the programme attached to a named decision it will inform.

## Comparisons & trade-offs
| Method | Best for | Cost | Bias/failure |
|---|---|---|---|
| Exact match | Extraction, classification, tool args | Near zero | Punishes valid variation |
| Rubric scoring | Absolute quality, thresholds, trends | Rater/judge calibration | Scale drift, anchoring failures |
| Pairwise comparison | A/B model and prompt choices | Judge calls x pairs | Position/length bias, no absolute bar |
| Property checks | Must/must-not constraints | Rule writing | Only checks what you listed |

## Failure modes & traps
- **Exact match on open-ended tasks:** measuring phrasing conformity, calling it quality.
- **Unanchored rubrics:** 1-5 scales with no examples drift between raters and months.
- **Pairwise without order swapping:** position bias decides the winner.
- **Win rate without interval:** 52% on 100 pairs treated as a verdict.
- **Relative-only monitoring:** pairwise champion degrading in absolute terms, unnoticed.
- **Judge = contestant:** a model judging its own outputs, with self-preference unexamined.

## Interview follow-ups
**Q: Which scoring method for which task?**
A: Exact match for determinate outputs, rubric for absolute quality and thresholds, pairwise for relative model/prompt decisions. Most programmes need all three.

**Q: Why do judges prefer pairwise?**
A: Comparison is an easier judgement than absolute scoring, so agreement and consistency rise. The cost is losing the absolute bar.

**Q: How do you control pairwise bias?**
A: Swap presentation order, blind model identity, watch length correlation, use enough pairs for the interval to exclude 50% before deciding.

**Q: Rubric scores drift upward over time. Why?**
A: Rater leniency, judge prompt changes, or genuinely better outputs. Anchored examples, calibration sets and frozen reference outputs separate the causes.

**Q: Offline evals say ship; what else before launch?**
A: Slice and harm checks, cost/latency verification, shadow or canary exposure, online metrics and rollback triggers. Offline gates, online confirms.

## Cheat sheet
- Exact match: determinate outputs, normalised, zero judge cost.
- Rubric: absolute quality and thresholds; anchors prevent drift.
- Pairwise: relative decisions; swap order, report intervals.
- 54% wins on 200 pairs is not yet a decision.
- Relative methods cannot detect joint degradation; keep an absolute bar.
- Offline evals gate and compare; online metrics confirm.
