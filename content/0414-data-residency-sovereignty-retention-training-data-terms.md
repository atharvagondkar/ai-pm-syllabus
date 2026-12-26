---
title: Data residency, sovereignty, retention & training-data terms
group: Latest — Dec 2026 update
order: 414
---

# Data residency, sovereignty, retention & training-data terms

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Data residency is where data is physically stored and processed; sovereignty adds which jurisdiction's laws and government-access regimes apply; retention is how long data is kept; and training-data terms state whether customer inputs may be used to improve models. For AI products the relevant data is broader than a database: prompts, retrieved documents, outputs, embeddings, logs, traces, feedback and backups all carry customer content. Regulations such as GDPR in Europe and DPDP in India, plus sector rules in banking and health, turn these choices into contractual commitments that architecture must be able to honour region by region.

## 2. Intuition
Customers asking about residency are really asking three questions: who could compel access to our data, who inside your company and supply chain can see it, and can we make it disappear. A region pin on the primary database answers none of these if prompts are logged in another country, a sub-processor trains on them, or backups linger for a year after deletion. Think of every copy of the data as a separate promise. The PM's craft is enumerating the copies — inference, storage, logs, analytics, support tooling — and attaching a location, retention period and training-use answer to each.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Residency | Where data is stored and processed; region pinning, processing-versus-rest distinctions. | See failure table in section 9 |
| Sovereignty | Which jurisdiction's law can compel access; operator nationality and support-access paths matter. | See failure table in section 9 |
| Retention & training terms | How long prompts/outputs/logs persist; explicit no-training commitments and subprocessor lists. | See failure table in section 9 |

### 3.1 Residency
Where data is stored and processed; region pinning, processing-versus-rest distinctions. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Sovereignty
Which jurisdiction's law can compel access; operator nationality and support-access paths matter. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Retention & training terms
How long prompts/outputs/logs persist; explicit no-training commitments and subprocessor lists. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Data residency, sovereignty, retention &amp; training-data terms diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Residency</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Sovereignty</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Retention &amp; training</tspan><tspan x="485" dy="15">terms</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Map the data lifecycle before negotiating. For each data class (prompts, outputs, embeddings, traces, feedback, backups) record processing region, storage region, retention default, deletion mechanism, sub-processors involved and training-use status. Zero-retention or short-retention modes, regional inference endpoints, customer-managed encryption keys and private networking are the technical levers; data processing agreements, sub-processor lists with change notification, and region commitments are the contractual ones. Note that residency can raise cost: regional capacity is scarcer, some models launch later in smaller regions, and pinning prevents global load balancing.

```
copies_inventory = for each data class: {process_region, store_region, retention_days,
                                          training_use, sub_processors, deletion_proof}
residency_coverage = customer_data_classes_fully_pinned / total_data_classes
```

Embeddings deserve special attention: they are derived from customer content, can leak information, and are often stored in a separate vector service with its own region and retention. Track residency coverage, retention defaults by plan, DPA exception requests, and deletion completion time. Price strict residency and zero-retention as enterprise tiers when they constrain model choice or capacity.

## 6. Deep mechanism: what experts actually manage
Residency, sovereignty and retention are distinct promises customers conflate and vendors must separate. Residency: data at rest and in processing stays in named regions — check whether inference processing can spill to other regions under load or specific deployment types. Sovereignty: legal compulsion exposure depends on operator and support access, not only server geography; sovereign-cloud offerings address this at premium cost. Retention/training: prompts, outputs, embeddings, logs and backups each need retention periods, deletion mechanics, and explicit terms that customer data does not train shared models, with subprocessor transparency. Put these in contract language with technical enforcement, and test region pinning rather than trusting configuration screenshots.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Compliance surface}= \text{data classes}\times\text{regions}\times\text{processors}\times\text{retention tiers}
$$

