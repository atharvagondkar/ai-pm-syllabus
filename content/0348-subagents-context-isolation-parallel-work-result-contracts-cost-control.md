---
title: Subagents & context isolation: parallel work, result contracts, cost control
group: Latest — Dec 2026 update
order: 348
---

# Subagents & context isolation: parallel work, result contracts, cost control

Subagents are worker agents spawned by a parent agent to handle bounded subtasks in isolated context windows, returning distilled results rather than full transcripts. Isolation is the point: the subagent can read fifty files, run twenty searches, or explore three dead ends without polluting the parent's context, and several subagents can work in parallel. The parent retains ownership, merges results, and remains accountable — subagents are a context-management and parallelism primitive, not a transfer of responsibility.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Subagents &amp; context isolation: parallel work, result contracts, cost control flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Lead delegates</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Subagent</tspan><tspan x="240" dy="15">explores</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Condensed</tspan><tspan x="395" dy="15">result</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Lead</tspan><tspan x="550" dy="15">synthesises</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Subagents isolate context for parallel work; result contracts and cost caps keep them economical. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A lead investigator does not personally read every archive box; she sends researchers to separate archives and reads their memos. Her desk stays clear for judgement, and the work finishes in an afternoon instead of a week. The failure mode is also familiar: a memo that omits the one contradictory document, written by a researcher who did not know it mattered. Subagent design is therefore mostly contract design — what to investigate, what evidence to bring back, what uncertainty to declare.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Context isolation

Clean context per subagent prevents search debris contaminating lead reasoning and enables parallelism.

### Task contracts

Objective, scope, output format, evidence requirements, token and time caps. Vague delegation returns verbose irrelevance.

### Result condensation

Structured findings with citations, confidence and open questions, token-capped. Condensation quality is graded.

### Parallelism management

Fan-out width by task value and independence; duplicate-work detection across subagents.

### Cost control

Per-subagent and total budgets, model tiering for exploration, early termination of unproductive branches.

### Failure handling

Timeout, empty or invalid results isolated; lead proceeds with partial evidence and disclosure.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
\text{Subagent value} = \text{parallel quality gain} + \text{context protection} - \text{coordination and token cost}
$$

Subagents pay when exploration is broad, independent and context-heavy. For narrow sequential work they add cost and synthesis loss; route by task shape and value.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Manage subagent fleets with explicit budgets per task tier and dashboards showing spawn counts, depth distribution, token share and merge-conflict rates. Sample subagent reports against their full transcripts to estimate omission rates; if decisive details are being lost, strengthen result contracts before blaming models. Cache or reuse subagent findings within a task where subtasks overlap, and deduplicate briefs the parent generates in parallel. Review spawn policy whenever base models improve: longer context windows and stronger single agents shrink the region where isolation pays, and the spawn threshold should move accordingly rather than remaining a launch-day constant.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a codebase-migration agent. Parent plans the migration; subagents each explore one module (dependencies, test coverage, risky patterns) in parallel, returning structured reports. Sequential single-agent exploration: 48 minutes, parent context saturated with file dumps, migration plan quality rated 3.2/5 by engineers. Subagent version: 11 minutes wall-clock, parent context holds only six module reports, plan quality 4.1/5. Token cost rises 1.9× (USD 2.30 to USD 4.40 per migration assessment, hypothetical), but engineer review time falls by a hypothetical 35 minutes. One failure is instructive: a subagent omits a generated-code directory from its report because the brief did not mention it — brief templates gain a mandatory "exclusions and blind spots" field.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: lead agent alone researches 12 sources serially, context bloated, success 76%, 4.10 dollars. Four subagents explore in parallel returning 800-token findings each: success 87%, cost 2.60 dollars, latency halved (teaching numbers). Isolation plus condensation converted context liability into parallelism asset.

## 5. Code and artefacts

```python
async def delegate(lead, subtasks, budget):
    results = await gather_isolated([
        spawn_subagent(t, token_cap=budget.per_worker,
                       result_schema=Finding) for t in subtasks],
        timeout=budget.deadline)
    findings = [r for r in results if r.valid]
    return lead.synthesise(findings, require_citations=True)
```

Result schema and token caps enforced by harness; invalid or late results isolated. Log subagent cost and acceptance rate to tune fan-out width per task class.

