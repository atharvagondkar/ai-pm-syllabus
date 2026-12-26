---
title: Telemetry privacy: PII redaction, content capture policies, sampling, retention
group: Latest — Dec 2026 update
order: 384
---

# Telemetry privacy: PII redaction, content capture policies, sampling, retention

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Telemetry privacy governs what AI observability systems may capture, retain, and share: prompts, outputs, retrieved documents, and tool arguments routinely contain personal, financial, health, or commercially sensitive data. The discipline sets content-capture policies by data class, PII detection and redaction, sampling and retention rules, access controls, regional residency, and customer-facing controls — so debugging power does not become a data-leak surface, including through the observability vendor itself.

## 2. Intuition
Traces are a diary of everything users told the AI and everything it did. That diary is gold for debugging and a liability in a breach, a subpoena, or a customer's security review. Privacy design decides which pages are written, which are blacked out, who may read them, and when they are burned.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Content capture policy | What prompts/outputs are stored, where, for how long, under whose access — decided per data class. | See failure table in section 9 |
| PII redaction | Detection and masking before storage/export, with measured recall on your data types. | See failure table in section 9 |
| Sampling & retention | Head/tail sampling, retention tiers, deletion proof across traces, eval sets and backups. | See failure table in section 9 |

### 3.1 Content capture policy
What prompts/outputs are stored, where, for how long, under whose access — decided per data class. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 PII redaction
Detection and masking before storage/export, with measured recall on your data types. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Sampling & retention
Head/tail sampling, retention tiers, deletion proof across traces, eval sets and backups. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Telemetry privacy: PII redaction, content capture policies, sampling, retention diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Content capture</tspan><tspan x="95" dy="15">policy</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">PII redaction</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Sampling &amp; retention</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Classify data first: identifiers (names, emails, account numbers), sensitive content (health, financial, credentials), customer business data, and system data (versions, timings, token counts). Capture policy follows class: system data always; content captured only where debugging value justifies it, with redaction at ingestion — detect and mask PII before storage, because redacting on read leaves the raw data at rest. Measure redaction quality like any classifier:

```
redaction recall    = PII instances masked / PII instances present   # misses are leaks
redaction precision = true PII masked / all masked spans             # over-masking hurts debugging
residual risk ≈ traces stored × PII density × (1 − recall)
```

Sampling reduces exposure and cost: keep full content for errors, escalations, and a small random sample; store metadata-only for the rest. Retention tiers: short (days) for raw content, longer (months) for redacted traces and aggregates, aligned to dispute, audit, and regulatory windows — GDPR erasure requests must reach trace stores and backups, which requires user-keyed indexing and deletion tooling. Access control: role-based, logged, break-glass for production content; support sees redacted views by default. Vendor evaluation is a security review: residency regions, encryption, sub-processors, training-on-your-data prohibitions, deletion SLAs, and exit/export. Customer controls for enterprise tiers: capture on/off per tenant, bring-your-own storage, custom retention. The PM owns the policy trade-offs and customer commitments; security/legal own classification and regulatory mapping; engineering owns enforcement at ingestion.

## 6. Deep mechanism: what experts actually manage
Observability data is production data with production sensitivity: prompts contain customer PII, secrets pasted by users, and regulated content. Policy must specify capture levels (metadata only, redacted content, full content) per environment and customer tier, redaction before export to third-party observability vendors, access controls and audit on trace viewing itself, and retention with deletion that reaches backups and derived eval sets. Sampling is a privacy lever too: tail-sample failures and expensive traces, head-sample the rest at low rates. Enterprise deals increasingly hinge on these answers; 'we log everything to a vendor indefinitely' fails security review and, in some jurisdictions, the law.

Observability for agents must reconstruct decisions, not just record uptime: what the agent saw, which versions acted, what it called, what it spent and where quality was lost. The design centre is attribution — every outcome joinable to trace, version tuple, user segment and cost. Without that join, quality incidents become opinion contests and cost surprises arrive as invoices. Privacy is a design constraint from the first span, not a redaction project after the first enterprise review.

## 7. Formal model (KaTeX)
$$
\text{Exposure}=\text{records}\times P(\text{sensitive}\mid\text{record})\times \text{retention days}\times \text{access breadth}
$$

