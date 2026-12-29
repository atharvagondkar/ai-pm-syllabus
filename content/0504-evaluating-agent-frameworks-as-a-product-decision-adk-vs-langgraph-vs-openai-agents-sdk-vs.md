---
title: 'Evaluating agent frameworks as a product decision: ADK vs LangGraph vs OpenAI Agents SDK vs Microsoft Agent Framework — primitives, prototype speed vs production control, exit cost'
group: Latest — Dec 2026 update
order: 504
---

# Evaluating agent frameworks as a product decision: ADK vs LangGraph vs OpenAI Agents SDK vs Microsoft Agent Framework — primitives, prototype speed vs production control, exit cost

> L1. Agentic products & harness era (2026) · Agent Engineer course

## Definition

Evaluating an agent framework as a product decision means scoring Google ADK, LangGraph, the OpenAI Agents SDK and Microsoft Agent Framework not on demo speed or developer taste, but on which primitives are first-class — state, sub-agents, human-in-the-loop interrupts, evals, tracing — how fast a prototype becomes a governed production service, and what it costs to leave. The framework owns your loop, your state model and often your deployment target; those are product commitments with hiring, roadmap and exit consequences, not library choices. A PM who cannot name the primitives, the production constraint that cannot be retrofitted, and the exit seam has delegated the product architecture to whoever wrote the first prototype.

> Evidence note: Attribution note: *Agent Engineer* is Addy Osmani's personal free open-source (Apache-2.0) 19-lesson course on a Google ADK/Vertex stack (addyosmani.com/agents, github.com/addyosmani/agent-engineer, created 2026-03-19). The author is now a Member of Technical Staff at Anthropic working on Claude Code (ex-Google Cloud AI director) — it is **not an Anthropic course**, and ADK is Google's. The FDE / business-value angle in seed posts is the poster's framing, not the course's: the course targets software engineers building and shipping agents and has no customer-discovery, pilot, adoption or value module. Do not confuse it with Osmani's separate *agent-skills* pack (the other "19"). Seed post exact wording is unverified in public search. Hypothetical numbers labelled.

## Intuition

Demos reward the wrong axis. Every framework can produce a convincing agent in an afternoon; they differ in what happens on the hundredth day — a tenant asks for audit logs, a regulator asks where state lives, a model swap is demanded, a sub-agent loops at 3 a.m. and someone must replay the trajectory. Prototype speed is a one-time saving; production control is a recurring tax or dividend. The intuition is to pick for the constraint you cannot retrofit — identity, audit, tenancy, data residency, eval gating — and rent everything else. Own your prompts, tool contracts and eval sets, which encode the product; rent the loop, which is increasingly a commodity.

## How it works / Formal framework

- **Score primitives, not features.** List the primitives your product needs — explicit state/checkpointing, sub-agent delegation, HITL approval bound to an action payload, tool governance, trajectory evals, tracing — and mark each first-class, bolted-on or absent per framework. A missing primitive you need weekly costs more than a missing integration you need once.

- **Time-to-first-eval, not time-to-first-demo.** Measure how quickly each option gets a labelled eval set running in CI with trajectory scoring. Frameworks that make evals an afterthought will ship prompt changes blind; that is a product-quality decision disguised as tooling.

- **Control of loop and state.** Ask who owns stop conditions, budgets, retries and the state schema. Graph-explicit control (LangGraph-style) suits regulated, known processes; delegation-tree control (ADK-style) suits open-ended routing; SDK handoffs suit model-provider-native builds. Mismatch here surfaces as workarounds in every feature.

- **Deployment and lock-in surface.** Map the blessed deployment target (Agent Runtime/Vertex, Azure AI Foundry, provider-hosted, self-hosted containers) against your tenancy, VPC and residency needs. Lock-in is rarely the API; it is state format, session store, tracing data and eval history that cannot be exported.

- **Hiring and community signal.** Framework choice is also a hiring funnel and a maintenance bet: documentation quality, release cadence, breaking-change discipline and the pool of engineers who have debugged it in production. Discount star counts; weight production post-mortems and upgrade stories.

- **Exit cost, estimated before entry.** Write the exit memo at adoption: which artefacts are portable (prompts, tools, evals), which must be rewritten (loop, state, callbacks), and the dual-run cost. If exit cost cannot be estimated, the abstraction seams are not yet yours.

$$ \text{framework value} \approx \text{production control} + \text{eval velocity} - \text{exit cost} - \text{lock-in tax} $$

