---
title: Handoff to steady state: operations, support, ownership transfer
group: Latest — Dec 2026 update
order: 432
---

# Handoff to steady state: operations, support, ownership transfer

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Handoff to steady state is the planned transition of a deployed AI system from the forward deployed pod to durable ownership — customer operations, customer success and platform support — without quality or adoption decay. It includes runbooks, monitoring and eval ownership, incident and escalation paths, support tiers, customer enablement and a success-plan transfer. Deployments that never hand off trap scarce FDPM capacity in maintenance; handoffs done carelessly watch quality drift, adoption fade and renewal value evaporate within quarters.

## 2. Intuition
A deployment pod is a launch crew, not a permanent garrison. The system must survive their departure: someone watches quality sampling, someone responds when a data pipeline breaks, someone trains new joiners, someone owns the next improvement. Handoff is designing that someone — named owners on both sides, documented procedures, rehearsed incidents — before the pod rolls to the next customer. The customer's confidence at handoff predicts renewal better than launch-day enthusiasm, because it answers their real question: what happens when you leave?

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Steady-state ownership | Named owners for operations, quality, support and roadmap after FDPM exit. | See failure table in section 9 |
| Runbooks & observability | Incident paths, dashboards, eval cadence and escalation that survive handoff. | See failure table in section 9 |
| Exit criteria | Stability metrics over time, trained customer/vendor operators, knowledge transfer verified. | See failure table in section 9 |

### 3.1 Steady-state ownership
Named owners for operations, quality, support and roadmap after FDPM exit. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Runbooks & observability
Incident paths, dashboards, eval cadence and escalation that survive handoff. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Exit criteria
Stability metrics over time, trained customer/vendor operators, knowledge transfer verified. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Handoff to steady state: operations, support, ownership transfer diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Steady-state</tspan><tspan x="95" dy="15">ownership</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Runbooks &amp;</tspan><tspan x="290" dy="15">observability</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Exit criteria</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Plan transition from the start, with readiness criteria. Operational readiness: runbooks for common incidents, monitoring dashboards for quality, latency, cost and adoption, alert thresholds with named responders, eval sampling cadence with ground-truth refresh, model/prompt change procedure with regression gates. Ownership transfer: RACI across customer ops, vendor support and success teams; support tier and SLA confirmed; escalation path tested with a game-day exercise. Enablement: admin and user training completed, champion network self-sustaining, documentation in the customer's systems. Success-plan handoff: outcome metrics, review cadence and expansion roadmap transferred to customer success with the sponsor present.

```
post_handoff_quality_retention = eval_pass_rate_90d_after / eval_pass_rate_at_handoff
adoption_retention             = workflow_share_90d_after / workflow_share_at_handoff
incident_rate_trend            = incidents_per_month before vs after handoff
support_load                   = tickets_per_100_active_users per month
```

Phase the withdrawal: pod leads, then shadows, then on-call only, with gate metrics at each step and a defined route back if quality or adoption drops below thresholds.

## 6. Deep mechanism: what experts actually manage
Handoff converts a deployment into an operation. Define steady-state owners on both sides — platform operations, quality/eval ownership, support tiers, customer process owners — with RACI that survives individuals leaving. Transfer runbooks, dashboards, alert thresholds, eval cadence, vendor escalation paths and known-issue inventory; verify by game-day: operators handle a simulated incident without FDPM rescue. Exit criteria are metric-based: quality/cost/adoption stable over an agreed window, support tickets within normal bands, customer operators certified. Premature exit to free FDPM capacity is a false economy that returns as churn; indefinite FDPM presence blocks scale and customer ownership.

Forward deployment converts product capability into customer outcomes inside real workflows, data and politics — then converts field evidence back into product. The dual mandate is the role: account outcome now, generalisable learning next, bespoke debt minimised always. Credibility comes from quantified baselines, honest no-build recommendations, eval-gated pilots and value attribution that survives customer finance. Titles vary; accountability split between outcome, build, roadmap and renewal is the thing to interrogate.

## 7. Formal model (KaTeX)
$$
\text{Exit readiness}= \text{stability window met}\land\text{operators certified}\land\text{game-day passed}
$$

