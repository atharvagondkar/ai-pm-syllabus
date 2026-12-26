---
title: Google Cloud for AI PMs: Gemini Enterprise Agent Platform (Vertex AI evolution), ADK, Agent Runtime
group: Latest — Dec 2026 update
order: 408
---
# Google Cloud for AI PMs: Gemini Enterprise Agent Platform (Vertex AI evolution), ADK, Agent Runtime

## Definition

Google Cloud's Gemini Enterprise Agent Platform is the managed stack, evolved from Vertex AI, for building, deploying, governing and optimising enterprise agents on Google Cloud. For a PM it bundles four decisions that are often bought separately: which models are available (Gemini family plus third-party and open models in Model Garden), how agents are authored (Agent Development Kit, ADK, in code; Agent Studio / low-code builders for faster assembly), where they run (managed Agent Runtime with sessions, memory and scaling), and how they are controlled (agent gateway, identity, VPC Service Controls, customer-managed encryption keys, data-residency and audit logging). The product question is not whether the parts exist, but whether using the managed path shortens time-to-production without surrendering model choice or portability.

## Intuition

Think of Vertex AI as the workshop where models were trained, tuned and served, and the agent platform as the factory floor built on top of it: workstations for building agents, a runtime that keeps them running with state, and inspectors who check identity, data boundaries and quality. A GCP-committed customer already has data in BigQuery, identity in Google Workspace or Cloud Identity, and network controls in VPCs; the platform's value is that an agent can reach that data under those existing controls instead of forcing a new security review for every tool. The risk is symmetrical: every managed convenience — proprietary memory, gateway policies, eval formats — is a future switching cost.

## Diagram

```text
Gemini Enterprise Agent Platform (evolved from Vertex AI)
  Build: ADK / Agent Studio    Scale: Agent Runtime + memory
  Govern: gateway, identity, VPC-SC, CMEK, residency, audit
```

Primary source: Google Cloud (Gemini Enterprise Agent Platform as Vertex AI evolution; ADK, Agent Runtime, Memory Bank, Agent Identity/Registry/Gateway), https://cloud.google.com/blog/topics/google-cloud-next/next26-day-1-recap

## How it works / Formal theory

Organise evaluation around Build, Scale, Govern, Optimise. **Build:** ADK gives code-first agent definitions, tool declarations and multi-agent orchestration that engineers can version and test; studio builders trade control for speed and suit internal copilots. **Scale:** Agent Runtime removes server management, session persistence and autoscaling, but the PM must still specify concurrency, timeout, retry and cost ceilings per agent. **Govern:** VPC-SC perimeters limit data exfiltration paths, CMEK puts encryption keys under customer control, regional endpoints pin processing, and the gateway centralises tool access, policy checks and logging. **Optimise:** tracing, evaluation and prompt/model versioning close the loop from production failures to fixes.

Model strategy is the commercial core. Gemini models usually get earliest platform integration, long context and multimodal features; third-party models in Model Garden hedge capability and price; open models suit data-sensitive or fine-tuned niches. Price the whole task, not the token:

```
cost_per_successful_task =
  (input_tokens x price_in + output_tokens x price_out
   + tool_calls x tool_cost + runtime_minutes x runtime_rate
   + human_review_minutes x loaded_rate)
  / tasks_meeting_quality_gate
```

Track time-to-production in weeks, eval pass rate on a customer-owned golden set, p95 latency, cost per successful task, and percentage of agent tools reachable only through the governed gateway. A platform claim is credible only when those five numbers move together.

## Worked example (hypothetical)

Hypothetical: a logistics firm on GCP wants an agent that answers shipment-exception questions from BigQuery, Drive documents and a tracking API. You prototype in ADK with Gemini for reasoning and a smaller model for classification, deploy on Agent Runtime inside a VPC-SC perimeter, and route the tracking API through the gateway with per-user identity. The golden set has 300 historical exceptions labelled by operations staff. Suppose the agent resolves 78% without escalation at $0.11 per successful task, versus $2.40 fully loaded for a human handling each case in 6 minutes. Even at half the resolution rate, unit economics hold; the binding constraint becomes the 22% escalations, so you invest in retrieval quality for the top failure cluster rather than a larger model. Rollout goes to one region first because data-residency terms differ by customer contract.

## Comparisons & trade-offs

| Choice | Wins when | Costs / risks |
| --- | --- | --- |
| Managed Agent Runtime | Speed, sessions/memory, autoscaling matter | Proprietary state formats, less runtime control |
| Self-hosted ADK on GKE/Cloud Run | Portability, custom networking, existing platform team | You own scaling, patching, observability |
| Gemini-first | Multimodal, long context, GCP integration | Single-vendor capability and price exposure |
| Multi-model via Model Garden | Hedging, task-level routing, negotiation leverage | More eval surfaces, inconsistent behaviour |
| Studio / low-code build | Internal tools, non-engineer builders | Weak versioning, hard to test at scale |

## Failure modes & traps

- **Assuming Vertex AI familiarity transfers:** agent identity, tool permissions and session state are new failure surfaces; a model endpoint that passed review does not make an autonomous tool-using agent safe.
- **Gateway bypass:** if developers can call tools directly, audit logs and policy checks are decorative. Make the governed path the easiest path.
- **Memory without retention rules:** managed sessions quietly accumulate personal data; set TTLs, deletion and export before launch.
- **Region drift:** a model available in one region may route or log elsewhere; verify processing, storage and support-access locations separately.
- **Eval-free migration:** moving a prompt from a notebook to the runtime changes context assembly; re-run the golden set on the deployed agent, not the prototype.

## Interview follow-ups

**Q: A GCP-committed customer asks why not build on another cloud's agent stack?** A: Start from data gravity, identity and existing security approvals; quantify migration and re-review cost, then concede where the rival is stronger, such as a specific model, and propose routing only that workload out if policy allows.

**Q: How do you price this deployment?** A: Cost per successful task with token, tool, runtime and human-review components, a quality gate in the denominator, and sensitivity at half adoption and double token volume.

**Q: What governance do you specify on day one?** A: VPC-SC perimeter, CMEK where required, regional pinning, gateway-only tool access, per-agent identity, audit-log export and memory retention limits.

**Q: When is ADK wrong?** A: When the team needs a framework-agnostic codebase across clouds, or the agent is a simple deterministic workflow that plain code handles more cheaply and predictably.

## Cheat sheet

- Four pillars: Build (ADK/Studio), Scale (Agent Runtime), Govern (gateway, VPC-SC, CMEK), Optimise (tracing, evals).
- Vertex AI heritage: Model Garden, tuning, endpoints; new layer: agents, sessions, memory, gateway.
- Core metrics: time-to-production, eval pass rate, p95 latency, cost per successful task, gateway coverage.
- Price tasks, not tokens; include human escalation in unit economics.
- Verify residency for processing, storage, logs and support access as four separate facts.
