---
title: Running 2–3 engagements in parallel: prioritisation across customers
group: Latest — Dec 2026 update
order: 433
---
# Running 2–3 engagements in parallel: prioritisation across customers

## Definition

Running two or three engagements in parallel is portfolio management across enterprise customers: allocating pod capacity by value, risk and deadlines, absorbing context-switching costs, maintaining stakeholder confidence in each account, and escalating early when demand exceeds capacity. Forward deployed PMs rarely serve one customer at a time for long; the skill is preventing the loudest account from consuming the capacity that quieter, higher-value commitments need, while keeping every sponsor informed enough that prioritisation never feels like neglect.

## Intuition

Attention is the scarce resource, and it fragments. Each engagement carries its own stakeholders, data quirks, political weather and deadline pressure; switching between them costs re-immersion time that never appears in plans. The failure mode is not laziness but silent triage — the account that escalates gets served, the account that trusts quietly slips, until it escalates too. Explicit portfolio management replaces silent triage with visible trade-offs: capacity allocated on stated criteria, risks reviewed on a cadence, and not-yet communicated with evidence and dates.

## Diagram

```text
2-3 engagements in parallel: context-switch cost is real
  prioritise by customer value + deadlines; protect deep-work blocks
```

## How it works / Formal theory

Run a weekly portfolio review across engagements. Score each account on value at stake (contract, expansion, reference value), risk (quality, adoption, sponsor health, dependency slippage), deadline hardness (regulatory dates, renewal, executive commitments) and effort to unblock. Allocate pod capacity in blocks — half-days minimum — to limit context switching, protect deep-work time for discovery and eval analysis, and reserve explicit buffer for incidents. Maintain a single risk register and a communication cadence per sponsor so no account learns of a delay from someone else.

```
capacity_allocation: sum(allocated_hours) <= available_hours x 0.85   # 15% incident buffer
context_switch_cost: switches_per_day x re_immersion_minutes          # minimise switches
portfolio_health = on_time_milestones / total_milestones   (per account, not just average)
escalation_trigger: risk_score high AND deadline_hard -> reallocate + inform affected sponsors same day
```

Track on-time milestone rate per account, utilisation, sponsor satisfaction and forecast accuracy. When two accounts escalate simultaneously, triage by irreversibility — which delay causes unrecoverable harm — communicate options and trade-offs to both sponsors, and pull leadership in for capacity decisions beyond your authority.

## Worked example (hypothetical)

Hypothetical: three engagements run concurrently — a bank pilot with a regulatory deadline, an insurer expansion with a renewal in six weeks, and a logistics discovery phase. In one week the bank's data access slips and the insurer reports adoption dropping in a key region. Portfolio scoring shows the bank deadline is hard but the slip is the customer's dependency, so effort goes to a documented workaround and sponsor escalation rather than pod overtime; the insurer adoption issue is reversible now but expensive later, so champion intervention gets priority blocks. Logistics discovery, flexible by design, absorbs a one-week stretch communicated to its sponsor with reasons. Suppose milestone adherence stays above 90% across all three because trade-offs were explicit instead of accidental.

Documentation discipline is what makes parallelism survivable: a short written state per engagement — current gate, top risk, next decision, owner — updated weekly, so context can be reloaded in minutes and colleagues can cover during absence. Without it, every switch costs reconstruction and every holiday becomes a risk event. The same artefact feeds leadership reporting, replacing status meetings with exception-based discussion focused only where decisions or capacity help are needed.

Guard personal sustainability as a portfolio variable. Parallel enterprise engagements generate evening escalations across time zones; an FDPM who absorbs all of them becomes the bottleneck and then the attrition risk. Explicit on-call expectations, sponsor communication windows and leadership escalation paths protect both the person and the accounts, because a depleted deployment lead makes exactly the silent-triage errors the portfolio system exists to prevent.

## Comparisons & trade-offs

| Prioritisation factor | Question | Signal |
| --- | --- | --- |
| Value at stake | Contract, expansion, reference value? | ARR, pipeline, logo importance |
| Risk | Quality, adoption, sponsor health? | Eval trend, workflow share, sponsor engagement |
| Deadline hardness | Regulatory, renewal, executive date? | External commitment documents |
| Unblock effort | Hours to remove the constraint? | Dependency owner, workaround options |
| Reversibility | Harm if delayed one week? | Recovery cost curve |

## Failure modes & traps

- **Loudest-account allocation:** escalation volume, not value or risk, determines capacity.
- **Context-switch thrash:** hourly interleaving of accounts destroying deep work.
- **Silent slippage:** trusting accounts deprioritised without communication until they escalate.
- **Zero buffer:** capacity planned at 100%, so any incident cascades across all accounts.
- **Average-only metrics:** portfolio health hiding one failing account behind two healthy ones.

## Interview follow-ups

**Q: Two customers escalate the same week — triage and communicate.** A: Score value, risk, deadline hardness and reversibility; allocate to irreversible harm first; tell both sponsors the trade-off, options and dates the same day; escalate capacity decisions beyond your authority.

**Q: How do you protect quality across three engagements?** A: Block capacity in half-days, reserve incident buffer, run a weekly portfolio review with per-account milestone and risk metrics.

**Q: When do you say not-yet to a customer?** A: When capacity evidence shows accepting now endangers committed outcomes; offer a dated alternative and interim workaround.

**Q: What metrics show portfolio health?** A: On-time milestones per account, utilisation versus buffer, sponsor satisfaction and forecast accuracy.

## Cheat sheet

- Allocate by value, risk, deadline hardness, reversibility — not volume of escalation.
- Block capacity, reserve ~15% incident buffer, minimise context switches.
- Weekly portfolio review; per-account metrics, never averages alone.
- Communicate not-yet early, with evidence, options and dates.
- Escalate capacity trade-offs beyond your authority promptly.
