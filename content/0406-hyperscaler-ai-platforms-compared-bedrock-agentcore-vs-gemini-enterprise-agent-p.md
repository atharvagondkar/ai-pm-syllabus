---
title: Hyperscaler AI platforms compared: Bedrock/AgentCore vs Gemini Enterprise Agent Platform vs Microsoft Foundry
group: Latest — Dec 2026 update
order: 406
---
# Hyperscaler AI platforms compared: Bedrock/AgentCore vs Gemini Enterprise Agent Platform vs Microsoft Foundry

> L13. Cloud deployment for AI PMs: AWS vs Google Cloud vs Azure (2026)

## Definition
The three hyperscaler AI platforms — AWS Amazon Bedrock with Bedrock AgentCore, Google Cloud's Gemini Enterprise Agent Platform (the evolution of Vertex AI), and Microsoft Foundry (formerly Azure AI Foundry) with Azure OpenAI — are the shortlist enterprise customers force on AI vendors and internal platform teams. Comparison dimensions: model catalogue, agent runtime, identity and governance, data gravity, pricing shape, and lock-in. Names and packaging change frequently; the durable PM skill is evaluating the dimensions, not memorising this quarter's labels.

## Intuition
Choosing a hyperscaler AI platform is choosing a landlord for your agents: rent structure, house rules, neighbourhood (where your data already lives), and how hard moving out would be. The apartment tour features matter less than the lease.

## Diagram

```text
AWS: Bedrock + AgentCore | Google: Gemini Enterprise Agent
Platform (ex-Vertex AI)    | Microsoft: Foundry (ex-Azure AI Foundry)
  compare: models, runtime, identity, data gravity, pricing, lock-in
```

Primary source: AWS, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html ; Google Cloud, https://cloud.google.com/blog/topics/google-cloud-next/next26-day-1-recap ; Microsoft, https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry

## How it works / Formal theory
Evaluate in a fixed order. Data gravity first: where enterprise data already resides (S3, BigQuery, Microsoft 365/SharePoint) usually decides the shortlist before model quality is discussed, because moving data has cost, latency, and compliance consequences. Model catalogue: first-party models (Amazon Nova/Titan class, Google Gemini, Microsoft/OpenAI models on Azure), third-party models (Anthropic Claude on Bedrock and Foundry, open-weight models), regional availability, and version-pinning policies. Agent runtime: managed hosting for agents with session isolation, memory, tool gateway, identity integration with corporate IdPs, and protocol support (MCP/A2A) — AgentCore on AWS, the agent platform services on Google Cloud, Foundry agent services on Azure. Governance: IAM integration, VPC/private networking, audit logging, content controls, data-residency and no-training commitments, compliance certifications. Pricing shape: per-token model pricing, runtime consumption (per session/vCPU-hour), provisioned throughput options, and the egress and ancillary-service costs that surprise. Lock-in: proprietary agent APIs, memory formats, and evaluation tooling versus portable layers (OpenTelemetry traces, standard protocols, own orchestration). Scoring method: weighted matrix from customer requirements, proof-of-concept on the customer's actual workload with eval gates, and total cost per successful task including platform fees — not token price alone. Enterprise reality: many customers mandate their incumbent cloud, so vendor PMs often need multi-cloud deployment stories rather than a single winner.

## Worked example
Hypothetical: a bank standardised on AWS with data in S3 and strict VPC requirements evaluates agent platforms for a document-processing agent. Bedrock/AgentCore wins on data gravity, IAM integration, and private networking, despite a rival's model scoring 2 points higher on the eval set — the quality gap is closable by model choice within Bedrock's catalogue, while data movement is not closable at acceptable risk. A second customer, a Microsoft 365-heavy insurer, reaches the mirror-image conclusion for Foundry because document access and identity live there. The platform decision followed data and identity in both cases; model quality was a tiebreaker, not the driver.

## Comparisons & trade-offs
| Dimension | AWS Bedrock + AgentCore | Google Gemini Enterprise Agent Platform | Microsoft Foundry |
|---|---|---|---|
| Model catalogue | First-party + Anthropic + open models | Gemini family + third-party/open | Azure OpenAI + Anthropic + open models |
| Agent runtime | AgentCore Runtime/Identity/Memory/Gateway | Managed agent platform services | Foundry agent services |
| Data gravity | S3, AWS data estate | BigQuery, Google Workspace/data estate | Microsoft 365, Azure data estate |
| Identity/governance | IAM, VPC, AWS compliance | Google IAM, VPC-SC class controls | Entra ID, Azure policy/compliance |
| Lock-in watch | AgentCore APIs/memory formats | Platform agent APIs | Foundry APIs, OpenAI model dependence |
| Typical forcing factor | Incumbent AWS estate | Data/AI-first Google estate | Microsoft enterprise estate |

## Failure modes & traps
- **Model-quality-only selection:** ignoring data gravity, identity, and residency that actually decide enterprise deals.
- **Token-price comparison:** platform runtime, egress, and ancillary fees omitted from cost per successful task.
- **Name-chasing:** platform rebrands (Vertex AI, Azure AI Foundry) treated as capability changes; evaluate dimensions.
- **Lock-in blindness:** proprietary memory/agent APIs adopted without export or portability plan.
- **Single-cloud assumption:** enterprise customers mandate incumbents; multi-cloud story may be the product requirement.

Proof-of-concept discipline separates platform evaluation from slideware: run the same golden eval set, the same agent workload, and the same failure injections on each candidate, inside realistic network and identity constraints, and measure quality, latency percentiles, and cost per successful task. Include the unglamorous tests — audit log completeness, deletion requests, region failover, support escalation paths — because enterprise deals die on those, not on benchmark deltas. Document the decision with the weights used, so when packaging or pricing changes, the team can re-score rather than re-argue from memory.

## Interview follow-ups
**Q: How do you compare the three platforms?** A: Weighted matrix: data gravity, model catalogue, agent runtime, identity/governance, residency/compliance, total cost per successful task, lock-in — validated by proof-of-concept on the real workload.
**Q: What usually decides?** A: Incumbent cloud, data location, and identity estate; model quality is often a tiebreaker within catalogue choices.
**Q: How do you limit lock-in?** A: Standard protocols (MCP/A2A), OpenTelemetry traces, portable orchestration, exportable memory/eval assets, and contractual exit terms.
**Q: Pricing traps?** A: Runtime consumption, provisioned throughput minimums, egress, and ancillary services; model total cost per successful task at forecast volume.
**Q: Vendor PM: customer mandates a cloud you do not run on. Response?** A: Deployment options in customer cloud, portable architecture, and a clear statement of which features degrade — honesty beats a forced migration pitch.

## Cheat sheet
- Dimensions: data gravity, models, agent runtime, identity/governance, pricing, lock-in.
- Incumbent estate usually decides; model quality breaks ties.
- Cost per successful task including runtime/egress, not token price alone.
- Portability: standard protocols, open telemetry, exportable assets.
- Platform names change; evaluation dimensions endure.
