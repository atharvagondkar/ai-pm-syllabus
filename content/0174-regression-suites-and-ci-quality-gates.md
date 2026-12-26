---
title: regression suites and CI quality gates
group: TRACK B — AI Product Management (core to frontier)
order: 174
---

# Regression suites and CI quality gates

## Definition
A regression suite is a fixed set of eval cases — especially every previously fixed failure — run automatically on each change to model, prompt, retrieval or tools. CI quality gates are the pass/fail rules attached to that suite in the delivery pipeline: merge or deploy is blocked, or requires explicit override, when quality, harm or cost metrics breach thresholds. Together they convert evals from reports into controls.

## Intuition
Software teams learned decades ago that "we fixed that bug" means nothing without a test that would catch its return. AI systems regress more subtly — a prompt edit for tone quietly breaks refund calculations — and more often, because models, data and prompts all change. The regression suite is the institutional memory that says: these specific failures must never come back, and we check every time, automatically, before users do.

## Diagram

```text
Code/prompt/model change -> CI runs regression suite -> quality gates
  pass -> merge/deploy;  fail -> block + show failing slices/cases
```

## How it works / Formal theory
Suite composition: must-pass cases (safety, compliance, past incidents — zero tolerance), golden-set slices (representative quality with statistical thresholds), and cost/latency checks. Tiering by speed and cost keeps CI usable: a fast smoke suite on every commit, the full suite on merge or nightly, expensive human-labelled evaluation on release candidates.

Gate design is statistics plus policy. For sampled quality metrics, gates must respect measurement noise: blocking deploys on a 1-point dip within standard error trains teams to override reflexively, destroying the gate's authority.

```
gate rule example:
must-pass suite: 100% required, no override without incident review
representative quality: block if drop > 2 points AND beyond noise band
harm-weighted failures: block on any increase in severity-5 category
cost per task: warn at +10%, block at +25% without approval
```

Overrides exist — emergencies happen — but are logged, time-boxed and reviewed; an override rate above a few percent means thresholds or the suite need work. Flaky cases (nondeterministic outputs flipping pass/fail) get quarantined, investigated and either stabilised with property checks or removed; a flaky gate is worse than none. Version everything the suite depends on: dataset, rubric, judge model and prompt, so a red build is attributable to the change under test, not measurement drift.

## Worked example
Hypothetical: a prompt change improves tone scores and passes manual review. CI regression: representative quality flat, must-pass suite fails two cases — a disclosure omitted in a lending answer, an old injection case succeeding again. Merge blocked. Investigation: the tone edit shortened responses and dropped a disclosure instruction's emphasis. Revised prompt restores disclosure, keeps tone gains, suite green. Total cost: one blocked merge. Without the gate: a compliance incident discovered by audit weeks later, plus an injection regression nobody would have retested manually. The suite paid for a year of its maintenance in one afternoon.

Suite runtime is a quality issue in its own right. A regression suite that takes three hours will be skipped, batched or resented into irrelevance, however good its cases. Parallelise execution, cache deterministic components, use smaller calibrated judges for smoke tiers, and publish suite duration as a tracked metric with an owner. Fast gates get run; slow gates get routed around, and a routed-around gate protects nothing.

## Comparisons & trade-offs
| Gate style | Protection | Friction | Failure mode |
|---|---|---|---|
| Must-pass zero tolerance | Safety, past incidents | Blocks on single case | Flaky case halts all delivery |
| Statistical threshold | Quality trends | Needs noise-aware rules | Thresholds gamed or ignored |
| Warn-only dashboards | Visibility | None | Nobody acts; decoration |
| Human release review | Judgement | Slow, inconsistent | Reviewer fatigue, rubber stamps |
| Tiered: smoke/full/release | Balanced | Pipeline design effort | Tiers drift out of sync |

## Failure modes & traps
- **Gate inside the noise band:** random dips block deploys; overrides become routine and the gate dies.
- **Flaky cases left in:** same code passes and fails; trust evaporates.
- **Suite never grows:** new incidents fixed but not added as cases; regressions return on schedule.
- **Judge drift unversioned:** red builds caused by measurement change, blamed on developers.
- **Override without review:** emergency path becomes the normal path.
- **Full suite too slow:** teams route around CI; tier by speed instead of abandoning gates.

## Interview follow-ups
**Q: What belongs in a regression suite?**
A: Every past incident and fixed failure as must-pass, representative golden slices for quality, adversarial cases, and cost/latency checks — tiered by speed.

**Q: How do you set gate thresholds?**
A: Zero tolerance for safety and must-pass; statistical thresholds beyond the noise band for sampled quality; explicit cost gates. Review override rates to recalibrate.

**Q: A gate blocks an urgent fix. Then?**
A: Logged, time-boxed override with named approver and a follow-up task; override frequency itself is a metric of gate health.

**Q: How do you handle flaky eval cases?**
A: Quarantine, diagnose nondeterminism, convert to property checks or stabilise sampling; never leave flakiness in a blocking gate.

**Q: CI evals versus production monitoring?**
A: CI prevents known failures returning; production monitoring discovers new ones. Each production failure feeds the suite, closing the loop.

## Cheat sheet
- Regression suite = institutional memory, checked automatically.
- Must-pass zero tolerance; statistical gates beyond noise for quality.
- Tier suites by speed: smoke, full, release-candidate.
- Every incident becomes a case; version dataset, rubric and judge.
- Overrides logged and reviewed; high override rate means fix the gate.
- Quarantine flaky cases immediately.
