---
title: Agent pricing: per task, per outcome, per resolution — and metering by protocol
group: Latest — Dec 2026 update
order: 404
---
# Agent pricing: per task, per outcome, per resolution — and metering by protocol

> L12. Latest model & product landscape (2026)

## Definition
Agent pricing charges for completed work rather than access or tokens: per task, per resolution, or per verified outcome, instead of per seat or per million tokens. Metering by protocol extends this to machine-to-machine commerce, where agents calling tools and other agents via MCP/A2A-style protocols generate billable events — tool calls, subagent tasks, data accesses — that must be metered, capped, and attributed. The PM design problem is defining success precisely enough to bill on it without disputes eating the margin.

## Intuition
Seat pricing charges for the gym membership; outcome pricing charges per kilo lost. Customers love paying for results, but someone must define the weigh-in, handle disputed scales, and absorb the cost of members who never lose weight. Outcome pricing transfers risk from buyer to seller — price must include that risk.

## Diagram

```text
per task / per resolution / per verified outcome
  margin = price - (cost per attempt / success rate) - review cost
  metering hooks into protocol events (task completed, artifact)
```

## How it works / Formal theory
Define the billable unit with contractual precision: a resolved ticket (customer confirms or no recontact within 7 days), a booked meeting that occurs, a processed invoice matching source documents. Partial credit rules handle near-misses: escalated to human after genuine progress, task completed but late, outcome achieved then reversed. Unit economics must include failures:

```
margin per outcome = price − (cost per attempt ÷ success rate) − review/dispute cost
example: price $1.00, attempt cost $0.22, success 80% → cost/outcome $0.275 before review
dispute rate and refund policy are margin variables, not legal footnotes
```

Cost ceilings per task protect the seller: step/token/dollar budgets with escalation rather than unbounded effort on pathological cases. Metering infrastructure: every tool call, model call, and subagent delegation emits a metered event with tenant, task, and outcome linkage; protocol-level metering (per MCP tool invocation, per A2A task) enables partners to charge for capabilities agents consume. Fraud and gaming run both directions: customers reclassifying successes as failures, agents declaring premature success, tasks split or merged to game per-task pricing. Defences: outcome verification independent of the agent's self-report, audit sampling, and definitions anchored in customer systems of record. Pricing research: value-based ceiling (cost of human alternative), cost floor (fully loaded cost per outcome), and risk premium for variance the seller absorbs.

## Worked example
Hypothetical: a support-agent vendor moves from $30/seat/month to $0.90 per resolved ticket, resolution defined as no recontact within 7 days and no human touch. Attempt cost averages $0.24, success (billable resolution) rate 78%, so inference cost per billed resolution ≈ $0.31; human review sampling and dispute handling add $0.07. Gross margin per resolution ≈ $0.52 (58%). Disputes run 2.1% of billed tickets, mostly recontact-window edge cases; tightening the definition and showing customers the trace evidence cuts disputes to 0.9%. A cost ceiling of $1.50/task with human escalation prevents pathological tickets from erasing a day of margin. Expansion follows: customers route more ticket types once payment tracks outcomes.

## Comparisons & trade-offs
| Pricing model | Customer appeal | Seller risk | Metering need |
|---|---|---|---|
| Per seat | Familiar, predictable | Low; value uncaptured | Minimal |
| Per token/usage | Transparent cost-plus | Low; bill shock for buyer | Token metering |
| Per task attempted | Predictable per unit | Medium; failures billed | Task counting |
| Per resolution/outcome | Highest; pays for results | High; success definition + variance | Outcome verification, dispute process |
| Protocol metering (per tool/subagent call) | Enables agent marketplaces | Medium; gaming surfaces | Event metering across protocols |

## Failure modes & traps
- **Fuzzy success definitions:** "resolved" undefined invites disputes that cost more than the margin at stake.
- **Agent self-certification:** billing on the agent's claim of success without independent verification.
- **Uncapped effort:** pathological tasks consuming unbounded cost under fixed outcome price.
- **Gaming both ways:** task splitting/merging, premature success, customer reclassification; audit sampling required.
- **Margin maths without failures:** pricing from cost per attempt instead of cost per outcome including review and disputes.

Sales and contracting change with outcome pricing: procurement must agree success definitions, measurement sources, and audit rights, which lengthens cycles but deepens integration once signed. Finance must recognise revenue against verified outcomes rather than seats shipped, and forecasting needs success-rate distributions, not just pipeline. Internally, incentives shift healthily — every point of success-rate improvement is directly margin — but the temptation to redefine success downward must be governed, because customers audit definitions precisely when invoices grow.

## Interview follow-ups
**Q: Design pricing for a support agent.** A: Per verified resolution anchored in the customer's system, partial-credit and recontact rules, per-task cost ceilings with escalation, dispute process with trace evidence, margin modelled on cost per outcome.
**Q: Why not per seat?** A: Agents decouple value from headcount; outcome pricing captures value and aligns incentives, at the cost of seller-borne variance that price must cover.
**Q: How do you meter agent-to-agent work?** A: Billable events per tool call/subagent task with tenant and outcome linkage, caps per task, and settlement rules between providers.
**Q: Customers dispute 5% of outcomes. Response?** A: Tighten definitions, surface trace evidence, audit sample, and price expected dispute cost in — or the model is not ready.
**Q: What protects margin?** A: Cost ceilings, routing cheap models where quality allows, success-rate improvement, and definitions that exclude out-of-scope work.

## Cheat sheet
- Billable unit = verified outcome in customer's system of record, not agent self-report.
- Margin = price − attempt cost/success rate − review/dispute cost.
- Partial-credit, recontact, and reversal rules are pricing design.
- Per-task cost ceilings with escalation; meter tool/subagent events by protocol.
- Audit sampling against gaming in both directions.
