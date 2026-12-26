---
title: Trace trees for agents: spans for model calls, tools, retrieval, subagents
group: Latest — Dec 2026 update
order: 379
---

# Trace trees for agents: spans for model calls, tools, retrieval, subagents

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
A trace tree is the structured record of one user task executed by an agent: a root span for the task, child spans for each model call, tool invocation, retrieval query, and subagent delegation, each with start/end times, inputs and outputs (subject to privacy policy), token counts, cost, model and prompt versions, and status. Parent–child links preserve causality, so the tree shows not just what happened but what triggered what. For PMs, trace trees are the primary debugging and accountability artefact: where quality, cost, or latency went, and proof of what the agent actually did.

## 2. Intuition
A final answer with no trace is a verdict with no court transcript. The trace tree is the transcript: every witness called, every document consulted, every pause. When a customer asks "why did it refund the wrong order?", the trace is the difference between an answer and a shrug.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Span taxonomy | Model calls, tool executions, retrieval, subagent invocations, human approvals — each a typed span. | See failure table in section 9 |
| Tree structure | Parent-child causality across async, parallel and subagent work; trace context propagation. | See failure table in section 9 |
| Trace as debugging unit | One trace answers: what did the agent see, decide, call, and spend, in order? | See failure table in section 9 |

### 3.1 Span taxonomy
Model calls, tool executions, retrieval, subagent invocations, human approvals — each a typed span. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Tree structure
Parent-child causality across async, parallel and subagent work; trace context propagation. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Trace as debugging unit
One trace answers: what did the agent see, decide, call, and spend, in order? In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Trace trees for agents: spans for model calls, tools, retrieval, subagents diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Span taxonomy</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Tree structure</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Trace as debugging</tspan><tspan x="485" dy="15">unit</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Each span carries a standard attribute set: span type (model/tool/retrieval/subagent), name, duration, token usage for model spans, arguments and result summary for tool spans, document IDs and scores for retrieval, and error status with error class. The root span carries task-level attributes: user or tenant ID (pseudonymised as policy requires), feature, experiment cohort, prompt/model/tool/harness versions, total cost, and outcome label once known. Reading a trace is a skill: find the critical path (spans whose durations sum to end-to-end latency — parallel tool calls overlap, so wall-clock is not the sum of spans), locate retries and loops, check whether retrieval returned the document the answer cites, and verify the model's tool arguments against the user's actual request. Key PM metrics derive from traces: trace coverage (% of tasks with complete trees — target near 100% for agent actions), time-to-diagnose incidents, span error rates by tool, and the distribution of steps per task. Requirements to specify before launch: trace IDs surfaced in bug reports, support tooling, and admin consoles; retention matched to dispute windows; sampling policy that never samples away errors or high-cost outliers; and export in an open format so changing observability vendors does not orphan history. Subagent spans nest recursively — a delegated research agent is a child tree, with its own cost rolled up to the root so total task cost is never understated.

## 6. Deep mechanism: what experts actually manage
A trace tree is the agent's flight recorder. Every model call, tool execution, retrieval and subagent run becomes a span with start/end, inputs/outputs (or references), token and cost attribution, version stamps and status. The hard parts are propagation across async boundaries and subagent delegation, sampling that keeps failures and expensive traces preferentially, and cardinality discipline so attributes remain queryable. Design span taxonomy before choosing a vendor: if 'retrieval' and 'tool call' are indistinguishable in traces, quality debugging degenerates into reading raw logs. Link traces to eval verdicts and user feedback so a bad outcome opens its own evidence.

Observability for agents must reconstruct decisions, not just record uptime: what the agent saw, which versions acted, what it called, what it spent and where quality was lost. The design centre is attribution — every outcome joinable to trace, version tuple, user segment and cost. Without that join, quality incidents become opinion contests and cost surprises arrive as invoices. Privacy is a design constraint from the first span, not a redaction project after the first enterprise review.

## 7. Formal model (KaTeX)
$$
\text{Trace cost}=\sum_{spans} \text{cost}_{span},\qquad \text{critical path}=\max_{\text{paths}}\sum \text{duration}_{span}
$$

Cost sums over all spans; latency follows the critical path through parallel branches — optimising off-path spans does not move p95.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: users report a travel agent "takes forever and books wrong dates". A sampled trace tree shows: root task 48s; planner model call 3s; flight search tool 2s; hotel search 2s (parallel); then eleven sequential model calls of ~3.5s each re-checking the same itinerary — a reflection loop with no step budget; final booking tool call with a checkout date one day off, because the retrieval span returned a policy document with dates in DD/MM format that the model read as MM/DD. Two fixes with owners: cap reflection steps at 3 (latency), and normalise dates to ISO format in tool outputs (correctness). Median task latency falls from 41s to 14s; date errors in the sampled audit fall to zero. Neither fix was findable from aggregate metrics alone.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical debugging session: p95 task latency 18s. Trace waterfall shows model calls 5.1s on critical path, a sequential chain of 6 tool calls 9.8s (four independent, parallelisable), retrieval 1.4s, approval wait 1.7s. Parallelising the four independent calls cuts critical path by about 6s with zero model change. Cost attribution from the same traces: 12% of tasks consume 47% of tokens, all sharing one subagent loop pattern — a budget cap there funds the latency work. Neither insight is available from aggregate dashboards.

