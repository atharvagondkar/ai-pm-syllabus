---
title: Token, cost & latency telemetry: attribution by user, feature, task and customer
group: Latest — Dec 2026 update
order: 380
---

# Token, cost & latency telemetry: attribution by user, feature, task and customer

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Token, cost, and latency telemetry is the attribution layer that records, for every AI task, how many input and output tokens were consumed, what they cost, and how long each phase took — broken down by user, feature, task type, model, and customer. It converts inference from an undifferentiated cloud bill into unit economics a PM can price against: cost per task, cost per successful task, margin by customer cohort, and latency percentiles by slice.

## 2. Intuition
A restaurant that knows its monthly food bill but not the cost per dish cannot price the menu. Token telemetry is the per-dish costing: which features, customers, and task types consume expensive ingredients, and which menu items lose money on every sale.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Token telemetry | Input, output, cached and reasoning tokens separately; they price and behave differently. | See failure table in section 9 |
| Cost attribution | Per user, feature, task, customer and model version — the dimensions pricing and COGS decisions need. | See failure table in section 9 |
| Latency decomposition | Queueing, prefill/TTFT, decode/TPOT, tool time, approval wait; percentiles, not averages. | See failure table in section 9 |

### 3.1 Token telemetry
Input, output, cached and reasoning tokens separately; they price and behave differently. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Cost attribution
Per user, feature, task, customer and model version — the dimensions pricing and COGS decisions need. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Latency decomposition
Queueing, prefill/TTFT, decode/TPOT, tool time, approval wait; percentiles, not averages. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Token, cost &amp; latency telemetry: attribution by user, feature, task and customer diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Token telemetry</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Cost attribution</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Latency</tspan><tspan x="485" dy="15">decomposition</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Capture at the model-call span: input tokens, output tokens, cached tokens, model and version, price per token applied, time to first token (TTFT), time per output token (TPOT), and end-to-end task latency including tool time and queueing. Aggregate with attribution keys — tenant, user cohort, feature, task type, experiment arm — stamped at request time, because retrofitting attribution onto anonymous usage logs is impossible. Core derived metrics:

```
cost per task            = Σ (input_tokens×p_in + output_tokens×p_out + tool costs)
cost per successful task = total spend / successful tasks
gross margin per cohort  = (revenue_cohort − inference_cohort) / revenue_cohort
latency: report p50/p95/p99 of TTFT and end-to-end, by slice — never means alone
```

Latency means hide tails; a feature with 800ms mean and 9s p95 feels broken to one user in twenty. Cost distributions are similarly skewed: a small share of users or tasks (long documents, agent loops, abuse) often drives a large share of spend, so track cost concentration — top 1% of customers' share of inference cost — and set per-user and per-task budgets with graceful degradation. Telemetry feeds decisions: pricing tiers, model routing (cheap model where quality allows), caching investment, rate limits, and abuse detection (token burn inconsistent with human use). Reconcile telemetry totals against provider invoices monthly; attribution that does not sum to the bill will not be trusted by finance. Include non-model costs where material: retrieval, tool API fees, human review — cost per successful task should be fully loaded or margin claims are fiction.

## 6. Deep mechanism: what experts actually manage
Telemetry must answer three questions at once: what did it cost, how long did it take, and who/what caused it. Token counts split by type (uncached input, cached input, output, reasoning) because unit prices differ by an order of magnitude; cost attribution joins usage to price tables versioned by date so historical reports stay correct after price changes. Latency needs decomposition — queue, time-to-first-token, per-token decode, tool execution, human wait — because each segment has a different owner and fix. Report percentiles and tail contributors: mean latency hides the enterprise tenant whose long documents dominate p99.

Observability for agents must reconstruct decisions, not just record uptime: what the agent saw, which versions acted, what it called, what it spent and where quality was lost. The design centre is attribution — every outcome joinable to trace, version tuple, user segment and cost. Without that join, quality incidents become opinion contests and cost surprises arrive as invoices. Privacy is a design constraint from the first span, not a redaction project after the first enterprise review.

## 7. Formal model (KaTeX)
$$
C_{task}=\sum_{calls}\left(p_{in}T_{in}+p_{cache}T_{cache}+p_{out}T_{out}\right)+C_{tools}+C_{runtime}
$$