## 6. Options, comparisons and trade-offs

| Approach | Context protection | Parallelism | Cost | Risk |
|---|---|---|---|---|
| Single agent | None | No | Lowest tokens | Window saturation, slow |
| Subagents | Strong | Yes | Higher total tokens | Omission in summaries |
| Supervisor–workers | Strong | Yes | Coordination overhead | Routing/synthesis errors |
| Agent-as-tool | Scoped | Possible | Low | Bounded I/O only |
| Handoff | Transfers | No | Context transfer | Ownership moves |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Summary omission:** the decisive detail stays in the subagent's discarded context.
- **Spawn explosion:** recursive subagents, each spawning more; cost and latency detonate without caps.
- **Brief starvation:** subagent lacks a constraint the parent assumed was obvious, optimises the wrong thing.
- **Merge mush:** parent averages contradictory reports instead of investigating the contradiction.
- **Parallel waste:** spawning five subagents for work one search would settle.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Set fan-out policy by task value, require result contracts in designs and monitor duplicate work. Subagent count is a budget decision, not an ambition signal.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Result acceptance rate | Contract quality | By subtask type |
| Lead context consumed per finding | Condensation quality | Verbose results taxed |
| Duplicate exploration rate | Coordination waste | Partition subtasks explicitly |
| Cost and latency vs single agent | Whether isolation pays | Equal-task comparison |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify result acceptance rate — contract quality; enforce: by subtask type.
- Verify lead context consumed per finding — condensation quality; enforce: verbose results taxed.
- Verify duplicate exploration rate — coordination waste; enforce: partition subtasks explicitly.
- Verify cost and latency vs single agent — whether isolation pays; enforce: equal-task comparison.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Subagents or one agent with tools?**

Model answer: Subagents for parallel independent exploration and context protection; single agent for sequential context-heavy work. Compare cost, latency and quality on representative tasks.

Follow-up to expect: Hybrid? Lead retains judgment, subagents explore, tools execute.

**Q2. Subagents duplicate each other's work. Fixes?**

Model answer: Explicit partition of scope, shared visited-set, lead-side deduplication and fan-out tuned to independence.

Follow-up to expect: Metric? Overlap rate of sources and findings.

### Rapid-fire follow-ups

**Q: When do subagents beat one agent?** A: Parallelisable, context-heavy exploration where the parent needs conclusions and evidence, not transcripts — and where subtasks are independently briefable.

**Q: What belongs in a result contract?** A: Answer, evidence pointers, confidence, assumptions, exclusions/blind spots, and gaps — enabling merge and challenge.

**Q: How do you control cost?** A: Caps on count, depth, tokens and time; cheaper models for exploration; spawn only when parallelism or isolation pays.

**Q: How do you debug a bad merged answer?** A: Linked traces parent-to-child; attribute to brief quality, subagent execution, or merge logic, each with its own eval slice.

**Q: Subagents versus supervisor–worker?** A: Subagents are an ephemeral spawn-and-return primitive inside a parent's task; supervisor–worker is a standing architecture with routing and synthesis ownership. They compose.

## 10. Practice problems with solutions

**Problem 1.** Four subagents, each returns 6k tokens. Lead context impact?

Solution: 24k tokens of findings; enforce condensation caps and schemas.

**Problem 2.** Exploration is sequential and dependent. Primitive?

Solution: Single agent; subagents add synthesis loss without parallelism gain.

**Problem 3.** Subagent branch unproductive. Control?

Solution: Token and time caps, progress checks, early termination.

## 11. Cheat sheet

- Subagent = isolated context, bounded brief, distilled structured result, parent accountable.
- Isolation protects parent context; total tokens usually rise.
- Result contract: answer, evidence, confidence, assumptions, blind spots.
- Cap count, depth, tokens, time; tier models by role.
- Ideal: parallel, context-heavy, independently verifiable subtasks.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Context isolation, Task contracts, Result condensation, Parallelism management, Cost control, Failure handling); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, How We Built Our Multi-Agent Research System: [https://www.anthropic.com/engineering/multi-agent-research-system](https://www.anthropic.com/engineering/multi-agent-research-system)
- Anthropic, Effective Context Engineering for AI Agents: [https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
