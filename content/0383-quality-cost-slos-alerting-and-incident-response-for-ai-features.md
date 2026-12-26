---
title: Quality & cost SLOs, alerting and incident response for AI features
group: Latest — Dec 2026 update
order: 383
---

# Quality & cost SLOs, alerting and incident response for AI features

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Quality and cost SLOs are explicit service-level objectives for AI features beyond uptime: task success rate, groundedness or safety failure ceilings, latency percentiles, and cost per task bounds, each with a measurement window, an error budget, and alerting tied to budget burn. Incident response for AI features adds playbooks for quality collapses and cost spikes — kill switches, model or prompt rollback, traffic shedding, and customer communication — rehearsed before they are needed.

## 2. Intuition
Traditional SLOs ask "is it up and fast?" AI features can be up, fast, and confidently wrong, or up, fast, and bankrupting you through a retry loop. Quality and cost SLOs extend the definition of "working" to "working correctly at a sustainable price".

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Quality SLOs | Task success, severe-failure rate, groundedness — with error budgets like reliability SLOs. | See failure table in section 9 |
| Cost SLOs | Cost per task and burn-rate alerts; runaway loops are incidents, not surprises. | See failure table in section 9 |
| Incident response | Detection, mitigation levers (rollback, routing, abstention), comms, postmortem with eval additions. | See failure table in section 9 |

### 3.1 Quality SLOs
Task success, severe-failure rate, groundedness — with error budgets like reliability SLOs. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Cost SLOs
Cost per task and burn-rate alerts; runaway loops are incidents, not surprises. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Incident response
Detection, mitigation levers (rollback, routing, abstention), comms, postmortem with eval additions. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Quality &amp; cost SLOs, alerting and incident response for AI features diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Quality SLOs</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Cost SLOs</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Incident response</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Choose SLIs (indicators) users actually feel: task success from sampled scoring or outcome joins, critical-failure rate (safety/policy breaches — often a zero-tolerance SLI), p95 end-to-end latency, and cost per successful task. Set SLO targets by harm: a drafting assistant tolerates 85% success; an autonomous payments agent needs far higher plus zero unauthorised actions. Error budgets convert targets into operational tempo:

```
error budget = (1 − SLO) × window volume        # e.g. 90% SLO, 100k tasks/mo → 10k failures
burn rate    = observed failure rate / (1 − SLO)  # burn 2× exhausts budget in half the window
alert: page on fast burn (e.g. 14× over 1h), ticket on slow burn (2× over 3d)
```

Multi-window burn alerts separate incidents from noise. Cost SLOs mirror this: alert when cost per task or spend rate exceeds budget multiples, with automatic guardrails — per-user token caps, loop/step limits, circuit breakers that degrade to a cheaper model or queue rather than failing open. Incident playbooks are AI-specific: quality collapse (roll back prompt/model/index version, enable human review, banner users), cost spike (identify abusive or looping traffic, tighten caps, shed low-tier load), safety breach (kill switch for the tool or feature, preserve traces for investigation, notify affected customers per policy). Every incident ends with traces promoted to the regression suite and SLO/threshold review. The PM owns target levels and the customer-facing trade-offs; engineering owns measurement and response mechanics; both rehearse with game days using injected failures.

## 6. Deep mechanism: what experts actually manage
AI features need SLOs on quality and cost alongside latency and availability, because the common incident is not downtime but degradation: success rate down 6 points, cost per task tripled by a loop, severe failures spiking in one slice. Define SLOs with windows and error budgets, alert on burn rate rather than instantaneous wobble, and pre-build mitigation levers — artefact rollback, fallback model routing, autonomy reduction (more approvals), abstention tightening, per-tenant kill switches. Incident response roles and customer communication templates should exist before the first quality incident, and every postmortem must add eval cases reproducing the failure or explain why not.

Observability for agents must reconstruct decisions, not just record uptime: what the agent saw, which versions acted, what it called, what it spent and where quality was lost. The design centre is attribution — every outcome joinable to trace, version tuple, user segment and cost. Without that join, quality incidents become opinion contests and cost surprises arrive as invoices. Privacy is a design constraint from the first span, not a redaction project after the first enterprise review.

## 7. Formal model (KaTeX)
$$
\text{Burn rate}=\frac{\text{observed error rate}}{\text{budgeted error rate}},\quad \text{alert if burn}>2\text{ over }1h\text{ and }6h
$$

