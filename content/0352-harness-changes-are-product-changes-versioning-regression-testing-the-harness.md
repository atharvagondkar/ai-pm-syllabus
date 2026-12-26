---
title: Harness changes are product changes: versioning & regression-testing the harness
group: Latest — Dec 2026 update
order: 352
---

# Harness changes are product changes: versioning & regression-testing the harness

Harness changes are product changes is the operating principle that any modification to an agent's surrounding system — prompts, tool definitions, loop limits, compaction policy, verification checks, routing, model version, even tool error messages — can shift quality, cost and safety as much as a model swap, and therefore requires the same discipline: versioning, evaluation gates, staged rollout and rollback. The harness is not scaffolding around the product; for users, it is the product they experience.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Harness changes are product changes: versioning &amp; regression-testing the harness flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Change harness</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Regression</tspan><tspan x="240" dy="15">suite</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Canary compare</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Version +</tspan><tspan x="550" dy="15">rollback</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Harness changes are product changes: versioned, regression-tested and canaried like model swaps. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A restaurant that changes its chef, menu, suppliers and kitchen layout in one week cannot explain why reviews fell. Agent teams do the equivalent constantly: tweak a prompt on Tuesday, add three tools on Wednesday, raise the step limit on Thursday, then wonder why success rates moved. Because model behaviour is probabilistic and interactions are non-linear — a new tool changes selection among old tools; a compaction change alters what the planner remembers — small harness edits have system-wide, hard-to-predict effects. Versioning plus evals converts superstition into engineering.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Harness as versioned artefact

Loop, tools, prompts, policies, compaction and verification under version control with changelogs.

### Regression suites

Golden tasks, trajectory checks, policy tests and cost/latency budgets run on every harness change.

### Attribution

Version pins on traces so quality moves attribute to harness, model or data changes unambiguously.

### Canary and rollback

Phased exposure with automatic rollback triggers; harness rollback rehearsed like code rollback.

### Change classification

Risk tiers: copy tweak versus permission change versus loop redesign, each with evidence requirements.

### Infrastructure noise

Harness and infra configuration move benchmark scores materially; control configuration in comparisons.

## 3. How it works, formally

Define a harness version as the complete configuration bundle: model identifier, system/developer prompts, tool schemas and descriptions, loop/budget parameters, memory/compaction settings, verification and policy rules, routing logic. Every run logs its harness version; every change increments it. Release process mirrors software: eval suite (golden tasks, regression cases from past incidents, adversarial slices) must pass thresholds; canary rollout to a cohort with live metrics compared against control; automatic rollback on guardrail breach.

```
quality delta = success(harness v+1) - success(harness v) on same eval set
regression catch rate = regressions caught pre-release / total regressions
canary decision: ship if primary metric non-inferior AND
  guardrails (cost, latency, incidents, escapes) within bounds
attribution: one meaningful change per version, or factorial design
```

Regression suites should grow from production failures: every incident becomes a permanent test case, so the harness cannot re-break the same way silently. Slice metrics by task type and customer segment — aggregate success can hide a catastrophic regression in a small, important slice. Cost and latency are release criteria alongside quality; a prompt change that adds 30% tokens for 0.5 points of success is a pricing decision, not an improvement. Configuration as code, reviewed like code, with changelogs users and support can read.

The quantitative core can be written compactly:

$$
\Delta\text{quality} = \Delta\text{model} + \Delta\text{harness} + \Delta\text{data} + \text{noise} \quad \text{— decompose before deciding}
$$

Unattributed deltas cause wrong rollbacks and false celebrations. Version everything, change one factor at a time where possible and size evals to detect changes above noise.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Make harness versioning visible in every artefact the team already reads: traces, eval reports, incident reviews and customer-facing changelogs where behaviour changes materially. Require eval evidence in the pull request for any harness change, the way tests are required for code. Track regression catch rate and canary rollback frequency as team health metrics; a rising rollback rate signals eval suites are losing contact with production. Periodically prune golden cases that no longer represent usage, and add fresh production samples, so gates measure the product users actually have rather than the one launched last year.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a support agent team ships harness v42 adding five new tools and a rewritten system prompt simultaneously, without eval gating. Aggregate resolution holds, but billing-task success falls 11 points — new tools with overlapping descriptions confuse selection on billing queries — discovered three weeks later via complaints. The team adopts versioning discipline: v43 reverts tool descriptions only, eval suite (600 golden tasks including 80 billing) catches the regression pre-release, canary at 5% confirms recovery, full rollout follows. Hypothetical steady state a quarter later: regression catch rate 85%, mean time to detect quality shifts down from weeks to hours, and prompt edits from product, support and engineering finally stop overwriting each other because configuration is versioned and reviewed.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: quality drops 4 points after a model upgrade; attribution shows harness compaction change shipped same day caused most of the drop, model alone was neutral. Rolling back compaction restores quality while keeping the model. Without version attribution, the team would have reverted the wrong component and learned nothing.

