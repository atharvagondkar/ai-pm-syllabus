---
title: Version attribution: prompt, model, tool, skill and harness versions on every trace
group: Latest — Dec 2026 update
order: 381
---

# Version attribution: prompt, model, tool, skill and harness versions on every trace

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Version attribution is the practice of stamping every trace, eval result, and feedback signal with the exact versions that produced it: prompt template version, model name and version, tool schema versions, skill or instruction-pack versions, retrieval index version, harness/agent-framework version, and experiment cohort. It makes quality changes localisable — when scores move, you can prove which component changed — and makes results reproducible months later.

## 2. Intuition
A lab notebook that does not record which reagent batch was used cannot explain why Tuesday's experiment differed. AI systems change through many small, frequent edits across prompts, models, and tools; without version stamps on every observation, every regression investigation starts from folklore.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Artefact versions | Prompt, model, tool schema, skill, harness, retrieval index, guardrail config — all versioned. | See failure table in section 9 |
| Trace stamping | Every trace carries the full version tuple; no archaeology during incidents. | See failure table in section 9 |
| Change correlation | Quality/cost deltas automatically annotated with deploys of any artefact. | See failure table in section 9 |

### 3.1 Artefact versions
Prompt, model, tool schema, skill, harness, retrieval index, guardrail config — all versioned. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Trace stamping
Every trace carries the full version tuple; no archaeology during incidents. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Change correlation
Quality/cost deltas automatically annotated with deploys of any artefact. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Version attribution: prompt, model, tool, skill and harness versions on every trace diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Artefact versions</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Trace stamping</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Change correlation</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Treat the deployed system as a version tuple and log it immutably on the root span of every trace:

```
version_tuple = (prompt_v, model_id+version, tool_schema_v, skill_v,
                 retrieval_index_v, harness_v, guardrail_v, experiment_arm)
attribution coverage = traces with complete tuple / all traces   # target ≥99%
regression localisation time = time from alert to implicated component
```

Prompts and skills live in version control with semantic versions and changelogs; model versions are pinned where the provider allows, and where it does not, the provider's returned model identifier is logged per call so silent upgrades are at least detectable. Tool schemas version independently because a renamed parameter breaks agents as surely as a model swap. Retrieval index versions matter: re-embedding a corpus or changing chunking alters answers with no prompt change at all. Analysis patterns this unlocks: quality by version tuple (did the regression start exactly at prompt v43?), bisecting changes when several shipped together, canary comparisons with clean cohort separation, and eval results that cite the tuple they measured. Deployment practice follows: change one component at a time where feasible; when bundling is unavoidable, the tuple still lets you segment production data by what each user actually received. Rollback becomes precise — revert the implicated component, not the whole feature. The PM requirement is coverage and discipline: no unversioned prompt edits in production consoles, no "quick tweak" bypassing the tuple, and dashboards that default to splitting by version after every release.

## 6. Deep mechanism: what experts actually manage
Agent behaviour is a function of a version tuple, not a model name. When quality moves, the first question is 'what changed?' — and the answer must be queryable, not reconstructed from chat history. Stamp every trace with prompt version, model identifier and provider snapshot, tool/skill versions, harness release, index version and feature-flag state. Store versions as immutable content hashes where possible; semantic version labels drift in meaning. This enables cohort analysis (compare quality by prompt version on live traffic), safe rollback of individual artefacts, and honest vendor conversations when a provider-side model update shifts behaviour under a stable name.

Observability for agents must reconstruct decisions, not just record uptime: what the agent saw, which versions acted, what it called, what it spent and where quality was lost. The design centre is attribution — every outcome joinable to trace, version tuple, user segment and cost. Without that join, quality incidents become opinion contests and cost surprises arrive as invoices. Privacy is a design constraint from the first span, not a redaction project after the first enterprise review.

## 7. Formal model (KaTeX)
$$
\text{Behaviour}=f(\text{prompt}_v,\text{model}_v,\text{tools}_v,\text{harness}_v,\text{index}_v,\text{flags})
$$

