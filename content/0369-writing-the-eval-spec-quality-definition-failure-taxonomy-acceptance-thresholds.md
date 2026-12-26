---
title: Writing the eval spec: quality definition, failure taxonomy, acceptance thresholds
group: Latest — Dec 2026 update
order: 369
---

# Writing the eval spec: quality definition, failure taxonomy, acceptance thresholds

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
An eval spec is the product document that defines quality for an AI feature before it is measured: what "good" means per user and task, the failure taxonomy with severity levels, the datasets and methods that will detect each failure, and the acceptance thresholds that govern launch, iteration and rollback decisions. It is the eval equivalent of a PRD — written by the PM with engineering and domain experts — and it prevents the common failure of building a demo, then shopping for a metric it happens to pass.

## 2. Intuition
"You'll know quality when you see it" works for art, not for systems answering a million questions. Without a spec, every stakeholder carries a private definition of good, eval results become Rorschach tests, and launch decisions collapse into whoever argues loudest with the freshest anecdote. The spec forces the argument to happen early, on paper, where it is cheap: which failures are unforgivable, which are tolerable, what evidence would change our minds.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Quality definition | What 'good' means for this user, task and stakes — written before any dataset exists. | See failure table in section 9 |
| Failure taxonomy | Named, countable failure classes with severity; the taxonomy is the product's quality ontology. | See failure table in section 9 |
| Acceptance thresholds | Pre-committed numeric gates per slice, including worst-slice floors, not just averages. | See failure table in section 9 |

### 3.1 Quality definition
What 'good' means for this user, task and stakes — written before any dataset exists. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Failure taxonomy
Named, countable failure classes with severity; the taxonomy is the product's quality ontology. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Acceptance thresholds
Pre-committed numeric gates per slice, including worst-slice floors, not just averages. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Writing the eval spec: quality definition, failure taxonomy, acceptance thresholds diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Quality definition</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Failure taxonomy</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Acceptance</tspan><tspan x="485" dy="15">thresholds</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Components: **quality definition** per task slice (correctness, groundedness, tone, latency, cost — weighted by user impact); **failure taxonomy** (classes such as hallucinated fact, stale data, policy violation, tone failure, tool misuse, each with severity and examples); **measurement plan** (golden datasets, human review, LLM judges, production sampling, adversarial sets — matched to failure classes); **acceptance thresholds** (launch gates, guardrail limits, rollback triggers, per slice not just aggregate); **operating cadence** (who reviews results, how often, how failures feed dataset refresh).

```
launch gate example:
  correctness >= 90% overall AND >= 85% per critical slice
  severe failures (policy/safety) = 0 in eval, < 0.1% in production
  p95 latency <= 3s; cost per task <= budget
  no slice regresses > 2 points vs current production version
severity-weighted score = sum over failures (count x severity weight)
```

Thresholds must be set before seeing results, or they will be negotiated around whatever the system achieved. Slices matter: aggregate 92% can hide 60% on the enterprise segment that pays. Severity weighting stops teams optimising many trivial wins while a rare catastrophic failure persists. The spec also defines what evals cannot decide — brand risk, regulatory posture — and who owns those judgements, so metric success does not auto-launch a product nobody should ship.

## 6. Deep mechanism: what experts actually manage
An eval spec is a contract: population, task, quality dimensions, failure taxonomy with severities, slices, thresholds, and the decision each threshold triggers. Writing it forces the disagreements that otherwise surface at launch — is a fluent but unsupported answer a minor defect or a launch blocker? Expert practice: define severity by user consequence (financial loss, safety, embarrassment, inconvenience), set thresholds per slice with minimum sample sizes, and pre-commit to what happens on failure (block, ship with mitigation, ship to limited cohort). Thresholds set after seeing results are not thresholds; they are rationalisations with decimals.

Evaluation is measurement engineering: define the construct, build an instrument, calibrate it, report uncertainty, and pre-commit decisions. Most eval failures are not statistical but definitional — the team never agreed what quality means, for whom, at what stakes. Expert practice separates representative measurement from challenge testing, keeps human judgement in the loop where consequences are severe, and treats every judge, rubric and dataset as a versioned artefact with known error.

## 7. Formal model (KaTeX)
$$
\text{Ship iff }\forall s\in\text{slices}:\ \hat{q}_s - z\cdot SE(\hat{q}_s)\ \ge\ \tau_s
$$

Gate on the lower confidence bound per slice, not the point estimate, so small slices cannot pass by luck.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a PM writes the eval spec for an agent that drafts customer emails. Quality: factual accuracy about account state, policy compliance, tone, no invented commitments. Taxonomy: invented commitment (severe), wrong account fact (major), policy breach (severe), tone miss (minor), formatting (trivial). Measurement: 800-case golden set sliced by intent, LLM judge calibrated against human labels for tone, deterministic checks for account facts, weekly production sampling. Gates: zero severe failures in golden set, major-failure rate under 1%, tone pass 90%, latency p95 under 8s. First eval run: overall pass 91% but invented commitments in 1.8% of refund-intent cases — slice gate blocks launch, team adds a commitment-checking verifier, re-eval passes. The spec converted a launch argument into an engineering task.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical spec: overall task success at least 85% (lower 95% bound), no language slice below 78%, severe-failure rate below 0.5%, p95 latency under 4s. Candidate scores 87.2% overall on n=600 (SE about 1.4 points, lower bound 84.5% — fails the gate despite the headline), Hindi slice 76% on n=120. Decision per pre-commitment: no launch; expand Hindi eval to n=300 to distinguish real gap from noise, fix top severe-failure class. The spec converted an argument into arithmetic.

