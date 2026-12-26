---
title: Running 2–3 engagements in parallel: prioritisation across customers
group: Latest — Dec 2026 update
order: 433
---

# Running 2–3 engagements in parallel: prioritisation across customers

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Running two or three engagements in parallel is portfolio management across enterprise customers: allocating pod capacity by value, risk and deadlines, absorbing context-switching costs, maintaining stakeholder confidence in each account, and escalating early when demand exceeds capacity. Forward deployed PMs rarely serve one customer at a time for long; the skill is preventing the loudest account from consuming the capacity that quieter, higher-value commitments need, while keeping every sponsor informed enough that prioritisation never feels like neglect.

## 2. Intuition
Attention is the scarce resource, and it fragments. Each engagement carries its own stakeholders, data quirks, political weather and deadline pressure; switching between them costs re-immersion time that never appears in plans. The failure mode is not laziness but silent triage — the account that escalates gets served, the account that trusts quietly slips, until it escalates too. Explicit portfolio management replaces silent triage with visible trade-offs: capacity allocated on stated criteria, risks reviewed on a cadence, and not-yet communicated with evidence and dates.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Portfolio prioritisation | Allocate FDPM attention by value at risk, phase criticality and unblock leverage across accounts. | See failure table in section 9 |
| Context-switching cost | Deep customer context is expensive to reload; batching and written state reduce tax. | See failure table in section 9 |
| Capacity honesty | 2-3 deep engagements is a real limit; saying so protects outcomes and the FDPM. | See failure table in section 9 |

### 3.1 Portfolio prioritisation
Allocate FDPM attention by value at risk, phase criticality and unblock leverage across accounts. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Context-switching cost
Deep customer context is expensive to reload; batching and written state reduce tax. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Capacity honesty
2-3 deep engagements is a real limit; saying so protects outcomes and the FDPM. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Running 2–3 engagements in parallel: prioritisation across customers diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Portfolio</tspan><tspan x="95" dy="15">prioritisation</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Context-switching</tspan><tspan x="290" dy="15">cost</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Capacity honesty</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Run a weekly portfolio review across engagements. Score each account on value at stake (contract, expansion, reference value), risk (quality, adoption, sponsor health, dependency slippage), deadline hardness (regulatory dates, renewal, executive commitments) and effort to unblock. Allocate pod capacity in blocks — half-days minimum — to limit context switching, protect deep-work time for discovery and eval analysis, and reserve explicit buffer for incidents. Maintain a single risk register and a communication cadence per sponsor so no account learns of a delay from someone else.

```
capacity_allocation: sum(allocated_hours) <= available_hours x 0.85   # 15% incident buffer
context_switch_cost: switches_per_day x re_immersion_minutes          # minimise switches
portfolio_health = on_time_milestones / total_milestones   (per account, not just average)
escalation_trigger: risk_score high AND deadline_hard -> reallocate + inform affected sponsors same day
```

Track on-time milestone rate per account, utilisation, sponsor satisfaction and forecast accuracy. When two accounts escalate simultaneously, triage by irreversibility — which delay causes unrecoverable harm — communicate options and trade-offs to both sponsors, and pull leadership in for capacity decisions beyond your authority.

## 6. Deep mechanism: what experts actually manage
Running parallel engagements is portfolio management under context-switching costs. Prioritise by value at risk and phase: a pilot gate week or incident outranks routine optimisation; unblocking customer dependencies early beats polishing deliverables. Protect deep-work blocks per account, maintain written state (decision logs, stakeholder maps, open risks) so context reloads in minutes, and standardise rituals across accounts where possible. Capacity honesty with leadership: two to three deep engagements per FDPM is the sustainable band in current role designs; a fourth converts all four into shallow account management. Track outcome attainment per account against attention allocation to make the trade visible.

Forward deployment converts product capability into customer outcomes inside real workflows, data and politics — then converts field evidence back into product. The dual mandate is the role: account outcome now, generalisable learning next, bespoke debt minimised always. Credibility comes from quantified baselines, honest no-build recommendations, eval-gated pilots and value attribution that survives customer finance. Titles vary; accountability split between outcome, build, roadmap and renewal is the thing to interrogate.

