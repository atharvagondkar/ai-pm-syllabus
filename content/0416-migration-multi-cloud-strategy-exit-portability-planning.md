---
title: Migration, multi-cloud strategy & exit/portability planning
group: Latest — Dec 2026 update
order: 416
---

# Migration, multi-cloud strategy & exit/portability planning

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Migration is moving workloads, data and users between platforms; multi-cloud strategy is deliberately running on more than one cloud; exit and portability planning is ensuring you can leave a provider within acceptable cost and time. For AI products the moving parts include model endpoints, prompts, retrieval indexes, agent state, eval datasets, identity integration and customer approvals — several of which are harder to move than compute. The PM question is never 'cloud A or B forever' but how much optionality to buy, at what ongoing complexity tax, and how a transition would actually sequence without breaking customers.

## 2. Intuition
Multi-cloud is insurance: valuable when the house burns down, wasteful if premiums exceed plausible losses. Running everything everywhere doubles identity, networking, observability and on-call expertise, and usually means using the lowest common denominator of each platform. The cheaper insurance is portability — containers, open protocols, exportable data, infrastructure as code — plus a rehearsed exit for the layers that matter. Negotiation leverage follows the same logic: a credible, costed exit plan changes renewal conversations even if you never execute it.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Migration planning | Workload inventory, dependency mapping, dual-run and cutover with rollback. | See failure table in section 9 |
| Multi-cloud strategy | Deliberate placement by workload versus accidental sprawl; abstraction layers and their tax. | See failure table in section 9 |
| Exit/portability | Tested export, contractual rights, and rehearsed departure — insurance priced into architecture. | See failure table in section 9 |

### 3.1 Migration planning
Workload inventory, dependency mapping, dual-run and cutover with rollback. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Multi-cloud strategy
Deliberate placement by workload versus accidental sprawl; abstraction layers and their tax. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Exit/portability
Tested export, contractual rights, and rehearsed departure — insurance priced into architecture. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Migration, multi-cloud strategy &amp; exit/portability planning diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Migration planning</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Multi-cloud strategy</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Exit/portability</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Sequence migration by dependency and risk. Identity and networking first, because everything authenticates through them; data next, because gravity and egress dominate timelines; models and agents after, with eval gates comparing old and new behaviour on the same golden set; customer-facing cutover last, cohort by cohort, with dual-running and rollback. Abstraction layers — model gateways, MCP tool contracts, standard containers — reduce switching cost but add latency, feature lag and their own maintenance; adopt them where the layer is commodity, skip them where proprietary capability is the product's edge.

```
migration_cost = rebuild + data_transfer_egress + dual_run_spend
               + revalidation (evals, security review, customer approvals)
               + productivity_dip_during_transition
optionality_value = probability_of_forced_move x cost_without_portability
                    + renewal_price_concessions_attributable_to_credible_exit
```

Rehearse exit annually on a small workload: restore data exports, redeploy from infrastructure as code, rerun evals, and time it. Track migration cost and duration estimates, dual-run cost, portability test results and percentage of services deployable from code without portal steps.

## 6. Deep mechanism: what experts actually manage
Migration and multi-cloud decisions should be driven by workload economics and risk, not symmetry. Inventory workloads by data gravity, latency, compliance and coupling; migrate in waves with dual-run validation of quality/cost parity; keep rollback until parity is proven. Multi-cloud abstraction layers (portable agent code, standard protocols, infrastructure as code) buy negotiating leverage and resilience at a tax: lowest-common-denominator features and duplicated operations. Exit planning is the discipline that makes all of it credible — documented export formats, tested restores elsewhere, contract terms secured while leverage exists. An untested exit plan is a hope with a heading.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Migration ROI}= \frac{\text{annual saving}+\text{risk reduction value}}{\text{migration cost}+\text{dual-run cost}}
$$

