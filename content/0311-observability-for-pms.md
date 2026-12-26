---
title: Observability for PMs
group: Latest — Dec 2026 update
order: 311
---

# Observability for PMs

AI observability is the instrumentation that lets a team see what a model-powered product actually did in production: traces of each request through prompts, retrieval, tool calls and model responses; cost, latency and quality signals per trace; and aggregation into dashboards, failure clusters and an error-analysis loop. For PMs it answers the questions dashboards of uptime cannot: why did quality drop on Tuesday, which failure class is growing, what does a successful task cost, and which slice of users is being failed.

Evals became the core PM skill because model capability stopped being the bottleneck: measurement is. Anthropic's January 2026 eval guidance, the tau-bench reliability results and the LLM-as-judge literature all converge on one lesson — a single success rate on an easy set is marketing, while sliced, calibrated, repeated-trial measurement with known grader error is engineering. Every launch, pricing and autonomy decision in this syllabus ultimately rests on whether the measurement system can detect the change you care about at the slice where harm or value concentrates.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Observability for PMs flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Trace every run</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Slice + alert</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Diagnose</tspan><tspan x="395" dy="15">failure</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Feed evals</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Observability turns stochastic behaviour into attributable evidence: traces, costs, quality signals and alerts. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Traditional software observability asks "is it up and fast?" AI observability must also ask "was it right, and how would we know?" Outputs are probabilistic, failures are semantic rather than crashes, and a 200 OK can contain a confidently wrong answer. Without traces, every quality debate is anecdote versus anecdote. With them, a PM can move from "users say it's worse" to "groundedness on refund cases fell after the index change, here are 40 examples."

Treat the eval as a measurement instrument with its own error bars. The task set defines the population, the rubric defines the construct, the grader adds noise and bias, and the sample size decides what change you can detect. Reporting a score without its slice sizes, grader agreement and version pins is like reporting revenue without currency or period: the number is not wrong, it is uninterpretable.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Trace trees

Spans for model calls, tools, retrieval and subagents with inputs, outputs, versions and costs. The trace is the unit of debugging and audit.

### Version attribution

Model, prompt, tool schema, skill and harness versions on every trace. Without attribution, regressions are undebuggable.

### Quality signals online

Acceptance, edits, overrides, escalations, abstentions and sampled judge scores as continuous quality telemetry.

### Cost and latency telemetry

Tokens, tool spend and latency percentiles by user, feature, task and customer — the COGS dashboard finance will ask for.

### Alerting on quality

Error budgets for task success and violation rate, not only uptime. AI features fail by degrading, not only by crashing.

### Privacy in telemetry

PII redaction, content-capture policy, sampling and retention. Observability that leaks user data into logs creates the incident it was meant to prevent.

## 3. How it works, formally

Instrument every request with a trace ID spanning: user/task metadata (segment, channel, risk tier), model and prompt versions, retrieved chunks with scores, tool calls with arguments/results, token counts and cost, latency per stage, output, and downstream outcome signals (accepted, edited, escalated, reopened, complained). Sample intelligently: store all high-risk and failed traces, sample routine successes, respect PII retention rules with redaction.

Dashboards a PM should own: task success and quality proxies over time by slice; cost per successful task; latency p50/p95 by stage; tool error rates; retrieval hit quality; escalation/override rates; judge scores on sampled traffic with human-audit calibration. Failure clustering groups traces by embedding or error taxonomy so a thousand failures become five named classes with counts and examples. The error-analysis loop is the operating rhythm:

```
sample failures -> label failure stage -> count by class -> fix largest class
-> add cases to golden set -> verify in eval gate -> watch class shrink in prod
```

Alerting on quality, not just errors: success-rate drop by slice, cost-per-success spike, tool failure surge, judge-score drift. Privacy and security: traces contain user data — access controls, redaction, retention TTLs, and audit of who viewed what are product requirements, especially in finance and health.

Tooling choices follow the same logic whether built or bought: OpenTelemetry-style trace standards, LLM-specific platforms for prompt/version management and judge scoring, and warehouse export for joining traces with business outcomes. The PM decision is what must be queryable in minutes during an incident: slice by version, segment, tool and failure class without an engineering ticket. Define trace schema as a product contract with engineering — fields, sampling, retention — and review it whenever a new model, tool or channel ships, because uninstrumented launches are unobservable launches. Cost observability deserves equal billing: token spend by feature, customer and task type, with alerts before finance finds the surprise.

The quantitative core can be written compactly:

$$
\text{Attributable regression} = \Delta\text{metric} \; \text{decomposed by version, slice and span}
$$

The formula is a discipline: every metric movement must decompose by the version that changed, the slice affected and the span responsible. If your telemetry cannot produce that decomposition within an hour, it is storage, not observability.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: resolution rate for a support agent falls from 71% to 66% over a week with no deploy. Traces sliced by intent show the drop concentrated in address-change tasks after a CRM tool schema update: the agent now sends a deprecated field, the tool silently ignores it, and tasks "complete" without effect. Failure clustering surfaces 1,300 such traces; outcome signals (repeat contact) confirm. Fix is a schema migration plus a state-verification step; the class is added to the golden set and a tool-contract test to CI. Without trace-level tool arguments and outcome joining, the team would have debated model quality for weeks. Time to diagnosis: one afternoon (hypothetical).

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: task success falls 88% to 83% overnight. Version attribution shows a prompt change at 02:00; slice decomposition isolates document-heavy tasks; span analysis shows retrieval returning fewer chunks after a context-budget change in the same release. Rollback restores 87.6% within the hour. Without attribution, the same incident becomes a week of model-blaming. Fund the decomposition path before you need it.

