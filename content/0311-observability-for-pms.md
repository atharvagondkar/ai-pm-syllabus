---
title: Observability for PMs
group: Latest — Dec 2026 update
order: 311
---
# Observability for PMs

> L3. Evals, quality & AI operations for PMs (2026)

## Definition

AI observability is the instrumentation that lets a team see what a model-powered product actually did in production: traces of each request through prompts, retrieval, tool calls and model responses; cost, latency and quality signals per trace; and aggregation into dashboards, failure clusters and an error-analysis loop. For PMs it answers the questions dashboards of uptime cannot: why did quality drop on Tuesday, which failure class is growing, what does a successful task cost, and which slice of users is being failed.

## Intuition

Traditional software observability asks "is it up and fast?" AI observability must also ask "was it right, and how would we know?" Outputs are probabilistic, failures are semantic rather than crashes, and a 200 OK can contain a confidently wrong answer. Without traces, every quality debate is anecdote versus anecdote. With them, a PM can move from "users say it's worse" to "groundedness on refund cases fell after the index change, here are 40 examples."

## Diagram

```text
request --> prompt/retrieval/tool/model spans (trace)
        |
        v
cost + latency + quality per trace --> dashboards --> failure clusters
        ^                                                    |
        +---------------- fix + re-eval ---------------------+
```

## How it works / Formal theory

Instrument every request with a trace ID spanning: user/task metadata (segment, channel, risk tier), model and prompt versions, retrieved chunks with scores, tool calls with arguments/results, token counts and cost, latency per stage, output, and downstream outcome signals (accepted, edited, escalated, reopened, complained). Sample intelligently: store all high-risk and failed traces, sample routine successes, respect PII retention rules with redaction.

Dashboards a PM should own: task success and quality proxies over time by slice; cost per successful task; latency p50/p95 by stage; tool error rates; retrieval hit quality; escalation/override rates; judge scores on sampled traffic with human-audit calibration. Failure clustering groups traces by embedding or error taxonomy so a thousand failures become five named classes with counts and examples. The error-analysis loop is the operating rhythm:

```
sample failures -> label failure stage -> count by class -> fix largest class
-> add cases to golden set -> verify in eval gate -> watch class shrink in prod
```

Alerting on quality, not just errors: success-rate drop by slice, cost-per-success spike, tool failure surge, judge-score drift. Privacy and security: traces contain user data — access controls, redaction, retention TTLs, and audit of who viewed what are product requirements, especially in finance and health.

Tooling choices follow the same logic whether built or bought: OpenTelemetry-style trace standards, LLM-specific platforms for prompt/version management and judge scoring, and warehouse export for joining traces with business outcomes. The PM decision is what must be queryable in minutes during an incident: slice by version, segment, tool and failure class without an engineering ticket. Define trace schema as a product contract with engineering — fields, sampling, retention — and review it whenever a new model, tool or channel ships, because uninstrumented launches are unobservable launches. Cost observability deserves equal billing: token spend by feature, customer and task type, with alerts before finance finds the surprise.

## Worked example

Hypothetical: resolution rate for a support agent falls from 71% to 66% over a week with no deploy. Traces sliced by intent show the drop concentrated in address-change tasks after a CRM tool schema update: the agent now sends a deprecated field, the tool silently ignores it, and tasks "complete" without effect. Failure clustering surfaces 1,300 such traces; outcome signals (repeat contact) confirm. Fix is a schema migration plus a state-verification step; the class is added to the golden set and a tool-contract test to CI. Without trace-level tool arguments and outcome joining, the team would have debated model quality for weeks. Time to diagnosis: one afternoon (hypothetical).

## Comparisons & trade-offs

| Signal layer | Question answered | Latency to insight | Limitation |
|---|---|---|---|
| Uptime/latency APM | Is it running fast? | Minutes | Blind to wrong answers |
| Trace inspection | What happened in this case? | Minutes | Anecdote without aggregation |
| Quality dashboards by slice | Where is it failing? | Hours | Needs outcome labels/judges |
| Failure clustering | What are the failure classes? | Hours-days | Taxonomy needs human labelling |
| Outcome joining | Did it create business value? | Days-weeks | Attribution lag |

## Failure modes & traps

- **Logging outputs only:** no prompt/retrieval/tool context, failures unexplainable.
- **No version tags:** quality shifts unattributable to model/prompt/index changes.
- **Vanity dashboards:** volume and latency green while resolution rots.
- **Unsampled storage blowup or over-sampling:** cost explosion or missing rare failures.
- **PII in traces:** unredacted user data with broad internal access.
- **Analysis without loop:** clusters reported, never converted to fixes and eval cases.

## Interview follow-ups

**Q1. Quality dropped, no deploy. First moves?** A: Slice traces by intent/segment/version/tool, check upstream changes (index, tool schema, data), cluster failures, sample and label.

**Q2. What do you instrument per request?** A: Versions, retrieval, tool calls/results, tokens/cost, stage latency, output, outcome signals, risk tier — under one trace ID.

**Q3. How do you know answers are wrong at scale?** A: Outcome proxies (edit/override/escalation/reopen), sampled judge scoring calibrated by humans, complaint mining.

**Q4. Privacy in traces?** A: Redaction, access control, retention TTLs, audit; store high-risk traces fully, sample routine ones.

**Q5. PM's weekly observability ritual?** A: Review top failure classes, cost per success, slice regressions; assign fixes; verify last week's class shrank.

## Cheat sheet

- Trace = versions + retrieval + tools + cost/latency + output + outcome.
- Dashboards by slice: success, cost per success, latency, tool errors, escalations.
- Cluster failures into named classes; fix largest; add to golden set.
- Alert on quality drift, not only crashes.
- Redact PII, control access, TTL traces.
