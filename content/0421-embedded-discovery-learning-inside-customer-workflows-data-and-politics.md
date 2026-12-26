---
title: Embedded discovery: learning inside customer workflows, data and politics
group: Latest — Dec 2026 update
order: 421
---

# Embedded discovery: learning inside customer workflows, data and politics

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Embedded discovery is learning inside the customer's actual workflow, data and politics rather than from requirements documents: shadowing users, mapping the real process against the documented one, inspecting data quality firsthand, and identifying champions, blockers and budget owners. For a forward deployed PM it is the first phase of an engagement, typically the opening two weeks, ending with a scoped problem, a prototype aimed at the hardest unknown, and stakeholder alignment on what success means. Discovery quality determines whether the deployment solves a valuable problem or automates a fiction.

## 2. Intuition
Every organisation has two processes: the one in the handbook and the one that actually gets work done, held together by spreadsheets, chat messages and one veteran who knows which fields lie. AI deployed against the handbook process fails politely — accurate output nobody uses. Embedded discovery means sitting where work happens, watching exceptions accumulate, and asking who gets blamed when the process breaks. Politics is data too: the team whose budget shrinks if automation works will find reasons it cannot, and discovering that in week one is cheaper than discovering it at rollout.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Workflow immersion | Shadow real work: queues, exceptions, workarounds, systems of record versus systems of truth. | See failure table in section 9 |
| Data reality | Access, quality, labelling, permissioning — discovered in situ, not in sales decks. | See failure table in section 9 |
| Politics & incentives | Who gains/loses from automation; sponsors, blockers, and the informal org chart. | See failure table in section 9 |

### 3.1 Workflow immersion
Shadow real work: queues, exceptions, workarounds, systems of record versus systems of truth. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Data reality
Access, quality, labelling, permissioning — discovered in situ, not in sales decks. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Politics & incentives
Who gains/loses from automation; sponsors, blockers, and the informal org chart. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Embedded discovery: learning inside customer workflows, data and politics diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Workflow immersion</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Data reality</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Politics &amp;</tspan><tspan x="485" dy="15">incentives</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Run discovery as a structured sprint. Days 1-3: stakeholder map — sponsor, champion, end users, data owners, blockers — and workflow shadowing across roles and shifts. Days 3-7: process mapping of the real flow including exceptions, handoffs and waiting time; data inspection for completeness, label quality, access paths and refresh cadence. Week 2: prototype against the riskiest unknown — usually data quality or integration, not model capability — and test it with real users on real cases. Close with a findings readout: quantified pain, scoped use case, success metric, risks and a pilot proposal.

Quantify what you observe:

```
process_cost_per_case = touch_time_minutes x loaded_rate + rework_rate x rework_cost
exception_rate        = cases_leaving_standard_path / total_cases   # often 20-40%
data_readiness        = required_fields_present_and_trusted / required_fields
```

High exception rates change the design: the agent must handle or gracefully escalate the long tail, and eval sets must sample exceptions proportionally. Track discovery cycle time, prototype validation rate and stakeholder coverage — have you met every group that can veto adoption?

## 6. Deep mechanism: what experts actually manage
Embedded discovery replaces interview theatre with observed work. Shadow operators through real queues; catalogue exceptions and workarounds, because the exception path is where agents fail and where value hides. Audit data in situ: actual fields populated, label quality, access lead times, permission boundaries. Map incentives honestly — a workflow whose headcount is a manager's status symbol will resist automation regardless of ROI slides. Artefacts: workflow map with volumes/times/exceptions, data-readiness assessment, stakeholder/incentive map, and a ranked pain inventory with evidence quotes and counts. Discovery ends with a falsifiable hypothesis, not a requirements list.

Forward deployment converts product capability into customer outcomes inside real workflows, data and politics — then converts field evidence back into product. The dual mandate is the role: account outcome now, generalisable learning next, bespoke debt minimised always. Credibility comes from quantified baselines, honest no-build recommendations, eval-gated pilots and value attribution that survives customer finance. Titles vary; accountability split between outcome, build, roadmap and renewal is the thing to interrogate.

## 7. Formal model (KaTeX)
$$
\text{Opportunity}= \text{volume}\times\text{time/unit}\times\text{error cost}\times\text{automatable share}
$$

