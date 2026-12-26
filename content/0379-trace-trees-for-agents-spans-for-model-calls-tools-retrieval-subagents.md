---
title: Trace trees for agents: spans for model calls, tools, retrieval, subagents
group: Latest — Dec 2026 update
order: 379
---
# Trace trees for agents: spans for model calls, tools, retrieval, subagents

> L10. Telemetry & observability for PMs (2026)

## Definition
A trace tree is the structured record of one user task executed by an agent: a root span for the task, child spans for each model call, tool invocation, retrieval query, and subagent delegation, each with start/end times, inputs and outputs (subject to privacy policy), token counts, cost, model and prompt versions, and status. Parent–child links preserve causality, so the tree shows not just what happened but what triggered what. For PMs, trace trees are the primary debugging and accountability artefact: where quality, cost, or latency went, and proof of what the agent actually did.

## Intuition
A final answer with no trace is a verdict with no court transcript. The trace tree is the transcript: every witness called, every document consulted, every pause. When a customer asks "why did it refund the wrong order?", the trace is the difference between an answer and a shrug.

## Diagram

```text
root span: user task
  |- model call span (tokens, cost, version)
  |- retrieval span
  |- tool span
  +- subagent span
       +- model/tool spans...   (parent-child = causality)
```

## How it works / Formal theory
Each span carries a standard attribute set: span type (model/tool/retrieval/subagent), name, duration, token usage for model spans, arguments and result summary for tool spans, document IDs and scores for retrieval, and error status with error class. The root span carries task-level attributes: user or tenant ID (pseudonymised as policy requires), feature, experiment cohort, prompt/model/tool/harness versions, total cost, and outcome label once known. Reading a trace is a skill: find the critical path (spans whose durations sum to end-to-end latency — parallel tool calls overlap, so wall-clock is not the sum of spans), locate retries and loops, check whether retrieval returned the document the answer cites, and verify the model's tool arguments against the user's actual request. Key PM metrics derive from traces: trace coverage (% of tasks with complete trees — target near 100% for agent actions), time-to-diagnose incidents, span error rates by tool, and the distribution of steps per task. Requirements to specify before launch: trace IDs surfaced in bug reports, support tooling, and admin consoles; retention matched to dispute windows; sampling policy that never samples away errors or high-cost outliers; and export in an open format so changing observability vendors does not orphan history. Subagent spans nest recursively — a delegated research agent is a child tree, with its own cost rolled up to the root so total task cost is never understated.

## Worked example
Hypothetical: users report a travel agent "takes forever and books wrong dates". A sampled trace tree shows: root task 48s; planner model call 3s; flight search tool 2s; hotel search 2s (parallel); then eleven sequential model calls of ~3.5s each re-checking the same itinerary — a reflection loop with no step budget; final booking tool call with a checkout date one day off, because the retrieval span returned a policy document with dates in DD/MM format that the model read as MM/DD. Two fixes with owners: cap reflection steps at 3 (latency), and normalise dates to ISO format in tool outputs (correctness). Median task latency falls from 41s to 14s; date errors in the sampled audit fall to zero. Neither fix was findable from aggregate metrics alone.

## Comparisons & trade-offs
| Artefact | Shows | Misses |
|---|---|---|
| Trace tree | Causality, per-step cost/latency/errors, exact arguments | Aggregate trends (needs metrics layer) |
| Aggregate metrics/dashboards | Trends, SLOs, slice comparisons | Why a specific task failed |
| Raw logs | Everything, unstructured | Causality; painful to query |
| Session replay (UI) | What the user saw | Model/tool internals behind the answer |

## Failure modes & traps
- **Orphan spans:** subagent or async tool spans not linked to the root, so cost and errors vanish from task totals.
- **Sampling away the interesting:** uniform sampling keeps boring successes and drops rare failures; always keep errors, escalations, and cost outliers.
- **Payload-free traces:** spans with timings but no arguments/results cannot answer "why"; capture content under privacy policy, or at least hashes and IDs.
- **Clock and parallelism confusion:** summing span durations overstates latency when calls run in parallel; use the critical path.
- **Trace ID not in support flow:** engineers can debug, support cannot find the trace; surface IDs where complaints arrive.

## Interview follow-ups
**Q: What telemetry do you require before launching an agent?** A: Complete trace trees with version stamps, cost/token/latency per span, outcome labels, error-preserving sampling, trace IDs in support tooling, and retention covering the dispute window.
**Q: A task cost $4 when the median is $0.20. Investigate how?** A: Open the trace: count model calls, look for loops/retries, oversized retrieved context, and subagent fan-out; then set per-task budgets and loop caps.
**Q: Latency p95 doubled. First move?** A: Compare critical paths in sampled traces before/after: which span type grew — model time, tool time, queueing, or step count.
**Q: How much trace content do you store?** A: Enough to debug and audit under the privacy policy: arguments, IDs, and redacted payloads, with retention and access controls matched to data sensitivity.
**Q: Build or buy tracing?** A: Emit open-standard spans either way; buy the UI/analytics layer unless data residency or scale economics force building.

## Cheat sheet
- One task = one trace tree; spans for model, tool, retrieval, subagent calls.
- Root span: versions, cohort, total cost, outcome. Children roll cost up.
- Read the critical path for latency; count steps for cost and loop detection.
- Never sample away errors/outliers; surface trace IDs in support.
- Trace coverage near 100% for agent actions is a launch requirement.
