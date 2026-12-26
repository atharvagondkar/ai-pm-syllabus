---
title: agent loop anatomy (perceive–plan–act–observe)
group: TRACK B — AI Product Management (core to frontier)
order: 146
---
# Agent loop anatomy: perceive–plan–act–observe

## Definition

The agent loop is the repeating cycle by which an agent works: perceive the current state (goal, history, tool results, environment), plan the next step or steps, act by calling a tool or producing output, observe the result, and repeat until the goal is met, a budget is exhausted, or a stop condition triggers. Frameworks name variants — ReAct interleaves reasoning and acting, plan-and-execute separates planning from doing — but the anatomy is constant. For a PM, each stage is a design surface with its own failure modes, metrics, and controls.

## Intuition

A good investigator works in loops: look at the evidence board, decide the next lead, follow it, pin up what they found, reconsider. They do not write the entire investigation plan on day one, nor wander without a board. The loop's quality depends on the board (state), the judgement (planning), the legwork (tools), and honest updating when a lead dies (observation).

## How it works

Perception assembles state: original goal, constraints, completed steps, tool results, errors, remaining budget. State design — what is summarised, what stays verbatim, what is stored externally — determines whether long tasks stay coherent or drift. Planning ranges from implicit next-step choice to explicit task decomposition with dependencies and checkpoints; explicit plans are inspectable and approvable, implicit plans are flexible but opaque. Action executes through tools with validation, permissions, and idempotency. Observation returns results, including errors, in a form the model can reason about; raw stack traces and megabyte payloads poison the next iteration.

```
loop: state = perceive(goal, history, results, budget)
      plan  = decide next step(s) (+ rationale, expected outcome)
      act   = tool call(s) through governed runtime
      observe = result/error -> update state -> check stop conditions
stop: goal met | step/cost/time budget | repeated failure | human escalation
```

Stop conditions are product design, not afterthoughts: success criteria the system can verify, maximum steps and spend, no-progress detection (same tool, same arguments, same error), and escalation paths to humans with a useful summary. Checkpointing state enables pause, resume, approval gates mid-task, and post-hoc audit. Reflection steps — the agent critiquing its own progress against the goal — help on long tasks and waste tokens on short ones; apply by task length and stakes.

Metrics per stage: plan quality (steps needed versus taken), tool-call correctness, observation handling (recovery from errors), loop efficiency (cost and steps per success), and termination correctness (stopping when done, escalating when stuck).

## Diagram

```text
        [Perceive state + budget]
            |
            v
        [Plan next step(s)]
            |
            v
        [Act via governed tools]
            |
            v
        [Observe result / error]
            |
            v
        [Stop check: done/budget/escalate]
            ^
            +---- repeat (with updated evidence/state)
```

## Worked example

Hypothetical: a research agent preparing vendor briefs initially loops 25+ steps, re-searching the same sources, because state kept only raw history and no record of questions already answered. Redesign: structured state with goal, sub-questions, findings with citations, and budget; explicit plan shown for approval on long briefs; no-progress detection after two repeated searches; stop when all sub-questions have cited findings or budget ends. Median steps fall to 9, cost per brief drops 58%, and brief quality scores rise because findings are organised rather than rediscovered. Hypothetical numbers; state and stop design did the work.

Loop observability deserves the same investment as loop logic. Traces should reconstruct every iteration — state summary, plan, tool call, observation, budget consumed — in a form product and support teams can read without engineering help. Aggregate views reveal systemic patterns: tools that frequently error, plans that repeatedly replan at the same step, tasks that escalate for one fixable reason. Without this, agent improvement is guesswork; with it, each release targets the observed bottleneck, and users affected by failures can be identified and remediated rather than discovered through complaints.

## Comparisons & trade-offs

| Loop design | Strength | Weakness | Use when |
|---|---|---|---|
| ReAct (interleaved) | Adaptive, simple | Myopic, loops | Short/medium tasks |
| Plan-and-execute | Inspectable, parallelisable | Plan staleness | Long, structured tasks |
| Reflection/critic | Catches drift and errors | Extra cost/latency | High-stakes, long tasks |
| Human-gated loop | Oversight at key steps | Slower, staffing | Irreversible actions |

Budget design shapes behaviour in ways users feel. Tight step budgets produce rushed, shallow work; generous budgets produce thoroughness at cost and latency users may not value. Expose effort levels where appropriate — quick check versus deep research — priced and timed honestly, and let the loop allocate its budget to verification on high-stakes steps rather than uniform effort everywhere. Measuring quality against budget spent, per task type, turns these settings from guesses into tuned product parameters.

## Failure modes & traps

- No stop conditions: loops burn budget until timeout.
- State as raw history, causing repetition, drift, and context rot.
- Observations returned as raw errors or huge payloads the model cannot use.
- Plans never revised when observations invalidate them.
- Success declared by the agent without verifiable criteria.
- No checkpointing, so failures restart from zero and audits are impossible.

## Interview follow-ups

**Q1. Walk me through the agent loop.** Perceive state, plan next steps, act through governed tools, observe results, update state, check stop conditions — with budgets throughout.

**Q2. ReAct versus plan-and-execute?** Interleaved adaptation for shorter tasks; explicit plans for long, inspectable, parallelisable work, with replanning on surprises.

**Q3. How do you prevent infinite loops?** Step/cost/time budgets, no-progress detection, and escalation with a state summary.

**Q4. What state do you keep?** Goal, constraints, plan, findings with provenance, completed steps, budget — structured, checkpointed, summarised where safe.

**Q5. How do you know the agent is done?** Verifiable success criteria checked outside the model's self-assessment where possible.

## Cheat sheet

- Perceive–plan–act–observe, with budgets and stop conditions.
- Structured state beats raw history for long tasks.
- Observations must be model-usable: concise, typed, error-aware.
- Checkpoint for pause, approval, resume, audit.
- Measure steps/cost per success and termination correctness.