Any element of the tuple changing is a behaviour change requiring eval evidence proportionate to blast radius.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: task success drops from 87% to 81% on a Tuesday. Version-split dashboard shows the drop is confined to traces with retrieval_index_v18, shipped Monday evening; prompt and model versions are unchanged, and users still on index v17 (a staggered rollout) hold at 87%. The new index used larger chunks, diluting precise passages. Rollback of the index alone restores 86.5% within hours. Without attribution, the team would have spent days suspecting the model provider. Localisation time: 40 minutes, most of it confirming the split.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical incident: task success drops 4 points overnight. Version-stamped traces show the drop confined to harness v2.14 (rolled to 30% of traffic) with prompt/model unchanged; diff review finds a context-truncation change. Rollback of harness alone restores quality in 22 minutes. Without stamping, the team would have debated model quality for days. Cost of stamping: about 200 bytes per trace. The PM requirement to write into every vendor/platform evaluation: can we query quality by full version tuple, yes or no.

## 9. Comparisons, trade-offs and failure modes
| Practice | Localisation power | Overhead |
|---|---|---|
| No version stamps | Anecdote-driven debugging | Zero until the first incident |
| Model version only | Catches provider swaps | Blind to prompt/tool/index changes — the frequent ones |
| Full version tuple on traces | Bisect any component; clean canaries | Requires release discipline across teams |
| Tuple + one-change-at-a-time deploys | Fastest, unambiguous attribution | Slower release cadence for bundled work |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Console edits | **Console edits:** prompts tweaked directly in a vendor UI with no version bump; the tuple lies by omission. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Floating model aliases | **Floating model aliases:** "latest" endpoints change behaviour silently; pin or log returned model IDs. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Partial coverage | **Partial coverage:** subagents or background jobs emit traces without the tuple, hiding exactly the paths that break. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Version without changelog | **Version without changelog:** knowing v43 shipped is useless without what changed in v43; link versions to diffs. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Eval–production mismatch | **Eval–production mismatch:** eval results recorded without the tuple cannot be compared with production quality later. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Console edits:** prompts tweaked directly in a vendor UI with no version bump; the tuple lies by omission.
- **Floating model aliases:** "latest" endpoints change behaviour silently; pin or log returned model IDs.
- **Partial coverage:** subagents or background jobs emit traces without the tuple, hiding exactly the paths that break.
- **Version without changelog:** knowing v43 shipped is useless without what changed in v43; link versions to diffs.
- **Eval–production mismatch:** eval results recorded without the tuple cannot be compared with production quality later.

Attribution also protects the team in vendor and customer conversations: when a provider disputes that their model changed, logged model identifiers and quality-by-version splits are evidence; when a customer reports a regression, the tuple shows exactly what their tenant received and when. Retention of version metadata should outlive trace content — even after payloads are deleted for privacy, the tuple and outcome labels preserve the ability to analyse historical quality. Treat the tuple as part of the product's audit record, with the same care as financial logs.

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
| % traces with complete version tuple | Directly tied to artefact versions and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| time to identify changed artefact | Directly tied to trace stamping and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| rollback time per artefact type | Directly tied to change correlation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| quality by version cohort | Directly tied to artefact versions and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| unversioned change count (target 0) | Directly tied to trace stamping and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Quality regressed overnight, nobody deployed. First checks?** A: Version splits: provider model ID changes, retrieval index rebuilds, tool schema updates, guardrail changes — then input-mix drift if versions are clean.
**Q: What do you require from engineering before launch?** A: Complete version tuple on every trace with ≥99% coverage, pinned or logged model versions, prompt/skill versioning in source control, and version-split quality dashboards.
**Q: Several changes must ship together. How do you stay safe?** A: Stagger by cohort where possible, keep per-component rollback ready, and rely on tuple segmentation to isolate effects in production data.
**Q: Why version retrieval indexes?** A: Chunking, embedding model, or corpus changes alter answers as much as prompt edits; unattributed, they are invisible suspects.
**Q: How do you enforce discipline?** A: Make the tuple automatic in the harness, block unversioned production edits by process and permissions, and report attribution coverage as a quality metric.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for version attribution and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Log the full tuple: prompt, model, tools, skills, index, harness, guardrails, cohort.
- Attribution coverage ≥99%; version-split dashboards after every release.
- Pin model versions or log returned IDs to catch silent provider changes.
- Link each version to its diff/changelog; keep per-component rollback.
- No unversioned production prompt edits — ever.
- Split the bundle: Artefact versions; Trace stamping; Change correlation — own and measure each separately.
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
