---
title: Eval-gated launches & regression CI for prompts, models, tools and harness
group: Latest — Dec 2026 update
order: 376
---

# Eval-gated launches & regression CI for prompts, models, tools and harness

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Eval-gated launches make quality evidence a precondition for shipping: every change to prompt, model version, tools, retrieval, or agent harness runs a regression eval suite in CI, and rollout proceeds through canary stages only while quality gates hold. A gate is a pre-registered rule — metric, threshold, slice, minimum sample — that can block a release automatically. The discipline converts "we tested it and it seemed fine" into an auditable, repeatable decision that survives team turnover and deadline pressure.

## 2. Intuition
Software teams would not ship code that fails unit tests. AI features change behaviour through prompts and model swaps that no compiler checks, so evals are the test suite for behaviour. The gate is the red build: sometimes annoying, always cheaper than discovering a regression from customers.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Regression CI | Prompt, model, tool, skill and harness changes all trigger the same eval suite automatically. | See failure table in section 9 |
| Gates vs reports | Blocking gates for severe regressions; advisory reports for noisy or exploratory metrics. | See failure table in section 9 |
| Flakiness & variance | Non-deterministic systems need repeated runs, tolerance bands and statistical tests, not single-run diffs. | See failure table in section 9 |

### 3.1 Regression CI
Prompt, model, tool, skill and harness changes all trigger the same eval suite automatically. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Gates vs reports
Blocking gates for severe regressions; advisory reports for noisy or exploratory metrics. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Flakiness & variance
Non-deterministic systems need repeated runs, tolerance bands and statistical tests, not single-run diffs. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Eval-gated launches &amp; regression CI for prompts, models, tools and harness diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Regression CI</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Gates vs reports</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Flakiness &amp; variance</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Define the change surface: prompt edits, model upgrades (including silent provider updates — pin versions where possible), tool schema changes, retrieval index rebuilds, harness logic. Each triggers the suite: golden dataset scoring, trajectory checks, red-team library, latency and cost budgets. Gates combine absolute floors (task success ≥85%, zero critical safety failures) with regression deltas versus the current production version (no slice drops more than 3 points), because an absolute pass can still be a step backwards. Statistical honesty matters: with 300 eval items, a 2-point difference is noise. Use paired comparisons on identical items, report confidence intervals, and set delta thresholds above the noise floor:

```
SE of a rate p on n items ≈ sqrt(p(1−p)/n)   # p=0.85, n=300 → ~2.1 points
minimum detectable regression ≈ 2 × SE_paired  # paired designs shrink this
```

Flaky evals — nondeterministic judges, environment instability — must be measured (rerun unchanged code; flake rate above ~2% gets fixed or quarantined) or teams learn to ignore red builds, killing the gate. Rollout staging: offline suite → shadow mode (new version scores live traffic without serving) → canary 1–5% with online quality metrics → ramp with automatic rollback triggers on quality, latency, or cost SLO breach. Gate ownership sits with the PM: thresholds encode product risk appetite, and waivers require a named approver, a reason, and an expiry — never a silent override. Release cadence follows gate speed: a suite that takes six hours will be bypassed, so tier it — fast smoke suite (minutes) on every change, full suite nightly and pre-release.

## 6. Deep mechanism: what experts actually manage
Eval-gated CI treats every behaviour-changing artefact — prompt, model version, tool schema, retrieval config, harness code — as a release candidate that must pass the same quality gates. Design tiers: fast smoke suite on every change (minutes), full suite nightly or pre-release, adversarial suite on changes touching tools/permissions. Handle non-determinism explicitly: fixed seeds where possible, multiple samples per item for high-variance tasks, and significance-aware comparisons so a 0.4-point wobble does not block a launch or wave through a regression. Gate overrides require named approver and written rationale; override frequency is itself a health metric for the gate design.

Evaluation is measurement engineering: define the construct, build an instrument, calibrate it, report uncertainty, and pre-commit decisions. Most eval failures are not statistical but definitional — the team never agreed what quality means, for whom, at what stakes. Expert practice separates representative measurement from challenge testing, keeps human judgement in the loop where consequences are severe, and treats every judge, rubric and dataset as a versioned artefact with known error.

## 7. Formal model (KaTeX)
$$
\Delta=\hat{q}_{new}-\hat{q}_{base},\quad \text{block if }\Delta < -\delta\ \text{and}\ |\Delta|>z\cdot SE_{\Delta}
$$

