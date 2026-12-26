---
title: Feedback-loop instrumentation: acceptance, edits, overrides, escalations as signals
group: Latest — Dec 2026 update
order: 382
---

# Feedback-loop instrumentation: acceptance, edits, overrides, escalations as signals

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Feedback-loop instrumentation captures user reactions to AI outputs as structured signals linked to the trace that produced them: explicit signals (thumbs, ratings, free-text corrections) and implicit signals (accept, edit, copy, retry, regenerate, override, escalate to a human, abandon). Wired correctly, these signals feed eval sets, training data, and quality dashboards; wired carelessly, they encode interface artefacts and selection bias that mislead every downstream decision.

## 2. Intuition
Every user interaction is a tiny review of the AI's work — but only if you record it against the exact output reviewed. A thumbs-down floating free of its trace is a complaint with no address; attached to the trace, it becomes a labelled failure case the team can reproduce and fix.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Explicit signals | Thumbs, ratings, corrections, stated reasons — sparse but labelled. | See failure table in section 9 |
| Implicit signals | Acceptance, edits, overrides, retries, abandonment, escalation — dense but ambiguous. | See failure table in section 9 |
| Signal-to-eval pipeline | Feedback sampled, clustered and promoted into golden sets and failure taxonomy. | See failure table in section 9 |

### 3.1 Explicit signals
Thumbs, ratings, corrections, stated reasons — sparse but labelled. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Implicit signals
Acceptance, edits, overrides, retries, abandonment, escalation — dense but ambiguous. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Signal-to-eval pipeline
Feedback sampled, clustered and promoted into golden sets and failure taxonomy. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Feedback-loop instrumentation: acceptance, edits, overrides, escalations as signals diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Explicit signals</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Implicit signals</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Signal-to-eval</tspan><tspan x="485" dy="15">pipeline</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Design capture for low friction and honest interpretation. Explicit feedback: one-tap thumbs with optional reason chips (wrong, incomplete, tone, format) beats star ratings users interpret inconsistently; place it at the moment of judgement, not in a later survey. Implicit signals need careful semantics per surface:

```
acceptance rate = outputs used as-is / outputs shown
edit distance   = normalised change between AI draft and user-final version
override rate   = AI suggestions replaced by manual action / suggestions shown
escalation rate = tasks handed to humans / tasks attempted
retry rate      = regenerations / outputs shown
```

Acceptance is not satisfaction — users accept mediocre output when editing is costly or time is short — so triangulate: high acceptance plus high edit distance means "useful draft, never final". Feedback rate itself is a biased sample: unhappy and delighted users over-report, so never treat thumbs ratio as population quality; use it for failure discovery and trend within a stable interface. Every signal joins to the trace ID, version tuple, and task type, enabling slices (override rate spiking for one customer tier after a prompt change). Governance: consent and purpose limitation for using feedback as training data, PII handling in free-text corrections, and deduplication so one power user cannot dominate. The flywheel: negative-feedback traces are sampled into the golden set, corrections become preference pairs or fine-tuning examples after quality filtering, and the loop's health is measured by feedback rate, label yield (usable cases per thousand signals), and time from signal to shipped fix. Beware feedback-shaped gaming: optimising for thumbs can reward agreeable, confident, wrong answers — sycophancy is a feedback-loop failure mode, countered by keeping groundedness evals independent of user approval.

## 6. Deep mechanism: what experts actually manage
Feedback instrumentation converts usage into labelled data. Implicit signals need careful semantics: an edit can mean 'nearly right, minor fix' or 'completely wrong, rewrote it' — edit distance and edit type distinguish them. Overrides of agent recommendations, escalations to humans, and retry-with-rephrase are each failure-class hints. Design capture at the moment of the signal with full trace linkage, then run a weekly pipeline: sample, cluster by failure taxonomy, estimate class rates with denominators, promote representative cases into golden sets. Beware selection bias: unhappy users over-report; calibrate signal rates against sampled human review of all traffic.

Observability for agents must reconstruct decisions, not just record uptime: what the agent saw, which versions acted, what it called, what it spent and where quality was lost. The design centre is attribution — every outcome joinable to trace, version tuple, user segment and cost. Without that join, quality incidents become opinion contests and cost surprises arrive as invoices. Privacy is a design constraint from the first span, not a redaction project after the first enterprise review.

## 7. Formal model (KaTeX)
$$
\text{Acceptance}=\frac{\text{accepted unchanged}}{\text{all outputs shown}},\quad \text{edit severity}=\frac{\text{edit distance}}{\text{output length}}
$$

