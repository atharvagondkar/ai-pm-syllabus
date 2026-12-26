---
title: Harness changes are product changes: versioning & regression-testing the harness
group: Latest — Dec 2026 update
order: 352
---
# Harness changes are product changes: versioning & regression-testing the harness

## Definition

Harness changes are product changes is the operating principle that any modification to an agent's surrounding system — prompts, tool definitions, loop limits, compaction policy, verification checks, routing, model version, even tool error messages — can shift quality, cost and safety as much as a model swap, and therefore requires the same discipline: versioning, evaluation gates, staged rollout and rollback. The harness is not scaffolding around the product; for users, it is the product they experience.

## Intuition

A restaurant that changes its chef, menu, suppliers and kitchen layout in one week cannot explain why reviews fell. Agent teams do the equivalent constantly: tweak a prompt on Tuesday, add three tools on Wednesday, raise the step limit on Thursday, then wonder why success rates moved. Because model behaviour is probabilistic and interactions are non-linear — a new tool changes selection among old tools; a compaction change alters what the planner remembers — small harness edits have system-wide, hard-to-predict effects. Versioning plus evals converts superstition into engineering.

## Diagram

```text
harness change (prompt/tools/loop) = product change
        |
        v
version it --> regression evals --> staged rollout --> monitor
```

## How it works / Formal theory

Define a harness version as the complete configuration bundle: model identifier, system/developer prompts, tool schemas and descriptions, loop/budget parameters, memory/compaction settings, verification and policy rules, routing logic. Every run logs its harness version; every change increments it. Release process mirrors software: eval suite (golden tasks, regression cases from past incidents, adversarial slices) must pass thresholds; canary rollout to a cohort with live metrics compared against control; automatic rollback on guardrail breach.

```
quality delta = success(harness v+1) - success(harness v) on same eval set
regression catch rate = regressions caught pre-release / total regressions
canary decision: ship if primary metric non-inferior AND
  guardrails (cost, latency, incidents, escapes) within bounds
attribution: one meaningful change per version, or factorial design
```

Regression suites should grow from production failures: every incident becomes a permanent test case, so the harness cannot re-break the same way silently. Slice metrics by task type and customer segment — aggregate success can hide a catastrophic regression in a small, important slice. Cost and latency are release criteria alongside quality; a prompt change that adds 30% tokens for 0.5 points of success is a pricing decision, not an improvement. Configuration as code, reviewed like code, with changelogs users and support can read.

## Worked example

Hypothetical: a support agent team ships harness v42 adding five new tools and a rewritten system prompt simultaneously, without eval gating. Aggregate resolution holds, but billing-task success falls 11 points — new tools with overlapping descriptions confuse selection on billing queries — discovered three weeks later via complaints. The team adopts versioning discipline: v43 reverts tool descriptions only, eval suite (600 golden tasks including 80 billing) catches the regression pre-release, canary at 5% confirms recovery, full rollout follows. Hypothetical steady state a quarter later: regression catch rate 85%, mean time to detect quality shifts down from weeks to hours, and prompt edits from product, support and engineering finally stop overwriting each other because configuration is versioned and reviewed.

## Comparisons & trade-offs

| Practice | Change safety | Speed | Attribution | Fits |
|---|---|---|---|---|
| Edit prompts live | Low | Fastest | None | Prototypes only |
| Version + eval gate | High | Medium | Per version | Production agents |
| Canary by cohort | High, live evidence | Medium | Cohort comparison | Risky changes |
| Feature flags per component | High | Medium | Component-level | Large platforms |
| Full A/B test | Highest | Slowest | Causal | Major changes, high volume |

## Failure modes & traps

- **Bundled changes:** model + prompt + tools in one release; quality moves, nobody knows why.
- **Eval-free tweaks:** "just a wording change" that reroutes tool selection across the product.
- **Aggregate-only metrics:** overall success flat while a critical slice collapses.
- **Stale eval suites:** golden tasks from launch day, unrepresentative of current usage and failures.
- **No rollback path:** harness config not versioned, so reverting means archaeology.

## Interview follow-ups

**Q: Why treat prompt edits as releases?** A: They shift behaviour system-wide and interact with tools/routing; without versioning and evals, quality drift is undetectable and unattributable.

**Q: What is in a harness version?** A: Model, prompts, tool schemas/descriptions, loop/budget parameters, memory/compaction, verification/policy rules, routing — logged on every run.

**Q: How do you roll out safely?** A: Eval gate, canary cohort with guardrail metrics, staged expansion, automatic rollback on breach.

**Q: How do eval suites stay relevant?** A: Grow them from production incidents and sampled live tasks; refresh slices as usage shifts; retire cases that no longer represent real work.

**Q: Quality up, cost up 30% — ship?** A: That is a unit-economics decision: compare cost per successful task and willingness to pay per segment; possibly tier by customer or task value.

## Operating notes

Make harness versioning visible in every artefact the team already reads: traces, eval reports, incident reviews and customer-facing changelogs where behaviour changes materially. Require eval evidence in the pull request for any harness change, the way tests are required for code. Track regression catch rate and canary rollback frequency as team health metrics; a rising rollback rate signals eval suites are losing contact with production. Periodically prune golden cases that no longer represent usage, and add fresh production samples, so gates measure the product users actually have rather than the one launched last year.

## Cheat sheet

- Harness version = model + prompts + tools + loop + memory + verification + routing.
- Log version on every run; one meaningful change per version.
- Eval gate, canary, guardrails, rollback — software release discipline.
- Slice metrics; aggregates hide critical regressions.
- Every production incident becomes a permanent regression case.