Every combination needs an answer in security review; minimise combinations by architecture.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: an Indian insurer requires in-country processing under DPDP-aligned terms and zero retention of prompts. You check the stack: inference can pin to an India region, but trace logs default to a US region and the eval tool stores prompts for 90 days. Remediation means regional log storage, disabling prompt capture in traces, contractual zero-retention from the model provider, and deletion verification for embeddings. Suppose regional capacity raises inference cost 18% and the compliant model is one generation behind the global default, costing 3 points of eval accuracy. You present that trade explicitly, price the compliant tier 25% higher, and let the customer's risk owner choose with eyes open rather than discovering the gap in audit.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical EU bank deal: requires EU residency for processing and rest, 30-day log retention, no training on customer data, subprocessor list with notice period. Vendor architecture: region-pinned deployment, deployment type verified for in-region processing, log pipeline regionalised, contractual no-training clause aligned with cloud provider terms. One gap: support engineers outside EU could access traces — resolved with access approval workflow and customer-visible access logs. Deal closes after sovereignty questions answered precisely instead of with generic 'GDPR compliant' claims.

## 9. Comparisons, trade-offs and failure modes
| Dimension | Lax default | Enterprise commitment | Cost of commitment |
| --- | --- | --- | --- |
| Processing region | Global routing | Pinned region/country | Capacity scarcity, model lag |
| Retention | 30-90 days logs | Zero or customer-set retention | Harder debugging and eval |
| Training use | Opt-out buried in terms | Contractual never-train | Loses data flywheel |
| Sub-processors | Long, changing list | Named, change notification | Slower vendor swaps |
| Deletion | Best-effort | Timed, verified, incl. backups/embeddings | Engineering effort |
| Encryption | Provider keys | Customer-managed keys (CMEK/BYOK) | Key-management complexity |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Database-only residency | **Database-only residency:** primary store pinned while logs, traces and analytics export prompts abroad. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Embeddings amnesia | **Embeddings amnesia:** vector indexes treated as non-data despite deriving from sensitive documents. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Training-use ambiguity | **Training-use ambiguity:** marketing says 'we don't train on your data' while terms permit improvement use; align contract, settings and marketing. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Deletion theatre | **Deletion theatre:** records deleted from the app but retained in backups, warehouses and eval sets indefinitely. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Sovereignty confusion | **Sovereignty confusion:** assuming an in-country region defeats foreign government-access law applying to the provider; sovereignty is legal as well as geographic. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Database-only residency:** primary store pinned while logs, traces and analytics export prompts abroad.
- **Embeddings amnesia:** vector indexes treated as non-data despite deriving from sensitive documents.
- **Training-use ambiguity:** marketing says 'we don't train on your data' while terms permit improvement use; align contract, settings and marketing.
- **Deletion theatre:** records deleted from the app but retained in backups, warehouses and eval sets indefinitely.
- **Sovereignty confusion:** assuming an in-country region defeats foreign government-access law applying to the provider; sovereignty is legal as well as geographic.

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
| region pinning verification | Directly tied to residency and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| processing vs rest residency | Directly tied to sovereignty and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| retention by data class | Directly tied to retention & training terms and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| no-training contract coverage | Directly tied to residency and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| subprocessor change notice | Directly tied to sovereignty and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Customer requires in-country processing and zero retention — design and price it.** A: Inventory every data copy, pin inference/storage/logs, disable prompt capture, contract never-train and zero-retention with providers, verify deletion including embeddings, then price the capacity and model-choice cost as a tier.

**Q: Residency versus sovereignty?** A: Residency is geography; sovereignty adds jurisdiction, provider ownership and government-access exposure.

**Q: How do you debug with zero retention?** A: Customer-approved redacted traces, synthetic reproduction, and eval sets the customer controls; accept slower incident analysis as a priced trade.

**Q: What do you put in the DPA?** A: Regions per data class, retention defaults, sub-processor list with notice, training-use prohibition, deletion timelines and audit rights.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for data residency, sovereignty, retention & training-data terms and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Inventory copies: prompts, outputs, embeddings, traces, feedback, backups — each needs region, retention, training-use.
- Residency = geography; sovereignty = geography + jurisdiction + provider exposure.
- Levers: regional endpoints, zero-retention modes, CMEK, private networking, DPA terms.
- Strict residency costs capacity and model freshness; price it as a tier.
- Deletion must cover embeddings, logs and backups, with verification.
- Split the bundle: Residency; Sovereignty; Retention & training terms — own and measure each separately.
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