Risk scales multiplicatively; cutting retention or access breadth is often cheaper than perfect redaction.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a finance assistant's traces contain account numbers and transaction details. Policy: metadata always; content captured with ingestion-time redaction; raw content retained 14 days, redacted traces 13 months for audit; errors kept at 100%, successes sampled at 5% for content. Redaction evaluation on a labelled set: recall 97.5% for account numbers, 92% for free-text names — the name gap drives a second detection pass and a rule that high-risk tenants get metadata-only capture. An enterprise customer's security review passes because residency, deletion tooling, and a no-training clause with the observability vendor are documented. Debugging slows slightly for name-related cases; the team accepts that as the price of the contract.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical audit: full prompt/response capture retained 400 days in a third-party tool, accessible to 60 staff. Redesign: metadata always, content captured for 5% sampled traces plus failures, PII redaction at ingestion with 97.5% measured recall on seeded tests, retention 30 days content / 13 months metadata, trace access role-gated and logged. Storage cost falls 71%; debugging capability retained for incidents via failure sampling. The residual 2.5% redaction miss rate is documented and compensated by access control — honest layered defence beats claimed perfection.

## 9. Comparisons, trade-offs and failure modes
| Capture policy | Debugging power | Exposure |
|---|---|---|
| Full content, long retention | Maximum | Maximum breach/regulatory risk |
| Redacted content, tiered retention | High for most failure classes | Residual redaction misses |
| Metadata only | Timing/cost/version analysis | Cannot answer "why this answer" |
| Sampled content (errors + small %) | High where it matters | Rare success-path issues may be missed |
| Customer-controlled (BYO storage/off) | Varies by tenant | Enterprise trust; operational complexity |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Redact-on-read | **Redact-on-read:** raw PII at rest in the trace store and vendor backups; redact at ingestion. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Vendor as leak | **Vendor as leak:** observability platform breaches or trains on data; contract, residency, and deletion terms are product requirements. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Erasure blind spot | **Erasure blind spot:** GDPR deletion honoured in the app database but not traces, eval sets, or backups. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Over-capture by default | **Over-capture by default:** full prompts logged "just in case" with no retention limit; every stored byte needs a purpose. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Support overexposure | **Support overexposure:** broad internal access to raw conversations; default to redacted views with logged break-glass. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Redact-on-read:** raw PII at rest in the trace store and vendor backups; redact at ingestion.
- **Vendor as leak:** observability platform breaches or trains on data; contract, residency, and deletion terms are product requirements.
- **Erasure blind spot:** GDPR deletion honoured in the app database but not traces, eval sets, or backups.
- **Over-capture by default:** full prompts logged "just in case" with no retention limit; every stored byte needs a purpose.
- **Support overexposure:** broad internal access to raw conversations; default to redacted views with logged break-glass.

Incident readiness completes the picture: if the trace store is breached, the team must know exactly what classes of content were captured, for which tenants, over what window — an inventory that only exists if capture policy was deliberate and logged. Tabletop exercises should include the observability vendor as a breach source. Customer trust is built by publishing clear capture and retention commitments and then demonstrating them in security reviews; vague assurances lose enterprise deals that precise policies win.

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
| content capture rate | Directly tied to content capture policy and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| redaction recall (seeded) | Directly tied to pii redaction and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| retention adherence | Directly tied to sampling & retention and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| trace-access audit coverage | Directly tied to content capture policy and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| deletion completion time | Directly tied to pii redaction and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: What telemetry privacy do you require before launch?** A: Data classification, ingestion-time redaction with measured recall, sampling and retention tiers, role-based logged access, erasure tooling covering traces, and vendor residency/no-training terms.
**Q: Debugging needs raw prompts; security says no. Resolve.** A: Tiered compromise: redacted by default, short raw retention for errors, break-glass access, tenant-level controls — quantify redaction recall so residual risk is explicit.
**Q: How do you handle a deletion request?** A: User-keyed indexing across traces, eval sets, and feedback stores, with backup expiry documented; verify deletion and report completion.
**Q: Enterprise customer demands no content capture. Product impact?** A: Metadata-only mode per tenant: quality monitoring shifts to outcome metrics and customer-shared examples; price and support expectations adjust accordingly.
**Q: Redaction recall is 95%. Acceptable?** A: Depends on PII density and sensitivity: 5% of account numbers in stored traces is a leak at scale; raise recall, cut sampling, or shorten retention until residual risk fits policy.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for telemetry privacy and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Classify data; capture policy by class; redact at ingestion, measure recall/precision.
- Errors at 100%, success content sampled; raw days, redacted months.
- Erasure must reach traces, eval sets, feedback, and backups.
- Vendor review: residency, no-training, deletion SLA, export/exit.
- Enterprise controls: per-tenant capture off, BYO storage, custom retention.
- Split the bundle: Content capture policy; PII redaction; Sampling & retention — own and measure each separately.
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
