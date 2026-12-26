---
title: Model catalogue, data gravity & lock-in negotiation across clouds
group: Latest — Dec 2026 update
order: 410
---

# Model catalogue, data gravity & lock-in negotiation across clouds

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Data gravity is the tendency of applications and AI workloads to cluster where large datasets already live, because moving data is slow, expensive and risky. A model catalogue is the set of models a cloud makes available under its commercial and compliance wrapper. Lock-in is the total cost — technical, contractual and organisational — of leaving. For an AI PM these three combine into one negotiation: the cloud whose catalogue contains the model you want, sitting next to the data you cannot move, will try to convert that advantage into proprietary agent services, committed spend and egress fees that raise your future switching cost.

## 2. Intuition
Imagine data as a heavy object bending the space around it: every new service you place nearby — vector indexes, agent memory, eval history, fine-tunes — adds mass and makes escape harder. Early choices feel free because the managed service is genuinely convenient. The bill arrives at renewal, when the vendor knows your migration would take two quarters and prices accordingly. The PM skill is not avoiding gravity; often the data really should stay put. It is deciding consciously which layers may become proprietary and which must remain portable, before convenience decides for you.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Model catalogue | Breadth, version pinning, regional availability, retirement policy per cloud. | See failure table in section 9 |
| Data gravity | Data location, egress cost and latency pull compute toward the data's cloud. | See failure table in section 9 |
| Lock-in negotiation | Portability clauses, export formats, price protections, termination assistance — negotiated before dependence. | See failure table in section 9 |

### 3.1 Model catalogue
Breadth, version pinning, regional availability, retirement policy per cloud. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Data gravity
Data location, egress cost and latency pull compute toward the data's cloud. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Lock-in negotiation
Portability clauses, export formats, price protections, termination assistance — negotiated before dependence. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Model catalogue, data gravity &amp; lock-in negotiation across clouds diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Model catalogue</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Data gravity</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Lock-in negotiation</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Run a lock-in audit per layer: models, prompts, retrieval indexes, agent runtime, memory/state, eval datasets, observability traces, identity and billing commitments. Score each layer for portability (open format or protocol?), rebuild cost in engineer-weeks, and data volume to move. Portable layers use open protocols such as MCP for tools and A2A for agent-to-agent communication, standard containers, and exportable data formats. Proprietary layers are acceptable when they buy measurable speed or quality — but price that trade:

```
switching_cost = rebuild_engineer_weeks x loaded_cost
               + data_egress_GB x egress_rate
               + dual_run_months x monthly_spend
               + revalidation_cost (evals, security review, customer approvals)
lock_in_ratio  = switching_cost / annual_platform_spend
```

A ratio above roughly 0.5 means the vendor can raise prices materially before leaving is rational. Negotiation levers follow from the audit: price-protection caps on renewal, model-substitution rights when a model is deprecated, egress-fee waivers on exit, data-export formats and timelines written into the contract, termination assistance, and committed-spend flexibility across services rather than a single proprietary SKU. Keep a credible alternative warm — even a small workload elsewhere changes renewal dynamics.

## 6. Deep mechanism: what experts actually manage
Lock-in accumulates through model-specific tuning, proprietary memory/tool formats, data egress pricing, identity integration and team skills. Negotiation leverage is highest before migration and at renewal; convert it into contractual portability: data/trace/memory export in open formats, egress fee caps or waivers on exit, model version availability commitments, price-change notice periods, and termination assistance. Architecturally, keep agent code framework-portable, tools behind standard protocols (MCP), prompts/evals in your own repo, and a tested exit path for at least the critical workload. Catalogue breadth matters less than the two or three models you will actually run, their regional availability where your customers are, and retirement notice periods.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Switching cost}= \text{re-platforming}+\text{re-validation}+\text{egress}+\text{retraining}+\text{downtime risk}
$$

