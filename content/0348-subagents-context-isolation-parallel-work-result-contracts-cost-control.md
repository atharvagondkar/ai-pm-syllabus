---
title: Subagents & context isolation: parallel work, result contracts, cost control
group: Latest — Dec 2026 update
order: 348
---
# Subagents & context isolation: parallel work, result contracts, cost control

## Definition

Subagents are worker agents spawned by a parent agent to handle bounded subtasks in isolated context windows, returning distilled results rather than full transcripts. Isolation is the point: the subagent can read fifty files, run twenty searches, or explore three dead ends without polluting the parent's context, and several subagents can work in parallel. The parent retains ownership, merges results, and remains accountable — subagents are a context-management and parallelism primitive, not a transfer of responsibility.

## Intuition

A lead investigator does not personally read every archive box; she sends researchers to separate archives and reads their memos. Her desk stays clear for judgement, and the work finishes in an afternoon instead of a week. The failure mode is also familiar: a memo that omits the one contradictory document, written by a researcher who did not know it mattered. Subagent design is therefore mostly contract design — what to investigate, what evidence to bring back, what uncertainty to declare.

## Diagram

```text
parent agent --> subagent 1 (isolated context) --+
             --> subagent 2 (isolated context) --+--> merge results
             --> subagent 3 (isolated context) --+
  contract: inputs, output format, budget, timeout
```

## How it works / Formal theory

The parent decomposes work, spawns subagents with scoped instructions, tools, permissions and budgets, and receives structured results: answer, evidence pointers, confidence, assumptions, gaps. Parallel spawn suits independent subtasks; sequential spawn suits staged exploration where each result shapes the next brief. Context isolation cuts both ways — the subagent lacks the parent's full context, so briefs must carry relevant constraints explicitly, and result contracts must surface assumptions the parent would otherwise never see.

```
wall-clock(parallel) approx max(subagent times) + merge time
token cost = parent context + sum(subagent contexts)
             (isolation saves parent tokens, not total tokens)
net benefit = value of parallelism + parent-context protection
              - coordination, merge and omission risk
merge/conflict rate = results needing reconciliation / total results
```

Cost control: cap subagent count, depth (subagents spawning subagents multiplies fast), tokens and time per subagent; tier models so exploration uses cheaper models and synthesis uses the strong one. Decide spawn policy by task shape, not enthusiasm: parallelisable, context-heavy, independently verifiable subtasks are ideal; tightly coupled reasoning where each step depends on subtle prior context belongs in one agent. Tracing must link parent and child runs so a bad final answer can be attributed to brief, subagent, or merge.

## Worked example

Hypothetical: a codebase-migration agent. Parent plans the migration; subagents each explore one module (dependencies, test coverage, risky patterns) in parallel, returning structured reports. Sequential single-agent exploration: 48 minutes, parent context saturated with file dumps, migration plan quality rated 3.2/5 by engineers. Subagent version: 11 minutes wall-clock, parent context holds only six module reports, plan quality 4.1/5. Token cost rises 1.9× ($2.30 to $4.40 per migration assessment, hypothetical), but engineer review time falls by a hypothetical 35 minutes. One failure is instructive: a subagent omits a generated-code directory from its report because the brief did not mention it — brief templates gain a mandatory "exclusions and blind spots" field.

## Comparisons & trade-offs

| Approach | Context protection | Parallelism | Cost | Risk |
|---|---|---|---|---|
| Single agent | None | No | Lowest tokens | Window saturation, slow |
| Subagents | Strong | Yes | Higher total tokens | Omission in summaries |
| Supervisor–workers | Strong | Yes | Coordination overhead | Routing/synthesis errors |
| Agent-as-tool | Scoped | Possible | Low | Bounded I/O only |
| Handoff | Transfers | No | Context transfer | Ownership moves |

## Failure modes & traps

- **Summary omission:** the decisive detail stays in the subagent's discarded context.
- **Spawn explosion:** recursive subagents, each spawning more; cost and latency detonate without caps.
- **Brief starvation:** subagent lacks a constraint the parent assumed was obvious, optimises the wrong thing.
- **Merge mush:** parent averages contradictory reports instead of investigating the contradiction.
- **Parallel waste:** spawning five subagents for work one search would settle.

## Interview follow-ups

**Q: When do subagents beat one agent?** A: Parallelisable, context-heavy exploration where the parent needs conclusions and evidence, not transcripts — and where subtasks are independently briefable.

**Q: What belongs in a result contract?** A: Answer, evidence pointers, confidence, assumptions, exclusions/blind spots, and gaps — enabling merge and challenge.

**Q: How do you control cost?** A: Caps on count, depth, tokens and time; cheaper models for exploration; spawn only when parallelism or isolation pays.

**Q: How do you debug a bad merged answer?** A: Linked traces parent-to-child; attribute to brief quality, subagent execution, or merge logic, each with its own eval slice.

**Q: Subagents versus supervisor–worker?** A: Subagents are an ephemeral spawn-and-return primitive inside a parent's task; supervisor–worker is a standing architecture with routing and synthesis ownership. They compose.

## Operating notes

Manage subagent fleets with explicit budgets per task tier and dashboards showing spawn counts, depth distribution, token share and merge-conflict rates. Sample subagent reports against their full transcripts to estimate omission rates; if decisive details are being lost, strengthen result contracts before blaming models. Cache or reuse subagent findings within a task where subtasks overlap, and deduplicate briefs the parent generates in parallel. Review spawn policy whenever base models improve: longer context windows and stronger single agents shrink the region where isolation pays, and the spawn threshold should move accordingly rather than remaining a launch-day constant.

## Cheat sheet

- Subagent = isolated context, bounded brief, distilled structured result, parent accountable.
- Isolation protects parent context; total tokens usually rise.
- Result contract: answer, evidence, confidence, assumptions, blind spots.
- Cap count, depth, tokens, time; tier models by role.
- Ideal: parallel, context-heavy, independently verifiable subtasks.
