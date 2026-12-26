---
title: Azure for AI PMs: Microsoft Foundry (formerly Azure AI Foundry) + Azure OpenAI in Foundry Models
group: Latest — Dec 2026 update
order: 409
---

# Azure for AI PMs: Microsoft Foundry (formerly Azure AI Foundry) + Azure OpenAI in Foundry Models

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Microsoft Foundry, formerly Azure AI Foundry, is Azure's unified platform for building and operating AI applications and agents: model deployments including Azure OpenAI models in Foundry Models, the Foundry Agent Service, evaluations, content-safety tooling, and governance through Azure RBAC, Azure Policy and Microsoft Entra ID. For a PM, Foundry is rarely evaluated on model quality alone. Its decisive advantage is fit with an existing Microsoft estate — Entra identity, Microsoft 365 data, Azure networking, procurement agreements — which can collapse security review and identity integration from months to configuration. The corresponding danger is that convenience quietly standardises the product on Azure-specific agent, eval and identity constructs.

## 2. Intuition
Picture a large enterprise that already trusts Microsoft with email, documents, identity and endpoint management. Selling that customer an agent on Foundry feels like adding a room to a house they own; selling a rival cloud feels like asking them to build a second house and a bridge. That is why Foundry wins deals where the model comparison is a tie. The PM's job is to exploit the estate advantage for speed while keeping the product's own logic — prompts, tools, eval sets, customer data — in formats that could move, so today's fast signature does not become tomorrow's ransom negotiation.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Microsoft Foundry | Formerly Azure AI Foundry (before that Azure AI Studio): unified platform/resource with projects. | See failure table in section 9 |
| Azure OpenAI in Foundry Models | OpenAI models sold/hosted by Azure within a broader multi-provider catalogue; upgrade path preserves endpoint/keys. | See failure table in section 9 |
| Agent Service & governance | Foundry Agent Service, evaluations, guardrails, unified RBAC/networking/policy under one resource provider. | See failure table in section 9 |

### 3.1 Microsoft Foundry
Formerly Azure AI Foundry (before that Azure AI Studio): unified platform/resource with projects. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Azure OpenAI in Foundry Models
OpenAI models sold/hosted by Azure within a broader multi-provider catalogue; upgrade path preserves endpoint/keys. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Agent Service & governance
Foundry Agent Service, evaluations, guardrails, unified RBAC/networking/policy under one resource provider. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Azure for AI PMs: Microsoft Foundry (formerly Azure AI Foundry) + Azure OpenAI in Foundry Models diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Microsoft Foundry</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Azure OpenAI in</tspan><tspan x="290" dy="15">Foundry Models</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Agent Service &amp;</tspan><tspan x="485" dy="15">governance</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Understand the resource model first. A Foundry resource/project organises model deployments, agents, evaluations and connections; Azure RBAC scopes who can deploy models, invoke agents or read traces, and Azure Policy can restrict regions, models or public network access across subscriptions. Entra ID supplies SSO, conditional access and managed identities, so an agent acts as a governed identity rather than a shared API key. Deployment choice matters commercially: standard on-demand deployments suit variable traffic, provisioned throughput units reserve capacity for predictable latency and volume, and regional versus global deployments trade data-residency strictness against availability and quota.

Quota is a product constraint, not an ops detail: tokens-per-minute limits are granted per model, region and subscription, so a launch plan needs quota requests ahead of demand. Model the capacity check explicitly:

```
required_TPM = peak_tasks_per_minute x avg_tokens_per_task x safety_factor (1.5-2)
headroom     = granted_quota_TPM - required_TPM   # must stay positive per region/model
```

Evaluation tooling, prompt management and tracing inside Foundry shorten the quality loop, but export eval datasets and results in open formats. Measure time-to-SSO-live, quota headroom at peak, eval pass rate, cost per successful task by deployment type, and the share of product logic stored only in Foundry-specific artefacts.

## 6. Deep mechanism: what experts actually manage
Per Microsoft Learn, Microsoft Foundry unifies agents, models and tools under a single management grouping with unified RBAC, networking and policies; previous concepts map as Azure AI Studio/Azure AI Foundry to Microsoft Foundry, hub+separate resources to a single Foundry resource with projects, and Azure OpenAI resources can upgrade to Foundry resources preserving endpoint, keys and state. Foundry Models catalogue spans Microsoft, OpenAI, Anthropic, Meta and others (Microsoft cites 10,000+ models). PM evaluation: Entra ID/identity estate, Azure networking and policy fit, model catalogue and regional deployment types (data residency of processing versus at rest), provisioned throughput economics, and classic-versus-new Foundry migration state. Verify current names, GA status and retirement schedules in Microsoft Learn.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Upgrade value}= \text{new capabilities} - \text{re-validation cost},\quad \text{endpoint/keys preserved per Microsoft}
$$