## 5. Code and artefacts

```yaml
harness_release:
  version: harness-2026.12.4
  changes: [compaction_trigger_60k, tool_schema_v9]
  risk_tier: medium
  gates: {golden_suite: pass, policy_tests: pass,
          cost_per_success: "<= 1.05x", p95_latency: "<= 8s"}
  rollout: {canary_pct: [1, 10, 50], auto_rollback: true}
  rollback_to: harness-2026.12.3
```

Release records tie changes, gates, rollout and rollback target together. Infrastructure configuration — timeouts, resources, retries — belongs in the record; it moves scores.

## 6. Options, comparisons and trade-offs

| Practice | Change safety | Speed | Attribution | Fits |
|---|---|---|---|---|
| Edit prompts live | Low | Fastest | None | Prototypes only |
| Version + eval gate | High | Medium | Per version | Production agents |
| Canary by cohort | High, live evidence | Medium | Cohort comparison | Risky changes |
| Feature flags per component | High | Medium | Component-level | Large platforms |
| Full A/B test | Highest | Slowest | Causal | Major changes, high volume |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Bundled changes:** model + prompt + tools in one release; quality moves, nobody knows why.
- **Eval-free tweaks:** "just a wording change" that reroutes tool selection across the product.
- **Aggregate-only metrics:** overall success flat while a critical slice collapses.
- **Stale eval suites:** golden tasks from launch day, unrepresentative of current usage and failures.
- **No rollback path:** harness config not versioned, so reverting means archaeology.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Enforce harness change discipline equal to model changes: versioning, gates, canaries and attribution. Review harness changelog in quality reviews.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Regression suite pass rate per change | Change safety | Failures block or waiver with expiry |
| Attribution time for quality moves | Observability | Version pins on every trace |
| Canary rollback frequency | Release quality | Rising rollbacks signal weak gates |
| Harness change failure rate by tier | Risk calibration | Tier evidence requirements adjusted |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify regression suite pass rate per change — change safety; enforce: failures block or waiver with expiry.
- Verify attribution time for quality moves — observability; enforce: version pins on every trace.
- Verify canary rollback frequency — release quality; enforce: rising rollbacks signal weak gates.
- Verify harness change failure rate by tier — risk calibration; enforce: tier evidence requirements adjusted.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Prompt tweak: product change or config?**

Model answer: Product change: version, regression-test and canary proportionate to risk. Prompt edits have caused as many incidents as code edits.

Follow-up to expect: Fast path? Low-risk tier with automated suite and quick rollback.

**Q2. Quality moved after simultaneous model and harness changes. Attribution?**

Model answer: Factorial comparison on golden set: old/new model crossed with old/new harness. Then roll back the guilty factor only.

Follow-up to expect: Prevention? One-factor-at-a-time release discipline for consequential changes.

### Rapid-fire follow-ups

**Q: Why treat prompt edits as releases?** A: They shift behaviour system-wide and interact with tools/routing; without versioning and evals, quality drift is undetectable and unattributable.

**Q: What is in a harness version?** A: Model, prompts, tool schemas/descriptions, loop/budget parameters, memory/compaction, verification/policy rules, routing — logged on every run.

**Q: How do you roll out safely?** A: Eval gate, canary cohort with guardrail metrics, staged expansion, automatic rollback on breach.

**Q: How do eval suites stay relevant?** A: Grow them from production incidents and sampled live tasks; refresh slices as usage shifts; retire cases that no longer represent real work.

**Q: Quality up, cost up 30% — ship?** A: That is a unit-economics decision: compare cost per successful task and willingness to pay per segment; possibly tier by customer or task value.

## 10. Practice problems with solutions

**Problem 1.** Compaction change ships without evals. Risk?

Solution: Silent fidelity loss; gate on resume evals and golden suite.

**Problem 2.** Benchmark gap 2 points, infra configs differ. Conclusion?

Solution: Inconclusive; match configuration before comparing models.

**Problem 3.** Rollback target undefined. Release decision?

Solution: Block until rollback rehearsed and recorded.

## 11. Cheat sheet

- Harness version = model + prompts + tools + loop + memory + verification + routing.
- Log version on every run; one meaningful change per version.
- Eval gate, canary, guardrails, rollback — software release discipline.
- Slice metrics; aggregates hide critical regressions.
- Every production incident becomes a permanent regression case.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Harness as versioned artefact, Regression suites, Attribution, Canary and rollback, Change classification, Infrastructure noise); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Anthropic, Effective Harnesses for Long-Running Agents: [https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- Google, Site Reliability Engineering (release engineering): [https://sre.google/sre-book/release-engineering/](https://sre.google/sre-book/release-engineering/)