Size each workflow step; embedded discovery exists to replace assumed values in this equation with observed ones.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a bank asks for an agent to speed loan-document checks, estimating two days per file. Shadowing reveals touch time is only 35 minutes; the two days are queueing between three teams, and 30% of files bounce back for missing documents. The valuable intervention is not faster checking but an intake agent that validates completeness at submission and routes exceptions to the right team. Data inspection shows document types are mislabelled in 18% of historical files, so the prototype targets classification first. Two weeks of embedded discovery redirected the project from a marginal summariser to a cycle-time reduction worth modelling in the business case.

Access negotiation is part of discovery craft. Requesting to shadow users, inspect production data and interview sceptics can alarm sponsors who expected a requirements workshop. Frame each request by the decision it informs and the risk it retires, offer confidentiality handling for sensitive observations, and share early findings quickly so the customer sees value before the formal readout. Trust earned here compounds through the whole deployment.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical insurance ops immersion: assumed claims triage 12 min/unit; observed 19 min with 31% exception rate driven by missing documents. Data audit: 22% of claims lack structured cause codes; document store permissions block agent access to 40% of attachments pending approval. Incentive map: team leads measured on queue clearance, supportive; a middle layer measured on headcount, quietly resistant. Revised opportunity: document-chasing automation first (high volume, low politics), triage agent second after data fixes. Sequence changed entirely by being there.

## 9. Comparisons, trade-offs and failure modes
| Method | Reveals | Watch out for |
| --- | --- | --- |
| User shadowing | Real workflow, workarounds, exceptions | Hawthorne effect; sample across shifts |
| Process mapping | Handoffs, queues, rework loops | Documented process presented as real |
| Data inspection | Completeness, label quality, access | Demo datasets cleaner than production |
| Stakeholder interviews | Champions, blockers, incentives | Sponsor's view mistaken for consensus |
| Rapid prototype | Feasibility of hardest unknown | Polished demo hiding data problems |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Requirements-document discovery | **Requirements-document discovery:** building to the handbook process while real work happens elsewhere. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Sponsor-only access | **Sponsor-only access:** never meeting end users or blockers until rollout resistance appears. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Clean-data illusion | **Clean-data illusion:** prototyping on curated samples; production data quality then sinks the pilot. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Exception blindness | **Exception blindness:** designing for the standard path when 30% of cases leave it. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Discovery without end | **Discovery without end:** weeks of interviews, no prototype, no quantified problem, momentum lost. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Requirements-document discovery:** building to the handbook process while real work happens elsewhere.
- **Sponsor-only access:** never meeting end users or blockers until rollout resistance appears.
- **Clean-data illusion:** prototyping on curated samples; production data quality then sinks the pilot.
- **Exception blindness:** designing for the standard path when 30% of cases leave it.
- **Discovery without end:** weeks of interviews, no prototype, no quantified problem, momentum lost.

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
| observed vs assumed cycle time | Directly tied to workflow immersion and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| exception rate by workflow step | Directly tied to data reality and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| data access lead time | Directly tied to politics & incentives and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| stakeholder support/blocker map | Directly tied to workflow immersion and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| pain inventory with counts | Directly tied to data reality and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Enter a customer with fuzzy goals — first two weeks?** A: Stakeholder map and shadowing, real-process mapping with exception rates, data inspection, prototype on the riskiest unknown, then a quantified readout with scoped pilot proposal.

**Q: How do you find blockers?** A: Ask who loses budget, headcount or status if this works; meet them early, understand their legitimate concerns, and design roles for them in the new process.

**Q: What do you prototype first?** A: The hardest unknown — usually data quality, integration or user trust — on real cases, not a polished demo on clean data.

**Q: How do you know discovery is done?** A: Quantified pain, named users and owners, data readiness assessed, success metric agreed and prototype evidence on the key risk.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for embedded discovery and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Two processes exist: documented and real; deploy against the real one.
- Two-week sprint: stakeholders, shadowing, process map, data inspection, prototype, readout.
- Quantify touch time, queue time, exception rate, data readiness.
- Politics is data: map champions, blockers and budget owners early.
- Prototype the riskiest unknown on real cases.
- Split the bundle: Workflow immersion; Data reality; Politics & incentives — own and measure each separately.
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
