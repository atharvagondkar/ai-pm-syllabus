---
title: Model orchestration and routing (frontier vs small vs specialised, cascades)
group: TRACK B — AI Product Management (core to frontier)
order: 202
---

# model orchestration and routing (frontier vs small vs specialised, cascades)

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Model orchestration and routing is the layer that decides, per request, which model or sequence of models handles it — frontier, small, specialised or deterministic — based on task difficulty, quality needs, latency, cost and risk. Cascades try cheap models first and escalate on low confidence; routers classify upfront; orchestrators decompose tasks across models and tools.

## Intuition
Using a frontier model for every request is like sending every parcel by private jet: some deserve it, most do not. Most production traffic is easy — classification, extraction, formatting, routine answers — where small models match frontier quality at a fraction of cost and latency. Routing captures that margin; the craft is knowing which requests are actually hard before you have paid to answer them.


## How it works / Formal theory
Patterns: **rule-based routing** (task type, customer tier, language, document length) — simple, predictable; **classifier routing** — a small model predicts difficulty or category; **cascade** — small model answers, confidence or verifier checks, escalate if below threshold; **ensemble/verifier** — generate cheap, verify with a stronger model or rules; **decomposition** — planner model splits work, specialists execute. Design variables: quality threshold per task, escalation rate, latency budget (cascades add serial latency when escalating), and failure behaviour. Confidence signals include self-reported certainty (poorly calibrated), log-probabilities, agreement across samples, verifier scores and schema validity. Economics:

```
routed cost = Σ share_i × cost_i + escalation_rate × frontier_cost
win when: quality_routed ≥ quality_target AND routed cost << frontier-only cost
```

Evaluate routing as a system: end-to-end quality on golden sets, cost per successful task, p95 latency, escalation precision (escalated cases truly needed it) and recall (hard cases caught). Log routing decisions for audit; in regulated flows, the route is part of the decision record. Gateways implement routing with rate limits, caching, fallbacks and per-tenant budgets.

## Worked example (hypothetical)
Hypothetical: support copilot, 1M requests monthly. Frontier-only: USD 0.030/request = USD 30k monthly, quality 94% task success. Routed: 70% to small model at USD 0.002, 20% to mid model at USD 0.008, 10% escalate to frontier at USD 0.030, plus verifier cost USD 0.001 average. Blended ≈ 0.7×0.002 + 0.2×0.008 + 0.1×0.030 + 0.001 = USD 0.007 — about USD 7k monthly, 77% saving, quality 93.5% (hypothetical). The 0.5-point quality delta is bought back by spending part of the saving on better retrieval. Latency improves for the 70% small-model path.

## Comparisons & trade-offs
| Pattern | Cost saving | Latency | Risk |
|---|---|---|---|
| Frontier only | None | Predictable | Margin destruction at scale |
| Rule-based routing | High | Low | Rules miss difficulty variance |
| Classifier router | High | Low | Router errors send hard cases cheap |
| Cascade + verifier | Highest | Higher on escalation | Confidence miscalibration |
| Decomposition/orchestration | Varies | Highest | Complexity, compounding errors |

## Failure modes & traps
- **Confidence that lies**: escalating on self-reported certainty without calibration against real outcomes.
- **Quality cliff by segment**: routed quality holds on average but collapses for a language, document type or customer segment; slice evals.
- **Latency tail**: cascades make hard cases slowest exactly when users are most frustrated; set time budgets and partial responses.
- **Router as single point of failure**: routing layer outage or misconfiguration sends everything to the wrong tier.
- **Optimising cost per request** instead of cost per successful task; cheap failures that create support tickets are expensive.

## Deep dive: the mechanisms that decide quality

Most summaries of model orchestration and routing (frontier vs small vs specialised, cascades) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Routing signals

Task type, difficulty, stakes, latency budget, and language should drive model choice. Routing on vibes or habit wastes either money or quality on every request.

Judge routing signals by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Cascades and escalation

Small models handle easy cases, escalating low-confidence or high-stakes ones to frontier models. Cascade design needs confidence calibration and escalation thresholds tuned on evals.

Judge cascades and escalation by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Specialised models

Fine-tuned or purpose-built models for extraction, classification, and guardrails often beat general frontier models on cost, latency, and consistency for narrow tasks.

Judge specialised models by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Router as product surface

The router embodies cost-quality policy; version it, evaluate it, and monitor route distribution drift. Silent routing changes are silent quality changes.

Judge router as product surface by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

With escalation rate q, expected cost and quality are mixtures; the design task is choosing q by stakes and confidence so quality loss concentrates where it is cheap.