Include dual-run and re-validation costs; migrations justified on licence savings alone often disappoint.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a provider announces a 25% price rise and deprecates the model your agent depends on. Your exit plan, rehearsed the previous year, shows prompts and tools portable, embeddings exportable, but agent memory proprietary. You dual-run for six weeks: new cloud serves shadow traffic, eval pass rate must match within 2 points on the golden set before cohort cutover. Suppose migration costs USD 180,000 including dual-running on USD 90,000/month spend, versus USD 540,000 extra annual cost from the price rise. The plan pays for itself, and merely presenting the costed timeline in negotiation wins a partial concession even before cutover begins.

Customer communication is part of the migration design, not an afterthought. Enterprise customers need notice periods, data-processing addenda updates when sub-processors change, and evidence that eval parity was demonstrated rather than asserted. Contracts signed before the move may name regions or providers explicitly, so legal review belongs in the sequence alongside identity and data. A migration that is technically clean but contractually surprising still damages trust and can trigger termination rights.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: inference workload migrated between clouds for GPU availability. Dual-run 6 weeks cost USD 38,000; quality parity within 0.5 points, latency improved 12%, unit cost down 17% at current pricing. Exit rehearsal: restore agent stack from exports into a third environment in 3 days, gaps found in memory export and secrets handling, fixed and re-tested. The rehearsal cost USD 9,000 and converted portability from slideware into evidence usable in enterprise negotiations.

## 9. Comparisons, trade-offs and failure modes
| Strategy | Wins when | Complexity tax |
| --- | --- | --- |
| Single cloud, portable layers | Most products; speed with optionality | Low-medium: abstraction upkeep |
| Active-active multi-cloud | Regulation, resilience, customer mandates | High: duplicated platform, lowest-common-denominator |
| Primary + warm standby | Disaster recovery, negotiation leverage | Medium: sync and rehearsal |
| Cloud-agnostic self-hosting | Sovereignty, air-gapped segments | High: you operate everything |
| Proprietary deep adoption | Capability edge, fastest launch | Low now, high exit cost later |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Abstraction theatre | **Abstraction theatre:** a gateway layer that leaks provider specifics everywhere, giving neither portability nor full proprietary power. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Forgetting revalidation | **Forgetting revalidation:** technical migration done, but customer security approvals and eval sign-off take longer than the move. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Egress underestimation | **Egress underestimation:** data, backups, logs and indexes leaving at per-GB rates, plus transfer time at real bandwidth. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Dual-run drift | **Dual-run drift:** two systems diverging in data and behaviour during a long transition with no reconciliation plan. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Unrehearsed exit | **Unrehearsed exit:** a plan document nobody has executed; the first real attempt discovers missing exports under deadline pressure. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Abstraction theatre:** a gateway layer that leaks provider specifics everywhere, giving neither portability nor full proprietary power.
- **Forgetting revalidation:** technical migration done, but customer security approvals and eval sign-off take longer than the move.
- **Egress underestimation:** data, backups, logs and indexes leaving at per-GB rates, plus transfer time at real bandwidth.
- **Dual-run drift:** two systems diverging in data and behaviour during a long transition with no reconciliation plan.
- **Unrehearsed exit:** a plan document nobody has executed; the first real attempt discovers missing exports under deadline pressure.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Customer estate on one cloud | Default to that cloud unless eval/regulatory gap is decisive | Fighting identity/networking gravity |
| Vendor discount for long commit | Price exit cost and portability clauses into the deal | Discount bought with dependence |
| Regional/regulatory constraint | Verify processing residency and support-access paths | Residency claim failing legal review |
| Platform rebrand/GA change | Re-verify names, scope and pricing in primary docs; update artefacts | Questionnaires answered with stale facts |

## 11. Code / artefact

