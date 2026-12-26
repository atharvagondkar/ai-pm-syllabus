---
title: LLM-as-judge calibration: agreement with humans, biases, judge model selection
group: Latest — Dec 2026 update
order: 371
---

# LLM-as-judge calibration: agreement with humans, biases, judge model selection

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
LLM-as-judge calibration is the process of validating an automated model grader against trusted human labels before its scores are allowed to gate launches, rank prompts, or trigger alerts. A judge receives an input, a candidate output (sometimes two), and a rubric, then emits a score, a preference, or a pass/fail verdict with a rationale. Calibration measures how often that verdict matches adjudicated human judgement, overall and per slice, and quantifies systematic biases: position bias (favouring the first or second answer), verbosity bias (rewarding length), self-preference (favouring outputs from its own model family), and style bias (rewarding confident formatting over correctness). An uncalibrated judge is not a metric; it is an opinion with an API.

## 2. Intuition
Think of the judge as a new analyst hired to grade thousands of answers a day. You would not trust their grades on day one. You give them a marked answer key, watch where they disagree with senior reviewers, discover they reward long answers, retrain them, and only then let them grade unsupervised — with spot checks forever. Calibration is that onboarding, repeated every time the judge model, rubric, or task distribution changes.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Agreement calibration | Judge vs human labels: raw agreement, Cohen's kappa, per-class precision/recall. | See failure table in section 9 |
| Bias catalogue | Position, verbosity, self-enhancement and style biases documented in Zheng et al. and mitigations for each. | See failure table in section 9 |
| Judge selection & versioning | Judge model, prompt and rubric are a versioned measurement system; changing any one re-baselines everything. | See failure table in section 9 |

### 3.1 Agreement calibration
Judge vs human labels: raw agreement, Cohen's kappa, per-class precision/recall. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Bias catalogue
Position, verbosity, self-enhancement and style biases documented in Zheng et al. and mitigations for each. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Judge selection & versioning
Judge model, prompt and rubric are a versioned measurement system; changing any one re-baselines everything. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="LLM-as-judge calibration: agreement with humans, biases, judge model selection diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Agreement</tspan><tspan x="95" dy="15">calibration</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Bias catalogue</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Judge selection &amp;</tspan><tspan x="485" dy="15">versioning</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Build a calibration set of 200–500 items with double human labels and adjudication, stratified by task type, difficulty, language, and known failure modes. Run the judge blind to which system produced each output. Report agreement beyond chance, not raw accuracy:

```
Cohen's kappa = (p_observed - p_chance) / (1 - p_chance)
pairwise accuracy = correct preferences / total pairs (ties excluded or half-counted)
position-flip rate = verdicts that change when A/B order is swapped / total pairs
```

Rules of thumb: kappa above 0.6 is usable for trend tracking, above 0.75 for launch gating on low-risk surfaces; below 0.4 the rubric or judge is broken. Audit bias directly: swap answer order and require flip rate under ~5%; pad a correct answer with filler and check the score does not rise; test outputs from the judge's own family against equally good rivals. Prefer pairwise comparison for ranking (humans and judges are both more reliable choosing than scoring absolutely) and rubric-based pointwise scoring for pass/fail gates, with each rubric criterion scored separately — groundedness, correctness, tone — rather than one blended 1–5. Decompose: a single score hides which dimension regressed. Pin judge model version, temperature (0 where supported), and rubric version on every score; a silent judge upgrade invalidates trend lines. Cost per judgement matters: a frontier judge at a few cents per call is fine for 500-item regression suites and ruinous for grading every production trace, so tier judges — cheap judge for volume, strong judge for calibration audits.

## 6. Deep mechanism: what experts actually manage
LLM-as-judge scales evaluation by substituting a model for human raters; Zheng et al. showed strong judges can match human agreement levels while exhibiting position, verbosity and self-enhancement biases. Calibration is therefore not optional: label a human gold set, measure agreement per failure class (judges are usually weakest exactly on subtle factual errors), test bias with swapped positions and padded answers, and re-calibrate on every judge/prompt/rubric change. Use judges for ranking and regression detection; keep humans for threshold decisions near the gate and for severe-failure classes. A judge scoring its own model family's outputs needs extra scepticism and ideally a cross-family check.

