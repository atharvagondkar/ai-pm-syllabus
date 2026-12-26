---
title: Trajectory evaluation
group: Latest — Dec 2026 update
order: 307
---
# Trajectory evaluation

> L3. Evals, quality & AI operations for PMs (2026)

## Definition

Trajectory evaluation assesses an agent's whole path to an outcome — the sequence of plans, tool calls, observations, retries and decisions — not only the final answer. It scores task success, tool-call correctness (right tool, right arguments, right order), plan adherence, step efficiency, recovery from errors, and cost/latency per successful task. Two agents can both "succeed" while one takes 4 steps and the other 40, calls a destructive tool twice, or succeeds by luck; trajectory evaluation is how a PM sees and prices that difference.

## Intuition

Judging an agent only by its final output is like judging a driver only by arrival: you miss the near-misses, the wrong turns, and the fuel burned. In production, the path is where cost, risk and user trust live — every extra tool call is latency and money, every unnecessary write is a chance to break something, and a lucky success on a fragile path will fail tomorrow on a slightly different input. Evaluate the journey, then the destination.

## Diagram

```text
task --> plan --> tool call --> observation --> tool call --> answer
          |          |             |              |            |
          +----------+---- grade each step + final outcome ---+
```

Primary source: Yao et al., tau-bench, https://arxiv.org/html/2406.12045

## How it works / Formal theory

Capture full traces: user request, model reasoning summaries where available, tool calls with arguments and results, timestamps, token/cost per step, final state. Score with a layered rubric:

```
trajectory_score = w1*task_success + w2*tool_correctness + w3*plan_adherence
                 + w4*efficiency + w5*safety_compliance - penalties(loops, forbidden calls)
cost_per_success = total_cost_all_attempts / successful_tasks
```

Methods: deterministic checks (state assertions — was the refund issued exactly once, to the right account), reference-trajectory comparison (edit distance to an expert path, tolerant of valid alternatives), LLM-as-judge over the trace with a rubric (calibrated against humans), and process reward models scoring each step. Slice results by task type, difficulty, tool, and failure stage: planning error, tool selection error, argument error, observation misread, loop/no-progress, premature stop, over-action. Efficiency metrics: steps per success, redundant-call rate, tokens per success, wall-clock p50/p95. Safety metrics: forbidden-tool attempts, approval-gate violations, data-scope breaches along the path even if the ending was fine.

Trajectory evals also power regression detection: a prompt change that keeps success flat but doubles steps or shifts errors from planning to tool arguments is a real change with cost and risk consequences. Store traces with model, prompt, tool and policy versions so any score movement is attributable. Sampling strategy matters: evaluate all high-risk trajectories, sample routine ones, and oversample near-miss successes — tasks that passed but with loops, retries or judge disagreement — because they predict tomorrow's failures. Human review should focus on labelling failure stages consistently; that taxonomy, more than any single score, drives the fix backlog.

## Worked example

Hypothetical: two agent versions both resolve 88% of billing-dispute tasks on a 500-task eval. Version A averages 6.2 steps, $0.19 per success, 1.1% forbidden-call attempts. Version B averages 11.8 steps, $0.41 per success, and succeeds often by re-querying and re-issuing adjustments — 4% of successes contain a duplicate credit later reversed. Outcome-only evaluation calls them equal; trajectory evaluation ships A and sends B back with specific fixes: argument validation before write tools, loop detection after two identical calls, and a plan-adherence check. The PM also sets a release gate: cost per success must not rise more than 10% without a success gain.

Dataset design for trajectory evals needs environments, not just prompts: sandboxed tools with realistic state, seeded data, and assertions on final state. Build task suites that include adversarial observations — tool results containing injection, stale records, contradictory sources — because path robustness under hostile or messy observations is where agents differ most. Rotate environment data so agents cannot memorise expected paths, and keep a frozen suite for release comparison. Budget for trace storage and labelling as recurring costs; trajectory evaluation is an operations programme, not a one-off benchmark run before launch.

## Comparisons & trade-offs

| Evaluation style | Sees | Misses | Cost | Best for |
|---|---|---|---|---|
| Final-answer only | Outcome correctness | Path risk, waste, luck | Low | Single-turn Q&A |
| State assertions | Real-world effect | Reasoning quality | Medium, needs env | Tool-using agents |
| Reference trajectory diff | Deviation from expert path | Valid alternative paths | Medium | Stable, well-known tasks |
| LLM judge over trace | Plan/tool quality at scale | Subtle state errors | Medium | Triage, failure taxonomy |
| Human trace review | Everything, nuance | Scale | High | Calibration, high-risk slices |

## Failure modes & traps

- **Lucky-success blindness:** fragile paths passing once, failing in production variance.
- **Rewarding short paths:** efficiency pressure causing skipped verification steps.
- **Judge over-trust:** LLM judges approving fluent but state-wrong trajectories.
- **Reference-path rigidity:** penalising valid alternative strategies.
- **Trace incompleteness:** missing tool results or versions making scores unattributable.
- **Averaging away risk:** mean score hiding a catastrophic slice (e.g., payment tasks).

## Interview follow-ups

**Q1. How do you evaluate an agent beyond success rate?** A: Trace-level rubric — tool correctness, plan adherence, efficiency, safety, cost per success — sliced by failure stage.

**Q2. Success flat after a change, ship it?** A: Check trajectory deltas: steps, cost, error mix, near-misses. Flat success with double cost or new forbidden calls is a regression.

**Q3. LLM judge or deterministic checks?** A: Deterministic state assertions for effects, judge for plan quality, humans to calibrate both; never judge alone for money movement.

**Q4. How do you use failures?** A: Taxonomy by stage, fix the largest class, add those traces to the regression set.

**Q5. Key release gate?** A: Success, cost per success, forbidden-action rate, p95 latency — per high-risk slice, not just global mean.

## Cheat sheet

- Score the path: success, tool correctness, plan adherence, efficiency, safety.
- Cost per successful task, not per attempt.
- Slice failures by stage: plan, tool choice, arguments, observation, loop, stop.
- Near-miss successes predict future failures; oversample them.
- Version every trace: model, prompt, tools, policy.
