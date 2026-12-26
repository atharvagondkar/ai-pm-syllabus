---
title: AWS for AI PMs: Amazon Bedrock + Bedrock AgentCore (Runtime, Identity, Memory, Gateway)
group: Latest — Dec 2026 update
order: 407
---
# AWS for AI PMs: Amazon Bedrock + Bedrock AgentCore (Runtime, Identity, Memory, Gateway)

> L13. Cloud deployment for AI PMs: AWS vs Google Cloud vs Azure (2026)

## Definition
For AI PMs, AWS's AI stack splits into Amazon Bedrock — managed access to foundation models (first-party and third-party such as Anthropic Claude) with knowledge bases, guardrails, and evaluation features — and Bedrock AgentCore, the managed runtime for deploying agents: Runtime (serverless agent/tool hosting with session isolation), Identity (agent authentication integrated with corporate identity providers), Memory (managed short- and long-term agent memory), and Gateway (turning APIs and services into agent-accessible tools). Together they are AWS's answer to "run agents inside the customer's AWS account with enterprise controls".

## Intuition
Bedrock is the model showroom and rental desk; AgentCore is the serviced office building where agents live: secure rooms per session, a front desk checking identity, filing cabinets for memory, and a switchboard connecting agents to company tools. Enterprises buy the building's security and address as much as the rooms.

## Diagram

```text
Bedrock (models, KBs, guardrails, evals)
   +
AgentCore: Runtime | Identity | Memory | Gateway (APIs->MCP tools)
   = run agents in customer AWS account with enterprise controls
```

Primary source: Amazon Bedrock AgentCore overview, https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html

## How it works / Formal theory
Bedrock decisions: model selection from the catalogue by eval quality, price, latency, and regional availability; provisioned throughput versus on-demand pricing for predictable volume; guardrails and knowledge-base (managed RAG) features versus building your own. AgentCore decisions: Runtime hosts agent code/frameworks serverlessly with per-session isolation, support for long-running sessions, and MCP/A2A protocol support, priced on consumption — the PM metrics are cost per session/task, cold-start and session latency, and concurrency limits. Identity integrates corporate IdPs so agents act with scoped, auditable permissions rather than shared API keys; Gateway exposes existing APIs/Lambda functions as tools with authentication handled centrally; Memory provides managed conversation and long-term memory with the governance questions that follow (retention, deletion, per-tenant isolation). Networking is often decisive: VPC integration and private access to customer resources let agents reach internal systems without public exposure. Design pattern for customer-account deployment: agent in AgentCore Runtime, tools via Gateway to customer APIs, identity federated to the customer's IdP, data staying in the customer's account and region, traces exported to the customer's observability stack. Lock-in assessment: AgentCore-specific APIs and memory formats versus portable agent code and standard protocols; exit plan stated upfront. Verify current service details against AWS documentation when making commitments — capabilities and pricing evolve quickly.

## Worked example
Hypothetical: a vendor sells a claims-processing agent to an insurer standardised on AWS. Deployment: models via Bedrock (Claude-class model selected by eval), agent hosted in AgentCore Runtime inside the insurer's account, Gateway exposing the claims API as tools with scoped permissions, Identity federated to the insurer's IdP so every tool call is attributable, Memory retaining case context with 90-day retention and deletion tooling. Cost model: model tokens plus Runtime consumption per session; at 40,000 claims/month the platform portion is a hypothetical $0.11 per claim against $0.38 model cost. The insurer's security review passes on VPC-private access and in-account data residency — the deciding factors, ahead of a rival platform's marginally cheaper tokens.

## Comparisons & trade-offs
| Layer | AWS service | PM decision | Watch out |
|---|---|---|---|
| Model access | Amazon Bedrock | Catalogue choice, throughput pricing, guardrails | Regional availability, version pinning |
| Agent hosting | AgentCore Runtime | Consumption cost/session, session isolation | Cold starts, concurrency limits |
| Agent identity | AgentCore Identity | IdP federation, scoped permissions | Permission design per tool |
| Agent memory | AgentCore Memory | Retention, isolation, deletion | Lock-in of memory format |
| Tool access | AgentCore Gateway | API-to-tool conversion, auth | Tool schema quality still yours |
| Self-managed alternative | ECS/EKS + own harness | Control vs operations burden | On-call, scaling, security patching |

## Failure modes & traps
- **Shared API keys instead of identity:** unattributable agent actions fail enterprise security review; federate identity with scoped permissions.
- **Memory governance gap:** managed memory without retention/deletion/isolation policy becomes a compliance liability.
- **Consumption-cost surprise:** per-session runtime plus model tokens unmodelled at volume; cost per task includes both.
- **Public-network shortcuts:** agent reaching customer systems over public endpoints when VPC-private access was the requirement.
- **Lock-in by convenience:** proprietary memory/gateway features adopted without export plan or portable agent code.

Operating the stack well means treating AgentCore configuration as product surface: session timeouts, memory retention, gateway tool scopes, and identity policies are versioned, reviewed, and eval-gated like prompts. Cost dashboards split model, runtime, memory, and gateway charges per customer so enterprise contracts price the whole system. Support readiness matters too — when an agent fails inside a customer's account, trace access and responsibility boundaries between vendor and customer must be agreed before the first incident, not negotiated during it.

## Interview follow-ups
**Q: Design an agent deployment inside a customer's AWS account.** A: Bedrock for models, AgentCore Runtime for hosting with session isolation, Identity federated to their IdP, Gateway for scoped tool access, Memory with retention/deletion policy, VPC-private networking, traces exported to their stack.
**Q: Bedrock versus AgentCore — what is each for?** A: Bedrock is model access and related managed features; AgentCore is the agent runtime layer — hosting, identity, memory, tool gateway.
**Q: What metrics do you track?** A: Cost per session/task split model versus runtime, session latency and cold starts, tool-call success, and quality by model version.
**Q: When is AWS-native the wrong choice?** A: Customer estate elsewhere, portability requirements, or model/runtime needs the catalogue cannot meet; multi-cloud honesty beats forced fit.
**Q: How do you manage lock-in?** A: Standard protocols (MCP/A2A), portable agent code, exportable memory/traces, and an exit plan in the contract conversation.

## Cheat sheet
- Bedrock = models; AgentCore = agent runtime (Runtime, Identity, Memory, Gateway).
- Session isolation, IdP federation, VPC-private access are the enterprise selling points.
- Cost per task = model tokens + runtime consumption; model both.
- Memory needs retention, isolation, deletion policy from day one.
- Verify current capabilities/pricing in AWS docs before committing.
