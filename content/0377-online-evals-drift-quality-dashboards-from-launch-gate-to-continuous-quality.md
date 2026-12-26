---
title: Online evals, drift & quality dashboards: from launch gate to continuous quality
group: Latest — Dec 2026 update
order: 377
---

# Online evals, drift & quality dashboards: from launch gate to continuous quality

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Online evals are the continuous measurement of AI quality on live production traffic: sampled human and judge review of real interactions, drift detection on inputs and outputs, failure clustering, and quality dashboards sliced by task, language, customer tier, and model version. Where launch gates answer "may this ship?", online evals answer "is it still good, for whom, and what broke first?" — because user behaviour, data, and provider models all change after launch.

## 2. Intuition
A launch gate is a medical exam; online evals are the wearable that notices your resting heart rate creeping up. Most production quality loss is not a dramatic outage but slow drift — a new user segment, a changed document corpus, a provider model tweak — visible only to continuous measurement.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Online quality signals | Sampled judge/human scoring of live traffic, sliced by segment, language, version. | See failure table in section 9 |
| Drift detection | Input drift (topics, language mix), output drift (length, refusal rate), quality drift (scores). | See failure table in section 9 |
| Dashboards & alerts | Quality SLOs with alert thresholds tied to user impact and on-call response, not vanity charts. | See failure table in section 9 |

### 3.1 Online quality signals
Sampled judge/human scoring of live traffic, sliced by segment, language, version. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Drift detection
Input drift (topics, language mix), output drift (length, refusal rate), quality drift (scores). In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Dashboards & alerts
Quality SLOs with alert thresholds tied to user impact and on-call response, not vanity charts. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Online evals, drift &amp; quality dashboards: from launch gate to continuous quality diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Online quality</tspan><tspan x="95" dy="15">signals</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Drift detection</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Dashboards &amp; alerts</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Sample production traces for scoring: stratified random sampling (by task, language, tier) plus enriched sampling of suspicious cases (low confidence, user retries, escalations, negative feedback). Score with a calibrated judge for volume and humans for audits and novel failures. Dashboards show quality trend with confidence bands, not naked lines: a daily sample of 200 scored traces has roughly ±5-point noise at p=0.8, so alert on sustained shifts using control-chart logic or sequential tests rather than single-day dips. Drift detection covers three layers: input drift (topic mix, language mix, document sources changing), output drift (length, refusal rate, format), and quality drift (scored success by slice). Population stability index (PSI) is a common input-drift gauge: below 0.1 stable, 0.1–0.25 investigate, above 0.25 significant shift. Failure clustering groups low-scored traces by embedding or error taxonomy so the weekly review fixes the biggest cluster, not the loudest anecdote. The operating loop: dashboard → weekly failure review → top cluster becomes golden-set cases and a fix → fix verified offline and watched online → fix-to-recovery time tracked. Tie alerts to SLO burn: page on fast quality collapse, ticket on slow erosion. Every incident and every newly discovered failure class feeds the offline regression suite, closing the loop between online discovery and pre-launch prevention.

## 6. Deep mechanism: what experts actually manage
Launch gates certify a moment; online evals police a process. Sample production traffic for continuous scoring (judge-scored with human audit), monitor input/output distributions for drift, and alert on quality deltas by slice — a global average can stay flat while one language or enterprise tenant degrades. Distinguish three drift sources with different owners: user behaviour change (product), upstream data change (integrations), and silent model/provider change (vendor management). Version attribution on every trace is what makes drift diagnosable; without it, every quality dip becomes an archaeology project. Set alert thresholds from user-impact math, and rehearse the response: rollback, route to fallback model, tighten abstention.

Evaluation is measurement engineering: define the construct, build an instrument, calibrate it, report uncertainty, and pre-commit decisions. Most eval failures are not statistical but definitional — the team never agreed what quality means, for whom, at what stakes. Expert practice separates representative measurement from challenge testing, keeps human judgement in the loop where consequences are severe, and treats every judge, rubric and dataset as a versioned artefact with known error.

## 7. Formal model (KaTeX)
$$
\text{PSI}=\sum_i (a_i-e_i)\ln\frac{a_i}{e_i}
$$

