---
title: agent failure modes (loops, tool misuse, compounding errors, runaway cost
group: TRACK B — AI Product Management (core to frontier)
order: 161
---

# Agent failure modes (loops, tool misuse, compounding errors, runaway cost)

## Definition
Agent failure modes are the characteristic ways autonomous, multi-step systems go wrong beyond single-response errors: loops that repeat actions without progress, tool misuse (wrong tool, wrong arguments, right tool for the wrong goal), compounding errors where an early mistake poisons later steps, and runaway cost where token, time or money spend escapes its budget. They arise from autonomy plus iteration: the system acts on its own outputs.

## Intuition
A chatbot's mistake is a wrong sentence. An agent's mistake is a wrong sentence it then believes, acts on, spends money on, and uses as evidence for the next step. Like a rumour inside a company, errors gain authority as they circulate. Designing agents means designing circuit breakers for your own system's momentum.

## Diagram

```text
Step 1 ok -> Step 2 ok -> ... -> Step n   (success prob multiplies)
Failure modes: loop | wrong tool | compounding error | runaway cost
Guards: verifier, step/cost caps, loop detection, kill switch
```

## How it works / Formal theory
Loops: the agent retries a failing action, oscillates between two states, or re-plans identically because the observation never changes. Detection is mechanical: hash recent action-observation pairs, cap steps, and require progress signals. Tool misuse spans selection errors, argument errors, and semantic misuse — using a send-email tool to "test" an address, or a delete tool where archive existed. Least-privilege tool design (separate read/write, no destructive tool when a reversible one suffices) prevents whole classes.

Compounding is arithmetic. With per-step success p over n steps, task success is p^n if errors are fatal, and worse, early errors are often not detected because later steps treat them as ground truth.

```
p=0.98, n=25 -> 0.60 task success (illustrative, assuming independent steps)
with a verifier catching 80% of step errors: effective p ~ 0.996 -> 0.90
```

Verification and checkpointing therefore beat raw model quality for long tasks. Runaway cost has three drivers: loops, context growth (each step re-sends a longer history, so cost per step rises), and fan-out (subagents spawning subagents). Budgets must be enforced in the runtime across tokens, calls, time and money, with graceful degradation — summarise, narrow scope, escalate — rather than a hard crash at the cap.

A failure taxonomy with counts is the management tool: classify every failed task (loop, tool selection, arguments, stale data, permission, external failure, reasoning) and fix the largest cluster first. Without counts, teams fix whichever failure they last saw in a demo.

## Worked example
Hypothetical: a research agent occasionally costs 40x the median task. Tracing 200 tasks: median cost Rs 18, but 6 tasks exceed Rs 500. All six looped: a search tool returned empty results, the agent rephrased and retried 60+ times, context ballooning each turn. Fixes: identical-action detection after 3 repeats, a per-task budget with escalation to a summary of findings so far, empty-result guidance in the tool response ("no results; try broader terms or conclude"), and context pruning. P99 cost falls from Rs 640 to Rs 95, median unchanged, task quality unchanged. The tail was a harness problem wearing a model costume.

## Comparisons & trade-offs
| Failure | Signature | Detection | Primary fix |
|---|---|---|---|
| Loop | Repeated action-observation pairs | Hashing, step caps | Progress checks, forced replan/escalate |
| Tool misuse | Wrong tool/args, destructive choice | Argument validation, audit | Least-privilege tools, caps, approvals |
| Compounding error | Early false "fact" drives later steps | Verifier steps, provenance | Checkpoints, evidence requirements |
| Runaway cost | Tail cost/time explosion | Budget meters, p99 alerts | Runtime budgets, context pruning |
| Silent partial failure | Task "done", subtask skipped | Completion criteria checks | Explicit done-conditions |

## Failure modes & traps
- **Step cap as only breaker:** stops loops but discards work; pair caps with escalation that preserves partial results.
- **Retrying non-idempotent tools** inside loops, multiplying side effects.
- **Context as error amplifier:** a wrong early conclusion sits in history, cited by every later step. Mark unverified claims; require evidence links.
- **Budget in the prompt:** the model cannot meter itself; enforce in runtime.
- **Averages hiding tails:** mean cost fine, p99 catastrophic. Monitor distributions.
- **Fixing anecdotes:** no failure taxonomy, so effort follows recency and volume of complaint, not frequency or severity.

## Interview follow-ups
**Q: An agent task succeeds 60% of the time. First move?**
A: Trace and classify failures before touching the model. With 25 steps, 98% per-step reliability already explains 60%; look for loops, tool errors and unverified early assumptions.

**Q: How do you prevent loops?**
A: Detect repeated action-observation pairs, cap steps and retries per tool, require progress signals, and escalate with partial results preserved rather than crashing.

**Q: How do you bound cost?**
A: Runtime budgets on tokens, calls, time and money per task, context pruning, fan-out caps, and p99 cost alerting. Degrade gracefully at the cap.

**Q: Tool misuse versus reasoning error?**
A: Misuse is often a design problem: too many similar tools, destructive tools where reversible ones exist, weak schemas. Fix the toolset before blaming the model.

**Q: What verification is worth its cost?**
A: Verifiers on irreversible or consequential steps — amounts, recipients, completion criteria. Cheap programmatic checks first, model critics where judgement is needed.

## Cheat sheet
- Autonomy plus iteration creates loops, misuse, compounding and runaway cost.
- Task success ~ p^n; verification raises effective p more than model swaps.
- Detect loops mechanically; escalate with partial work preserved.
- Least-privilege, reversible-first tool design prevents misuse classes.
- Budgets enforced in runtime; watch p99 cost, not the mean.
- Classify failures with counts; fix the largest cluster first.
