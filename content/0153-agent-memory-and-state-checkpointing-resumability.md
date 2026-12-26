---
title: agent memory and state, checkpointing, resumability
group: TRACK B — AI Product Management (core to frontier)
order: 153
---

# Agent memory and state, checkpointing, resumability

## Definition
Agent state is everything needed to continue a task: conversation history, plan, tool results, artefacts, budgets consumed and pending approvals. Checkpointing is persisting that state at defined points so a run can resume after a crash, timeout, deployment or human pause. Resumability is the product property that a resumed run continues correctly — without repeating side effects, losing work or silently restarting from scratch. Memory, by contrast, is what persists across tasks: user preferences, learned facts, prior outcomes.

## Intuition
A long agent task is a multi-day project, not a phone call. A professional keeps a project file: what was decided, what was sent, what is owed. If they fall ill, a colleague picks up the file and continues. Checkpointing is maintaining that file; resumability is whether the colleague can actually continue without re-sending emails that already went out. Most agent failures in production are not reasoning failures; they are lost-file failures.

## Diagram

```text
Agent step -> write state + checkpoint -> next step -> checkpoint
Crash/timeout -> resume from last checkpoint (not from scratch)
Memory: working (context) | episodic (past runs) | semantic (facts)
```

## How it works / Formal theory
State should be explicit and structured, not just a transcript. A practical schema: task ID, goal, plan with step statuses, tool-call ledger (call, arguments hash, result, idempotency key), artefacts with versions, budget spent, approval state, and a version number for optimistic concurrency. Checkpoint after every step that has a side effect or is expensive to recompute; the transcript alone is a poor checkpoint because replaying it re-runs the model's nondeterminism.

Resume semantics need a decision per step type. Read-only steps can be replayed freely. Mutating steps must be recorded as done with their result, and resume must skip them — the classic exactly-once problem, solved in practice by idempotency keys plus a ledger, giving effectively-once behaviour.

```
checkpoint cost  ~ state size x write frequency
recovery cost    ~ steps since last checkpoint (recompute + risk)
rule: checkpoint after any irreversible or expensive step
```

Durable execution frameworks (Temporal-style workflows, or graph checkpointers such as LangGraph's) formalise this: the workflow code is deterministic, side effects live in activities, and history is replayed to rebuild state. Whether you adopt a framework or hand-roll, the PM questions are the same: what is persisted, for how long, who can see it, and what does the user experience when a run pauses for approval for three days and then resumes?

Memory across tasks adds governance: what is stored, with what consent, how it is corrected or deleted, and how stale facts expire. A remembered preference from six months ago can be wrong today; timestamp and provenance on every memory item.

## Worked example
Hypothetical: an agent prepares a vendor onboarding pack in 14 steps, including sending two external emails and creating accounts in three systems. It crashes at step 11 after a deployment. Without checkpoints, the run restarts: duplicate emails, duplicate account attempts, and a confused vendor. With a ledger checkpointed after each side effect, resume reads steps 1-10 as complete with their results, re-runs only the read-only step 11, and finishes. The user sees "resumed after interruption, no actions repeated" — a sentence that does more for trust than any model upgrade. Cost: state writes of a few kilobytes per step, negligible against model spend.

## Comparisons & trade-offs
| Approach | Resume quality | Complexity | Risk |
|---|---|---|---|
| Transcript only | Poor; replay is nondeterministic | Low | Repeated side effects |
| Structured state + ledger | Good; skips completed mutations | Medium | Schema evolution over long pauses |
| Durable workflow framework | Best; history replay built in | Higher adoption cost | Framework lock-in, learning curve |
| Restart from scratch | Simple, predictable | Low | Duplication, wasted spend, user distrust |

## Failure modes & traps
- **Checkpointing the conversation but not the ledger:** resume knows what was said, not what was done.
- **Non-idempotent resume:** re-sending, re-charging, re-creating. The ledger plus idempotency keys is the fix.
- **State schema drift:** a run paused for a week resumes under new code that cannot read old state. Version state and migrate, or expire paused runs explicitly.
- **Secrets in checkpoints:** tokens and personal data persisted in state widen your breach surface. Redact, encrypt, set retention.
- **Memory without provenance:** stored "facts" with no source or date get treated as truth forever.
- **Silent restart:** the user is never told the run restarted and repeated work. Disclose interruptions.

## Interview follow-ups
**Q: State versus memory?**
A: State continues this task; memory carries across tasks. Different schemas, retention, consent and correctness requirements — conflating them causes both bugs and privacy incidents.

**Q: When do you checkpoint?**
A: After every irreversible or expensive step, and before every human approval pause. Checkpoint cost is trivial next to recompute and duplication risk.

**Q: How do you get exactly-once side effects?**
A: You do not, strictly; you get effectively-once with idempotency keys, a durable ledger of completed calls, and resume logic that skips recorded mutations.

**Q: A run paused for approval for a month. Resume it?**
A: Only with revalidation: permissions, data freshness, prices and policy may have changed. Long pauses need expiry and a re-confirmation step, designed in advance.

**Q: What do you persist for audit?**
A: Goal, plan versions, tool ledger with arguments and results, approvals with who and when, model and prompt versions — enough to reconstruct why each action happened.

## Cheat sheet
- State continues the task; memory crosses tasks; govern them separately.
- Checkpoint structured state and a tool ledger, not just the transcript.
- Checkpoint after irreversible or expensive steps and before approval pauses.
- Effectively-once = idempotency keys + ledger + skip-on-resume.
- Version state schemas; expire or revalidate long-paused runs.
- Redact secrets from checkpoints; set retention deliberately.