All three conditions; calendar pressure alone does not constitute readiness.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a claims agent hands over to the insurer's operations team over six weeks. Weeks 1-2, customer ops shadow the pod on incidents and quality sampling; weeks 3-4 they lead with pod review; weeks 5-6 the pod is on-call only. A game-day simulates a document-pipeline outage and a quality drop from a form redesign; both are handled from runbooks. Suppose ninety days after handoff, eval pass rate retains 98% of its handoff value and workflow share is stable, while support tickets run at 3 per 100 users monthly within the contracted tier. The pod redeploys, and renewal discussion starts from sustained numbers.

Contractual clarity supports the transition: support tiers, response times, quality-monitoring responsibilities and change-approval rights should be written down before handoff, not negotiated during the first serious incident. Where the vendor retains platform responsibilities — model updates, infrastructure, security patches — state how customers are notified and how regression testing protects their workflows. Ambiguity here converts routine operations into disputes about who was supposed to act.

Knowledge transfer should include failure history, not only procedures: which failure clusters appeared, how they were diagnosed, which customer-specific quirks matter. A short deployment retrospective shared with the receiving teams, covering what surprised the pod and what they would watch, transfers judgement that runbooks alone cannot. Schedule the first joint business review before the pod leaves so value reporting continues without a gap.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical handoff: 90-day stability window (quality within 1.5 points, cost/task within 8%, adoption above 75%), customer operators complete training and shadow on-call, game-day incident handled in 47 minutes without FDPM intervention. FDPM transitions to monthly quality review for two quarters, then quarterly. Account health stays green; FDPM capacity redeploys to two new engagements. One earlier rushed handoff in the same org regressed within a month and consumed more FDPM time than proper handoff would have — cited in the playbook.

## 9. Comparisons, trade-offs and failure modes
| Element | Pod-owned phase | Steady state |
| --- | --- | --- |
| Quality monitoring | Pod samples and hill-climbs | Customer ops + vendor support, scheduled evals |
| Incidents | Pod responds directly | Runbooks, support tier, escalation path |
| Changes | Pod ships prompt/model updates | Change procedure with regression gates |
| Training | Pod-led sessions | Champions + customer enablement |
| Value reporting | Pod presents outcomes | CS success plan, joint business reviews |
| Improvement backlog | Pod prioritises | Shared roadmap with owners and cadence |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Cliff-edge departure | **Cliff-edge departure:** pod leaves on a date, not on readiness criteria. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Undocumented system | **Undocumented system:** prompts, eval sets and incident knowledge in departing heads. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Monitoring without owners | **Monitoring without owners:** dashboards nobody watches, alerts routed to a defunct channel. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Quality drift unnoticed | **Quality drift unnoticed:** no scheduled eval sampling after handoff; decay found via complaints. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Adoption orphaning | **Adoption orphaning:** champions and training lapse as staff turn over. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Cliff-edge departure:** pod leaves on a date, not on readiness criteria.
- **Undocumented system:** prompts, eval sets and incident knowledge in departing heads.
- **Monitoring without owners:** dashboards nobody watches, alerts routed to a defunct channel.
- **Quality drift unnoticed:** no scheduled eval sampling after handoff; decay found via complaints.
- **Adoption orphaning:** champions and training lapse as staff turn over.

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
| stability window attainment | Directly tied to steady-state ownership and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| operator certification | Directly tied to runbooks & observability and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| game-day performance | Directly tied to exit criteria and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| post-handoff quality/adoption | Directly tied to steady-state ownership and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| FDPM hours post-exit | Directly tied to runbooks & observability and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Hand over a live agent system to customer ops.** A: Readiness criteria, runbooks, monitoring and eval ownership, RACI and support tier, phased withdrawal with game-day rehearsal, and gate metrics ninety days out.

**Q: When is a deployment ready for handoff?** A: Stable quality and adoption, documented operations, trained owners on both sides, tested escalation and a success plan transferred to CS.

**Q: Quality decays after handoff — prevention?** A: Scheduled ground-truth sampling, change gates for model/prompt updates, drift alerts and a route back to pod support below thresholds.

**Q: How do you measure handoff success?** A: Quality and adoption retention at ninety days, incident trends and support load versus tier.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for handoff to steady state and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Handoff on readiness criteria, not calendar dates.
- Runbooks, monitoring, eval ownership, RACI, support tier, game-day.
- Phased withdrawal: lead, shadow, on-call, with gate metrics.
- Success plan and value reporting transfer to customer success.
- Judge at ninety days: quality/adoption retention, incidents, support load.
- Split the bundle: Steady-state ownership; Runbooks & observability; Exit criteria — own and measure each separately.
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