## 5. Code and artefacts

```python
with tracer.span("agent_run", task_id=task.id) as run:
    run.set_attributes({
        "model": model.version, "prompt": prompt.version,
        "harness": harness.version, "tenant": task.tenant})
    with tracer.span("retrieve") as s:
        docs = retriever.search(task.query)
        s.set_attribute("docs_returned", len(docs))
    with tracer.span("tool_call", name=tool.name) as s:
        result = tool.execute(args, idempotency_key=key)
        s.set_attribute("cost_usd", result.cost)
```

OpenTelemetry-style spans with version and cost attributes; GenAI semantic conventions are standardising names across vendors. Redact content by policy, sample intelligently and retain traces long enough for incident and audit needs.

## 6. Options, comparisons and trade-offs

| Signal layer | Question answered | Latency to insight | Limitation |
|---|---|---|---|
| Uptime/latency APM | Is it running fast? | Minutes | Blind to wrong answers |
| Trace inspection | What happened in this case? | Minutes | Anecdote without aggregation |
| Quality dashboards by slice | Where is it failing? | Hours | Needs outcome labels/judges |
| Failure clustering | What are the failure classes? | Hours-days | Taxonomy needs human labelling |
| Outcome joining | Did it create business value? | Days-weeks | Attribution lag |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Logging outputs only:** no prompt/retrieval/tool context, failures unexplainable.
- **No version tags:** quality shifts unattributable to model/prompt/index changes.
- **Vanity dashboards:** volume and latency green while resolution rots.
- **Unsampled storage blowup or over-sampling:** cost explosion or missing rare failures.
- **PII in traces:** unredacted user data with broad internal access.
- **Analysis without loop:** clusters reported, never converted to fixes and eval cases.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Require traceability in vendor contracts and internal launch checklists; review quality and cost dashboards weekly with engineering. Decide content-capture policy with privacy counsel and communicate it to enterprise buyers as a feature.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Trace completeness rate | Debuggability | Missing spans block autonomy increases |
| Time to attribute a regression | Observability value | Target under one hour for major moves |
| Cost per successful task by segment | COGS control | Alert on retry and token inflation |
| Quality-signal coverage | Online measurement | Acceptance/edit/override captured per feature |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: refresh a rotating slice of the golden set from production monthly while keeping a frozen core, recalibrate judges against fresh human labels, audit grader agreement per dimension and publish an eval card with every release. Measurement systems drift like products do; without scheduled recalibration, gates quietly stop meaning what the launch review thinks they mean.

Decision checklist for this topic:

- Verify trace completeness rate — debuggability; enforce: missing spans block autonomy increases.
- Verify time to attribute a regression — observability value; enforce: target under one hour for major moves.
- Verify cost per successful task by segment — cogs control; enforce: alert on retry and token inflation.
- Verify quality-signal coverage — online measurement; enforce: acceptance/edit/override captured per feature.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Uptime is 99.99% but users say quality collapsed. Response?**

Model answer: AI degradation is not downtime: check quality signals, version changes, slice decomposition and span behaviour. Alert on task success and violations beside availability.

Follow-up to expect: First artefact? Traces from before and after the suspected change, same task class.

**Q2. Build or buy observability?**

Model answer: Buy commodity tracing and dashboards; build domain quality signals, eval integration and cost attribution that encode your product semantics. OpenTelemetry conventions reduce lock-in.

Follow-up to expect: Lock-in control? Exportable traces and standard conventions in contract.

### Rapid-fire follow-ups

**Q1. Quality dropped, no deploy. First moves?** A: Slice traces by intent/segment/version/tool, check upstream changes (index, tool schema, data), cluster failures, sample and label.

**Q2. What do you instrument per request?** A: Versions, retrieval, tool calls/results, tokens/cost, stage latency, output, outcome signals, risk tier — under one trace ID.

**Q3. How do you know answers are wrong at scale?** A: Outcome proxies (edit/override/escalation/reopen), sampled judge scoring calibrated by humans, complaint mining.

**Q4. Privacy in traces?** A: Redaction, access control, retention TTLs, audit; store high-risk traces fully, sample routine ones.

**Q5. PM's weekly observability ritual?** A: Review top failure classes, cost per success, slice regressions; assign fixes; verify last week's class shrank.

## 10. Practice problems with solutions

**Problem 1.** Success drops only for one tenant. Decomposition path?

Solution: Version, slice, span: check tenant config, data freshness, permission changes before model theories.

**Problem 2.** Logs contain full user documents. Actions?

Solution: Redaction policy, retention limits, access control, purge and incident review; capture metadata by default.

**Problem 3.** Cost per task doubles, success flat. Likely spans?

Solution: Retries, context growth, tool loops or reasoning budget change; span cost attributes identify which.

## 11. Cheat sheet

- Trace = versions + retrieval + tools + cost/latency + output + outcome.
- Dashboards by slice: success, cost per success, latency, tool errors, escalations.
- Cluster failures into named classes; fix largest; add to golden set.
- Alert on quality drift, not only crashes.
- Redact PII, control access, TTL traces.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Trace trees, Version attribution, Quality signals online, Cost and latency telemetry, Alerting on quality, Privacy in telemetry); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- OpenTelemetry, GenAI semantic conventions: [https://opentelemetry.io/docs/specs/semconv/gen-ai/](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Google, Site Reliability Engineering (monitoring): [https://sre.google/sre-book/monitoring-distributed-systems/](https://sre.google/sre-book/monitoring-distributed-systems/)
