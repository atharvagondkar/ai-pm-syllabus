---
title: OpenTelemetry GenAI conventions & observability build-vs-buy (Langfuse/LangSmith/Phoenix class)
group: Latest — Dec 2026 update
order: 385
---

# OpenTelemetry GenAI conventions & observability build-vs-buy (Langfuse/LangSmith/Phoenix class)

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
OpenTelemetry GenAI semantic conventions standardise how AI operations are traced: span names and attributes for model calls, embeddings, tool use, and agent steps — model identifier, token usage, request parameters, finish reasons — emitted in a vendor-neutral format. Observability platforms in the Langfuse/LangSmith/Phoenix class consume these traces and add evals, datasets, prompt management, and dashboards. For PMs, the decision is build versus buy for the analytics layer, while emitting standard telemetry either way to avoid lock-in.

## 2. Intuition
Standardised shipping containers did not care which port crane lifted them. OpenTelemetry spans are the container format for AI telemetry: instrument once, and the traces can land in any compliant backend. The PM question shifts from "whose SDK do we marry?" to "whose analysis layer earns its price?"

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| OTel GenAI conventions | Standard gen_ai.* span/attribute names for model, agent and tool operations — still Development status, version-pin them. | See failure table in section 9 |
| Vendor platforms | Langfuse/LangSmith/Phoenix-class tools: trace UI, eval integration, prompt management, dataset workflows. | See failure table in section 9 |
| Build vs buy boundary | Own the instrumentation and data model; buy visualisation/eval workflow where it does not lock in traces. | See failure table in section 9 |

### 3.1 OTel GenAI conventions
Standard gen_ai.* span/attribute names for model, agent and tool operations — still Development status, version-pin them. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Vendor platforms
Langfuse/LangSmith/Phoenix-class tools: trace UI, eval integration, prompt management, dataset workflows. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Build vs buy boundary
Own the instrumentation and data model; buy visualisation/eval workflow where it does not lock in traces. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="OpenTelemetry GenAI conventions &amp; observability build-vs-buy (Langfuse/LangSmith/Phoenix class) diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">OTel GenAI</tspan><tspan x="95" dy="15">conventions</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Vendor platforms</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Build vs buy</tspan><tspan x="485" dy="15">boundary</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Instrumentation emits spans per operation with conventional attributes: gen_ai.system (provider), gen_ai.request.model, gen_ai.usage.input_tokens / output_tokens, temperature and max-token settings, plus tool-call and agent-step spans linked into the trace tree. Content attributes (prompts, completions) are opt-in, aligning with privacy policy. Backends then provide: trace search and visualisation, cost and latency aggregation, eval scoring pipelines, dataset curation from production traces, prompt/version management, and alerting. Evaluate platforms on PM criteria, not feature lists: convention fidelity (do they ingest and export standard spans losslessly?), data residency and retention controls, pricing model (per trace/span/event — at agent scale, span counts explode: a 20-step agent emits 20+ spans per task, so per-span pricing can exceed inference cost for cheap models), eval and dataset workflow fit, access controls and audit logs, and exit plan (export traces and datasets in open formats). Build-versus-buy maths:

```
buy cost  = platform fees (traces × spans/trace × price) + integration effort
build cost = storage + query infra + eng time for UI/evals/alerts + maintenance
break-even shifts with span volume, residency constraints, and eval workflow depth
```

A common pattern: emit OpenTelemetry everywhere, buy the platform for speed, and keep a raw span archive in own storage so history survives a vendor switch. Re-evaluate annually; the category moves fast and pricing models change.

## 6. Deep mechanism: what experts actually manage
OpenTelemetry GenAI semantic conventions standardise names for model calls, agent invocations and tool executions, but as of late 2026 they remain Development status and moved to a dedicated repository — pin a conventions version and expect renames. The strategic point stands: emit standard-shaped telemetry from your own instrumentation, store traces in a form you can export, and let vendor platforms compete on analysis UX, eval workflows and collaboration rather than data custody. Evaluate build-vs-buy on total cost: ingestion pricing at your trace volume, retention, self-hosting option for regulated customers, eval/dataset features your team will actually use, and exit cost measured by an actual export test, not a sales assurance.

Observability for agents must reconstruct decisions, not just record uptime: what the agent saw, which versions acted, what it called, what it spent and where quality was lost. The design centre is attribution — every outcome joinable to trace, version tuple, user segment and cost. Without that join, quality incidents become opinion contests and cost surprises arrive as invoices. Privacy is a design constraint from the first span, not a redaction project after the first enterprise review.

## 7. Formal model (KaTeX)
$$
\text{TCO}_{obs}= \text{ingestion}+\text{storage}\times\text{retention}+\text{seats}+\text{engineering time}+\text{exit cost}
$$