Block only when the drop exceeds both the tolerance delta and statistical noise; otherwise you are gating on randomness.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a team swaps to a cheaper model. Offline suite on 600 items: overall success 86.1% versus 87.0% current — within noise. But the Spanish-language slice (n=90) drops from 84% to 76%, and tool-argument errors double. The slice gate blocks launch. Investigation shows the cheaper model mishandles Spanish date formats in tool calls; a prompt fix plus argument validation recovers the slice to 83%. Shadow mode confirms parity on live traffic, canary at 5% holds quality and cuts cost per task 31%, and rollout completes. Without slice gates, the average would have shipped a regression concentrated on one user population.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: prompt change scores 86.1% versus baseline 87.0% on n=800 paired items. Paired analysis: discordant pairs 74 vs 88, difference not significant (p about 0.26); severe-failure slice unchanged; cost/query down 18%. Gate verdict: pass with advisory. Contrast a model swap scoring 88.4% overall but severe failures doubling 0.4% to 0.9% on the adversarial slice — blocked despite the headline gain. Both decisions are only defensible because thresholds and statistics were pre-specified.

## 9. Comparisons, trade-offs and failure modes
| Gate design | Strength | Risk |
|---|---|---|
| Absolute thresholds only | Clear quality bar | Ships regressions that stay above the floor |
| Delta vs production only | Catches backsliding | Slow drift downward, each step "within tolerance" |
| Absolute + slice deltas | Bar plus regression protection | More false blocks; needs sample-size discipline |
| Human sign-off only | Judgement for novel changes | Inconsistent, unscalable, deadline-fragile |
| Full suite on every commit | Maximum safety | Slow; teams bypass it |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Noise-chasing | **Noise-chasing:** blocking or shipping on differences smaller than the confidence interval; pair items and pre-register thresholds. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Gate erosion | **Gate erosion:** frequent waivers and ignored flakes teach the team red means nothing; fix flakes, expire waivers. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Stale golden set | **Stale golden set:** the suite passes while production failures are of kinds the dataset never contained; promote real incidents into the suite. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Average-only gates | **Average-only gates:** regressions hide in language, tier, or task slices; gate critical slices explicitly. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Unpinned dependencies | **Unpinned dependencies:** provider silently updates the model and behaviour shifts with no change on your side; pin versions and monitor online quality regardless. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Noise-chasing:** blocking or shipping on differences smaller than the confidence interval; pair items and pre-register thresholds.
- **Gate erosion:** frequent waivers and ignored flakes teach the team red means nothing; fix flakes, expire waivers.
- **Stale golden set:** the suite passes while production failures are of kinds the dataset never contained; promote real incidents into the suite.
- **Average-only gates:** regressions hide in language, tier, or task slices; gate critical slices explicitly.
- **Unpinned dependencies:** provider silently updates the model and behaviour shifts with no change on your side; pin versions and monitor online quality regardless.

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
| gate pass/block/override rate | Directly tied to regression ci and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| suite runtime | Directly tied to gates vs reports and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| flaky-test rate | Directly tied to flakiness & variance and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| regressions caught pre-launch | Directly tied to regression ci and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| override rationale completeness | Directly tied to gates vs reports and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Design launch gates for an agent feature.** A: Offline golden + trajectory + red-team suites with absolute floors and slice deltas, shadow mode, 5% canary with online quality/cost/latency triggers, automatic rollback, waiver process with expiry.
**Q: Eval suite takes 4 hours; team wants to skip it. Response?** A: Tier it: minutes-long smoke suite per change, full suite pre-release; parallelise and cache judge calls; a gate too slow to run is a gate that does not exist.
**Q: New model is 1 point worse overall but 40% cheaper. Ship?** A: Check significance and slices first; if the drop is noise and no critical slice regresses, the cost saving may fund quality elsewhere — decide against pre-registered thresholds, not vibes.
**Q: How do you handle a flaky gate blocking a hotfix?** A: Quarantine the flaky case with an owner and deadline, use the waiver path with named approval, and fix flakiness before the next release.
**Q: Who sets thresholds?** A: PM with engineering and risk owners, based on user harm per failure class; thresholds are product decisions expressed as numbers.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for eval-gated launches & regression ci for prompts, models, tools and harness and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Gate every prompt/model/tool/retrieval/harness change; pin model versions.
- Absolute floors + slice deltas; zero tolerance for critical safety failures.
- n=300 → ~2-point SE; do not gate on noise. Pair items.
- Tier suites for speed; measure and fix flake rate.
- Shadow → canary → ramp, with automatic rollback and expiring waivers.
- Split the bundle: Regression CI; Gates vs reports; Flakiness & variance — own and measure each separately.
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
