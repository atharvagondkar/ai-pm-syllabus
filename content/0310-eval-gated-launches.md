---
title: Eval-gated launches
group: Latest — Dec 2026 update
order: 310
---
# Eval-gated launches

> L3. Evals, quality & AI operations for PMs (2026)

## Definition

An eval-gated launch makes release conditional on measured quality thresholds rather than dates or demos: offline evals on golden sets, shadow mode on live traffic without user impact, canary rollout to a small percentage with online metrics, and pre-agreed rollback triggers. Regression suites run in CI so prompt, model, retrieval or policy changes cannot silently degrade quality. The gate is a contract agreed before results arrive — what must pass, on which slices, with what sample sizes, and who can override.

## Intuition

AI changes are not like code changes: swapping a model or editing a prompt can improve average quality while breaking a critical slice, and nobody can eyeball ten thousand behaviours. Eval gates replace launch-day optimism with staged evidence. Each stage buys information at increasing realism and risk: offline is safe but artificial, shadow is real but consequence-free, canary is real with bounded blast radius. Skipping stages is borrowing confidence you have not earned.

## Diagram

```text
change --> offline evals --> shadow --> canary --> full rollout
              | fail            | fail     | fail
              +---- block / rollback triggers (pre-agreed) ----+
```

## How it works / Formal theory

Stage 1, offline gate: golden-set scores per slice (task, segment, risk tier) must meet thresholds and not regress beyond tolerance versus the current production version; cost/latency budgets included. Stage 2, shadow: new version processes mirrored live traffic, outputs logged and compared, no user exposure; measures distribution match, disagreement rate, latency under real load. Stage 3, canary: 1–5% of users, online metrics — task success, acceptance/edit/override rates, escalation, complaints, cost per success — with statistical guardrails and minimum sample sizes before promotion. Stage 4, progressive rollout with automatic rollback triggers.

Gate design specifics:

```
promote if: slice_quality >= threshold AND regression <= tolerance
            AND cost_per_success <= budget AND safety_violations == 0 (high-risk)
rollback if: error_rate or complaint_rate exceeds trigger for T minutes
```

Regression suites in CI run on every prompt/model/tool change; a failing suite blocks merge like a failing unit test. Include adversarial and policy cases, not only happy paths. Define override process in advance: who can waive a gate, with what written risk acceptance, because schedule pressure will test it. Feature flags decouple deployment from exposure and enable instant rollback without redeploy. Post-launch, production failures feed back into the golden set, closing the loop.

Sample-size honesty separates real gates from ritual. A canary of 200 users cannot detect a 2-point quality drop; compute required samples from baseline rates and the smallest regression worth catching, and let the canary run until it has power or accept a wider tolerance explicitly. Sequential monitoring with pre-set stopping rules prevents both premature promotion on lucky early data and endless canaries. Also gate the whole system, not just the model: retrieval index changes, tool schema updates, policy edits and judge changes all alter behaviour and belong behind the same regression suite. Version the full bundle — model, prompt, tools, index, policy — so rollback restores a known-good combination, not a guess.

## Worked example

Hypothetical: a support agent v2 scores +4 points offline overall but −6 on refund-policy cases, a high-risk slice. The gate blocks launch despite the headline gain. After a retrieval fix, offline passes; shadow mode on 100% mirrored traffic shows disagreement with v1 on 11% of cases, sampled review favouring v2, latency p95 within budget. Canary at 3% for four days: resolution rate +2.1 points, escalation flat, cost per resolution +6% within the 10% budget. Rollout proceeds to 25%, then 100%, with rollback trigger armed at complaint rate 1.5× baseline. Two weeks later a prompt tweak fails the CI regression suite on policy cases and is blocked before users see it — the gate working as designed.

## Comparisons & trade-offs

| Stage | Realism | User risk | Catches | Misses |
|---|---|---|---|---|
| Offline golden set | Low-medium | None | Regressions, slice failures | Distribution shift |
| Shadow mode | High | None | Real-traffic disagreement, latency | User reaction, outcomes |
| Canary 1–5% | Full | Bounded | Online metrics, complaints | Rare-event failures |
| Full launch + monitoring | Full | Full | Everything, late | Prevention |
| A/B test | Full | Half exposed | Causal lift | Safety absolutes |

## Failure modes & traps

- **Gate theatre:** thresholds set after seeing results, or waived routinely under deadline pressure.
- **Mean-only gates:** overall pass hiding high-risk slice regression.
- **Underpowered canary:** tiny sample, promotion on noise.
- **No rollback plan:** triggers undefined, flags missing, rollback untested.
- **CI suite rot:** regression cases stale or leaked into prompts, always green.
- **Shadow without review:** disagreement logged, never sampled or judged.

## Interview follow-ups

**Q1. Design a launch process for a new agent version.** A: Offline slice gates, shadow comparison, powered canary with online guardrails, progressive rollout, automatic rollback, CI regression suite.

**Q2. Overall +4, one critical slice −6. Ship?** A: No. High-risk slices have absolute floors; fix or scope-exclude that slice with routing to the old version/human.

**Q3. How big a canary?** A: Sized from baseline rates and minimum detectable regression; run until powered, with pre-set stopping rules.

**Q4. Who can override a gate?** A: Named owner with written risk acceptance and expiry; overrides logged and reviewed.

**Q5. What runs in CI?** A: Golden-set regression, policy/adversarial cases, cost/latency checks on every model/prompt/tool/index change.

## Cheat sheet

- Offline → shadow → canary → progressive rollout, each stage gated.
- Slice floors for high-risk categories; means do not override them.
- Power the canary; pre-agree thresholds, triggers, override owner.
- Regression suite in CI blocks merges like failing tests.
- Flags + tested rollback; production failures refresh the golden set.