In-place upgrade lowers migration friction; budget still for security/eval re-validation.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a bank standardised on Microsoft 365 wants a document-review agent over SharePoint content. Entra ID groups already encode who may see which libraries, so the agent inherits permissions instead of rebuilding them — the single biggest schedule saving. You deploy an Azure OpenAI model in Foundry in the bank's home region, request quota for 3x pilot peak, and run evaluations on 400 labelled documents before any user sees output. Suppose provisioned throughput costs USD 18,000/month and handles 90,000 reviews, i.e. USD 0.20 of capacity per review before platform costs, while on-demand at the same volume would cost USD 26,000 with worse latency variance. Provisioned wins only above roughly 62% utilisation, so you start on-demand for the pilot and convert when two consecutive months clear that threshold.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical bank on Azure: Azure OpenAI resource upgraded in place to Foundry resource, endpoint unchanged, agent built in Foundry Agent Service, evaluations and guardrails enabled, Entra RBAC scoping per project. Procurement reuses existing Azure agreement and security approvals with a delta review. Model choice: Azure OpenAI flagship for reasoning tasks, smaller catalogue model for classification, both under one bill and policy plane. Watch item: model retirement schedule tracked quarterly so a pinned model version never surprises production.

## 9. Comparisons, trade-offs and failure modes
| Choice | Wins when | Costs / risks |
| --- | --- | --- |
| Foundry Agent Service | Fast enterprise launch, Entra-integrated identity | Azure-specific agent constructs |
| Self-hosted agents on Azure (AKS/Container Apps) | Portability, custom runtime | More platform engineering |
| Azure OpenAI in Foundry | Frontier models with Azure compliance wrapper | Quota, region availability, model retirement cycles |
| Open models in Foundry catalogue | Data control, fine-tuning, cost at volume | You own quality gaps vs frontier models |
| Provisioned throughput | Predictable volume, latency guarantees | Idle-capacity cost below break-even utilisation |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Quota surprise | **Quota surprise:** a signed enterprise launch blocked by tokens-per-minute limits in the required region. Request quota during the pilot, not after signature. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Identity shortcut | **Identity shortcut:** running agents under a broad service account because Entra group mapping is tedious; this destroys per-user permissioning and audit quality. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Model retirement blindness | **Model retirement blindness:** Azure OpenAI model versions retire on schedules; pin versions, monitor deprecation notices and budget re-evaluation time. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Estate overreach | **Estate overreach:** assuming Microsoft 365 presence means data is clean; SharePoint permission sprawl and stale documents poison retrieval regardless of platform. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Portability debt | **Portability debt:** prompts, evals and agent definitions trapped in portal-only configuration with no export or infrastructure-as-code. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Quota surprise:** a signed enterprise launch blocked by tokens-per-minute limits in the required region. Request quota during the pilot, not after signature.
- **Identity shortcut:** running agents under a broad service account because Entra group mapping is tedious; this destroys per-user permissioning and audit quality.
- **Model retirement blindness:** Azure OpenAI model versions retire on schedules; pin versions, monitor deprecation notices and budget re-evaluation time.
- **Estate overreach:** assuming Microsoft 365 presence means data is clean; SharePoint permission sprawl and stale documents poison retrieval regardless of platform.
- **Portability debt:** prompts, evals and agent definitions trapped in portal-only configuration with no export or infrastructure-as-code.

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
| upgrade/migration effort | Directly tied to microsoft foundry and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| model retirement horizon | Directly tied to azure openai in foundry models and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| RBAC/policy coverage | Directly tied to agent service & governance and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| deployment-type residency fit | Directly tied to microsoft foundry and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost per task by model | Directly tied to azure openai in foundry models and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: How do you sell into a Microsoft-standardised enterprise without surrendering portability?** A: Use Entra ID, RBAC and Policy for speed, but keep prompts, tools (via open protocols), eval sets and data in exportable formats, and rehearse an exit on paper with costs.

**Q: Standard versus provisioned deployment?** A: Compute break-even utilisation from the price ratio, start on-demand while demand is uncertain, convert when sustained utilisation clears the threshold with headroom for peaks.

**Q: What breaks first at scale?** A: Quota and regional capacity, then retrieval permissioning, then eval coverage as document types diversify.

**Q: Which governance controls do you demo to a CISO?** A: Entra conditional access, managed identity per agent, RBAC separation of deploy versus invoke, Policy region locks, audit logs to their SIEM, and content-safety filters with measured false-positive rates.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for azure for ai pms and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Foundry = models (incl. Azure OpenAI) + Agent Service + evals + governance (RBAC, Policy, Entra ID).
- Estate fit is the moat: identity and Microsoft 365 data already governed.
- Quota is per model/region/subscription; request early, track headroom.
- Provisioned throughput wins only above break-even utilisation; compute it.
- Keep prompts, tools, evals and data exportable to preserve negotiating power.
- Split the bundle: Microsoft Foundry; Azure OpenAI in Foundry Models; Agent Service & governance — own and measure each separately.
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
