---
title: Context compaction, summarisation & context-rot management
group: Latest — Dec 2026 update
order: 347
---
# Context compaction, summarisation & context-rot management

## Definition

Context compaction is the process of shrinking a long agent conversation or task history — by summarising, truncating, or extracting structured state — so work can continue within the model's context window. Context rot is the degradation that precedes it: as context fills with stale tool outputs, dead ends and repeated content, attention dilutes, instructions get buried, and quality falls even before hard limits hit. Managing both is a product decision about what the agent must never forget, what it may summarise, and what users should see of the process.

## Intuition

A long project accumulates a desk buried in printouts. Compaction is tidying: file the signed contract, bin the drafts, write a one-page status note. Done well, the agent works faster and clearer. Done carelessly, someone bins the contract and keeps the drafts — the agent then confidently violates a constraint agreed an hour ago. The risk is asymmetric: losing small talk costs nothing; losing an approval, a budget, a "never contact this client" instruction, or the exact error message being debugged costs the task.

## Diagram

```text
long context --> compaction / summarisation --> working context
        |  risk: lost detail, context rot                    |
        +---- keep anchors: goals, decisions, open items ----+
```

## How it works / Formal theory

Strategies form a ladder. **Truncation:** drop oldest turns; simple, brutal. **Summarisation:** model-written digest of history, optionally structured into goals, decisions, constraints, state, open items. **Extraction:** move durable facts into typed state/memory outside the window, retrieved on demand. **Tool-output pruning:** replace bulky results (file dumps, search results) with references or digests once used. Triggers: token threshold (e.g. 70–80% of window), step count, or phase boundaries. Protected content classes must bypass compaction verbatim: system/policy instructions, user constraints and approvals, current plan, unresolved errors, identifiers and numbers that will be acted on.

```
effective context = protected content + structured state
                  + summary + recent turns (verbatim)
compaction loss risk rises with: summary compression ratio,
  share of constraints in compacted region, turns since compaction
metrics: post-compaction error rate, constraint-violation rate,
  task completion vs context length, tokens saved per task
```

User-visible summaries are a trust feature: "Here's what I'm carrying forward" lets users correct the record before errors compound. Eval design: run long tasks with and without compaction at several thresholds, scoring completion and constraint adherence; the optimal trigger is empirical, not aesthetic. Also plan for compaction of the compaction — summaries of summaries drift, so periodic re-grounding from structured state and source artefacts beats endless digest chains.

## Worked example

Hypothetical: a research agent running 3-hour investigations. Without compaction it hits the window at ~90 minutes and quality (citation accuracy) declines after ~60 minutes as tool outputs accumulate — context rot measured as a 9-point accuracy drop. V1 summarises everything at 80% fullness: tasks complete, but constraint violations ("exclude pre-2020 sources") appear in 6% of reports because constraints were summarised away. V2 protects constraints/approvals verbatim, extracts findings into structured state with source pointers, prunes tool outputs to digests, and shows users the carried-forward summary. Hypothetical result: completion 94% (from 78%), constraint violations 0.7%, token cost per task down 35%, and users correct the summary in 3% of tasks — catching errors no eval had enumerated.

## Comparisons & trade-offs

| Strategy | Continuity | Cost saving | Risk | Fits |
|---|---|---|---|---|
| No compaction, bigger window | Full until limit | None, cost grows | Rot + hard stop | Short tasks |
| Truncation | Poor | High | Loses early constraints | Disposable chat |
| Free-text summary | Medium | High | Drift, lost specifics | General long tasks |
| Structured state + summary | High | High | Schema design effort | Production agents |
| Retrieval over history | High | Medium | Retrieval misses | Very long horizons |

## Failure modes & traps

- **Compacting the contract:** constraints, approvals and budgets summarised into vague prose, then violated.
- **Summary drift:** each compaction paraphrases the last; numbers and names mutate silently.
- **Invisible compaction:** users cannot see or correct what the agent now believes.
- **Premature compaction:** summarising at 30% fullness to save tokens, paying quality for pennies.
- **Losing error evidence:** the exact stack trace being debugged is digested into "an error occurred".

## Interview follow-ups

**Q: What must never be compacted?** A: Policy/system instructions, user constraints and approvals, budgets, current plan, unresolved errors, and exact identifiers/numbers awaiting action.

**Q: When do you trigger compaction?** A: Empirically — measure quality versus context length, trigger before rot bites (often 70–80% fullness or at phase boundaries), not only at the hard limit.

**Q: How do you evaluate compaction?** A: Long-task evals with/without, scoring completion, constraint adherence and post-compaction errors; compare thresholds and strategies.

**Q: Structured state versus summary?** A: State for facts that must be exact and queryable; summary for narrative continuity. Production systems use both.

**Q: Should users see summaries?** A: Yes for consequential work — inspection and correction convert silent drift into a trust feature.

## Operating notes

Tune compaction with production telemetry, not intuition. Plot task success and constraint violations against context length at compaction time to find where rot actually begins for your workload; different task types rot at different rates. Audit summaries by sampling: compare carried-forward summaries against the history they replaced, scoring omitted constraints and mutated numbers. Version the compaction prompt and protected-content rules like any harness component, and include long-task cases in regression evals so a compaction change cannot silently shorten the agent's effective memory. Offer users a visible memory summary on long tasks — corrections there are free labelled data.

## Cheat sheet

- Context rot degrades quality before the window fills; compaction trades detail for continuity.
- Protect constraints, approvals, budgets, plan and errors verbatim.
- Structured state + summary + recent verbatim turns beats summary alone.
- Trigger by measured quality decay, not just token count.
- Show users the carried-forward summary; let them correct it.
