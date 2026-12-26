---
title: observability and tracing (prompt/response/tool traces, latency, cost, errors
group: TRACK B — AI Product Management (core to frontier)
order: 177
---

# Observability and tracing (prompt/response/tool traces, latency, cost, errors)

## Definition
Observability for AI systems is the ability to reconstruct what happened in any interaction and understand system behaviour in aggregate: full traces of prompts, retrieved context, model responses, tool calls and results, with latency, token and cost accounting, error classification and quality signals attached. Tracing is the per-request record; observability is what the collection of traces lets you diagnose.

## Intuition
Running an AI product without traces is flying with the cockpit voice recorder thrown away. When a user reports "it told me the wrong fee", you need the exact prompt, the documents retrieved, the model version and the tool results from that moment — not a similar conversation you generate later and hope matches. Every serious AI incident review begins with the same question: show me the trace.

## Diagram

```text
Request -> trace: prompt, retrieval, tool calls, tokens, latency, cost
  -> dashboards + alerts -> drill into failing traces -> fix + eval case
```

## How it works / Formal theory
A trace is a tree of spans: request, context assembly, retrieval, model call, tool calls, guardrail checks, response. Each span records inputs, outputs, timing, tokens, cost, model and prompt versions, and outcome. Attach identifiers that join the AI trace to product analytics and support tickets, so a complaint, a metric dip and a trace are one investigation, not three.

Aggregate views matter as much as individual traces: latency percentiles (p50/p95/p99) per stage, cost per task distribution, error rates by type, tool failure rates, quality scores from sampled judging joined to traces. Percentiles, not averages: mean latency hides the tail users actually complain about.

```
per-request cost = sum over model calls (input tokens x price_in
                   + output tokens x price_out) + tool/API costs
track: median and p95 cost per successful task, not per request
```

Privacy engineering is integral: traces contain user data and sometimes secrets pasted into prompts. Redact at capture, encrypt at rest, restrict access by role, set retention by data class, and honour deletion. Sampling strategy balances cost and completeness: full traces for errors, escalations and sampled successes; metrics for everything. Finally, traces feed the improvement loop — failure clustering, eval case mining, regression suites — which is where observability pays for itself.

A further consideration is versioning discipline: model, prompt template, retrieval index and tool schemas all change, and a trace without versions cannot be compared across time. Stamp every trace with the full configuration identity, so quality movements can be attributed to a change rather than debated from memory. The same stamp makes rollbacks verifiable: after reverting, traces should show the old configuration serving traffic.

## Worked example
Hypothetical: users report intermittent wrong account balances from an assistant. Aggregate metrics look normal. Trace inspection of complaint-linked requests shows a pattern: when a balance tool call times out, the model answers from an earlier cached figure in the conversation instead of admitting failure. The trace makes the mechanism undeniable — tool span error, followed by a confident answer citing the stale number. Fix: on tool failure, the harness injects an explicit "balance unavailable" result and the prompt forbids answering balances from history; a regression case is added. Without traces, the team would have debated model quality for weeks; with them, diagnosis took an afternoon.

## Comparisons & trade-offs
| Practice | Diagnoses | Cost | Blind spot |
|---|---|---|---|
| Full traces, sampled retention | Individual failures, mechanisms | Storage, privacy engineering | Aggregate trends need metrics layer |
| Metrics only | Trends, alerts | Low | Cannot explain any single failure |
| User reports only | Severe visible issues | Support burden | Silent failures, no mechanism |
| Quality judging joined to traces | Failure clusters at scale | Judge cost | Judge bias, sampling limits |

## Failure modes & traps
- **Logging outputs without inputs:** the answer is recorded, the prompt and retrieved context that caused it are not.
- **No version stamps:** model/prompt/index changes invisible in traces; regressions unattributable.
- **Averages instead of percentiles:** tail latency and cost explosions hidden.
- **Traces as privacy liability:** raw user data retained indefinitely, broadly accessible.
- **Unjoinable systems:** AI traces, analytics and tickets with no shared IDs.
- **Collecting without mining:** terabytes of traces, no failure clustering or eval-case pipeline.

## Interview follow-ups
**Q: What must a trace contain?**
A: Inputs, retrieved context, model/prompt/index versions, tool calls and results, guardrail outcomes, latency, tokens, cost, and IDs joining to analytics and tickets.

**Q: Full logging versus sampling?**
A: Metrics for everything; full traces for errors, escalations and a success sample, with retention and redaction by data class. Cost and privacy both demand sampling design.

**Q: How does observability drive quality work?**
A: Failure clustering from traces prioritises fixes; mined failures become regression cases; quality judging joined to traces shows which slices degrade.

**Q: Latency p95 spiked. Where do you look?**
A: Stage-level percentiles: retrieval, model time-to-first-token, tool calls, guardrails. The span tree localises the regression.

**Q: Privacy controls on traces?**
A: Redaction at capture, encryption, role-based access, retention limits, deletion honouring — designed before launch, not after an audit.

## Cheat sheet
- Trace = span tree: context, retrieval, model, tools, checks, versions.
- Stamp configuration versions or lose attribution.
- Percentiles for latency and cost; cost per successful task.
- Join traces to analytics and tickets with shared IDs.
- Redact, restrict, retain deliberately — traces hold user data.
- Mine traces for failure clusters and regression cases.