## 7. Formal model (KaTeX)
$$
\text{Effective capacity}= \text{hours}\times(1-\text{switching tax}),\quad \text{switching tax}\uparrow\text{ with engagement count}
$$

Each added engagement taxes all others; marginal account value must clear the tax on existing accounts.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: three engagements run concurrently — a bank pilot with a regulatory deadline, an insurer expansion with a renewal in six weeks, and a logistics discovery phase. In one week the bank's data access slips and the insurer reports adoption dropping in a key region. Portfolio scoring shows the bank deadline is hard but the slip is the customer's dependency, so effort goes to a documented workaround and sponsor escalation rather than pod overtime; the insurer adoption issue is reversible now but expensive later, so champion intervention gets priority blocks. Logistics discovery, flexible by design, absorbs a one-week stretch communicated to its sponsor with reasons. Suppose milestone adherence stays above 90% across all three because trade-offs were explicit instead of accidental.

Documentation discipline is what makes parallelism survivable: a short written state per engagement — current gate, top risk, next decision, owner — updated weekly, so context can be reloaded in minutes and colleagues can cover during absence. Without it, every switch costs reconstruction and every holiday becomes a risk event. The same artefact feeds leadership reporting, replacing status meetings with exception-based discussion focused only where decisions or capacity help are needed.

Guard personal sustainability as a portfolio variable. Parallel enterprise engagements generate evening escalations across time zones; an FDPM who absorbs all of them becomes the bottleneck and then the attrition risk. Explicit on-call expectations, sponsor communication windows and leadership escalation paths protect both the person and the accounts, because a depleted deployment lead makes exactly the silent-triage errors the portfolio system exists to prevent.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical quarter: FDPM runs three engagements — one pilot gate, one expansion, one steady-state optimisation. Attention allocation 50/35/15 by phase criticality, reviewed weekly. Written state packs cut context reload from half-days to 30 minutes. A fourth account request is declined with data: pilot-gate account outcome at risk worth USD 480,000 ARR; leadership assigns a second FDPM instead. All three engagements hit gates. The portfolio view, not heroics, produced the result.

## 9. Comparisons, trade-offs and failure modes
| Prioritisation factor | Question | Signal |
| --- | --- | --- |
| Value at stake | Contract, expansion, reference value? | ARR, pipeline, logo importance |
| Risk | Quality, adoption, sponsor health? | Eval trend, workflow share, sponsor engagement |
| Deadline hardness | Regulatory, renewal, executive date? | External commitment documents |
| Unblock effort | Hours to remove the constraint? | Dependency owner, workaround options |
| Reversibility | Harm if delayed one week? | Recovery cost curve |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Loudest-account allocation | **Loudest-account allocation:** escalation volume, not value or risk, determines capacity. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Context-switch thrash | **Context-switch thrash:** hourly interleaving of accounts destroying deep work. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Silent slippage | **Silent slippage:** trusting accounts deprioritised without communication until they escalate. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Zero buffer | **Zero buffer:** capacity planned at 100%, so any incident cascades across all accounts. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Average-only metrics | **Average-only metrics:** portfolio health hiding one failing account behind two healthy ones. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Loudest-account allocation:** escalation volume, not value or risk, determines capacity.
- **Context-switch thrash:** hourly interleaving of accounts destroying deep work.
- **Silent slippage:** trusting accounts deprioritised without communication until they escalate.
- **Zero buffer:** capacity planned at 100%, so any incident cascades across all accounts.
- **Average-only metrics:** portfolio health hiding one failing account behind two healthy ones.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Sponsor demands bespoke feature | Classify config/extension/core/decline with demand evidence | Roadmap mortgaged to one account |
| Pilot quality passes, adoption stalls | Change management, incentives, routing defaults | More model work for an organisational problem |
| Value claim challenged by finance | Counterfactual, cashable vs capacity split, ranges | Inflated attribution destroying trust |
| Expansion pressure before proof | Gate on outcome/quality/adoption; protect first deployment | Second failure endangering the first |

