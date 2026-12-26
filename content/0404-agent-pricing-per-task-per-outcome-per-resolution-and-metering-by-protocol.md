---
title: Agent pricing: per task, per outcome, per resolution — and metering by protocol
group: Latest — Dec 2026 update
order: 404
---

# Agent pricing: per task, per outcome, per resolution — and metering by protocol

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Agent pricing charges for completed work rather than access or tokens: per task, per resolution, or per verified outcome, instead of per seat or per million tokens. Metering by protocol extends this to machine-to-machine commerce, where agents calling tools and other agents via MCP/A2A-style protocols generate billable events — tool calls, subagent tasks, data accesses — that must be metered, capped, and attributed. The PM design problem is defining success precisely enough to bill on it without disputes eating the margin.

## 2. Intuition
Seat pricing charges for the gym membership; outcome pricing charges per kilo lost. Customers love paying for results, but someone must define the weigh-in, handle disputed scales, and absorb the cost of members who never lose weight. Outcome pricing transfers risk from buyer to seller — price must include that risk.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Per task / per seat | Familiar units; misaligned when agent work volume varies wildly per user. | See failure table in section 9 |
| Per outcome / resolution | Pay for verified results; attribution and gaming risks move to centre stage. | See failure table in section 9 |
| Metering by protocol | Tool calls, tokens and steps metered via gateway/protocol logs as billing-grade records. | See failure table in section 9 |

### 3.1 Per task / per seat
Familiar units; misaligned when agent work volume varies wildly per user. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Per outcome / resolution
Pay for verified results; attribution and gaming risks move to centre stage. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Metering by protocol
Tool calls, tokens and steps metered via gateway/protocol logs as billing-grade records. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Agent pricing: per task, per outcome, per resolution — and metering by protocol diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Per task / per seat</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Per outcome /</tspan><tspan x="290" dy="15">resolution</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Metering by protocol</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Define the billable unit with contractual precision: a resolved ticket (customer confirms or no recontact within 7 days), a booked meeting that occurs, a processed invoice matching source documents. Partial credit rules handle near-misses: escalated to human after genuine progress, task completed but late, outcome achieved then reversed. Unit economics must include failures:

```
margin per outcome = price − (cost per attempt ÷ success rate) − review/dispute cost
example: price USD 1.00, attempt cost USD 0.22, success 80% → cost/outcome USD 0.275 before review
dispute rate and refund policy are margin variables, not legal footnotes
```

Cost ceilings per task protect the seller: step/token/dollar budgets with escalation rather than unbounded effort on pathological cases. Metering infrastructure: every tool call, model call, and subagent delegation emits a metered event with tenant, task, and outcome linkage; protocol-level metering (per MCP tool invocation, per A2A task) enables partners to charge for capabilities agents consume. Fraud and gaming run both directions: customers reclassifying successes as failures, agents declaring premature success, tasks split or merged to game per-task pricing. Defences: outcome verification independent of the agent's self-report, audit sampling, and definitions anchored in customer systems of record. Pricing research: value-based ceiling (cost of human alternative), cost floor (fully loaded cost per outcome), and risk premium for variance the seller absorbs.

## 6. Deep mechanism: what experts actually manage
Agent pricing aligns price with value and cost drivers. Per-seat fails when one seat runs 10,000 tasks and another runs ten. Per-task needs a task definition resistant to splitting/merging games. Per-outcome (resolution, booked meeting, processed claim) aligns incentives best and transfers performance risk to the vendor, demanding verifiable outcome definitions, attribution windows, dispute processes and protection against cherry-picking easy cases. Metering infrastructure — protocol-level logs of tool calls, tokens, steps, with idempotency and audit — becomes billing infrastructure, held to financial-grade accuracy. Hybrid models dominate: platform fee plus outcome fee with caps/floors sharing risk.

Frontier capabilities arrive as dials, not magic: compute budget, model tier, modality and autonomy each trade quality against cost, latency and risk. Product advantage comes from routing and packaging these dials per task and segment, with evals mapping the exchange rates. The failure pattern is uniform maximum capability — dearest, slowest, sometimes least accurate — or uniform minimum capability that wastes the frontier where it would differentiate.

