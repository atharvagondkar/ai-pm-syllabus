---
title: Eval-gated launches & regression CI for prompts, models, tools and harness
group: Latest — Dec 2026 update
order: 376
---
# Eval-gated launches & regression CI for prompts, models, tools and harness

> L9. Evals as product specification (2026)

## Definition
Eval-gated launches make quality evidence a precondition for shipping: every change to prompt, model version, tools, retrieval, or agent harness runs a regression eval suite in CI, and rollout proceeds through canary stages only while quality gates hold. A gate is a pre-registered rule — metric, threshold, slice, minimum sample — that can block a release automatically. The discipline converts "we tested it and it seemed fine" into an auditable, repeatable decision that survives team turnover and deadline pressure.

## Intuition
Software teams would not ship code that fails unit tests. AI features change behaviour through prompts and model swaps that no compiler checks, so evals are the test suite for behaviour. The gate is the red build: sometimes annoying, always cheaper than discovering a regression from customers.

## Diagram

```text
any change (prompt/model/tools/harness) --> CI regression evals
        | pass                              | fail: block merge
        v
canary stages while gates hold --> full rollout / rollback
```

## How it works / Formal theory
Define the change surface: prompt edits, model upgrades (including silent provider updates — pin versions where possible), tool schema changes, retrieval index rebuilds, harness logic. Each triggers the suite: golden dataset scoring, trajectory checks, red-team library, latency and cost budgets. Gates combine absolute floors (task success ≥85%, zero critical safety failures) with regression deltas versus the current production version (no slice drops more than 3 points), because an absolute pass can still be a step backwards. Statistical honesty matters: with 300 eval items, a 2-point difference is noise. Use paired comparisons on identical items, report confidence intervals, and set delta thresholds above the noise floor:

```
SE of a rate p on n items ≈ sqrt(p(1−p)/n)   # p=0.85, n=300 → ~2.1 points
minimum detectable regression ≈ 2 × SE_paired  # paired designs shrink this
```

Flaky evals — nondeterministic judges, environment instability — must be measured (rerun unchanged code; flake rate above ~2% gets fixed or quarantined) or teams learn to ignore red builds, killing the gate. Rollout staging: offline suite → shadow mode (new version scores live traffic without serving) → canary 1–5% with online quality metrics → ramp with automatic rollback triggers on quality, latency, or cost SLO breach. Gate ownership sits with the PM: thresholds encode product risk appetite, and waivers require a named approver, a reason, and an expiry — never a silent override. Release cadence follows gate speed: a suite that takes six hours will be bypassed, so tier it — fast smoke suite (minutes) on every change, full suite nightly and pre-release.

## Worked example
Hypothetical: a team swaps to a cheaper model. Offline suite on 600 items: overall success 86.1% versus 87.0% current — within noise. But the Spanish-language slice (n=90) drops from 84% to 76%, and tool-argument errors double. The slice gate blocks launch. Investigation shows the cheaper model mishandles Spanish date formats in tool calls; a prompt fix plus argument validation recovers the slice to 83%. Shadow mode confirms parity on live traffic, canary at 5% holds quality and cuts cost per task 31%, and rollout completes. Without slice gates, the average would have shipped a regression concentrated on one user population.

## Comparisons & trade-offs
| Gate design | Strength | Risk |
|---|---|---|
| Absolute thresholds only | Clear quality bar | Ships regressions that stay above the floor |
| Delta vs production only | Catches backsliding | Slow drift downward, each step "within tolerance" |
| Absolute + slice deltas | Bar plus regression protection | More false blocks; needs sample-size discipline |
| Human sign-off only | Judgement for novel changes | Inconsistent, unscalable, deadline-fragile |
| Full suite on every commit | Maximum safety | Slow; teams bypass it |

## Failure modes & traps
- **Noise-chasing:** blocking or shipping on differences smaller than the confidence interval; pair items and pre-register thresholds.
- **Gate erosion:** frequent waivers and ignored flakes teach the team red means nothing; fix flakes, expire waivers.
- **Stale golden set:** the suite passes while production failures are of kinds the dataset never contained; promote real incidents into the suite.
- **Average-only gates:** regressions hide in language, tier, or task slices; gate critical slices explicitly.
- **Unpinned dependencies:** provider silently updates the model and behaviour shifts with no change on your side; pin versions and monitor online quality regardless.

## Interview follow-ups
**Q: Design launch gates for an agent feature.** A: Offline golden + trajectory + red-team suites with absolute floors and slice deltas, shadow mode, 5% canary with online quality/cost/latency triggers, automatic rollback, waiver process with expiry.
**Q: Eval suite takes 4 hours; team wants to skip it. Response?** A: Tier it: minutes-long smoke suite per change, full suite pre-release; parallelise and cache judge calls; a gate too slow to run is a gate that does not exist.
**Q: New model is 1 point worse overall but 40% cheaper. Ship?** A: Check significance and slices first; if the drop is noise and no critical slice regresses, the cost saving may fund quality elsewhere — decide against pre-registered thresholds, not vibes.
**Q: How do you handle a flaky gate blocking a hotfix?** A: Quarantine the flaky case with an owner and deadline, use the waiver path with named approval, and fix flakiness before the next release.
**Q: Who sets thresholds?** A: PM with engineering and risk owners, based on user harm per failure class; thresholds are product decisions expressed as numbers.

## Cheat sheet
- Gate every prompt/model/tool/retrieval/harness change; pin model versions.
- Absolute floors + slice deltas; zero tolerance for critical safety failures.
- n=300 → ~2-point SE; do not gate on noise. Pair items.
- Tier suites for speed; measure and fix flake rate.
- Shadow → canary → ramp, with automatic rollback and expiring waivers.