## Diagram

```text
Product constraints (identity, audit, tenancy, residency)
  -> primitive scorecard: ADK / LangGraph / OpenAI SDK / Microsoft
  -> prototype bake-off scored on time-to-first-eval
  -> exit memo: own prompts+tools+evals, rent the loop
  -> decision + migration seams kept framework-neutral
```

## Worked example

Hypothetical worked example (illustrative only). A B2B support-agent team bake-offs three frameworks on the same 40-case eval set. All demo in a day. Scoring primitives: only two support approval interrupts bound to the exact refund payload without custom state plumbing; one exports trajectories in a format their existing observability stack ingests; one requires its managed runtime, which conflicts with a customer's VPC requirement. Time-to-first-eval differs by days, not hours, because trajectory scoring is native in one and hand-rolled in another. The team picks the framework that clears the non-retrofittable constraints (VPC deployment, audit export) even though its demo was slowest, keeps prompts/tools/evals in framework-neutral files, and records an exit estimate of roughly two engineer-weeks. The numbers are invented; scoring production constraints before demo speed is the transferable move.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|

| ADK (Google) | Sub-agent trees, state scopes, callbacks, Vertex/Agent Runtime path | Google-stack gravity; younger ecosystem | Gemini/Vertex estate, delegation-shaped agents |

| LangGraph | Explicit graph state, checkpointing, HITL interrupts | Graph ceremony for open-ended agents | Regulated/known processes, durable workflows |

| OpenAI Agents SDK | Lightweight handoffs, provider-native tooling | Provider gravity; thinner governance surface | OpenAI-native builds, fast iteration |

| Microsoft Agent Framework | Enterprise/Azure integration, .NET+Python | Azure gravity; framework churn history | Microsoft estate, enterprise procurement |

## Failure modes & traps

- Choosing on demo speed or a creator post's ranking instead of your non-retrofittable constraints.

- Calling the seed course 'Anthropic's' and inferring an Anthropic stack — it is Osmani's personal Google-ADK course; author affiliation is not course provenance.

- Letting prompts, tool contracts and evals live only inside framework objects, making exit a rewrite.

- Scoring features (integrations, UI) above primitives (state, interrupts, trajectory evals).

- No exit memo at adoption, so lock-in is discovered during the first forced migration.

## Interview follow-ups

**1. What is the single best framework?**

There is none independent of constraints. Answer with your scorecard: primitives needed, deployment/tenancy limits, eval velocity, exit cost — then the pick follows.

**2. How do you run the bake-off fairly?**

Same agent, same tools, same labelled eval set including trajectory checks and one HITL approval flow; score time-to-first-eval and failure visibility, not demo polish.

**3. When do you refuse all frameworks?**

When the loop is simple, control/audit needs are extreme, or framework state models fight your tenancy model — build the loop, keep the seams, revisit when complexity earns a framework.

**4. What do you keep portable from day one?**

Prompts, tool contracts/schemas, eval sets and trace format. Those encode product behaviour; the loop is replaceable.

**5. How does this relate to build-vs-buy?**

Framework choice is rent-the-loop; build-vs-buy is own-the-product. Conflating them either over-builds commodity plumbing or rents away your differentiation.

## Mastery check

- Write a one-page primitive scorecard for ADK/LangGraph/OpenAI SDK/Microsoft against a real use case.

- Run a bake-off scored on time-to-first-eval with trajectory checks.

- Draft the exit memo: portable artefacts, rewrite surface, dual-run cost.

- Name your non-retrofittable constraint and show the pick follows from it.

## Sources

- Seed post, Hossein Hashemi, 2026-12-28 — https://lnkd.in/p/dBBcBPmF (exact wording unverified in public search; FDE/business-value framing is the poster's, not the course's)

- Addy Osmani, *Agent Engineer* course (personal open-source, Google ADK stack — not an Anthropic course) — https://addyosmani.com/agents/

- Addy Osmani, agent-engineer repo (Apache-2.0) — https://github.com/addyosmani/agent-engineer

- Addy Osmani (author page: MTS at Anthropic, Claude Code; ex-Google Cloud AI) — https://addyosmani.com/

- Comparator: Microsoft, *AI Agents for Beginners* (18 lessons) — https://github.com/microsoft/ai-agents-for-beginners

- Comparator: Hugging Face, *Context Course* — https://huggingface.co/learn/context-course/unit0/introduction.md