Include exit cost explicitly; observability lock-in compounds because historical traces and eval sets accumulate.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: an agent product emits 2M tasks/month averaging 14 spans each — 28M spans. A platform pricing per span at a hypothetical USD 0.0005/span costs USD 14,000/month, rivaling model spend for the cheap-model tier. Alternatives: sample success traces at 10% for the platform while keeping 100% of errors and a full raw archive in object storage; platform cost falls to roughly USD 2,000/month with debugging coverage retained where it matters. The team verifies the platform ingests standard GenAI attributes (token usage populates cost dashboards without custom mapping) and exports datasets cleanly, then signs a one-year term with residency in their required region.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: 8M traces/month, mean 14 spans. Vendor A: USD 0.0009/span ingested = about USD 100,800/month at full capture — forcing sampling decisions. Self-hosted open-source option: infrastructure USD 6,500/month plus 0.4 FTE platform time. Hybrid chosen: OTel instrumentation owned in-house, tail sampling to 12% of traces exported to vendor for eval workflow, full-fidelity metadata in own warehouse. Export test verified quarterly. The decision is revisited annually against actual trace growth, not renewed by inertia.

## 9. Comparisons, trade-offs and failure modes
| Option | Speed to value | Lock-in | Watch out |
|---|---|---|---|
| Vendor SDK + platform | Fastest | High if spans are proprietary | Exit cost; pricing at span scale |
| OpenTelemetry + bought platform | Fast | Low–medium | Convention support varies; verify export |
| OpenTelemetry + build analytics | Slow | None | UI/eval/alert maintenance burden |
| Logs + dashboards only | Fast start | Low | No trace causality; debugging pain |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Proprietary instrumentation | **Proprietary instrumentation:** vendor-specific spans that cannot move; insist on standard emission plus raw archive. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Per-span pricing surprise | **Per-span pricing surprise:** agent step counts multiply spans; model cost at production volume before signing. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Content capture by default | **Content capture by default:** platform defaults logging full prompts against privacy policy; configure capture deliberately. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Eval workflow mismatch | **Eval workflow mismatch:** platform evals that cannot represent trajectory or slice gates the team needs. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| No exit test | **No exit test:** export promised but never tried; test trace and dataset export during evaluation. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Proprietary instrumentation:** vendor-specific spans that cannot move; insist on standard emission plus raw archive.
- **Per-span pricing surprise:** agent step counts multiply spans; model cost at production volume before signing.
- **Content capture by default:** platform defaults logging full prompts against privacy policy; configure capture deliberately.
- **Eval workflow mismatch:** platform evals that cannot represent trajectory or slice gates the team needs.
- **No exit test:** export promised but never tried; test trace and dataset export during evaluation.

Sampling policy belongs in the platform decision: full-fidelity tracing of every span is rarely affordable or necessary, so define what is kept complete (errors, escalations, high-cost tasks), what is sampled (routine successes), and what is aggregated only. The platform must support those policies without losing the ability to reconstruct a single bad task end to end. Retention tiers interact with pricing too — hot searchable traces for weeks, cold archive for audit — and the contract should state deletion and export behaviour in operational terms your team has actually tested, not marketing assurances.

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
| trace volume and sampling rate | Directly tied to otel genai conventions and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| observability cost per 1k tasks | Directly tied to vendor platforms and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| export test pass/fail | Directly tied to build vs buy boundary and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| conventions version pinned | Directly tied to otel genai conventions and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| eval workflow adoption by team | Directly tied to vendor platforms and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Build or buy LLM observability?** A: Emit OpenTelemetry GenAI spans regardless; buy the analytics/eval layer for speed unless residency, span-volume economics, or workflow fit force building; keep a raw archive and tested export.
**Q: What do you check in a vendor evaluation?** A: Convention fidelity, residency/retention, pricing at realistic span volume, eval/dataset workflow, access controls, and a proven exit path.
**Q: Why do standards matter to a PM?** A: They convert a marriage into a contract: switching costs fall, negotiation leverage rises, and trace history survives vendor changes.
**Q: Platform cost exceeds model cost. Response?** A: Sample success traces, keep errors complete, archive raw spans cheaply, renegotiate pricing model, or build the thin layer actually used.
**Q: What must be in every span?** A: Model/provider, token usage, versions, attribution keys, status — with content capture governed by privacy policy.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for opentelemetry genai conventions & observability build-vs-buy (langfuse/langsmith/phoenix class) and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Emit OpenTelemetry GenAI spans; buy or build the analysis layer separately.
- Agent span volume drives platform pricing — model it before signing.
- Verify convention fidelity and test export during evaluation.
- Keep a raw span archive in own storage; residency and retention are requirements.
- Content capture opt-in, aligned to telemetry privacy policy.
- Split the bundle: OTel GenAI conventions; Vendor platforms; Build vs buy boundary — own and measure each separately.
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