Acceptance without edit-severity hides near-misses; together they separate polish problems from correctness problems.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: an email-drafting assistant shows 78% acceptance, which leadership reads as success. Instrumentation depth tells another story: median edit distance is 42% of the draft changed, retry rate is 19%, and thumbs-down reasons cluster on "wrong tone" for external recipients while internal drafts score well. Slicing by recipient type shows external-email acceptance is only 51%. Fixes: tone profiles by recipient, shorter default drafts. External acceptance rises to 68%, edit distance falls to 27%. The headline acceptance metric barely moved; the diagnostic signals found and verified the real improvement.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical drafting assistant: acceptance 62%, minor edits 24%, major rewrites 11%, abandonment 3%. Clustering major rewrites shows 40% share one cause — wrong tone for external recipients — a prompt/context fix lifts acceptance to 71% in two weeks. Override analysis on recommendations: users override 18% overall but 41% when the agent cites no source, quantifying the trust value of citations. Each signal class gets a denominator and a weekly owner; unowned feedback dashboards decay into decoration.

## 9. Comparisons, trade-offs and failure modes
| Signal | Volume | Meaning clarity | Main bias |
|---|---|---|---|
| Thumbs + reason chips | Low (1–5% of tasks) | High for failure discovery | Self-selection extremes |
| Accept/copy | High | Medium | Cost-of-editing confound |
| Edit distance | High where editable | High for draft quality | User style differences |
| Retry/regenerate | High | Medium | Exploration vs dissatisfaction |
| Escalation/override | Medium | High (costly action) | Policy and habit effects |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Thumbs ratio as quality KPI | **Thumbs ratio as quality KPI:** a self-selected sample treated as population truth; use for discovery, calibrate with sampled review. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Acceptance worship | **Acceptance worship:** users accepting output because fixing it is expensive; pair with edit distance and outcome metrics. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Sycophancy flywheel | **Sycophancy flywheel:** training on approval teaches agreeableness over correctness; keep independent groundedness evals. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Unlinked signals | **Unlinked signals:** feedback stored without trace/version joins cannot be sliced or reproduced. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Consent and privacy debt | **Consent and privacy debt:** corrections containing customer PII flow into training sets without governance. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Thumbs ratio as quality KPI:** a self-selected sample treated as population truth; use for discovery, calibrate with sampled review.
- **Acceptance worship:** users accepting output because fixing it is expensive; pair with edit distance and outcome metrics.
- **Sycophancy flywheel:** training on approval teaches agreeableness over correctness; keep independent groundedness evals.
- **Unlinked signals:** feedback stored without trace/version joins cannot be sliced or reproduced.
- **Consent and privacy debt:** corrections containing customer PII flow into training sets without governance.

Feedback instrumentation should also capture absence: tasks abandoned mid-flow, outputs never viewed, suggestions ignored repeatedly — silent signals that often precede churn and never appear in thumbs data. Funnel analysis from output shown to outcome achieved locates where value leaks. When interface changes alter feedback affordances, mark the discontinuity on trend charts; a thumbs-rate jump after moving the button is measurement change, not quality change, and confusing the two corrupts the flywheel's training labels.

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
| acceptance rate | Directly tied to explicit signals and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| major-edit rate | Directly tied to implicit signals and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| override rate by confidence/citation | Directly tied to signal-to-eval pipeline and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| escalation rate | Directly tied to explicit signals and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| feedback-to-golden-set promotion rate | Directly tied to implicit signals and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Design feedback for an AI drafting feature.** A: One-tap thumbs with reason chips, accept/edit-distance/retry instrumentation joined to traces, slices by task and recipient type, weekly sampling of negative cases into the golden set.
**Q: Acceptance is 85% but churn is rising. Reconcile.** A: Acceptance may reflect editing cost, not value; check edit distance, repeat usage, outcome quality, and whether accepted output creates downstream rework.
**Q: How do you use feedback for training safely?** A: Consent, PII filtering, quality thresholds, deduplication, and holding out independent evals so approval-optimisation cannot silently degrade correctness.
**Q: Feedback rate is 0.8%. Useful?** A: For failure discovery yes, if reason chips and trace links exist; for population quality no — supplement with sampled judge/human review.
**Q: Which single signal would you alert on?** A: Escalation or override rate by slice — costly user actions are the least ambiguous quality signal.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for feedback-loop instrumentation and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Join every signal to trace ID + version tuple + task type.
- Thumbs discover failures; implicit signals measure behaviour; neither alone is quality.
- Acceptance + edit distance together distinguish "final" from "useful draft".
- Guard the flywheel: consent, PII filtering, anti-sycophancy evals.
- Track label yield and signal-to-fix time, not just feedback volume.
- Split the bundle: Explicit signals; Implicit signals; Signal-to-eval pipeline — own and measure each separately.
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
