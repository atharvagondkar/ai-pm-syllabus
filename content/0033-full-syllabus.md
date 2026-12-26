---
title: Full syllabus
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 33
---
# Full syllabus

> A3. Metrics, analytics, statistics, experimentation, SQL [P0/L2–L3]

## Definition

This page is the map of the metrics, analytics, statistics, experimentation and SQL track: the quantitative core of product management. It covers metric systems and North Star design; funnels, cohorts and segmentation; metric diagnosis; fintech and AI product metrics; descriptive and inferential statistics including Bayesian reasoning; A/B testing and its alternatives (shadow mode, champion–challenger, switchback, geo experiments, difference-in-differences); instrumentation and dashboards; a SQL pattern library for product questions; and estimation under uncertainty. Each area below names what mastery looks like, so the track can be studied and self-tested topic by topic.

The unifying idea: a PM who cannot define, measure and interrogate numbers is negotiating blind — with engineering on impact, with leadership on strategy, and with themselves on whether the product works.

## Intuition

Think of the product as an aircraft and metrics as its instrument panel. A North Star is the destination bearing; input metrics are altitude, speed and fuel; guardrails are warning lights. Statistics is knowing how much the gauges wobble in turbulence before you yank the controls. Experimentation is test-flying one change at a time. SQL is being able to open the panel and inspect the wiring yourself instead of waiting for a mechanic.

## How it works / Formal theory

**Metric systems.** North Star metric (the single measure of customer value delivered, e.g. weekly transacting merchants), input/driver tree beneath it, guardrail metrics (fraud rate, latency, complaints), and the discipline of pairing every growth metric with a quality counterweight. Vanity vs actionable metrics; ratios vs counts; leading vs lagging indicators.

**Funnels, cohorts, segmentation.** Conversion funnels with step-level drop-off; cohort retention curves and their shapes; segmentation by acquisition channel, segment, platform; Simpson's paradox as the standing warning against blended averages.

**Diagnosis.** When a metric moves: check instrumentation first, then segment decomposition, mix shift vs rate change, external events, and release correlation — a repeatable playbook instead of panic.

**Fintech and AI metrics.** Fintech: approval rate, fraud basis points (1 bp = 0.01%), chargeback rate, cost per successful transaction, KYC pass rate, delinquency buckets. AI: task success rate, precision/recall and their trade-off, hallucination/error rate, latency, cost per query, human-override rate, evaluation-set design.

**Statistics and Bayes.** Distributions, mean vs median, variance, sampling error, confidence intervals, p-values and their misreading, statistical power, and Bayesian updating with priors — essential for small samples and sequential decisions.

```text
Margin of error ≈ 1.96 x sqrt(p(1-p)/n)        (95% confidence)
Bayes: P(H|data) ∝ P(data|H) x P(H)
Fraud rate in bps = fraud value / total value x 10,000
Precision = TP/(TP+FP);  Recall = TP/(TP+FN)
```

**Experimentation.** A/B test design: hypothesis, primary metric, sample size and duration from minimum detectable effect, randomisation unit, guardrails, peeking discipline. Alternatives when A/B is impossible: shadow mode (AI models scoring silently), champion–challenger (credit/risk policies), switchback (marketplaces, time-based), geo experiments (regional rollouts), difference-in-differences (policy changes with a control group).

**Instrumentation, dashboards, SQL.** Event taxonomy, tracking plans, data-quality checks; dashboards that answer decisions, not decorate walls; SQL patterns — joins, aggregation, window functions, cohort queries, funnel queries, deduplication — sufficient to answer product questions without a data-team ticket for every slice. Estimation: Fermi decomposition, ranges with stated assumptions, sanity checks against known anchors.

## Diagram

```text
[Metrics: North Star + drivers]
  +-- [Funnels / cohorts / segments]
  +-- [Statistics + Bayes]
  +-- [Experiments: A/B + alternatives]
  +-- [Instrumentation + SQL]
```

## Worked example

Hypothetical: checkout conversion falls from 61% to 57% in a week. Diagnosis playbook: instrumentation check finds no tracking change; segmentation shows mobile web down 9 points, app and desktop flat; mix analysis shows a new ad campaign doubled low-intent mobile traffic (mix shift) and, within existing traffic, a payment-method outage cut one bank's success rate. Cohort view confirms new users drive the drop. The PM reports two causes with sizes — mix shift ≈2.6 points, bank outage ≈1.4 points — instead of "conversion is down, redesign checkout." Follow-up experiment: a simplified mobile checkout tested with precomputed sample size (detect 2-point lift at 80% power needs roughly 9,500 users per arm at this baseline, hypothetical), guardrails on payment success and fraud bps.

## Comparisons & trade-offs

| Method | Use when | Watch out |
|---|---|---|
| A/B test | Traffic sufficient, user-level randomisation clean | Peeking, underpowered tests, novelty effects |
| Shadow mode | AI/model changes, risk of user harm | No user-behaviour feedback |
| Champion–challenger | Credit, pricing, risk policies | Small challenger samples, selection bias |
| Switchback | Marketplaces, network interference | Time confounds, carryover effects |
| Geo experiment | Regional media, pricing, rollouts | Few units, regional differences |
| Diff-in-diff | Policy change, no randomisation | Parallel-trends assumption |
| Cohort analysis | Retention quality over time | Slow signal, survivorship in late cohorts |

Trade-off across the track: rigour vs speed. Match method to decision stakes — a button colour needs less statistics than a credit-policy change.

## Failure modes & traps