Population Stability Index compares actual vs expected distribution across buckets; values above roughly 0.2 conventionally signal major shift worth investigating.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a summarisation feature holds 88% judge-scored quality for six weeks, then slides to 82% over ten days with no deploys on the team's side. Slice view: quality for PDFs over 50 pages fell from 85% to 63%; input drift shows long-document share rose from 8% to 19% after a customer onboarding. PSI on document length is 0.31. Clustering shows truncation: summaries omit final sections. Fix: chunked summarisation with section coverage checks for long documents. Quality on the slice recovers to 84% within a week; the long-document cases join the golden set, and a slice alert (long-doc quality, 3-day rolling) is added so the next mix shift pages earlier.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: overall quality score flat at 86% for three weeks, but slice view shows one enterprise tenant down 11 points after their document corpus migrated and ACL metadata changed, and Spanish queries down 6 points as traffic mix shifted to a new dialect region. PSI on intent distribution hits 0.24. Response: tenant-specific ingestion fix, Spanish golden slice expansion, no global rollback. Without slice dashboards the team would have shipped two unrelated prompt changes chasing a flat average.

## 9. Comparisons, trade-offs and failure modes
| Signal | Latency | Cost | Blind spot |
|---|---|---|---|
| Judge-scored sampled traces | Hours | Low per trace | Judge bias; novel failure classes |
| Human audit sample | Days | High per label | Small samples, slow |
| Implicit signals (retry, edit, escalate) | Minutes | Near zero | Ambiguous meaning; gaming |
| Input/output drift metrics | Minutes | Near zero | Drift ≠ quality loss by itself |
| User complaints/support tags | Days | Already paid | Vocal minority; lagging |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Dashboard without an owner | **Dashboard without an owner:** charts nobody reviews weekly; assign the failure review and cluster-fix loop explicitly. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Alerting on noise | **Alerting on noise:** daily samples are small; use rolling windows, confidence bands, and burn-rate logic or alerts get muted. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Sampling bias | **Sampling bias:** scoring only traces with feedback over-represents unhappy users; keep a true random stratum. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Judge drift masquerading as quality drift | **Judge drift masquerading as quality drift:** pin judge versions and audit agreement so measurement change is not mistaken for product change. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Fixing anecdotes | **Fixing anecdotes:** the loudest failure is rarely the biggest cluster; rank by volume × severity. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Dashboard without an owner:** charts nobody reviews weekly; assign the failure review and cluster-fix loop explicitly.
- **Alerting on noise:** daily samples are small; use rolling windows, confidence bands, and burn-rate logic or alerts get muted.
- **Sampling bias:** scoring only traces with feedback over-represents unhappy users; keep a true random stratum.
- **Judge drift masquerading as quality drift:** pin judge versions and audit agreement so measurement change is not mistaken for product change.
- **Fixing anecdotes:** the loudest failure is rarely the biggest cluster; rank by volume × severity.

Quality dashboards earn their keep when tied to decisions: release go/no-go, rollback triggers, staffing of the failure-review loop, and roadmap prioritisation of the biggest failure cluster. Every panel should answer a named question for a named owner; panels without owners get deleted. Review cadence matches signal speed — automated alerts for collapses, weekly human review for clusters and drift, monthly trend review for investment decisions — so the system produces actions at three tempos rather than one undifferentiated stream of charts.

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
| online quality by slice | Directly tied to online quality signals and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| drift PSI by signal | Directly tied to drift detection and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| alert precision (actionable/total) | Directly tied to dashboards & alerts and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| time to detect quality incident | Directly tied to online quality signals and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| sample rate for online scoring | Directly tied to drift detection and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Quality dropped 4 points this week, no deploys. Diagnose.** A: Check sample size and significance, slice by task/language/tier/version, look at input drift (mix shift), provider model changes, retrieval corpus changes, and judge version — in that order.
**Q: How much production traffic do you score?** A: Enough for slice-level precision within the alert window: detecting a 5-point drop needs a few hundred scored traces per critical slice per window; enrich suspicious cases on top of a random base.
**Q: What goes on the quality dashboard?** A: Scored success by slice with confidence bands, drift indicators, top failure clusters, cost/latency alongside quality, and fix-to-recovery time.
**Q: Online evals versus A/B tests?** A: Online evals monitor absolute quality continuously; A/B tests compare variants causally. You need monitoring to notice breakage and experiments to attribute improvements.
**Q: When do you page someone for quality?** A: Fast SLO burn — critical slice collapse or safety failures; slow erosion becomes a ticket with an owner and deadline.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for online evals, drift & quality dashboards and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Stratified random sample + enriched suspicious cases; judge for volume, humans for audit.
- Show confidence bands; alert on sustained shifts, not daily noise.
- Drift layers: input mix, output shape, scored quality. PSI >0.25 = significant.
- Weekly failure review fixes the biggest cluster; promote cases to the golden set.
- Pin judge versions so measurement drift is not read as product drift.
- Split the bundle: Online quality signals; Drift detection; Dashboards & alerts — own and measure each separately.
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