Estimate switching cost annually; if it grows faster than value received, renegotiate or re-architect.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: your product runs on one cloud with USD 1.2M annual spend. The audit finds prompts and tools portable, but agent memory and eval history are proprietary, and 40 TB of customer documents would incur egress fees. Rebuild is estimated at 14 engineer-weeks (USD 70,000 loaded), egress at USD 0.05/GB is about USD 2,000, dual-running for three months costs USD 300,000, and customer revalidation adds USD 80,000. Switching cost is roughly USD 452,000, a lock-in ratio near 0.38 — meaningful but not captive. You use that number to negotiate a 3% annual price cap, egress waiver on termination, and quarterly export of memory and eval data in open formats, reducing future switching cost before signing a larger commitment.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: vendor quotes 18% discount for 3-year commit. Exit-cost audit finds proprietary memory format (export untested), egress at list price would cost USD 84,000, and eval suites stored only in vendor UI. Negotiated instead: 12% discount, export formats and egress cap on exit, eval/prompt assets in customer repo, annual termination right. The 6-point discount difference bought an exit worth multiples if strategy changes. Procurement scored the deal on risk-adjusted cost, not headline discount.

## 9. Comparisons, trade-offs and failure modes
| Layer | Portable pattern | Proprietary pattern | PM stance |
| --- | --- | --- | --- |
| Models | Multi-model routing, abstraction | Single frontier model, deep feature use | Hedge if quality parity is close |
| Tools | MCP servers you own | Vendor-only tool registry | Own the tool contracts |
| Memory/state | Exportable store, TTLs | Managed memory, no export | Demand export or avoid |
| Evals | Datasets in your repo | Portal-only eval history | Always own the golden set |
| Runtime | Containers, standard orchestration | Managed agent runtime | Accept for speed, price the exit |
| Commercials | Flexible commit, price caps | SKU-locked commit, auto-renew uplift | Negotiate before signature |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Catalogue chasing | **Catalogue chasing:** re-platforming for each new model release; capability gaps usually close within quarters, migration costs do not refund. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Egress blindness | **Egress blindness:** discovering data-exit fees only when leaving; model egress in the audit, including backups, logs and indexes. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Fine-tune captivity | **Fine-tune captivity:** a fine-tuned model that cannot be exported is a hostage; check weights and adapter export rights before training. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Commitment mismatch | **Commitment mismatch:** committed spend locked to a service the roadmap may abandon; prefer portfolio-level commits. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Paper portability | **Paper portability:** an abstraction layer never tested by actually running elsewhere; rehearse a small exit annually. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Catalogue chasing:** re-platforming for each new model release; capability gaps usually close within quarters, migration costs do not refund.
- **Egress blindness:** discovering data-exit fees only when leaving; model egress in the audit, including backups, logs and indexes.
- **Fine-tune captivity:** a fine-tuned model that cannot be exported is a hostage; check weights and adapter export rights before training.
- **Commitment mismatch:** committed spend locked to a service the roadmap may abandon; prefer portfolio-level commits.
- **Paper portability:** an abstraction layer never tested by actually running elsewhere; rehearse a small exit annually.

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
| exit cost estimate | Directly tied to model catalogue and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| export test results | Directly tied to data gravity and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| egress exposure | Directly tied to lock-in negotiation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| model retirement notice | Directly tied to model catalogue and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| contract portability clauses | Directly tied to data gravity and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: How do you negotiate a platform deal that keeps a credible exit?** A: Audit switching cost per layer, keep tools/evals/data portable, contract price caps, egress waivers, export formats and termination assistance, and keep a minor workload on an alternative.

**Q: When is lock-in acceptable?** A: When the proprietary layer buys quantified speed, quality or compliance that exceeds the expected renewal premium implied by the lock-in ratio.

**Q: Data lives on cloud A, best model is on cloud B — what do you do?** A: Compare moving data, calling across clouds (latency, egress, residency), and waiting for catalogue parity; usually keep data put and route only non-sensitive tasks out.

**Q: What metric do you report to leadership?** A: Lock-in ratio and percentage of stack layers with tested export, reviewed at each renewal.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for model catalogue, data gravity & lock-in negotiation across clouds and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Data gravity: workloads cluster where data lives; every nearby managed service adds switching mass.
- Audit per layer: portability, rebuild weeks, data volume, revalidation cost.
- lock_in_ratio = switching_cost / annual_spend; above ~0.5, vendor pricing power is high.
- Own tools (MCP), eval golden sets and data exports; rent runtime convenience consciously.
- Contract levers: price caps, egress waivers, model-substitution rights, export timelines.
- Split the bundle: Model catalogue; Data gravity; Lock-in negotiation — own and measure each separately.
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
