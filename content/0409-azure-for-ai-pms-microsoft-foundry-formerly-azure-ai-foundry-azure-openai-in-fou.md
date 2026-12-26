---
title: Azure for AI PMs: Microsoft Foundry (formerly Azure AI Foundry) + Azure OpenAI in Foundry Models
group: Latest — Dec 2026 update
order: 409
---
# Azure for AI PMs: Microsoft Foundry (formerly Azure AI Foundry) + Azure OpenAI in Foundry Models

## Definition

Microsoft Foundry, formerly Azure AI Foundry, is Azure's unified platform for building and operating AI applications and agents: model deployments including Azure OpenAI models in Foundry Models, the Foundry Agent Service, evaluations, content-safety tooling, and governance through Azure RBAC, Azure Policy and Microsoft Entra ID. For a PM, Foundry is rarely evaluated on model quality alone. Its decisive advantage is fit with an existing Microsoft estate — Entra identity, Microsoft 365 data, Azure networking, procurement agreements — which can collapse security review and identity integration from months to configuration. The corresponding danger is that convenience quietly standardises the product on Azure-specific agent, eval and identity constructs.

## Intuition

Picture a large enterprise that already trusts Microsoft with email, documents, identity and endpoint management. Selling that customer an agent on Foundry feels like adding a room to a house they own; selling a rival cloud feels like asking them to build a second house and a bridge. That is why Foundry wins deals where the model comparison is a tie. The PM's job is to exploit the estate advantage for speed while keeping the product's own logic — prompts, tools, eval sets, customer data — in formats that could move, so today's fast signature does not become tomorrow's ransom negotiation.

## Diagram

```text
Microsoft Foundry (formerly Azure AI Foundry)
  Foundry Models (incl. Azure OpenAI) + Agent Service + evals
  governance: Entra ID, Azure RBAC/Policy, M365 estate fit
```

Primary source: Microsoft Foundry (Azure AI Studio -> Azure AI Foundry -> Microsoft Foundry), https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry

## How it works / Formal theory

Understand the resource model first. A Foundry resource/project organises model deployments, agents, evaluations and connections; Azure RBAC scopes who can deploy models, invoke agents or read traces, and Azure Policy can restrict regions, models or public network access across subscriptions. Entra ID supplies SSO, conditional access and managed identities, so an agent acts as a governed identity rather than a shared API key. Deployment choice matters commercially: standard on-demand deployments suit variable traffic, provisioned throughput units reserve capacity for predictable latency and volume, and regional versus global deployments trade data-residency strictness against availability and quota.

Quota is a product constraint, not an ops detail: tokens-per-minute limits are granted per model, region and subscription, so a launch plan needs quota requests ahead of demand. Model the capacity check explicitly:

```
required_TPM = peak_tasks_per_minute x avg_tokens_per_task x safety_factor (1.5-2)
headroom     = granted_quota_TPM - required_TPM   # must stay positive per region/model
```

Evaluation tooling, prompt management and tracing inside Foundry shorten the quality loop, but export eval datasets and results in open formats. Measure time-to-SSO-live, quota headroom at peak, eval pass rate, cost per successful task by deployment type, and the share of product logic stored only in Foundry-specific artefacts.

## Worked example (hypothetical)

Hypothetical: a bank standardised on Microsoft 365 wants a document-review agent over SharePoint content. Entra ID groups already encode who may see which libraries, so the agent inherits permissions instead of rebuilding them — the single biggest schedule saving. You deploy an Azure OpenAI model in Foundry in the bank's home region, request quota for 3x pilot peak, and run evaluations on 400 labelled documents before any user sees output. Suppose provisioned throughput costs $18,000/month and handles 90,000 reviews, i.e. $0.20 of capacity per review before platform costs, while on-demand at the same volume would cost $26,000 with worse latency variance. Provisioned wins only above roughly 62% utilisation, so you start on-demand for the pilot and convert when two consecutive months clear that threshold.

## Comparisons & trade-offs

| Choice | Wins when | Costs / risks |
| --- | --- | --- |
| Foundry Agent Service | Fast enterprise launch, Entra-integrated identity | Azure-specific agent constructs |
| Self-hosted agents on Azure (AKS/Container Apps) | Portability, custom runtime | More platform engineering |
| Azure OpenAI in Foundry | Frontier models with Azure compliance wrapper | Quota, region availability, model retirement cycles |
| Open models in Foundry catalogue | Data control, fine-tuning, cost at volume | You own quality gaps vs frontier models |
| Provisioned throughput | Predictable volume, latency guarantees | Idle-capacity cost below break-even utilisation |

## Failure modes & traps

- **Quota surprise:** a signed enterprise launch blocked by tokens-per-minute limits in the required region. Request quota during the pilot, not after signature.
- **Identity shortcut:** running agents under a broad service account because Entra group mapping is tedious; this destroys per-user permissioning and audit quality.
- **Model retirement blindness:** Azure OpenAI model versions retire on schedules; pin versions, monitor deprecation notices and budget re-evaluation time.
- **Estate overreach:** assuming Microsoft 365 presence means data is clean; SharePoint permission sprawl and stale documents poison retrieval regardless of platform.
- **Portability debt:** prompts, evals and agent definitions trapped in portal-only configuration with no export or infrastructure-as-code.

## Interview follow-ups

**Q: How do you sell into a Microsoft-standardised enterprise without surrendering portability?** A: Use Entra ID, RBAC and Policy for speed, but keep prompts, tools (via open protocols), eval sets and data in exportable formats, and rehearse an exit on paper with costs.

**Q: Standard versus provisioned deployment?** A: Compute break-even utilisation from the price ratio, start on-demand while demand is uncertain, convert when sustained utilisation clears the threshold with headroom for peaks.

**Q: What breaks first at scale?** A: Quota and regional capacity, then retrieval permissioning, then eval coverage as document types diversify.

**Q: Which governance controls do you demo to a CISO?** A: Entra conditional access, managed identity per agent, RBAC separation of deploy versus invoke, Policy region locks, audit logs to their SIEM, and content-safety filters with measured false-positive rates.

## Cheat sheet

- Foundry = models (incl. Azure OpenAI) + Agent Service + evals + governance (RBAC, Policy, Entra ID).
- Estate fit is the moat: identity and Microsoft 365 data already governed.
- Quota is per model/region/subscription; request early, track headroom.
- Provisioned throughput wins only above break-even utilisation; compute it.
- Keep prompts, tools, evals and data exportable to preserve negotiating power.