## 7. Formal model (KaTeX)
$$
\text{Margin/task}=P_{outcome}\times P(success)-C_{serve}-C_{support}-C_{risk}
$$

Outcome pricing margin depends on success probability; vendors pricing outcomes must know their success distribution by segment.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a support-agent vendor moves from USD 30/seat/month to USD 0.90 per resolved ticket, resolution defined as no recontact within 7 days and no human touch. Attempt cost averages USD 0.24, success (billable resolution) rate 78%, so inference cost per billed resolution ≈ USD 0.31; human review sampling and dispute handling add USD 0.07. Gross margin per resolution ≈ USD 0.52 (58%). Disputes run 2.1% of billed tickets, mostly recontact-window edge cases; tightening the definition and showing customers the trace evidence cuts disputes to 0.9%. A cost ceiling of USD 1.50/task with human escalation prevents pathological tickets from erasing a day of margin. Expansion follows: customers route more ticket types once payment tracks outcomes.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: support agent priced USD 0.85/resolution versus seat pricing USD 49/user/month. Customer volume 60,000 chats/month, resolution rate 46% gives 27,600 resolutions = USD 23,460/month. Vendor serving cost USD 0.31/chat = USD 18,600; margin thin until resolution rate or efficiency improves — exactly the incentive intended. Contract guards: resolution defined as no human touch and no reopen within 72h; easy-case mix monitored against baseline; cap at 130% of seat-equivalent for budget predictability. Both sides can model the deal; ambiguity is where outcome pricing dies.

## 9. Comparisons, trade-offs and failure modes
| Pricing model | Customer appeal | Seller risk | Metering need |
|---|---|---|---|
| Per seat | Familiar, predictable | Low; value uncaptured | Minimal |
| Per token/usage | Transparent cost-plus | Low; bill shock for buyer | Token metering |
| Per task attempted | Predictable per unit | Medium; failures billed | Task counting |
| Per resolution/outcome | Highest; pays for results | High; success definition + variance | Outcome verification, dispute process |
| Protocol metering (per tool/subagent call) | Enables agent marketplaces | Medium; gaming surfaces | Event metering across protocols |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Fuzzy success definitions | **Fuzzy success definitions:** "resolved" undefined invites disputes that cost more than the margin at stake. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Agent self-certification | **Agent self-certification:** billing on the agent's claim of success without independent verification. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Uncapped effort | **Uncapped effort:** pathological tasks consuming unbounded cost under fixed outcome price. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Gaming both ways | **Gaming both ways:** task splitting/merging, premature success, customer reclassification; audit sampling required. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Margin maths without failures | **Margin maths without failures:** pricing from cost per attempt instead of cost per outcome including review and disputes. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Fuzzy success definitions:** "resolved" undefined invites disputes that cost more than the margin at stake.
- **Agent self-certification:** billing on the agent's claim of success without independent verification.
- **Uncapped effort:** pathological tasks consuming unbounded cost under fixed outcome price.
- **Gaming both ways:** task splitting/merging, premature success, customer reclassification; audit sampling required.
- **Margin maths without failures:** pricing from cost per attempt instead of cost per outcome including review and disputes.

Sales and contracting change with outcome pricing: procurement must agree success definitions, measurement sources, and audit rights, which lengthens cycles but deepens integration once signed. Finance must recognise revenue against verified outcomes rather than seats shipped, and forecasting needs success-rate distributions, not just pipeline. Internally, incentives shift healthily — every point of success-rate improvement is directly margin — but the temptation to redefine success downward must be governed, because customers audit definitions precisely when invoices grow.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Capability demo impresses, unit cost unknown | Price per successful task by segment before roadmap commitment | Feature that cannot be sold profitably |
| Quality gain concentrated in hard slice | Route budget to hard slice; keep easy slice cheap | Uniform spend, diluted gain |
| New modality/model announced | Eval on own slices versus incumbent; migration cost counted | Churn without customer value |
| Autonomy increase proposed | Mandates, approvals, audit and liability design first | Capability outrunning authority |

