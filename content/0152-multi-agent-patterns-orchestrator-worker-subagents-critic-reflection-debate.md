---
title: multi-agent patterns (orchestrator–worker, subagents, critic/reflection, debate
group: TRACK B — AI Product Management (core to frontier)
order: 152
---

# Multi-agent patterns (orchestrator–worker, subagents, critic/reflection, debate)

## Definition
Multi-agent patterns split work across several model instances with distinct roles and contexts. The main patterns: orchestrator–worker, where a lead agent decomposes a task, delegates subtasks to workers and synthesises results; subagents, workers with isolated context windows returning summaries; critic/reflection, a second pass that reviews and revises an output; and debate, where multiple agents argue positions and a judge or vote decides. A pattern is defined by who holds context, who decides, and what crosses each boundary.

## Intuition
A single agent with a huge context is one person researching, drafting and proofreading in one sitting, increasingly confused by their own notes. Multi-agent design is an org chart: a lead who briefs specialists, specialists who return memos rather than raw notebooks, and an editor who only checks. You pay coordination overhead to buy focus, parallelism and fresh eyes. Like an org chart, it can also buy meetings about meetings.

## Diagram

```text
Orchestrator -> decompose -> Worker A --\
                           -> Worker B ---+-> synthesis -> answer
                           -> Worker C --/        ^
Critic/reflection reviews draft ------------------/ (revise loop)
```

## How it works / Formal theory
The strongest reason for subagents is context isolation: a worker can burn 50,000 tokens exploring a codebase or literature and return a 500-token summary, keeping the orchestrator's context clean for decisions. Parallelism is second: independent subtasks run concurrently, so wall-clock time approaches the slowest worker rather than the sum. Specialisation is third: different prompts, tools and even models per role — a cheap fast model for extraction, a strong model for synthesis.

Costs scale just as concretely. Each agent re-reads its briefing, summaries lose detail, and the orchestrator can mis-decompose. Multi-agent research systems commonly report token use an order of magnitude above single-agent chat.

```
cost    ~ orchestrator tokens + sum(worker tokens) + synthesis tokens
latency ~ decomposition + max(worker latency) + synthesis   (if parallel)
gain    = coverage (parallel search) + verification (critic)
loss    = bad decomposition + summary information loss
```

Critic/reflection works when the critic has a different vantage: a rubric, the source material, or a checker tool such as tests, a calculator or retrieval. A critic with the same context and no rubric mostly agrees — self-preference bias. Debate helps where disagreement is checkable or well structured; on open-ended taste questions it produces longer text, not better answers, and a majority vote among correlated models is weak evidence.

Choose by task shape: breadth-first research suits orchestrator–worker; long-horizon coding suits a lead with subagents for exploration; high-stakes single outputs suit generate-then-critic; genuinely contested analysis may suit debate with a judge given explicit criteria.

## Worked example
Hypothetical: competitive research on 12 rival products. A single agent working sequentially takes about 36 minutes, and by product 8 its context is polluted and early details are being forgotten. Orchestrator–worker: 12 workers in parallel, each returning a structured one-page brief — pricing, positioning, evidence links — in about 4 minutes; the orchestrator synthesises a comparison in 3 more. Wall clock about 7 minutes, but token cost roughly 3-4x the single run because each worker re-reads instructions and sources. If the deliverable is a board one-pager, that trade is usually right; if it is a quick internal answer, it is waste. The PM decision is which tasks earn the multiplier, encoded as routing rules rather than left to user choice.

## Comparisons & trade-offs
| Pattern | Buys | Costs | Fails when |
|---|---|---|---|
| Orchestrator–worker | Coverage, parallelism | Decomposition errors, token multiplier | Subtasks are tightly coupled |
| Subagents, isolated context | Clean lead context | Summary loss | Detail matters more than gist |
| Critic/reflection | Error catching with rubric or tools | Latency, false alarms | Critic shares the blind spots |
| Debate | Surfaces counterarguments | Long, correlated, judge-dependent | No checkable criteria |
| Single agent | Simplicity, coherence | Context rot, sequential | Breadth or length is large |

## Failure modes & traps
- **Decomposition theatre:** splitting a task that needed one coherent line of reasoning into fragments nobody can reassemble.
- **Summary telephone game:** each handoff loses caveats; the final answer states confidently what a worker flagged as uncertain. Require evidence and uncertainty fields in worker output schemas.
- **Critic as rubber stamp:** same model, same context, no rubric — agreement, not verification.
- **Unbounded fan-out:** workers spawning workers. Cap depth, count and total budget at the orchestrator.
- **Blended accountability:** when output is wrong, no single trace explains it. Log briefs, worker outputs and synthesis inputs.
- **Paying 10x for 2%:** multi-agent machinery for tasks one well-prompted call already does at ceiling.

## Interview follow-ups
**Q: When is multi-agent worth it?**
A: Breadth across many independent subtasks, context pressure from exploration, or verification value from a critic with tools or a rubric. Not for tightly coupled reasoning that belongs in one head.

**Q: How do you brief a worker?**
A: Objective, scope boundaries, output schema, evidence requirements, budget, and what to do when blocked. Vague briefs are the top cause of useless worker output.

**Q: Debate versus critic?**
A: Critic for checking a draft against criteria; debate for contested questions where counterarguments themselves are the value, judged against stated criteria.

**Q: How do you control cost?**
A: Per-task token budgets, cheaper models for workers, caps on fan-out and depth, and routing rules so only qualifying tasks receive multi-agent treatment.

**Q: How do you evaluate a multi-agent system?**
A: End-task quality plus per-role diagnostics: decomposition quality, worker output quality sampled independently, synthesis faithfulness to worker evidence, and cost and latency per task.

## Cheat sheet
- Patterns: orchestrator–worker, isolated subagents, critic/reflection, debate.
- Real benefits: context isolation, parallelism, specialisation, verification.
- Real costs: token multiplier, summary loss, decomposition errors.
- A critic needs a rubric, tools or a different vantage, else it rubber-stamps.
- Worker briefs: objective, boundaries, schema, evidence, budget.
- Cap fan-out, depth and spend at the orchestrator; log every handoff.