Evaluation is measurement engineering: define the construct, build an instrument, calibrate it, report uncertainty, and pre-commit decisions. Most eval failures are not statistical but definitional — the team never agreed what quality means, for whom, at what stakes. Expert practice separates representative measurement from challenge testing, keeps human judgement in the loop where consequences are severe, and treats every judge, rubric and dataset as a versioned artefact with known error.

## 7. Formal model (KaTeX)
$$
\kappa=\frac{p_o-p_e}{1-p_e}
$$

Cohen's kappa corrects observed agreement p_o for chance agreement p_e. Report kappa alongside raw agreement; 90% raw agreement can be kappa 0.4 when classes are imbalanced.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a support-answer feature grades 400 calibration items. Humans pass 72%. The judge passes 84%, agreeing on 82% of items. Chance agreement given those base rates is about 0.72×0.84 + 0.28×0.16 ≈ 0.65, so kappa = (0.82−0.65)/(1−0.65) ≈ 0.49 — too weak to gate. Slice analysis shows the judge passes long answers at 93% versus humans' 70%, a verbosity gap. After rewriting the rubric to score correctness and completeness separately, adding length-matched exemplars, and switching to a stronger judge, agreement rises to 90% and kappa to ~0.71. Order-swap flip rate is 4%. The team now gates launches on judge pass rate but keeps a weekly 100-item human audit; if kappa on the audit drops below 0.6, gating reverts to humans until recalibrated.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical calibration on 500 human-labelled answers, 12% failure rate: judge raw agreement 89%, but it catches only 54% of human-flagged failures (recall) while flagging 6% of good answers. Kappa = 0.52. Position-swap test flips 9% of pairwise verdicts; verbosity padding flips 7%. After rubric rewrite with failure-class definitions and two calibration examples per class: failure recall 78%, kappa 0.71, swap flips 3%. Judge is now fit for regression gating, still not for final launch sign-off on severe classes — a defensible, documented boundary.

## 9. Comparisons, trade-offs and failure modes
| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| Pairwise judge | Reliable ranking, less scale drift | No absolute quality bar; O(n²) for many candidates | Prompt/model A-vs-B decisions |
| Rubric pointwise | Pass/fail gates, per-dimension diagnosis | Score inflation, rubric gaming | Regression suites, launch gates |
| Human grading | Ground truth, catches novel failures | Slow, costly, inter-rater variance | Calibration sets, high-risk slices |
| Deterministic checks | Exact for format, citations, tool args | Blind to semantics | Schema, policy, numeric correctness |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Judge–generator collusion | **Judge–generator collusion:** the same model family generating and grading inflates scores; use a different family or prove parity on the calibration set. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Rubric leakage into training | **Rubric leakage into training:** optimising prompts against one judge overfits its quirks (Goodhart); rotate held-out human audits. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Base-rate illusion | **Base-rate illusion:** 90% agreement means little when 90% of items pass; always report kappa or per-class agreement. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Calibration decay | **Calibration decay:** product or user mix shifts, judge agreement silently rots; recalibrate on fresh production samples quarterly or after major launches. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Rationale theatre | **Rationale theatre:** fluent judge explanations are post-hoc and can contradict the score; trust the verdict statistics, not the prose. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Judge–generator collusion:** the same model family generating and grading inflates scores; use a different family or prove parity on the calibration set.
- **Rubric leakage into training:** optimising prompts against one judge overfits its quirks (Goodhart); rotate held-out human audits.
- **Base-rate illusion:** 90% agreement means little when 90% of items pass; always report kappa or per-class agreement.
- **Calibration decay:** product or user mix shifts, judge agreement silently rots; recalibrate on fresh production samples quarterly or after major launches.
- **Rationale theatre:** fluent judge explanations are post-hoc and can contradict the score; trust the verdict statistics, not the prose.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Threshold near observed score | Expand n or accept delay; do not move threshold | Launching on noise |
| Judge disagrees with humans on severe class | Humans decide severe class; judge for ranking | Automated blindness where it matters most |
| Aggregate passes, slice fails | Block or limited rollout excluding slice | Harming a segment invisibly |
| Score jumps suddenly | Suspect contamination or instrument change | Celebrating an artefact |

