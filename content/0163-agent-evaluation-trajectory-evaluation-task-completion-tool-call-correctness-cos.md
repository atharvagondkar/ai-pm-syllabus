---
title: agent evaluation (trajectory evaluation, task completion, tool-call correctness, cost/time per task)
group: TRACK B — AI Product Management (core to frontier)
order: 163
---

# Agent evaluation (trajectory evaluation, task completion, tool-call correctness, cost/time per task)

## Definition
Agent evaluation measures whether an autonomous system accomplishes tasks acceptably: task completion (did the goal get achieved, verified how), trajectory quality (were the steps sensible, safe and efficient), tool-call correctness (right tool, right arguments, right order), and cost/time per task. Unlike single-response evaluation, the unit is a multi-step episode with side effects, judged against an environment state, not just text.

## Intuition
Grading an agent by its final message is like grading a contractor by their invoice email. You check whether the work is actually done, whether they damaged anything on the way, how long they took and what they charged. Trajectory evaluation is inspecting the workmanship; task completion is checking the roof does not leak.

## Diagram

```text
Task set -> run agent -> trajectory (steps, tool calls, state)
  -> score: completion | tool precision/recall | harmful actions
            cost + time per task -> compare versions, slice failures
```

## How it works / Formal theory
A sound setup: a set of tasks in a reproducible environment (sandboxed tools, seeded data), success criteria checked programmatically where possible (database state, file contents, sent messages), and scoring across dimensions rather than one number.

```
report per task set:
  completion rate (verified state)      e.g. 82%
  partial credit distribution           (steps/goals achieved)
  tool-call precision/recall            (necessary vs made calls)
  harmful-action rate                   (wrong sends, deletes, spend)
  median + p90 cost and time per task
  escalation appropriateness            (asked when should, acted when should)
```

Trajectory judging — human or model — assesses step quality: redundant calls, ignored evidence, unsafe shortcuts, recovery from errors. It is diagnostic gold and expensive, so sample trajectories, oversampling failures. Beware rewarding lucky completion: an agent that reaches the right state via wrong actions will fail next time; trajectory scores catch that. Equally, penalising a sound trajectory that failed on an external outage teaches the wrong lesson; label environment failures separately.

Benchmarks (web, coding, computer-use suites) are useful for capability tracking and dangerous as product targets: tasks are public, contamination creeps in, and your users' distribution differs. Build a private task set from real usage, refreshed as usage shifts, and treat public benchmarks as a sanity signal.

Non-determinism demands repetition: run each task multiple times and report pass rates with spread. A task passed once in five is not "solved"; pass@k and pass^k (all k runs) answer different questions — capability ceiling versus production reliability.

## Worked example
Hypothetical: an agent resolves billing tickets in a sandbox with 120 seeded tasks. Completion by state check: 84%. Trajectory review of failures shows 6% looped on a lookup tool, 5% refunded the wrong invoice (argument error), 3% escalated unnecessarily, 2% claimed completion without acting. Tool-call precision 91%, recall 88%. Median cost Rs 14, p90 Rs 61; median time 90 seconds. Fixes target the refund argument validation first — highest harm — then loop detection. Re-run: completion 89%, harmful actions near zero, p90 cost Rs 44. Each number pointed at a different fix; a single blended score would have pointed at nothing.

Environment fidelity is the quiet determinant of agent eval validity. A sandbox whose tools always succeed, respond instantly and return clean data will certify agents that collapse against real latency, partial failures and malformed records. Inject realistic faults — timeouts, stale data, permission denials, ambiguous records — into the eval environment, and score recovery explicitly. An agent that completes 85% of clean tasks and recovers gracefully from faults is a better product than one completing 92% cleanly and failing catastrophically at the first timeout.

## Comparisons & trade-offs
| Method | Measures | Cost | Blind spot |
|---|---|---|---|
| State-check completion | Real goal achievement | Environment building | Path quality, luck |
| Trajectory judging | Step quality, safety | Human/model judge time | Final-state truth |
| Tool-call scoring | Selection/argument precision | Logging + labels | Whether calls served the goal |
| Public benchmarks | Capability comparison | Low | Your distribution, contamination |
| Production metrics | Real outcomes | Instrumentation | No counterfactual, slow signal |

## Failure modes & traps
- **Grading the final message:** fluent completion claims with nothing actually done.
- **Single-run verdicts:** nondeterminism makes one run anecdote; repeat and report spread.
- **Blended score:** completion, harm, cost averaged into meaninglessness.
- **Benchmark chasing:** optimising public tasks while private task performance stagnates.
- **Unsafe success counted as success:** right outcome, wrong recipient emailed on the way.
- **Stale task set:** evaluating last quarter's usage while the product and users moved on.

## Interview follow-ups
**Q: How do you evaluate an agent before launch?**
A: Private task set in a sandboxed environment, programmatic state checks for completion, sampled trajectory judging, tool-call precision/recall, harmful-action rate, cost/time distributions, repeated runs.

**Q: Pass@k versus pass^k?**
A: Pass@k asks if it can succeed in k tries — capability. Pass^k asks if it succeeds every time — reliability. Production cares about the second; research headlines quote the first.

**Q: Completion is high but users unhappy. Why?**
A: Check trajectory quality, harmful side actions, latency and cost, escalation behaviour and communication quality. The goal metric may be narrower than the user's goal.

**Q: How do you judge trajectories at scale?**
A: Programmatic checks first (redundant calls, budget, policy violations), model judges calibrated against human labels for judgement calls, humans on sampled failures.

**Q: How often do you refresh the task set?**
A: Continuously from production failures and new use cases; version it so score changes are interpretable, and keep a frozen slice for trend comparison.

## Cheat sheet
- Unit of evaluation is the episode: state-verified completion first.
- Report completion, partial credit, tool precision/recall, harm, cost/time.
- Trajectory judging catches lucky success and unsafe paths.
- Repeat runs; pass^k is the production number.
- Private task set from real usage; public benchmarks are a sanity check.
- Separate environment failures from agent failures.
