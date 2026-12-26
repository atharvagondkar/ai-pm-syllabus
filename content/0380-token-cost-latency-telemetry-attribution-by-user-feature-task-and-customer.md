---
title: Token, cost & latency telemetry: attribution by user, feature, task and customer
group: Latest — Dec 2026 update
order: 380
---
# Token, cost & latency telemetry: attribution by user, feature, task and customer

> L10. Telemetry & observability for PMs (2026)

## Definition
Token, cost, and latency telemetry is the attribution layer that records, for every AI task, how many input and output tokens were consumed, what they cost, and how long each phase took — broken down by user, feature, task type, model, and customer. It converts inference from an undifferentiated cloud bill into unit economics a PM can price against: cost per task, cost per successful task, margin by customer cohort, and latency percentiles by slice.

## Intuition
A restaurant that knows its monthly food bill but not the cost per dish cannot price the menu. Token telemetry is the per-dish costing: which features, customers, and task types consume expensive ingredients, and which menu items lose money on every sale.

## Diagram

```text
every task: input/output tokens + latency per phase
        |  attributed by user / feature / model / customer
        v
cost per task, cost per successful task, margin by cohort
```

## How it works / Formal theory
Capture at the model-call span: input tokens, output tokens, cached tokens, model and version, price per token applied, time to first token (TTFT), time per output token (TPOT), and end-to-end task latency including tool time and queueing. Aggregate with attribution keys — tenant, user cohort, feature, task type, experiment arm — stamped at request time, because retrofitting attribution onto anonymous usage logs is impossible. Core derived metrics:

```
cost per task            = Σ (input_tokens×p_in + output_tokens×p_out + tool costs)
cost per successful task = total spend / successful tasks
gross margin per cohort  = (revenue_cohort − inference_cohort) / revenue_cohort
latency: report p50/p95/p99 of TTFT and end-to-end, by slice — never means alone
```

Latency means hide tails; a feature with 800ms mean and 9s p95 feels broken to one user in twenty. Cost distributions are similarly skewed: a small share of users or tasks (long documents, agent loops, abuse) often drives a large share of spend, so track cost concentration — top 1% of customers' share of inference cost — and set per-user and per-task budgets with graceful degradation. Telemetry feeds decisions: pricing tiers, model routing (cheap model where quality allows), caching investment, rate limits, and abuse detection (token burn inconsistent with human use). Reconcile telemetry totals against provider invoices monthly; attribution that does not sum to the bill will not be trusted by finance. Include non-model costs where material: retrieval, tool API fees, human review — cost per successful task should be fully loaded or margin claims are fiction.

## Worked example
Hypothetical: a document-QA feature spends $18,000/month on inference. Attribution shows: 62% of cost from 4% of customers uploading very long documents; median cost per task $0.04 but p95 $0.61; cost per successful task $0.09 against a price allocation of $0.06 per task in the current tier — the feature loses money on heavy users while profiting on light ones. Latency p95 TTFT is 6.2s for long documents versus 0.9s overall. Actions: chunked retrieval instead of full-document context for large files (cost per long task down 55%), a fair-use tier boundary with overage pricing, and progress streaming to mask TTFT. Blended cost per successful task falls to $0.05, restoring margin without a headline price rise.

## Comparisons & trade-offs
| Attribution level | Enables | Cost/complexity |
|---|---|---|
| Provider invoice only | Total spend | No pricing or margin decisions possible |
| By feature | Feature P&L, routing decisions | Misses customer-level abuse/concentration |
| By customer/task type | Tiering, fair-use limits, margin by cohort | Needs identity stamping on every span |
| Per-task fully loaded | Cost per successful task, outcome pricing | Must join outcome labels to traces |

## Failure modes & traps
- **Mean latency/cost reporting:** tails are where users churn and margin dies; report percentiles and concentration.
- **Unattributed shared calls:** embeddings, judges, and background jobs left in an "other" bucket that quietly becomes 30% of spend.
- **Price-table staleness:** provider price changes or cached-token discounts not reflected, so telemetry diverges from invoices.
- **Success-free costing:** cost per task without joining outcomes rewards cheap failures; cost per successful task is the honest unit.
- **Telemetry as surveillance creep:** per-user attribution used beyond product/economics purposes; govern access and retention.

Attribution quality itself needs monitoring: the share of spend landing in unattributed buckets, spans missing tenant or feature stamps, and price-table freshness should be dashboard metrics with owners. When attribution coverage slips, every downstream margin and pricing decision inherits the error silently. Finance partnership helps: agree the cost taxonomy — model, tools, retrieval, judges, review, platform — once, map telemetry to it, and review the reconciliation monthly so product and finance argue from the same numbers.

## Interview follow-ups
**Q: Specify telemetry for a new AI feature.** A: Per-span tokens/cost/TTFT/TPOT with tenant, feature, task-type, model-version, and cohort stamps; outcome join for cost per successful task; percentile dashboards; monthly invoice reconciliation.
**Q: Inference bill doubled, usage up only 20%. Diagnose.** A: Slice cost by feature, model, task type, and customer concentration; check output-token growth, agent loop step counts, cache-hit rate, and any model-version change.
**Q: How do you price an AI add-on?** A: From cost per successful task by segment plus target margin, with tier boundaries where cost concentration sits, and budgets protecting the tail.
**Q: p50 latency is fine, users complain it's slow. Why?** A: The tail: p95/p99 TTFT and end-to-end by slice, especially long-input and peak-hour cohorts.
**Q: What do you alert on?** A: Cost-per-task and spend-rate anomalies by feature/customer, cache-hit collapse, and latency SLO burn — with owners, not just charts.

## Cheat sheet
- Stamp tenant/feature/task/model/cohort on every model span at request time.
- Cost per successful task (fully loaded) is the pricing unit.
- Percentiles for latency and cost; track top-1% cost concentration.
- Include judges, embeddings, tools, and review in fully loaded cost.
- Reconcile telemetry to provider invoices monthly.
