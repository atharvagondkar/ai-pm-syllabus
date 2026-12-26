---
title: AI pricing
group: Latest — Dec 2026 update
order: 315
---

# AI pricing

AI pricing is choosing what unit the customer pays for — seat, usage (tokens, calls, minutes), outcome (resolved ticket, completed task, recovered revenue), or hybrid — while protecting gross margin under variable AI COGS. Unlike classic SaaS, every additional use costs real money, heavy users can be loss-making, and value correlates with outcomes rather than logins. Pricing design, packaging, fair-use limits and FinOps budgets are therefore core product decisions, not finance afterthoughts.

Model commoditisation moved value from owning intelligence to owning distribution, workflow, proprietary feedback, trust and unit economics. Inference is now a cost of goods sold that moves with token prices, cache hit rates, reasoning budgets and utilisation, so pricing, packaging and build-buy-partner choices must be made with arithmetic, not adjectives. The PM who can do cost-per-successful-task maths live, state the sensitivity that would flip the decision, and tie it to willingness to pay will beat the PM with a longer feature list.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="AI pricing flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Value metric</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Cost per</tspan><tspan x="240" dy="15">success</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Package + meter</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Margin +</tspan><tspan x="550" dy="15">expansion</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: AI pricing aligns the meter with customer value while protecting margin against token-cost volatility. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Seat pricing assumes near-zero marginal cost and value per human; AI breaks both. An agent working overnight for one seat creates value no headcount metric captures, while a power user burning frontier-model tokens on trivial tasks destroys margin. Outcome pricing aligns price with value and transfers performance risk to the vendor — attractive, but only if outcomes are measurable, attributable and hard to game. The right model depends on how measurable value is and how variable cost is.

Anchor on cost per successful outcome, not cost per token or per seat. Tokens are an input whose price falls; outcomes are what customers renew for. Every strategic choice here — model tier, caching, reasoning budget, build versus buy, pricing meter — should be traceable to its effect on successful outcomes per dollar and on the moat that remains when a competitor rents the same model next quarter.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Value metric selection

Seats, usage, tasks, outcomes or resolutions. The meter should track value received and be predictable enough for budgeting.

### Outcome pricing

Per resolved ticket, completed task or verified result aligns incentives and demands measurement both sides trust. Define success contractually.

### Cost pass-through risk

Token prices fall and usage intensity rises; fixed prices with uncapped usage invite margin collapse. Caps, tiers and fair-use design protect both sides.

### Packaging by autonomy

Suggest, approve and autonomous tiers price the envelope and its risk, not just features. Higher autonomy carries verification and liability cost.

### Free tiers and trials

Abuse, cost exposure and conversion design. Meter trials by successful tasks to teach value and bound COGS.

### Enterprise terms

Committed use, data rights, deployment model and SLA pricing. Discounts trade against term, volume and reference rights explicitly.

## 3. How it works, formally

Unit economics first:

```
gross_margin_per_customer = price - (inference + tools + infra + support + review)
margin_at_p90_usage must stay positive, not just margin_at_mean
```

Model options. Seat: predictable, familiar procurement, misaligned when agents replace seats or usage varies wildly; needs fair-use caps. Usage: aligns with COGS, transparent for API-like products, but customers hate bill shock and may underuse value-creating features; needs budgets, alerts, committed tiers. Outcome/resolution: strongest value alignment (per resolved ticket, per booked meeting), requires agreed outcome definition, repeat-contact windows, attribution rules and audit rights. Hybrid: platform/seat base plus usage or outcome component, often the enterprise landing pattern. Value-based packaging tiers by capability, autonomy level, data access and support rather than raw tokens where possible.

FinOps as product surface: usage dashboards, per-team budgets, alerts at thresholds, model-tier controls for admins, and cost-per-outcome reporting customers can verify. Pricing experiments must watch quality perception: charging per resolution incentivises the vendor to resolve, but customers will audit definitions; charging per token incentivises verbosity nobody wants. Price declines in inference should be planned: share some with customers to expand usage, bank some as margin, and avoid contracts that freeze today's COGS assumptions for years.

Segmentation sharpens the design. Enterprises want predictability, procurement simplicity and budget caps; startups accept usage volatility for low entry cost; regulated buyers pay premiums for audit, residency and human oversight. Land-and-expand works when the entry tier proves outcome value cheaply and expansion units — more teams, channels, autonomy — are obvious. Grandfathering and price-change communication deserve planning before the first discount is signed, because AI COGS and model quality move fast enough that today's generous unlimited plan becomes tomorrow's margin emergency. Every pricing page promise is also an engineering requirement: metering accuracy, dispute handling and invoice explainability must be built, not improvised.

The quantitative core can be written compactly:

$$
\text{Gross margin} = 1 - \frac{\text{cost per successful task}}{\text{price per successful task}}
$$

Price from cost per success at realistic usage intensity, including verification and rescue, then test willingness to pay against the value metric. Margin sensitivity to reasoning budgets, cache rates and model mix belongs in every pricing review.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a support-agent vendor charges USD 50/seat/month; a 20-seat customer pays USD 1,000 while the agent resolves 9,000 tickets monthly at USD 0.35 inference+tool cost each — COGS USD 3,150, deeply negative, and the customer plans to cut seats because the agent works. Repriced as USD 0.90 per verified resolution (no repeat contact in 7 days) with a USD 500 platform minimum: revenue USD 8,100 on 9,000 resolutions, COGS USD 3,150 plus support, healthy margin, and the customer's cost per resolution beats their USD 4.20 human baseline (all hypothetical). Contract defines resolution, exclusions, audit sampling and a monthly cap with alerts. Sales cycle lengthens over definitions, but renewals strengthen because value is on the invoice.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: cost per resolved ticket is 1.10 dollars including rescue; price at 4 dollars per resolution gives 72.5% gross margin. A power-user segment averages 3x reasoning tokens, pushing cost to 2.60 dollars and margin to 35%. Options: tier by complexity, cap included resolutions, or route better. The pricing page decision starts from segment cost curves, not competitor screenshots.

