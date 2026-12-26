---
title: LLM-as-judge (design, calibration against human labels, biases
group: TRACK B — AI Product Management (core to frontier)
order: 171
---

# LLM-as-judge (design, calibration against human labels, biases)

## Definition
LLM-as-judge uses a language model to score or compare outputs against a rubric, replacing or augmenting human raters. Done well, it makes evaluation fast, cheap and continuous. Done carelessly, it manufactures precise-looking numbers encoding the judge's biases. The discipline is design (rubric, prompt, output format), calibration (measuring agreement with human labels), and bias control.

## Intuition
A judge model is a junior examiner: tireless, consistent in its own way, and possessed of strong unexamined preferences — for longer answers, confident tone, familiar phrasing, and its own family's style. You would not let a junior examiner grade finals unsupervised on day one; you would mark alongside them, compare, and keep auditing. Calibration is that supervision, made statistical.

## Diagram

```text
Outputs -> LLM judge (rubric) -> scores;  sample -> human labels
Compare judge vs humans (kappa/correlation, per slice) -> calibrate
Judge trusted only where agreement is proven, esp. safety slices
```

## How it works / Formal theory
Design choices: pointwise rubric scoring versus pairwise comparison; rubric with anchored levels and examples; requiring the judge to cite evidence or reason before scoring (reasoning first generally improves consistency); structured output for parsing; temperature low for stability; judge model at least as capable as the system being judged, ideally from a different family to reduce self-preference.

Calibration: label a representative sample with humans, run the judge on the same items, and measure agreement — correlation for scores, kappa for categories, per-slice breakdowns. Human-human agreement is the ceiling. Where judge and humans diverge systematically, fix the rubric wording first, then judge prompt, then consider a different judge. Re-calibrate whenever the system, rubric or judge model changes; calibration is a perishable good.

Known biases to test explicitly: position bias in pairwise (preferring first/second), verbosity bias (longer wins), self-preference (own-family outputs), authority bias (confident tone, citations present regardless of correctness), and formatting bias. Mitigations: order swapping, length controls, blinding identity, evidence requirements, and adversarial calibration items designed to trigger each bias.

```
judge usefulness ~ agreement with humans x coverage x speed
report: kappa/correlation overall AND per slice AND per category
a judge at kappa 0.75 overall but 0.3 on safety items is not calibrated
```

Cost economics favour judges for volume: thousands of cases nightly, every prompt change regression-tested. Humans then concentrate on calibration samples, disagreements and novel failure discovery — the highest-judgement work.

## Worked example
Hypothetical: a team adopts a judge for support-answer quality. Initial judge-human kappa: 0.52. Error review shows the judge rewards long, thorough-looking answers that humans mark down for burying the actual answer, and misses missing-disclosure failures entirely. Rubric revision: separate dimensions for directness and disclosure, disclosure as a pass/fail gate, evidence citation required. Kappa rises to 0.74 overall, 0.81 on disclosure. The judge now scores 2,000 cases nightly; humans label 150 a week for calibration and review judge-flagged failures. The rubric got better for humans too — a common side effect worth expecting.

Judge prompts themselves need version control and change discipline equal to production prompts. A well-meaning tweak to judge instructions mid-quarter silently breaks trend comparability, and quality movements get attributed to the product when the ruler changed. Treat judge changes as measurement changes: version them, re-calibrate, dual-run old and new judges through a transition window, and annotate every chart. The judge is part of the instrument; instruments get calibrated, not casually adjusted.

## Comparisons & trade-offs
| Evaluator | Speed/cost | Consistency | Judgement | Role |
|---|---|---|---|---|
| Human raters | Slow, expensive | Varies; needs training | Best on nuance, stakes | Calibration, adjudication, discovery |
| LLM judge | Fast, cheap | High self-consistency | Biased in known ways | Volume scoring, regression |
| Programmatic checks | Instant | Perfect | Only listed properties | Format, policy, exact constraints |
| User feedback | Real but sparse | Noisy, self-selected | Ground truth of satisfaction | Sampling signal, online signal |

## Failure modes & traps
- **Uncalibrated judge:** scores trusted because they look precise.
- **Overall agreement hiding slice failure:** calibrated on average, wrong on safety or a language.
- **Self-preference:** judge from the same family as the system, unexamined.
- **Verbosity and position bias** deciding pairwise comparisons.
- **Rubric the judge cannot apply:** vague dimensions produce confident noise; if humans cannot agree, the judge cannot either.
- **Calibration decay:** system or judge changed, calibration assumed eternal.

## Interview follow-ups
**Q: How do you trust an LLM judge?**
A: Calibrate against human labels on representative samples, per slice and category, with human-human agreement as ceiling; re-calibrate on any change to system, rubric or judge.

**Q: Judge-human kappa 0.55. Ship decisions on it?**
A: Not for gating. Diagnose divergences, fix rubric first, use the judge for ranking and triage meanwhile, humans for decisions.

**Q: Which biases do you test?**
A: Position, verbosity, self-preference, authority/confidence, formatting — with adversarial calibration items and order swapping.

**Q: Pointwise or pairwise judging?**
A: Pairwise for relative choices, pointwise rubric for absolute thresholds and trends. Many programmes run both.

**Q: Judge model choice?**
A: At least as capable as the system judged, preferably different family, low temperature, structured output, evidence before score.

## Cheat sheet
- Judge = fast junior examiner with known biases; supervise statistically.
- Calibrate against human labels per slice; human agreement is the ceiling.
- Rubric fixes precede judge swaps; vague rubrics defeat any judge.
- Test position, verbosity, self-preference and authority biases explicitly.
- Humans for calibration and discovery; judge for volume and regression.
- Re-calibrate on every system, rubric or judge change.
