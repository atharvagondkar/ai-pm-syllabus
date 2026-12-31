---
title: 'Choosing inside AWS: Bedrock vs SageMaker AI vs AgentCore vs AWS Quick vs Kiro — layer, user and composition decision for AI PMs'
group: Latest — Dec 2026 update
order: 527
---
# Choosing inside AWS: Bedrock vs SageMaker AI vs AgentCore vs AWS Quick vs Kiro — layer, user and composition decision for AI PMs

> Cloud AI product strategy · AI PM

## Definition

**Within-AWS service selection** is the decision of which AWS AI layer owns which job, for which user, in one composed architecture. The five names in this lesson are not five substitutes for the same job. **AWS Quick** is the ready-to-use employee surface (business intelligence, research, flows and automations for business users). **Kiro** is the developer surface (spec-driven agentic software development). **Amazon Bedrock** is managed foundation-model access through one API, with Knowledge Bases (managed RAG), Guardrails, model customisation and Custom Model Import. **Amazon Bedrock AgentCore** is the production agent platform — runtime, memory, identity, gateway, policy, observability, evaluations and more modular services — usable with any framework and model. **Amazon SageMaker AI** is the build-your-own ML layer: train, fine-tune, register and deploy models with the most control short of self-managing on EC2/EKS/ECS, with SageMaker HyperPod for large-scale training.

The PM error this lesson prevents is **layer confusion**: buying an employee surface to build a customer product, training a custom model where a catalogue model plus RAG suffices, standing up an agent runtime where the job was a BI copilot, or handing developers a general assistant where the workflow needed specs, tests and reviewable tasks. Bedrock vs AgentCore basics are already taught in [AWS for AI PMs](0407-aws-for-ai-pms-amazon-bedrock-bedrock-agentcore-runtime-identity-memory-gateway.html), hyperscaler comparison in [hyperscaler AI platforms compared](0406-hyperscaler-ai-platforms-compared-bedrock-agentcore-vs-gemini-enterprise-agent-p.html), and generic build/buy in [build vs buy vs partner per cloud capability](0419-build-vs-buy-vs-partner-per-cloud-capability.html). This page is only the selection and composition decision inside AWS.