## 11. Code / artefact

```python
# Engagement scorecard: outcome, learning and debt reviewed together
def engagement_review(account):
    return {
        "outcome_vs_baseline": account.attributable_delta(),   # vs counterfactual
        "quality_gates": account.eval_gate_status(),          # per slice
        "adoption_share": account.eligible_work_share(),
        "unit_economics": account.margin_per_outcome(),
        "generalisable_assets": account.assets_shipped_to_core(),
        "bespoke_debt": account.bespoke_inventory(),          # items + maintenance cost
        "risks": account.open_risks(),                        # data, politics, capacity
        "next_decision": account.next_gate(),                 # expand / iterate / stop / handoff
    }
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| outcome attainment per account | Directly tied to portfolio prioritisation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| attention allocation vs plan | Directly tied to context-switching cost and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| context reload time | Directly tied to capacity honesty and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| blocker age by account | Directly tied to portfolio prioritisation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| engagement count per FDPM | Directly tied to context-switching cost and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Two customers escalate the same week — triage and communicate.** A: Score value, risk, deadline hardness and reversibility; allocate to irreversible harm first; tell both sponsors the trade-off, options and dates the same day; escalate capacity decisions beyond your authority.

**Q: How do you protect quality across three engagements?** A: Block capacity in half-days, reserve incident buffer, run a weekly portfolio review with per-account milestone and risk metrics.

**Q: When do you say not-yet to a customer?** A: When capacity evidence shows accepting now endangers committed outcomes; offer a dated alternative and interim workaround.

**Q: What metrics show portfolio health?** A: On-time milestones per account, utilisation versus buffer, sponsor satisfaction and forecast accuracy.

**Q: How do you prove value in production?** A: Baseline from systems of record, defensible counterfactual, sustained production window, cashable versus capacity benefits separated, finance co-signed assumptions.

**Q: When do you recommend not building AI?** A: When rules, workflow redesign or data fixes beat AI on value/cost/risk in the same arithmetic — stated with numbers and an alternative path.

**Q: How do you balance one customer against the product?** A: Outcome for the account, evidence pack for the core: cross-account demand, revenue at stake, workaround cost, proposed abstraction; bespoke debt inventoried and retired.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Baseline cycle time 10 days; post-agent 7 days; control group improved 10 to 9 days. Attributable gain?

**Solution.** Observed gain 3 days minus counterfactual gain 1 day = 2 days attributable. Value = 2 days x volume x agreed unit value.

**Problem 2.** Pilot gates: outcome pass, quality pass, adoption 40% versus 70% gate. Expand?

**Solution.** No. Iterate on adoption causes (training, incentives, routing) with re-gate date; expansion would scale non-use.

**Problem 3.** Bespoke feature: 5 weeks build, one account, maintenance 0.5 day/month. Core candidate?

**Solution.** Only if cross-account demand evidence emerges. Otherwise configuration/extension or decline with rationale and alternative.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for running 2–3 engagements in parallel and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Allocate by value, risk, deadline hardness, reversibility — not volume of escalation.
- Block capacity, reserve ~15% incident buffer, minimise context switches.
- Weekly portfolio review; per-account metrics, never averages alone.
- Communicate not-yet early, with evidence, options and dates.
- Escalate capacity trade-offs beyond your authority promptly.
- Split the bundle: Portfolio prioritisation; Context-switching cost; Capacity honesty — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Palantir careers — https://www.palantir.com/uk/careers/ (primary; Delta = Forward Deployed Software Engineer, Echo = Deployment Strategist, Dev = platform software engineer).
- Ode with Anthropic, Forward Deployed Product Manager posting (Nov 2026, mirrored) — https://earlysignal.dev/jobs/forward-deployed-product-manager-sfny-ode-with-anthropic-18rpxorjon5o9 (role scope: prototype, data, evals, architecture trade-offs, kickoff-to-outcome ownership; verify live posting).
- Title caution: FDPM is newer and far less standardised than FDE; always verify accountability split in the actual posting/org design rather than trusting the label.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