$$
E[\text{cost}] = (1-q) \cdot c_{\text{small}} + q \cdot c_{\text{frontier}}, \qquad E[\text{quality}] = (1-q) \cdot a_{\text{small}} + q \cdot a_{\text{frontier}}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: frontier-only serving costs USD 0.040 per request at 94% quality. A cascade routes 75% to a small model at USD 0.004 with 92% quality on those easier cases, escalating 25% to frontier. Expected cost = 0.75 x 0.004 + 0.25 x 0.040 = USD 0.013, a 67% saving. Expected quality, if routing is accurate, is about 0.75 x 92 + 0.25 x 94 = 92.5% — but if the router misclassifies hard cases as easy, quality on the small-model slice falls to 85% and blended quality drops to 87.25%. Router accuracy, not model prices, determines whether the cascade is clever or careless; evaluate the router as rigorously as the models.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Model orchestration and routing (frontier vs small vs specialised, cascades) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Request arrives</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Router decides</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Model serves</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Quality and</tspan><tspan x="567" dy="15">cost logged</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a routing policy: signals, thresholds, cascade design, router evaluation, and drift monitoring. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Route distribution and drift | Share of traffic per model, over time and slice | Early warning before users or auditors find the problem. |
| Quality by route | Audited quality for small, frontier, and escalated paths | Early warning before users or auditors find the problem. |
| Cost per successful task | Blended spend divided by successful outcomes | Early warning before users or auditors find the problem. |

The failure to design against first is this: the router sends hard, high-stakes cases to the small model, saving money by failing exactly where failure costs most. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects dominate AI strategy because the underlying capability curve keeps moving. A feature that is a differentiator today becomes table stakes when the next model generation ships it natively, so the durable question is always what accumulates: proprietary data with consent to use it, workflow position, distribution, trust, or regulatory permission. Cost curves cut both ways — falling inference prices expand the addressable use cases while compressing the margin of anyone selling raw model access. Organisationally, AI features shift where scarce judgement sits, which changes hiring, support load, and who can credibly sign off on quality. The strategic error to avoid is evaluating each AI initiative as a standalone feature with standalone ROI; the portfolio effect — shared eval infrastructure, shared data pipelines, shared trust with customers — is usually where the compounding advantage actually lives.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Cascade saves 60% cost, quality down 1 point overall. Ship?**

Answer: Check quality by stakes slice: if the point came from high-stakes cases, no; if from trivial ones, probably yes. Blended quality hides the distribution that matters.

**Practice 2. Why version the router like a model?**

Answer: Routing changes alter quality and cost as surely as model changes. Versioning enables attribution, rollback, and honest before-after comparison.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether route distribution and drift is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit routing signals — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you decide routing thresholds?** A: From eval data: quality by model per task slice, cost and latency budgets, and error cost. Thresholds are tuned on golden sets and monitored in production.
**Q: Cascade or upfront router?** A: Router when difficulty is predictable from features; cascade when only the attempt reveals difficulty and latency budget allows escalation.
**Q: How do you prevent silent quality decay?** A: Continuous sampled evaluation per route, escalation-rate monitoring, and automatic threshold tightening on drift.
**Q: Where do specialised models fit?** A: Narrow high-volume tasks — extraction, classification, translation — where fine-tuned small models beat generalists on cost and consistency.

## Cheat sheet
- Route by difficulty, risk and latency budget; frontier is the escalation tier, not default.
- Cascades need calibrated confidence or verifiers, not self-reported certainty.
- Optimise cost per successful task; slice quality by segment.
- Log routing decisions; they are part of the audit record.
- Gateway implements routing, caching, budgets and fallbacks.

## Metrics and rollout
Dashboard per route: volume share, quality, cost, latency percentiles, escalation rate and downstream outcomes. Alert on escalation-rate shifts, which signal traffic or model drift. Roll out routing in shadow mode first — route decisions logged, frontier still answers — to estimate quality and saving before switching traffic. Then shift gradually with automatic rollback if quality gates breach. Re-tune thresholds at every model generation; yesterday's frontier-only task is tomorrow's small-model task, and routing tables that never update quietly overpay.

## Operational discipline for routing
Routing tables are production configuration and deserve versioning, review and rollback like code. Every threshold change should cite eval evidence and expected cost/quality impact. Monitor per-route quality with sampled human review, because automated metrics can miss segment-level decay. Plan capacity per tier: a marketing launch that shifts traffic mix can overwhelm the frontier tier's rate limits while small-model capacity idles. Include routing in incident playbooks — forcing all traffic to a known-good tier is a containment lever. Over time, expect the frontier share to shrink as small models improve; a routing mix that never changes signals stale thresholds.

## Sources

- Iansiti & Lakhani, *Competing in the Age of AI* (Harvard Business Review Press, 2020).
- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Anthropic, “Building Effective Agents”: https://www.anthropic.com/engineering/building-effective-agents