Multi-window burn-rate alerting, borrowed from SRE, balances fast detection against alert fatigue.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a support agent runs at 91% task success against a 90% SLO, cost per successful task USD 0.42 against a USD 0.50 ceiling. A provider model update (detected via version attribution) drops success to 84% within two hours — burn rate roughly (16% failures)/(10% budget) = 1.6× sustained, with the 1-hour window burning far faster, paging the on-call. Playbook: pin back to the previous model version, success recovers to 90.5%, and the new model version enters offline evaluation before any re-adoption. Separately, a cost alert fires when one tenant's looping integration burns USD 900 in a day; per-tenant caps and a step limit contain it, and the tenant gets a usage report rather than a surprise bill. Both events consume error budget visibly, informing the next release's risk appetite.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: severe-failure SLO 0.5% monthly; a tool-schema change pushes one slice to 2.1%. Burn-rate alert fires in 40 minutes versus the weekly review that would have caught it in 5 days. Mitigation: autonomy reduction for the affected tool (confirmation required) within 1 hour, rollback next day, 30 new eval cases from incident traces. Cost SLO catches a separate event: a retry loop raises cost/task 4x for 2% of tasks; per-task budget cap converts a potential USD 18,000 weekend into USD 640. Both are product-design decisions made in calm times.

## 9. Comparisons, trade-offs and failure modes
| SLO type | Protects | Measurement challenge |
|---|---|---|
| Availability/latency | Responsiveness | Easy; misses wrong-but-fast |
| Task success quality | User outcomes | Needs sampled scoring/outcome joins; lag |
| Critical-failure ceiling | Safety, trust, compliance | Rare events; needs complete capture |
| Cost per successful task | Margin | Needs full attribution + outcome join |
| Freshness (index/data age) | Answer currency | Often forgotten until stale answers surface |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Uptime-only SLOs | **Uptime-only SLOs:** green dashboards while quality collapses; AI incidents are usually correctness or cost events. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Unmeasurable targets | **Unmeasurable targets:** 99.9% quality with a 200-item weekly sample cannot be verified; match targets to measurement precision. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Alerts without playbooks | **Alerts without playbooks:** paging someone who has no kill switch, rollback path, or authority to degrade the feature. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Budget-free cost monitoring | **Budget-free cost monitoring:** noticing the bill at month-end; spend-rate alerts with automatic caps act in minutes. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Silent degradation | **Silent degradation:** falling back to a weaker model during incidents without user or support visibility. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Uptime-only SLOs:** green dashboards while quality collapses; AI incidents are usually correctness or cost events.
- **Unmeasurable targets:** 99.9% quality with a 200-item weekly sample cannot be verified; match targets to measurement precision.
- **Alerts without playbooks:** paging someone who has no kill switch, rollback path, or authority to degrade the feature.
- **Budget-free cost monitoring:** noticing the bill at month-end; spend-rate alerts with automatic caps act in minutes.
- **Silent degradation:** falling back to a weaker model during incidents without user or support visibility.

SLOs also shape roadmap negotiation: when error budget is healthy, the team can afford riskier launches; when it is exhausted, reliability work outranks features by pre-agreed policy rather than by argument. Communicating budget status to stakeholders in plain language — how much failure headroom remains this month and what it buys — turns abstract reliability into a shared planning resource. Review targets after incidents and after major traffic changes, because an SLO set for last year's scale and user mix silently stops representing current harm.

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
| quality SLO burn rate | Directly tied to quality slos and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost-per-task SLO breaches | Directly tied to cost slos and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| mean time to detect/mitigate | Directly tied to incident response and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| mitigation lever usage | Directly tied to quality slos and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| postmortem eval-case additions | Directly tied to cost slos and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Define SLOs for an AI support agent.** A: Task success ≥90% monthly from sampled scoring plus outcome joins, zero unauthorised actions, p95 latency under a stated bound, cost per resolution ceiling, burn-rate alerts, and rollback/kill-switch playbooks.
**Q: Quality SLO is burning but a big launch is due. Call?** A: Error budget policy decides: exhausted budget pauses risky launches until quality recovers; that is the point of pre-committing.
**Q: Cost spiked 5× overnight. Response?** A: Slice by tenant/feature/version, check loops and retries, enforce caps and circuit breakers, then fix root cause; communicate with affected customers proactively.
**Q: How do you alert on rare safety failures?** A: Complete capture of critical classes with immediate alerting on any occurrence; rate-based burn logic suits common failures, not zero-tolerance ones.
**Q: Who owns AI incident response?** A: Named on-call with PM partnership for customer trade-offs, rehearsed playbooks, and authority to roll back or disable without escalation delay.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for quality & cost slos, alerting and incident response for ai features and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- SLIs: task success, critical-failure ceiling, p95 latency, cost per successful task.
- Error budget + multi-window burn-rate alerts (page fast burn, ticket slow).
- Playbooks: version rollback, kill switch, caps/circuit breakers, customer comms.
- Match SLO targets to measurement precision; sample sizes bound verifiable quality.
- Every incident feeds the regression suite and an SLO review.
- Split the bundle: Quality SLOs; Cost SLOs; Incident response — own and measure each separately.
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