## 5. Code and artefacts

```python
def margin(price_per_success, attempts):
    cps = cost_per_success(attempts)      # from inference economics
    return 1 - cps / price_per_success

def segment_margins(segments, price):
    return {s.name: margin(price, s.attempts) for s in segments}
# Review monthly: model mix, cache rate and reasoning budgets drift.
```

Segment margin reporting prevents power users from silently repricing your product. Pair with usage-intensity distributions in sales conversations so enterprise commitments price the tail, not the average.

## 6. Options, comparisons and trade-offs

| Model | Value alignment | Margin risk | Customer friction | Best for |
|---|---|---|---|---|
| Seat | Low when agents scale | Heavy-user losses | Low, familiar | Copilots augmenting staff |
| Usage (tokens/calls) | Medium | Low, COGS passed through | Bill shock, underuse | APIs, developer products |
| Outcome/resolution | High | Performance risk on vendor | Definition/audit disputes | Support, sales, ops agents |
| Hybrid base + variable | High | Balanced | Moderate complexity | Enterprise platforms |
| Unlimited flat | High perceived | Severe adverse selection | None until repricing | Rarely; only with tight scope |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Unlimited AI on seat pricing:** adverse selection by heaviest users; margin collapse.
- **Mean-margin planning:** profitable on average, loss-making at p90 usage.
- **Outcome definition games:** resolutions that re-contact, cherry-picked easy cases.
- **Bill shock churn:** usage pricing without budgets/alerts.
- **Token-price pass-through:** exposing COGS structure and inviting commoditisation.
- **Frozen contracts:** multi-year prices while model costs and usage patterns shift.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Choose the value metric with sales and finance, define success measurably, and design caps and tiers from cost curves. Revisit pricing when model costs or autonomy levels shift; grandfathering policy is part of the product.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Gross margin by segment | Pricing health | Power-user tail priced explicitly |
| Usage intensity distribution | Cost exposure | Caps and tiers set from percentiles |
| Willingness-to-pay evidence | Value alignment | Win/loss and expansion data |
| Outcome dispute rate | Meter trust | Success definition clarity |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: review cost per successful task, segment margins and routing or cache levers monthly with finance; re-run model bake-offs quarterly or on major releases; and revisit build-buy-partner records when their named triggers fire. Strategy in this market decays quarterly, so decisions need expiry dates and evidence refresh, not annual planning theatre.

Decision checklist for this topic:

- Verify gross margin by segment — pricing health; enforce: power-user tail priced explicitly.
- Verify usage intensity distribution — cost exposure; enforce: caps and tiers set from percentiles.
- Verify willingness-to-pay evidence — value alignment; enforce: win/loss and expansion data.
- Verify outcome dispute rate — meter trust; enforce: success definition clarity.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Seat pricing or outcome pricing for an agent?**

Model answer: Outcome where success is measurable and attributable; seats or usage where value is diffuse. Hybrid: platform fee plus outcome meter balances predictability and alignment.

Follow-up to expect: Risk of outcome pricing? Measurement disputes and cherry-picking easy tasks; contract definitions and audit solve most.

**Q2. Token costs fall 50%. Cut prices?**

Model answer: Decide strategically: margin expansion, share gain or autonomy upgrades. Competitors face the same curve; value metric and moat decide how much to pass through.

Follow-up to expect: What if usage intensity rises instead? Caps, tiers and routing protect margin.

### Rapid-fire follow-ups

**Q1. Price an AI support agent.** A: Outcome per verified resolution with repeat window, platform minimum, caps/alerts; fallback usage tier for unmeasurable work.

**Q2. When is seat pricing still right?** A: Copilot value tied to individual productivity, usage variance modest, fair-use caps protecting p90 margin.

**Q3. Protect gross margin?** A: Model COGS at p90 usage, routing/caching discipline, budgets, tiered autonomy, contract repricing clauses.

**Q4. Customer fears bill shock.** A: Committed tiers, budget alerts, caps with graceful degradation, cost-per-outcome dashboards.

**Q5. Inference prices fall 40%. Response?** A: Split between margin, price/usage expansion and quality upgrades; pre-plan in contract terms.

## 10. Practice problems with solutions

**Problem 1.** Cost per success 0.80, price 2.00. Margin?

Solution: $1-0.8/2.0=60\%$.

**Problem 2.** Uncapped fixed price, top 1% users cost 20x average. Fix?

Solution: Fair-use caps, complexity tiers, overage meter; communicate before renewal shock.

**Problem 3.** Outcome meter disputes spike. Root causes?

Solution: Ambiguous success definition, attribution gaps, partial completions. Tighten contract and evidence.

## 11. Cheat sheet

- Price the unit of value: seat, usage, outcome, or hybrid — deliberately.
- Margin must hold at p90 usage, not the mean.
- Outcome pricing needs definition, repeat window, attribution, audit.
- Budgets, alerts and caps are product features.
- Never unlimited frontier inference on a flat seat.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Value metric selection, Outcome pricing, Cost pass-through risk, Packaging by autonomy, Free tiers and trials, Enterprise terms); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Pricing documentation: [https://platform.claude.com/docs/en/about-claude/pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- OpenAI, Pricing: [https://openai.com/api/pricing/](https://openai.com/api/pricing/)
- NIST, AI Risk Management Framework: [https://www.nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework)
