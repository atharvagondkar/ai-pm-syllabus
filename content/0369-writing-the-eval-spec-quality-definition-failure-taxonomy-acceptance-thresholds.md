---
title: Writing the eval spec: quality definition, failure taxonomy, acceptance thresholds
group: Latest — Dec 2026 update
order: 369
---
# Writing the eval spec: quality definition, failure taxonomy, acceptance thresholds

## Definition

An eval spec is the product document that defines quality for an AI feature before it is measured: what "good" means per user and task, the failure taxonomy with severity levels, the datasets and methods that will detect each failure, and the acceptance thresholds that govern launch, iteration and rollback decisions. It is the eval equivalent of a PRD — written by the PM with engineering and domain experts — and it prevents the common failure of building a demo, then shopping for a metric it happens to pass.

## Intuition

"You'll know quality when you see it" works for art, not for systems answering a million questions. Without a spec, every stakeholder carries a private definition of good, eval results become Rorschach tests, and launch decisions collapse into whoever argues loudest with the freshest anecdote. The spec forces the argument to happen early, on paper, where it is cheap: which failures are unforgivable, which are tolerable, what evidence would change our minds.

## Diagram

```text
quality definition --> failure taxonomy (severity)
        |                       |
        v                       v
datasets + methods per failure --> acceptance thresholds
        (launch / iterate / rollback decided in advance)
```

## How it works / Formal theory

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

## Worked example

Hypothetical: a PM writes the eval spec for an agent that drafts customer emails. Quality: factual accuracy about account state, policy compliance, tone, no invented commitments. Taxonomy: invented commitment (severe), wrong account fact (major), policy breach (severe), tone miss (minor), formatting (trivial). Measurement: 800-case golden set sliced by intent, LLM judge calibrated against human labels for tone, deterministic checks for account facts, weekly production sampling. Gates: zero severe failures in golden set, major-failure rate under 1%, tone pass 90%, latency p95 under 8s. First eval run: overall pass 91% but invented commitments in 1.8% of refund-intent cases — slice gate blocks launch, team adds a commitment-checking verifier, re-eval passes. The spec converted a launch argument into an engineering task.

## Comparisons & trade-offs

| Approach | Quality definition | Launch decision | Weakness |
|---|---|---|---|
| Demo-driven | Implicit, shifting | Anecdote and enthusiasm | Unmeasurable, unrepeatable |
| Single aggregate metric | One number | Threshold on average | Hides slice catastrophes |
| Eval spec with taxonomy/slices | Explicit per task/severity | Pre-set gates per slice | Upfront PM/expert time |
| Pure human review | Expert judgement | Sampling-based | Slow, costly, inconsistent |
| Production A/B only | Business metrics | Experiment results | Users absorb failures first |

## Failure modes & traps

- **Thresholds after results:** gates negotiated to fit whatever the system scored.
- **Aggregate-only gates:** critical slice failure hidden inside a healthy average.
- **Taxonomy without severity:** trivial and catastrophic failures counted alike, effort misallocated.
- **Unmeasurable quality claims:** "delightful, trustworthy" with no operational definition or method.
- **Spec written once:** failure classes from production never enter taxonomy or datasets.

## Interview follow-ups

**Q: Define quality for an agent feature in 10 minutes.** A: Name users/tasks, quality dimensions weighted by impact, failure taxonomy with severities, measurement per class, launch gates per slice, operating cadence.

**Q: Who owns the eval spec?** A: PM owns quality definition and thresholds; engineering owns measurement infrastructure; domain experts own failure taxonomy and labels.

**Q: How do you set thresholds without baseline data?** A: Risk-based absolutes for severe failures, competitor/current-process baselines for quality, and explicit review points to tighten as data arrives.

**Q: Aggregate passes, one slice fails — launch?** A: Only if the slice is explicitly deprioritised in the spec with stakeholder sign-off; otherwise the gate exists precisely to block this.

**Q: How does the spec evolve?** A: Production failures enter taxonomy and golden sets; thresholds tighten as capability grows; spec versioned with the product.

## Operating notes

Keep the eval spec beside the PRD and version them together, so scope changes visibly move quality gates. Review thresholds after launch with production data: tighten where capability allows, and investigate any gate that never binds or always binds, since both signal miscalibration. Publish eval results internally with slice breakdowns and failure examples, not only pass/fail, so teams learn the failure taxonomy by osmosis. Assign an owner for spec maintenance; an unowned spec freezes while the product moves, and frozen gates eventually certify the wrong thing.

## Cheat sheet

- Eval spec = quality definition + failure taxonomy/severity + measurement plan + thresholds + cadence.
- Set gates before seeing results; gate per critical slice, not just aggregate.
- Severity-weight failures; zero tolerance classes named explicitly.
- Match measurement method to failure class: deterministic, judge, human, adversarial.
- Production failures continuously refresh taxonomy and datasets.