> Evidence note: triggered by a seed post (Alok Sharan, 2026-12-29, https://lnkd.in/p/d7WCzmpH, "AWS AI Stack: Which service should you choose?"). Its four-layer outline is broadly correct and matches AWS's own decision-guide layering, but do not reuse it uncorrected: its AgentCore list (7 services) is a subset of the 13 modular services AWS docs currently list; fine-tuning is not SageMaker-only (Bedrock offers model customisation and Custom Model Import); SageMaker Model Monitor, shown in the seed infographic's MLOps loop, closed to new customers on 2026-07-30; "successors to Amazon Q" needs precision (Quick succeeds Q Business, Kiro succeeds Q Developer IDE plugins — different products, different dates); and the post carries a standing book-promotion footer. Current names, lifecycle status and scope below are from AWS primary sources listed at the end; re-verify before committing, because this surface renames often.

## Intuition

Think of a company building, not five competing buildings. Quick is the furnished office floor employees walk into — dashboards, research and automations already set up. Kiro is the workshop where developers build with drawings (specs) before cutting material (code). Bedrock is the utility supply — model power on tap, metered per use, no generator to maintain. AgentCore is the serviced plant room where production agents actually run, with locks, logs and inspectors. SageMaker AI is building your own generator: justified when the standard supply cannot meet a measured requirement, wasteful as a default. A good architecture often uses several floors at once; a bad one argues about which single floor is "the AI strategy".

AWS's own decision guide makes the same point as an ownership ladder: start with the most managed option that meets the requirement, and move toward control only when a named requirement forces it — decided per workload, not once for the whole company.

## The five layers: job, user, meter, exit

| Layer | Job it owns | Primary user | Cost meter to model | Lock-in / exit question |
|---|---|---|---|---|
| AWS Quick | Employee analytics, research, flows, automations; Quick Sight is the BI capability | Business users, analysts | Seats / capacity for the workplace surface | Dashboards, flows and indexed content migration; existing QuickSight APIs continue to work per AWS docs |
| Kiro | Spec-driven development: prompt → requirements/design/tasks → code, docs, tests; IDE, CLI and web forms | Developers | Developer seats / usage | Specs and steering files are artefacts you keep; code is yours; workflow habits are the switching cost |
| Amazon Bedrock | Catalogue foundation models via one API; Knowledge Bases, Guardrails, Flows, customisation, Custom Model Import, cross-Region inference | Product teams building customer/employee apps | Per-token / per-request on-demand, or provisioned throughput; no idle cost on-demand | Model choice is portable-ish via one API; prompts, guardrail configs and KB indexes are the sticky parts |
| Amazon Bedrock AgentCore | Running production agents: Harness, Runtime, Memory, Gateway, Identity, Code Interpreter, Browser, Observability, Payments, Evaluations, Optimization, Policy, Registry (13 modular services) | Platform / product teams shipping agents | Consumption across runtime, memory, gateway and evaluation meters, plus model tokens | Agent code can stay framework-portable (Strands, LangGraph, CrewAI, Google ADK, OpenAI Agents SDK and others; MCP + A2A); memory formats and policy configs are stickier |
| Amazon SageMaker AI | Train / fine-tune / register / deploy your own models; HyperPod for large-scale or nonstandard training | ML teams with a measured custom-model requirement | Training compute + endpoint instance-hours (idle endpoints still bill) | Model artefacts in standard formats are portable; pipelines, registry and endpoint plumbing are the rebuild cost |

Naming discipline matters in customer conversations. "SageMaker" alone now means the next-generation unified data/analytics/AI platform (Unified Studio, Lakehouse); the ML service was renamed **SageMaker AI** on 2024-12-03. "AWS Quick" is the name since 2026-11-09, after Amazon Quick Suite (2025-10-09, when QuickSight became Quick Sight inside it) and Amazon Quick — and some AWS pages still say "Amazon Quick Suite", so teach "AWS Quick (formerly Quick Suite/QuickSight)". Say "AgentCore", not "Agent Core".

## How it works / Formal framework

Select per workload with five questions, in this order. Skipping to question 5 is how layer confusion happens.

1. **Who is the user, and what surface do they already live in?** Employees asking questions of company data → Quick. Developers shipping code → Kiro. Customers using your product → you are building, so Bedrock and/or AgentCore. A model that must behave unlike any catalogue model → SageMaker AI enters the conversation.
2. **Are you consuming a finished capability, or building a product?** Consuming (BI copilot, research, coding assistance) points to Quick/Kiro and a seat-based business case. Building points to Bedrock (model access) plus AgentCore (agent runtime) and a per-task unit-cost case. The employee-analytics version of this choice is developed in [AI analytics product strategy](0488-ai-analytics-product-strategy-self-service-bi-copilot-autonomy-ladder-and-build-vs-buy.html); coding-surface effects in [coding agents and what they change for PMs](0158-coding-agents-and-what-they-change-for-pms-spec-quality-review-prototyping-veloc.html).
3. **Does a catalogue model plus retrieval meet the quality bar?** Test before training. Bedrock Knowledge Bases + Guardrails cover the common RAG-plus-safeguards shape; Bedrock model customisation and Custom Model Import cover light adaptation. SageMaker AI is justified by a measured gap — proprietary training data at scale, a non-LLM model class (fraud scoring, forecasting, ranking), latency/cost at volume that endpoint economics beat per-token pricing, or regulatory control over the full training lineage — not by a preference for "owning the model".
4. **Does the workload act, over multiple steps, with tools and identity?** A single model call is Bedrock alone. A production agent that calls APIs, remembers across sessions, must prove who authorised each action, and needs traces and evaluations is AgentCore territory: Gateway turns APIs/Lambda/services into MCP tools, Identity federates with Cognito/Okta/Entra ID/Auth0, Policy enforces deterministic rules at the gateway, Observability is OpenTelemetry-compatible, Evaluations score sessions/traces/spans. Note the lifecycle trap: Amazon Bedrock Agents ("Agents Classic") closed to new customers on 2026-07-30; new agent development goes to AgentCore, while Bedrock models, Knowledge Bases and Guardrails are unaffected.
5. **What do cost shape, Region and ops capacity allow?** Per-token pricing suits spiky, low-to-moderate volume with no idle cost; endpoint instance-hours suit steady high volume where utilisation stays high — and punish idle capacity. Check model availability and data residency per Region (cross-Region inference is a residency decision, not just a latency one), and be honest about team capacity: every step down the ownership ladder (Quick/Kiro → Bedrock → AgentCore → SageMaker AI → HyperPod → self-managed) trades AWS operations for yours. Cloud pricing mechanics are in [cloud AI pricing](0411-cloud-ai-pricing-on-demand-vs-provisioned-throughput-committed-use-discounts-mar.html) and catalogue/lock-in negotiation in [model catalogue, data gravity and lock-in](0410-model-catalogue-data-gravity-lock-in-negotiation-across-clouds.html).

$$ C_{\text{task}} = C_{\text{model tokens}} + C_{\text{agent runtime/memory/gateway}} + C_{\text{retrieval + guardrails}} + C_{\text{eval + observability}} $$

$$ \text{endpoint utilisation} = \frac{\text{busy instance-hours}}{\text{provisioned instance-hours}} \qquad \text{custom-model case needs: } \Delta\text{quality} \times \text{value} > \Delta\text{ops} + \Delta\text{idle cost} $$

The second line is the SageMaker gate in one inequality: a custom model must buy measured quality or unit-cost advantage worth more than the extra operations and idle-capacity cost it creates. "We might need control later" does not satisfy it.

## Diagram

```text
Employees -> AWS Quick (Sight BI, Research, Flows, Automate, Index)
Developers -> Kiro (spec -> design -> tasks -> code + tests)
Customer product -> AgentCore (Runtime, Identity, Memory, Gateway, Policy)
Customer product -> Bedrock (catalogue models, Knowledge Bases, Guardrails)
AgentCore -> Bedrock (model calls, any framework, MCP + A2A tools)
Bedrock -> SageMaker AI (only when measured gap: custom model import path)
SageMaker AI -> AgentCore (specialist model served as a tool / endpoint)
Quick -> Kiro (preview handoff claims: label preview, verify GA status)
```

Read it as composition, not a funnel: each row is a different user or job, and the arrows are the joins a PM must price and govern — identity, data flow and cost meter change at every arrow.

## Worked example

Hypothetical (illustrative numbers only): a bank standardised on AWS wants four things in one year — an employee analytics copilot, faster internal software delivery, a customer support agent, and a better fraud model.

- **Employee analytics copilot → AWS Quick.** The users are analysts and branch managers; the job is questions over governed data plus scheduled flows. Building this on Bedrock + AgentCore would mean rebuilding BI semantics, permissions and dashboarding to save seat costs — the classic layer-confusion trap. Success metric: weekly active analysts and time-to-answer, not model quality.
- **Internal delivery → Kiro.** Developers get spec-driven workflow (requirements/design/tasks before code) with steering files and agent hooks; the PM metric is reviewable change throughput and escaped-defect rate, not lines generated. Q Developer IDE plugins are end-of-support 2027-04-30 with new sign-ups ended 2026-05-15, so "stay on Q" is not a plan.
- **Customer support agent → Bedrock + AgentCore.** Catalogue model via Bedrock, Knowledge Bases over help-centre content, Guardrails on inputs/outputs; AgentCore Runtime hosts the agent, Gateway exposes account APIs as tools, Identity scopes what the agent may do per customer, Policy blocks disallowed actions deterministically, Evaluations score resolved sessions. Hypothetical unit cost: model tokens \$0.21 + runtime/memory/gateway \$0.06 + retrieval/guardrails \$0.02 + eval/observability \$0.01 = **\$0.30 per resolved contact**, against a hypothetical \$4.80 human-handled cost — the number to defend in pricing, with all four meters shown.
- **Fraud model → SageMaker AI, because the gate is met.** This is a non-LLM classification workload on proprietary labelled data, steady high volume, with audit requirements over training lineage. A catalogue LLM is the wrong tool class entirely. The composed pattern: the SageMaker-hosted fraud score is exposed as one tool the AgentCore support agent may call — Bedrock orchestrates conversation, SageMaker AI supplies the specialist judgement, AgentCore governs the action. That hybrid, not any single service, is the architecture answer.
- **What the PM refuses to build:** a custom LLM fine-tune for support tone (prompting + RAG + guardrails meet the bar; Bedrock customisation exists if evals later prove a gap), and a bespoke employee BI agent (Quick already owns that surface). Refusals are where the money is saved.

## Composition traps

- **Employee surface as customer product:** prototyping in Quick (or any BI copilot) then discovering there is no customer-grade identity, tenancy, latency or API contract to ship on. Prototype where you will ship, or label the prototype throwaway.
- **Custom training as default:** SageMaker AI chosen for "control" before a catalogue model + RAG baseline was ever evaluated. No baseline, no gap, no justification — and endpoint idle cost starts immediately.
- **Agent runtime where a copilot was the job:** AgentCore stood up to answer employee dashboard questions, inheriting runtime, memory and policy operations for a seat-licence problem.
- **Fine-tuning split myth:** assuming Bedrock cannot customise and SageMaker AI is the only tune path. Bedrock model customisation and Custom Model Import exist; SageMaker AI is the deeper-control path. Choose by depth of control needed, not by a false binary.
- **Stale lifecycle defaults:** designing new work on Agents Classic, Q Business (no longer open to new customers as of 2026-07-31; AWS recommends migrating to Quick), Q Developer IDE plugins, or SageMaker Model Monitor / Clarify / Debugger / Ground Truth (closed to new customers from 2026-07-30). Every architecture review should carry a lifecycle check with dates.
- **Partial AgentCore lists:** planning around the commonly repeated 7 services and missing Harness (managed agent loop), Code Interpreter, Browser, Payments, Optimization and Registry — or, conversely, buying all 13 when Runtime + Gateway + Identity + Observability cover the job. Modular means adopt per need.
- **Regulated-data shortcut:** claiming sensitive data automatically means SageMaker over Bedrock. Bedrock is used in regulated settings with guardrails, VPC/private access and residency controls; the selector is the specific control requirement, evidenced — not the data label alone.
- **Preview stated as GA:** Quick-to-Kiro handoff and some Kiro web/autonomous forms have been preview-labelled in sources; label preview features as preview in roadmaps and customer commitments, with a GA-status check date.
- **One-meter pricing:** quoting token cost while runtime, memory, gateway, evaluation and endpoint idle hours sit in other budgets. The composed stack has composed COGS.

## Decision table

| Situation | Product call | Why |
|---|---|---|
| Employees need answers over company data | AWS Quick first; build only the gaps | Finished surface beats rebuilding BI semantics |
| Developers need faster, reviewable delivery | Kiro spec-driven workflow; measure escaped defects | Specs/tasks make agent output reviewable |
| Customer-facing GenAI feature, catalogue model suffices | Bedrock (+ Knowledge Bases / Guardrails) | One API, per-token, no idle cost, fastest to eval |
| Multi-step agent acting on real systems in production | Add AgentCore modules per need | Identity, policy, memory, traces and evals are the product risk |
| Measured quality/cost gap, proprietary data, non-LLM model class | SageMaker AI (HyperPod at large scale) | The custom-model inequality is satisfied with evidence |
| Steady very high inference volume | Compare endpoint utilisation vs per-token honestly | Idle instance-hours invert the answer at low utilisation |
| Existing Agents Classic / Q Business / Model Monitor estate | Migration plan with dates, not expansion | Closed to new customers; new work belongs on successors |
| Vendor/creator stack diagram as roadmap input | Verify names, counts and lifecycle vs AWS docs | Creator lists lag renames and omit lifecycle closures |

## Interview follow-ups

- "Your company is standardised on AWS and wants a support agent, an employee analytics copilot and a custom fraud model — which services, in what composition, and what do you refuse to build?" Strong answers assign by layer/user, compose Bedrock + AgentCore + SageMaker-as-tool, put employees on Quick, and name refusals with the custom-model inequality.
- "A team built its customer agent inside the employee BI surface and trained a custom model where a catalogue model sufficed — diagnose and migrate." Strong answers name both layer confusions, keep the working parts (prompts, evals, data), sequence migration without downtime, and add lifecycle checks so the next closure is caught early.

## Sources

- Seed trigger: Alok Sharan, 2026-12-29, https://lnkd.in/p/d7WCzmpH — four-layer outline; corrections in the evidence note above; book-promotion footer flagged, not followed.
- Primary: AWS Decision Guide, Choosing a generative AI service (updated 2026-11-14) — assistants → build → host/train layering, per-workload choice. https://docs.aws.amazon.com/decision-guides/latest/decision-guides/genai-guide.html
- Primary: AWS Quick rename (2026-11-09) https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-quick-aws-quick ; QuickSight → Quick Suite (2025-10-09) https://aws.amazon.com/blogs/business-intelligence/reimagine-business-intelligence-amazon-quicksight-evolves-to-amazon-quick-suite/ ; What is AWS Quick https://docs.aws.amazon.com/quick/latest/userguide/what-is.html ; Q Business availability https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/qbusiness-availability-change.html
- Primary: Kiro documentation overview https://aws.amazon.com/documentation-overview/kiro ; Q Developer IDE end of support https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/q-developer-ide-end-of-support.html
- Primary: Amazon Bedrock AgentCore overview (13 modular services) https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html ; AgentCore FAQs https://aws.amazon.com/bedrock/agentcore/faqs
- Primary: next-generation SageMaker / SageMaker AI rename (2024-12-03) https://aws.amazon.com/blogs/aws/introducing-the-next-generation-of-amazon-sagemaker-the-center-for-all-your-data-analytics-and-ai/ ; SageMaker AI features lifecycle https://aws.amazon.com/sagemaker/ai/features
- Primary: Knowledge Bases + Guardrails https://aws.amazon.com/about-aws/whats-new/2024/05/knowledge-bases-amazon-bedrock-configure-guardrails/
- Cross-links in this site: [AWS for AI PMs: Bedrock + AgentCore](0407-aws-for-ai-pms-amazon-bedrock-bedrock-agentcore-runtime-identity-memory-gateway.html), [hyperscaler AI platforms compared](0406-hyperscaler-ai-platforms-compared-bedrock-agentcore-vs-gemini-enterprise-agent-p.html), [build vs buy vs partner per cloud capability](0419-build-vs-buy-vs-partner-per-cloud-capability.html), [AI analytics product strategy](0488-ai-analytics-product-strategy-self-service-bi-copilot-autonomy-ladder-and-build-vs-buy.html), [coding agents and what they change for PMs](0158-coding-agents-and-what-they-change-for-pms-spec-quality-review-prototyping-veloc.html), [cloud AI pricing](0411-cloud-ai-pricing-on-demand-vs-provisioned-throughput-committed-use-discounts-mar.html), [model catalogue, data gravity and lock-in](0410-model-catalogue-data-gravity-lock-in-negotiation-across-clouds.html).