- North Star chosen as revenue alone, so teams game monetisation against customer value; pair with input and guardrail metrics.
- Blended averages hiding segment reversals (Simpson's paradox).
- Underpowered A/B tests declared "no effect", or peeked until significance appears.
- p-value worship: statistically significant but commercially trivial effects shipped; large effects dismissed for missing 0.05.
- Instrumentation debt: events unnamed, unversioned, untested — analysis built on sand.
- Dashboard sprawl: forty charts, no decision attached to any.
- SQL without sanity checks: join fan-out double-counting revenue, timezone and deduplication errors.

## Interview follow-ups

**Q1: Define a North Star for a payments product.** A: Weekly successful transactions by retained merchants (value delivered), with inputs — activation, payment success rate, repeat rate — and guardrails: fraud bps, latency, complaint rate. Revenue follows value; it is not the star itself.

**Q2: Conversion dropped 4 points overnight. Walk me through diagnosis.** A: Instrumentation and releases first, then segment by platform/channel/segment, decompose mix vs rate, check external events and partner outages, size each cause before proposing fixes.

**Q3: How do you size an A/B test?** A: Baseline rate, minimum detectable effect worth acting on, power 80%, significance 5% → sample per arm → duration from traffic, avoiding weekly-cycle bias. Pre-register and do not peek.

**Q4: When is A/B testing the wrong tool?** A: Network interference, tiny traffic, irreversible or regulated changes, model risk — then shadow, switchback, geo or diff-in-diff as appropriate.

**Q5: Fraud rate definition in bps?** A: Fraud value divided by total processed value, times 10,000. State numerator (confirmed fraud vs chargebacks), denominator and window, or the number is meaningless.

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="Full syllabus diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Metric</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">systems</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Funnels</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">cohorts</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Statistics</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">Bayes</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Experiments</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">A/B+alt</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">SQL</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">instrumentation</text>
</svg>

*Figure: Full syllabus — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

This map page orients the quantitative track; mastery means connecting its parts into one operating system. Metric systems define what matters (North Star, input tree, guardrails). Funnels and cohorts localise where behaviour changes. Statistics disciplines how much to believe a change. Experimentation converts belief into causal evidence where possible, with shadow mode, champion–challenger, switchback, geo and difference-in-differences where A/B is impossible. Instrumentation and SQL make all of it self-serve rather than ticket-driven. Estimation ties numbers to decisions under uncertainty.

The expert habit is metric definition rigour: every metric needs numerator, denominator, population, window and exclusions stated, or two teams will argue from different numbers with the same name. Fraud rate is the canonical example — confirmed fraud value over processed value in basis points over a stated window, versus chargeback rate, versus fraud count rate; each answers a different question. AI metrics need the same rigour: task success defined by whom, on what sample, with what human-review standard.

Study sequence that works: metric trees and diagnosis first (daily use), then statistics and experiment design, then SQL patterns against your own product questions, revisiting fintech/AI metric definitions throughout. The interview signal is not formula recall; it is defining, decomposing and doubting numbers fluently.

## Second worked example (numerical)

Core formulas to wield live: fraud bps $$= \frac{\text{fraud value}}{\text{processed value}} \times 10{,}000$$ — ₹38 lakh fraud on ₹95 crore processed = 4.0 bps. Margin of error $$\approx 1.96\sqrt{p(1-p)/n}$$; precision $$= TP/(TP+FP)$$, recall $$= TP/(TP+FN)$$. Bayes: $$P(H\mid data) \propto P(data\mid H)P(H)$$ — with a 0.1% fraud base rate, even a 99% sensitive, 99% specific test yields mostly false alarms: $$P(\text{fraud}\mid +) = \frac{0.99 \times 0.001}{0.99\times0.001 + 0.01\times0.999} \approx 9\%$$. Base-rate fluency is non-negotiable in risk product work.

## PM metrics and decisions

**Metrics and decisions:** treat this track as a checklist — can you define, decompose, diagnose, size an experiment, choose an alternative design, and pull the data yourself? Decision: practise on real product questions weekly; numbers you have personally interrogated are the ones you can defend in interviews.

## Practice questions with solutions

**P1. Define fraud rate for a payments product, completely.**

Solution: Numerator (confirmed fraud value), denominator (processed value), window, bps conversion, exclusions, and how it differs from chargeback rate — plus guardrail pairing with approval rate.

**P2. Conversion fell 4 points. Your first three checks?**

Solution: Instrumentation/releases, segment decomposition, mix-vs-rate analysis — before any redesign proposal.

**P3. When do you choose shadow mode over A/B?**

Solution: Model/risk changes where user exposure could cause harm or labels arrive late; shadow scores silently against production for comparison.

## Advanced nuance and decision checklist

Advanced nuance: connect this track to decisions you will actually make — pricing tests need elasticity and experiment design, fraud thresholds need precision/recall and base rates, roadmap cases need estimation and unit economics. Build a personal metric-definition notebook for your domain (payments, lending, AI features) with numerator/denominator/window for each; it becomes interview armour. Practise SQL on realistic schemas until cohort and funnel queries are fluent, and sanity-check every query result against known totals. Checklist: define, decompose, diagnose, design experiments or alternatives, pull data yourself, state uncertainty. Quantitative fluency is demonstrated live, not claimed.

## Cheat sheet

- North Star = customer value; inputs drive it, guardrails constrain it.
- Diagnose: instrumentation → segment → mix vs rate → external → size causes.
- MoE ≈ 1.96·√(p(1−p)/n); power and MDE size every test.
- Alternatives: shadow, champion–challenger, switchback, geo, diff-in-diff.
- SQL fluency plus sanity checks; estimation with ranges and anchors.

## Sources

- [Google — experimentation and statistics resources (Trustworthy Online Controlled Experiments)](https://experimentguide.com/)
- [Nielsen Norman Group — analytics and metrics](https://www.nngroup.com/)
- [Mode — SQL and analytics tutorials](https://mode.com/sql-tutorial/)