## 9. Comparisons, trade-offs and failure modes
| Artefact | Shows | Misses |
|---|---|---|
| Trace tree | Causality, per-step cost/latency/errors, exact arguments | Aggregate trends (needs metrics layer) |
| Aggregate metrics/dashboards | Trends, SLOs, slice comparisons | Why a specific task failed |
| Raw logs | Everything, unstructured | Causality; painful to query |
| Session replay (UI) | What the user saw | Model/tool internals behind the answer |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Orphan spans | **Orphan spans:** subagent or async tool spans not linked to the root, so cost and errors vanish from task totals. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Sampling away the interesting | **Sampling away the interesting:** uniform sampling keeps boring successes and drops rare failures; always keep errors, escalations, and cost outliers. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Payload-free traces | **Payload-free traces:** spans with timings but no arguments/results cannot answer "why"; capture content under privacy policy, or at least hashes and IDs. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Clock and parallelism confusion | **Clock and parallelism confusion:** summing span durations overstates latency when calls run in parallel; use the critical path. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Trace ID not in support flow | **Trace ID not in support flow:** engineers can debug, support cannot find the trace; surface IDs where complaints arrive. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Orphan spans:** subagent or async tool spans not linked to the root, so cost and errors vanish from task totals.
- **Sampling away the interesting:** uniform sampling keeps boring successes and drops rare failures; always keep errors, escalations, and cost outliers.
- **Payload-free traces:** spans with timings but no arguments/results cannot answer "why"; capture content under privacy policy, or at least hashes and IDs.
- **Clock and parallelism confusion:** summing span durations overstates latency when calls run in parallel; use the critical path.
- **Trace ID not in support flow:** engineers can debug, support cannot find the trace; surface IDs where complaints arrive.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Quality dip, cause unknown | Slice by version tuple, tenant, language, intent | Global rollback punishing healthy segments |
| Trace volume cost exploding | Tail-sample failures/expensive, head-sample rest | Blindness or bankruptcy; choose sampling deliberately |
| Enterprise asks content policy | Capture levels per data class, redaction, retention, access audit | Deal blocked on observability design |
| Vendor platform evaluation | Own instrumentation; export test before contract | Trace/eval lock-in compounding |

## 11. Code / artefact

```python
# Emit version-stamped, cost-attributed spans for every agent step
def run_task(task, tracer, versions):
    with tracer.span("invoke_agent", attributes={
        "gen_ai.operation.name": "invoke_agent",
        "app.prompt_version": versions.prompt,
        "app.model_version": versions.model,
        "app.harness_version": versions.harness,
        "app.tenant_id": task.tenant_id,
    }) as root:
        plan = planner(task)                      # child span: plan
        for step in plan.steps:
            result = execute(step)                # child spans: chat / execute_tool / retrieval
            root.set_attribute("app.cost_usd", running_cost())
            if result.severe_failure:
                root.set_attribute("app.severe_failure", True)  # tail-sample this trace
        return assemble(plan)
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| trace completeness rate | Directly tied to span taxonomy and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| spans per task by type | Directly tied to tree structure and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| critical-path latency share | Directly tied to trace as debugging unit and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost concentration (top decile share) | Directly tied to span taxonomy and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| trace-to-feedback link rate | Directly tied to tree structure and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: What telemetry do you require before launching an agent?** A: Complete trace trees with version stamps, cost/token/latency per span, outcome labels, error-preserving sampling, trace IDs in support tooling, and retention covering the dispute window.
**Q: A task cost USD 4 when the median is USD 0.20. Investigate how?** A: Open the trace: count model calls, look for loops/retries, oversized retrieved context, and subagent fan-out; then set per-task budgets and loop caps.
**Q: Latency p95 doubled. First move?** A: Compare critical paths in sampled traces before/after: which span type grew — model time, tool time, queueing, or step count.
**Q: How much trace content do you store?** A: Enough to debug and audit under the privacy policy: arguments, IDs, and redacted payloads, with retention and access controls matched to data sensitivity.
**Q: Build or buy tracing?** A: Emit open-standard spans either way; buy the UI/analytics layer unless data residency or scale economics force building.

**Q: What belongs on every trace?** A: Version tuple, tenant/user segment, task type, token/cost attribution, outcome/feedback linkage and sampling flag. If a field is needed in incidents, it must be captured before incidents.

**Q: How do you sample without losing failures?** A: Tail sampling: keep errors, severe failures, expensive and slow traces at high rate; sample routine successes low. Report sampling rates alongside every metric.

**Q: Build or buy observability?** A: Own instrumentation and data model; buy analysis/eval workflow where export is proven. Re-test export quarterly.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** p95 latency 14s; critical path shows tools 8s, model 4s, queue 2s. First optimisation?

**Solution.** Tool chain: parallelise independent calls, cache lookups, set timeouts. Model optimisation addresses only 4s of the path.

**Problem 2.** Cost/task doubled; tokens/task flat. Hypotheses?

**Solution.** Price-table change, cached-token share collapse, retry/tool charges, runtime metering, mix shift to expensive segment. Attribution by token type and segment distinguishes them.

**Problem 3.** Sampling keeps 5% of traces; severe failure rate estimate is noisy. Fix?

**Solution.** Tail-sample severe failures at 100% with sampling-weight correction for rate estimates, or score quality on a separate stratified sample.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for trace trees for agents and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- One task = one trace tree; spans for model, tool, retrieval, subagent calls.
- Root span: versions, cohort, total cost, outcome. Children roll cost up.
- Read the critical path for latency; count steps for cost and loop detection.
- Never sample away errors/outliers; surface trace IDs in support.
- Trace coverage near 100% for agent actions is a launch requirement.
- Split the bundle: Span taxonomy; Tree structure; Trace as debugging unit — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- OpenTelemetry GenAI semantic conventions, open-telemetry/semantic-conventions-genai repository — Development status as of Dec 2026; pin a version and verify attribute names before implementing.
- OpenTelemetry specification and semantic conventions (opentelemetry.io) — traces, spans, context propagation, sampling.
- Vendor documentation for Langfuse, LangSmith and Phoenix-class platforms — verify ingestion pricing, retention and export behaviour at evaluation time.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
