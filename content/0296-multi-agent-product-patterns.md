---
title: Multi-agent product patterns
group: Latest — Dec 2026 update
order: 296
---
# Multi-agent product patterns

## Definition

Multi-agent product patterns are architectures where several specialised agents collaborate under some coordination scheme — orchestrator and workers, planner and executor, critic and generator, or peer handoffs — instead of one agent doing everything. The pattern choice determines cost, latency, reliability, and debuggability, and is justified only when it beats a single well-equipped agent on measured task outcomes.

## Intuition

Specialisation helps humans because attention and expertise are scarce; for agents, the analogous scarcities are context and reliability. Splitting work isolates context (each agent sees only what it needs), allows parallel execution, and lets different models or prompts optimise different subtasks. But every handoff loses information, multiplies cost, and adds failure modes. The mature position is sceptical: multi-agent is a tool for specific structural problems, not a default architecture or a marketing claim.

## Diagram

```text
                 +------------------+
   user task --> |  orchestrator    |
                 +---+----------+---+
                     |          |
              +------v---+  +---v-------+
              | worker A |  | worker B  |  (scoped tools/context)
              +------+---+  +---+-------+
                     +-----+----+
                           v
                     merged result
```

## How it works

Common patterns and their product logic:

```
Orchestrator-worker: central agent decomposes, delegates, integrates
                     - control and coherence; orchestrator is bottleneck
Planner-executor:    plan first, then execute steps, replan on failure
                     - inspectable plan; plan quality caps outcome
Generator-critic:    one produces, another evaluates against rubric
                     - quality lift; cost roughly doubles per iteration
Peer handoff/swarm:  agents transfer control by expertise
                     - flexible; loop and accountability risks
Parallel specialists: independent subtasks run concurrently, results merged
                     - latency win; merge conflicts need resolution rules
```

Design decisions: task decomposition boundaries (split by expertise or context need, not by org chart), shared state design (what each agent sees, blackboard versus message passing), result contracts (structured outputs the integrator can verify), budgets per agent and overall, loop prevention (handoff limits, progress checks), and trace design so a failure can be attributed to a specific agent and handoff. Evaluation must compare against the single-agent baseline on completion, quality, cost per successful task, and latency; patterns that win on quality but triple cost need a value justification.

Start single-agent. Add agents when evidence shows context overload, parallelisable latency, or a verification gap that a critic demonstrably closes.

## Worked example (hypothetical)

Hypothetical: a credit-memo drafting product. Single agent baseline: drafts from financials and policy documents; quality rubric score 3.6 of 5, frequent missed policy clauses. Multi-agent design: researcher agent extracts financial facts with citations; drafter writes the memo from facts only; critic agent checks memo against policy checklist and arithmetic, returning specific defects; drafter revises once. Measured hypothetically on 80 historical cases: rubric score 4.3, policy-clause misses down 70%, cost per memo up 2.4x, latency up from 40 to 95 seconds. Product decision: adopt for memos above a value threshold where quality justifies cost; keep single-agent for small cases. Note the discipline — pattern adopted selectively, on measured lift, with the baseline comparison stated.

## Comparisons & trade-offs

| Pattern | Strength | Cost/risk |
| --- | --- | --- |
| Single agent + tools | Simple, cheap, coherent | Context overload, no verification |
| Orchestrator-worker | Control, parallel workers | Bottleneck, integration burden |
| Planner-executor | Inspectable, resumable | Bad plans executed faithfully |
| Generator-critic | Measurable quality lift | Cost/latency multiply per round |
| Peer handoff | Flexible expertise routing | Loops, diffuse accountability |
| Parallel specialists | Latency reduction | Merge conflicts, duplicated work |

Central trade-off: quality and parallelism against cost, latency, and failure surface. Every additional agent is another probabilistic component whose errors compound; reliability maths punishes long chains of individually decent agents. Verification points and result contracts are how patterns earn back that reliability.

## Failure modes & traps

- **Multi-agent by fashion:** five agents where one with good tools suffices.
- **Handoff information loss:** context summarised into uselessness at each transfer.
- **Looping peers** passing a task back and forth without progress checks.
- **Cost explosion:** critic iterations and parallel workers without budgets.
- **Unattributable failures:** traces that cannot show which agent erred.
- **No baseline comparison:** pattern adopted without single-agent benchmark.
- **Shared-state chaos:** agents overwriting each other's work silently.
- **Accountability diffusion:** no single owner for the final outcome.

## Interview follow-ups

**Q: "When do multiple agents beat one?"**
Model answer: context isolation, parallel latency, specialisation, or a verification gap — demonstrated against a single-agent baseline on quality and cost per successful task.

**Q: "Which pattern for a research-and-report product?"**
Model answer: orchestrator with parallel researcher workers and a critic on the final report, with result contracts and per-agent budgets.

**Q: "How do you prevent agent loops?"**
Model answer: handoff limits, progress checks against task state, budget ceilings, and escalation when iterations stop improving quality.

**Q: "How do you evaluate a multi-agent system?"**
Model answer: end-task completion and quality versus baseline, cost and latency per success, plus per-agent and handoff failure attribution from traces.

**Q: "What is the biggest hidden cost?"**
Model answer: information loss and error compounding at handoffs, plus debugging complexity; structured result contracts and tracing mitigate both.

## Applying it

Organisationally, multi-agent systems need an owner for the whole, not just owners per agent. Someone must own decomposition choices, result contracts, end-to-end evaluation, and the decision to simplify back to fewer agents when evidence warrants. Without that ownership, patterns accrete — a critic added here, a specialist there — until cost and complexity exceed the value any single addition created, and nobody can reconstruct why the system looks as it does.

## Cheat sheet

- Start single-agent; add agents on measured evidence, not fashion.
- Patterns: orchestrator-worker, planner-executor, generator-critic, handoff, parallel.
- Split by context need or expertise; define structured result contracts.
- Budgets per agent and overall; loop prevention and progress checks.
- Always benchmark against single-agent baseline on cost per successful task.
- Trace every handoff so failures are attributable.