Task cost sums token-type prices across calls plus tool and runtime charges. Cached-input pricing makes prompt structure a cost lever.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a document-QA feature spends USD 18,000/month on inference. Attribution shows: 62% of cost from 4% of customers uploading very long documents; median cost per task USD 0.04 but p95 USD 0.61; cost per successful task USD 0.09 against a price allocation of USD 0.06 per task in the current tier — the feature loses money on heavy users while profiting on light ones. Latency p95 TTFT is 6.2s for long documents versus 0.9s overall. Actions: chunked retrieval instead of full-document context for large files (cost per long task down 55%), a fair-use tier boundary with overage pricing, and progress streaming to mask TTFT. Blended cost per successful task falls to USD 0.05, restoring margin without a headline price rise.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: feature shows mean cost USD 0.021/task, but attribution reveals free-tier users at USD 0.009 and one enterprise workflow at USD 0.14/task driven by 38k-token uncached context re-sent each turn. Adding prefix caching and context compaction cuts that workflow to USD 0.052. Latency: p50 2.1s, p95 11.6s; decomposition shows tool time is 58% of p95. Pricing decision follows: enterprise tier priced on tasks with a context-size fair-use band, rather than a flat seat price that this workflow would make unprofitable.

## 9. Comparisons, trade-offs and failure modes
| Attribution level | Enables | Cost/complexity |
|---|---|---|
| Provider invoice only | Total spend | No pricing or margin decisions possible |
| By feature | Feature P&L, routing decisions | Misses customer-level abuse/concentration |
| By customer/task type | Tiering, fair-use limits, margin by cohort | Needs identity stamping on every span |
| Per-task fully loaded | Cost per successful task, outcome pricing | Must join outcome labels to traces |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Mean latency/cost reporting | **Mean latency/cost reporting:** tails are where users churn and margin dies; report percentiles and concentration. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Unattributed shared calls | **Unattributed shared calls:** embeddings, judges, and background jobs left in an "other" bucket that quietly becomes 30% of spend. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Price-table staleness | **Price-table staleness:** provider price changes or cached-token discounts not reflected, so telemetry diverges from invoices. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Success-free costing | **Success-free costing:** cost per task without joining outcomes rewards cheap failures; cost per successful task is the honest unit. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Telemetry as surveillance creep | **Telemetry as surveillance creep:** per-user attribution used beyond product/economics purposes; govern access and retention. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Mean latency/cost reporting:** tails are where users churn and margin dies; report percentiles and concentration.
- **Unattributed shared calls:** embeddings, judges, and background jobs left in an "other" bucket that quietly becomes 30% of spend.
- **Price-table staleness:** provider price changes or cached-token discounts not reflected, so telemetry diverges from invoices.
- **Success-free costing:** cost per task without joining outcomes rewards cheap failures; cost per successful task is the honest unit.
- **Telemetry as surveillance creep:** per-user attribution used beyond product/economics purposes; govern access and retention.

Attribution quality itself needs monitoring: the share of spend landing in unattributed buckets, spans missing tenant or feature stamps, and price-table freshness should be dashboard metrics with owners. When attribution coverage slips, every downstream margin and pricing decision inherits the error silently. Finance partnership helps: agree the cost taxonomy — model, tools, retrieval, judges, review, platform — once, map telemetry to it, and review the reconciliation monthly so product and finance argue from the same numbers.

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
| cost per task by segment | Directly tied to token telemetry and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cached-token share | Directly tied to cost attribution and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| TTFT/TPOT percentiles | Directly tied to latency decomposition and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| tool-time share of p95 | Directly tied to token telemetry and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| telemetry coverage (% tasks attributed) | Directly tied to cost attribution and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Specify telemetry for a new AI feature.** A: Per-span tokens/cost/TTFT/TPOT with tenant, feature, task-type, model-version, and cohort stamps; outcome join for cost per successful task; percentile dashboards; monthly invoice reconciliation.
**Q: Inference bill doubled, usage up only 20%. Diagnose.** A: Slice cost by feature, model, task type, and customer concentration; check output-token growth, agent loop step counts, cache-hit rate, and any model-version change.
**Q: How do you price an AI add-on?** A: From cost per successful task by segment plus target margin, with tier boundaries where cost concentration sits, and budgets protecting the tail.
**Q: p50 latency is fine, users complain it's slow. Why?** A: The tail: p95/p99 TTFT and end-to-end by slice, especially long-input and peak-hour cohorts.
**Q: What do you alert on?** A: Cost-per-task and spend-rate anomalies by feature/customer, cache-hit collapse, and latency SLO burn — with owners, not just charts.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for token, cost & latency telemetry and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Stamp tenant/feature/task/model/cohort on every model span at request time.
- Cost per successful task (fully loaded) is the pricing unit.
- Percentiles for latency and cost; track top-1% cost concentration.
- Include judges, embeddings, tools, and review in fully loaded cost.
- Reconcile telemetry to provider invoices monthly.
- Split the bundle: Token telemetry; Cost attribution; Latency decomposition — own and measure each separately.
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