## 11. Code / artefact

```python
# Gate on lower confidence bound per slice, with paired comparison
import math
def lower_bound(p, n, z=1.96):
    se = math.sqrt(p * (1 - p) / n)
    return p - z * se

def gate(results, thresholds):
    verdicts = {}
    for slice_name, r in results.items():
        lb = lower_bound(r["success_rate"], r["n"])
        verdicts[slice_name] = {
            "point": r["success_rate"], "lower_95": round(lb, 4),
            "n": r["n"], "pass": lb >= thresholds[slice_name],
            "severe_rate": r["severe_rate"],
        }
    return verdicts  # ship only if every slice passes and severe rate is in budget
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| judge-human kappa | Directly tied to agreement calibration and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| failure-class recall of judge | Directly tied to bias catalogue and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| position-swap flip rate | Directly tied to judge selection & versioning and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| verbosity-padding flip rate | Directly tied to agreement calibration and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| judge cost per 1k verdicts | Directly tied to bias catalogue and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Would you trust a judge score to block a launch?** A: Only with a current calibration: kappa ≥0.7 on a stratified, adjudicated set, flip rate under 5%, per-slice agreement checked, judge version pinned — plus a human appeal path for borderline blocks.
**Q: Judge says quality rose 6 points after a prompt change. Real?** A: Check whether outputs got longer or more formatted (verbosity/style bias), rerun order-swapped, and confirm on a human-labelled subsample before claiming the gain.
**Q: How many calibration items do you need?** A: Enough for the decision: ~200 gives roughly ±7-point confidence on agreement; high-stakes gates or many slices push toward 500+ with at least 30–50 items per critical slice.
**Q: Cheap judge or frontier judge?** A: Calibrate both. If the cheap judge holds kappa within ~0.05 of the frontier one on your task, use it for volume and reserve the frontier judge for audits and disputed items.
**Q: The judge and humans disagree mainly on tone. What now?** A: That is a rubric-definition problem, not a model problem: tighten tone criteria with exemplars, or drop tone from the gate and measure it separately.

**Q: How large must your eval set be?** A: From the decision margin: to distinguish 85% from 87% needs roughly a thousand-plus items overall and adequate n per gated slice. State margins with every score.

**Q: When is LLM-as-judge sufficient?** A: For ranking, regression detection and high-volume screening after calibration (kappa, per-class recall, bias tests). Human adjudication remains for launch gates and severe failures.

**Q: How do you prevent eval gaming?** A: Frozen regression subsets, contamination canaries, rotating representative samples, and auditing sudden jumps. Optimising to the instrument is a governance failure, not a team failure.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Score 87% on n=400. Approximate 95% margin?

**Solution.** SE = sqrt(0.87x0.13/400) = 1.7 points; margin about plus/minus 3.3 points. An 85% gate is not proven passed.

**Problem 2.** Judge raw agreement 92% but failure recall 50%. Usable as launch gate?

**Solution.** No. With rare failures, raw agreement flatters. Gate on failure-class recall and kappa; use judge for screening with human review of flagged and sampled cases.

**Problem 3.** Two variants differ by 0.8 points on 600 paired items. Decide?

**Solution.** Use paired analysis (discordant pairs), check severe/slice effects and cost. A non-significant quality difference plus large cost saving can justify shipping; document the reasoning.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for llm-as-judge calibration and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Kappa: >0.75 gate-worthy, 0.6–0.75 trend-only, <0.4 broken.
- Always audit: order-swap flips, verbosity padding, self-preference.
- Pairwise for ranking; decomposed rubric scores for gates.
- Pin judge model + rubric version on every score; recalibrate after any change.
- 200–500 adjudicated, stratified items; weekly human spot audit in production.
- Split the bundle: Agreement calibration; Bias catalogue; Judge selection & versioning — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, NeurIPS 2023 Datasets and Benchmarks (arXiv:2306.05685) — position, verbosity and self-enhancement biases; agreement methodology.
- Cohen, A coefficient of agreement for nominal scales, Educational and Psychological Measurement, 1960 — kappa statistic.
- Primary practice sources to verify at use time: your model/provider evaluation documentation and internal incident/eval records; thresholds in this page are illustrative, not industry standards.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