## 11. Code / artefact

```python
# Route by predicted difficulty/stakes; measure the exchange rate per slice
def route(task, budget_table):
    difficulty = predict_difficulty(task)        # calibrated classifier
    stakes = task.stakes                         # regulated / financial / casual
    tier = budget_table.select(difficulty, stakes)
    result = run(task, model=tier.model, thinking_budget=tier.budget,
                 tools=tier.tools, approval=tier.approval_required)
    log(task, tier, result.quality_signals, result.cost_usd, result.latency_s)
    return result

# Weekly: re-estimate accuracy/cost/latency per tier and slice;
# move thresholds only through eval gates, never by anecdote.
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| resolution rate by segment | Directly tied to per task / per seat and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| reopen rate within window | Directly tied to per outcome / resolution and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| margin per outcome | Directly tied to metering by protocol and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| case-mix drift vs baseline | Directly tied to per task / per seat and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| billing dispute rate | Directly tied to per outcome / resolution and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Design pricing for a support agent.** A: Per verified resolution anchored in the customer's system, partial-credit and recontact rules, per-task cost ceilings with escalation, dispute process with trace evidence, margin modelled on cost per outcome.
**Q: Why not per seat?** A: Agents decouple value from headcount; outcome pricing captures value and aligns incentives, at the cost of seller-borne variance that price must cover.
**Q: How do you meter agent-to-agent work?** A: Billable events per tool call/subagent task with tenant and outcome linkage, caps per task, and settlement rules between providers.
**Q: Customers dispute 5% of outcomes. Response?** A: Tighten definitions, surface trace evidence, audit sample, and price expected dispute cost in — or the model is not ready.
**Q: What protects margin?** A: Cost ceilings, routing cheap models where quality allows, success-rate improvement, and definitions that exclude out-of-scope work.

**Q: How do you price a capability dial?** A: Map quality/cost/latency curves per segment, package tiers around willingness to pay for outcomes, and protect margin with routing and fair-use bands.

**Q: What evidence justifies adopting a new model/modality?** A: Slice-level eval gains on production-shaped tasks, total cost per success, latency, risk review and migration/rollback plan — not benchmark headlines.

**Q: Where does human approval belong?** A: Proportional to irreversibility, amount and error cost; deterministic policy enforcement outside the model, with approval UX measured for fatigue.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Thinking budget x4 lifts hard-slice accuracy 84 to 89%, easy slice flat. Routing decision?

**Solution.** Allocate high budget only to predicted-hard tasks; blended gain retained at fraction of cost. Validate difficulty classifier calibration.

**Problem 2.** Outcome pricing at USD 1.00/resolution, success 55%, serve cost USD 0.42/chat. Margin?

**Solution.** Revenue per chat = 0.55; margin before support/risk = USD 0.13/chat. Sensitivity to success rate and case mix decides viability.

**Problem 3.** Local model quality -5 points, cloud cost avoided USD 0.008/request, privacy-sensitive segment. Default?

**Solution.** Local-first for that segment if quality floor holds and escalation path exists; segment defaults may legitimately differ.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for agent pricing and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Billable unit = verified outcome in customer's system of record, not agent self-report.
- Margin = price − attempt cost/success rate − review/dispute cost.
- Partial-credit, recontact, and reversal rules are pricing design.
- Per-task cost ceilings with escalation; meter tool/subagent events by protocol.
- Audit sampling against gaming in both directions.
- Split the bundle: Per task / per seat; Per outcome / resolution; Metering by protocol — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Rafailov et al., Direct Preference Optimization, NeurIPS 2023 (arXiv:2305.18290).
- Shao et al., DeepSeekMath / Group Relative Policy Optimization, 2024 (arXiv:2402.03300).
- Fedus et al., Switch Transformers, JMLR 2022 (arXiv:2101.03961) — sparse MoE routing.
- Verify current model capabilities, pricing and protocol/payment standards against provider primary documentation before committing; this layer changes fastest.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