## 9. Comparisons, trade-offs and failure modes
| Approach | Quality definition | Launch decision | Weakness |
|---|---|---|---|
| Demo-driven | Implicit, shifting | Anecdote and enthusiasm | Unmeasurable, unrepeatable |
| Single aggregate metric | One number | Threshold on average | Hides slice catastrophes |
| Eval spec with taxonomy/slices | Explicit per task/severity | Pre-set gates per slice | Upfront PM/expert time |
| Pure human review | Expert judgement | Sampling-based | Slow, costly, inconsistent |
| Production A/B only | Business metrics | Experiment results | Users absorb failures first |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Thresholds after results | **Thresholds after results:** gates negotiated to fit whatever the system scored. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Aggregate-only gates | **Aggregate-only gates:** critical slice failure hidden inside a healthy average. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Taxonomy without severity | **Taxonomy without severity:** trivial and catastrophic failures counted alike, effort misallocated. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Unmeasurable quality claims | **Unmeasurable quality claims:** "delightful, trustworthy" with no operational definition or method. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Spec written once | **Spec written once:** failure classes from production never enter taxonomy or datasets. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Thresholds after results:** gates negotiated to fit whatever the system scored.
- **Aggregate-only gates:** critical slice failure hidden inside a healthy average.
- **Taxonomy without severity:** trivial and catastrophic failures counted alike, effort misallocated.
- **Unmeasurable quality claims:** "delightful, trustworthy" with no operational definition or method.
- **Spec written once:** failure classes from production never enter taxonomy or datasets.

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
| threshold pass/fail per slice | Directly tied to quality definition and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| severe-failure rate | Directly tied to failure taxonomy and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| eval sample size per slice | Directly tied to acceptance thresholds and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| spec change log | Directly tied to quality definition and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| time from result to decision | Directly tied to failure taxonomy and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Operating notes
Keep the eval spec beside the PRD and version them together, so scope changes visibly move quality gates. Review thresholds after launch with production data: tighten where capability allows, and investigate any gate that never binds or always binds, since both signal miscalibration. Publish eval results internally with slice breakdowns and failure examples, not only pass/fail, so teams learn the failure taxonomy by osmosis. Assign an owner for spec maintenance; an unowned spec freezes while the product moves, and frozen gates eventually certify the wrong thing.

## 14. Interview questions with model answers and follow-ups
**Q: Define quality for an agent feature in 10 minutes.** A: Name users/tasks, quality dimensions weighted by impact, failure taxonomy with severities, measurement per class, launch gates per slice, operating cadence.

**Q: Who owns the eval spec?** A: PM owns quality definition and thresholds; engineering owns measurement infrastructure; domain experts own failure taxonomy and labels.

**Q: How do you set thresholds without baseline data?** A: Risk-based absolutes for severe failures, competitor/current-process baselines for quality, and explicit review points to tighten as data arrives.

**Q: Aggregate passes, one slice fails — launch?** A: Only if the slice is explicitly deprioritised in the spec with stakeholder sign-off; otherwise the gate exists precisely to block this.

**Q: How does the spec evolve?** A: Production failures enter taxonomy and golden sets; thresholds tighten as capability grows; spec versioned with the product.

**Q: How large must your eval set be?** A: From the decision margin: to distinguish 85% from 87% needs roughly a thousand-plus items overall and adequate n per gated slice. State margins with every score.

**Q: When is LLM-as-judge sufficient?** A: For ranking, regression detection and high-volume screening after calibration (kappa, per-class recall, bias tests). Human adjudication remains for launch gates and severe failures.

**Q: How do you prevent eval gaming?** A: Frozen regression subsets, contamination canaries, rotating representative samples, and auditing sudden jumps. Optimising to the instrument is a governance failure, not a team failure.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 15. Practice problems with solutions
**Problem 1.** Score 87% on n=400. Approximate 95% margin?

**Solution.** SE = sqrt(0.87x0.13/400) = 1.7 points; margin about plus/minus 3.3 points. An 85% gate is not proven passed.

**Problem 2.** Judge raw agreement 92% but failure recall 50%. Usable as launch gate?

**Solution.** No. With rare failures, raw agreement flatters. Gate on failure-class recall and kappa; use judge for screening with human review of flagged and sampled cases.

**Problem 3.** Two variants differ by 0.8 points on 600 paired items. Decide?

**Solution.** Use paired analysis (discordant pairs), check severe/slice effects and cost. A non-significant quality difference plus large cost saving can justify shipping; document the reasoning.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for writing the eval spec and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 16. Cheat sheet
- Eval spec = quality definition + failure taxonomy/severity + measurement plan + thresholds + cadence.
- Set gates before seeing results; gate per critical slice, not just aggregate.
- Severity-weight failures; zero tolerance classes named explicitly.
- Match measurement method to failure class: deterministic, judge, human, adversarial.
- Production failures continuously refresh taxonomy and datasets.
- Split the bundle: Quality definition; Failure taxonomy; Acceptance thresholds — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 17. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, NeurIPS 2023 Datasets and Benchmarks (arXiv:2306.05685) — position, verbosity and self-enhancement biases; agreement methodology.
- Cohen, A coefficient of agreement for nominal scales, Educational and Psychological Measurement, 1960 — kappa statistic.
- Primary practice sources to verify at use time: your model/provider evaluation documentation and internal incident/eval records; thresholds in this page are illustrative, not industry standards.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