```python
# Score platforms on estate-first criteria; weights agreed before demos
CRITERIA = ["estate_fit", "identity_governance", "model_eval_on_own_tasks",
            "agent_runtime", "data_residency", "unit_cost", "exit_portability"]

def score_platforms(candidates, weights):
    assert abs(sum(weights.values()) - 1.0) < 1e-9
    ranking = []
    for name, scores in candidates.items():
        total = sum(weights[c] * scores[c] for c in CRITERIA)
        ranking.append((name, round(total, 3), scores))
    return sorted(ranking, key=lambda x: -x[1])

# Re-run at renewal or after major platform changes; archive dated evidence.
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| migration parity (quality/cost/latency) | Directly tied to migration planning and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| dual-run duration/cost | Directly tied to multi-cloud strategy and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| exit rehearsal time | Directly tied to exit/portability and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| portability gaps open | Directly tied to migration planning and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| abstraction-layer tax estimate | Directly tied to multi-cloud strategy and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Plan exit from a hyperscaler without breaking customers.** A: Inventory layers and switching costs, sequence identity, data, models, then cohort cutover with dual-running, eval parity gates and rollback; include customer revalidation time and egress.

**Q: Multi-cloud — yes or no?** A: Only where regulation, resilience or customer mandates pay the complexity tax; otherwise single cloud with portable layers and a rehearsed exit.

**Q: Where do abstraction layers pay?** A: Commodity layers such as model routing and tool contracts; not where proprietary capability is the differentiation.

**Q: How do you prove portability?** A: Annual exit rehearsal on a real workload: restore exports, redeploy from code, rerun evals, publish time and cost.

**Q: How do you compare hyperscaler AI platforms?** A: Estate/identity fit, model evals on own tasks, agent runtime maturity, residency, fully loaded unit cost and exit — weighted before demos, evidenced from primary docs.

**Q: What is your lock-in mitigation?** A: Portable agent code, standard protocols, owned prompts/evals, export-tested data/memory/traces, contractual egress/portability terms, rehearsed exit.

**Q: When is multi-cloud worth its tax?** A: When customer estate, regulation or capacity risk demands it and revenue covers duplicated operations; otherwise deliberate single-cloud with exit plan.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Provisioned throughput at 60% of on-demand price; expected utilisation 45%. Buy?

**Solution.** No: break-even utilisation is 60%. At 45% provisioned costs more per unit than on-demand.

**Problem 2.** Discount 20% for 3-year commit; exit cost estimated USD 150,000; annual spend USD 400,000. Evaluate.

**Solution.** Headline saving USD 240,000 over term versus exit exposure and lost flexibility. Negotiate portability/termination terms; risk-adjust before signing.

**Problem 3.** Security review asks where inference processing occurs. Answer standard?

**Solution.** Named regions for processing and rest, deployment type, subprocessor list, support-access controls and retention — evidenced, dated, from primary docs.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for migration, multi-cloud strategy & exit/portability planning and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Buy optionality, not duplication: portable layers plus rehearsed exit beats active-active for most.
- Migration sequence: identity/network, data, models/agents with eval parity, cohort cutover.
- migration_cost includes egress, dual-run, revalidation and productivity dip.
- Abstraction where commodity; proprietary where it is the edge.
- Rehearse exit annually; an untested plan is a hypothesis.
- Split the bundle: Migration planning; Multi-cloud strategy; Exit/portability — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- AWS, Amazon Bedrock AgentCore overview — https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html (primary; verify current services, GA status and pricing).
- Google Cloud, Google Cloud Next 2026 wrap-up — https://cloud.google.com/blog/topics/google-cloud-next/google-cloud-next-2026-wrap-up (primary; Gemini Enterprise Agent Platform as evolution of Vertex AI, ADK).
- Microsoft Learn, What is Microsoft Foundry? — https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry (primary; Foundry resource model, Azure OpenAI upgrade path, model catalogue).
- Regulatory/certification primary sources at use time: SOC 2 / ISO 27001 scope statements, HIPAA, GDPR and India DPDP texts, and each cloud's trust centre.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
