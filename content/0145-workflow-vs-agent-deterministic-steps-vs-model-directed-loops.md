---
title: Workflow vs agent (deterministic steps vs model-directed loops
group: TRACK B — AI Product Management (core to frontier)
order: 145
---
# Workflow vs agent: deterministic steps vs model-directed loops

## Definition

A workflow is a predetermined sequence of steps — code, model calls, tool calls, human approvals — where the path is designed in advance and the model fills in bounded sub-tasks. An agent is a model-directed loop: given a goal and tools, the model decides step by step what to do next, observes results, and adapts until done or stopped. The design principle is to choose the least autonomy that solves the problem, because autonomy buys flexibility with predictability, cost control, and auditability as currency.

## Intuition

A workflow is a train on rails: route fixed, stops known, timetable reliable, useless if the destination is off-network. An agent is a taxi driver: flexible routing through unfamiliar streets, but fare, route, and arrival vary, and you would not send one unsupervised with your house keys. Mature products run trains where rails exist and taxis only for the last unfamiliar mile.

## How it works

Autonomy is a spectrum, not a binary. Levels: single model call; chained calls with deterministic routing; model chooses among predefined branches; model plans within guardrails and tool budgets; open-ended agent with broad tools. Each level up multiplies evaluation difficulty, because behaviour space explodes: workflows can be unit-tested per step, agents need trajectory evaluation over many runs.

Decision criteria: task variability (fixed process versus open-ended), error cost and reversibility, latency and cost budgets, audit requirements, and data availability for evaluation. Regulated, high-volume, well-understood processes — claims intake, KYC checks, invoice processing — favour workflows with model calls at judgement points. Research, investigation, coding, and exception handling favour agents with supervision.

```
workflow: step1 -> model classify -> branch A/B -> tool -> human approve -> done
agent:    goal -> model plans -> tool -> observe -> replan -> ... -> done/stop
controls either way: budgets (steps, cost, time), permissions, approvals, logging
```

Hybrid designs dominate production: deterministic skeleton with agentic pockets. A workflow handles intake, validation, and approvals; an agent investigates exceptions inside a sandbox with bounded tools; results return to the workflow for governed completion. This contains agent unpredictability where flexibility pays and keeps the audit trail where regulators look.

## Diagram

```text
        [Path fixed + regulated?]
            |
            v
        [Workflow: deterministic steps]
            |
            v
        [Else agent: model-directed loop]
            |
            v
        < Budgets + approvals either way >
            |
            v
        [Evaluate end-to-end outcome]
```

## Worked example

Hypothetical: a lender automates document verification. The core flow is a workflow: upload, OCR, extract fields, rule checks, decision, audit log — 94% of cases complete untouched. Exceptions (mismatched names, unusual documents) route to an agent that can search records, compare documents, and draft an explanation for a human approver, with read-only tools and a 10-step budget. Exception handling time falls 55% while the regulated decision path remains deterministic and auditable. A fully agentic design was rejected: evaluation showed occasional skipped checks, unacceptable where every step must be provable. Hypothetical numbers; least-autonomy design is the principle.

Migration paths between the two styles should be designed, not improvised. A workflow whose exception rate keeps growing is signalling that its assumptions no longer match reality; instrumenting exception types shows where agentic flexibility would pay. Conversely, an agent whose trajectories converge on a stable pattern is a workflow waiting to be extracted — cheaper, testable, and auditable. Reviewing trajectory logs quarterly for extractable patterns, and exception logs for autonomy candidates, keeps the autonomy level matched to the task as both evolve.

## Comparisons & trade-offs

| Dimension | Workflow | Agent |
|---|---|---|
| Path | Designed in advance | Model-directed, adaptive |
| Predictability | High, testable per step | Variable, trajectory-evaluated |
| Flexibility | Handles anticipated cases | Handles novel combinations |
| Cost/latency | Bounded, forecastable | Variable, loop risk |
| Auditability | Step-level proof | Trace review required |
| Best for | Regulated, high-volume processes | Research, exceptions, coding |

Team skills differ by style as well. Workflows reward process design, integration engineering, and rule stewardship; agents reward evaluation design, tool design, and trajectory analysis. Staffing and roadmaps should reflect which style dominates the product, and hybrid systems need both disciplines with clear ownership of the boundary. Many agent disappointments trace to workflow teams building agents without trajectory evaluation, or agent teams rebuilding deterministic processes at ten times the cost.

## Failure modes & traps

- Agent-washing a fixed process, paying unpredictability for no flexibility gain.
- Workflows so rigid that every exception becomes manual work.
- No step, cost, or time budgets on agent loops.
- Evaluating agents on single demo runs instead of trajectory distributions.
- Write permissions granted to agents that only needed to investigate.
- No human approval design until the first irreversible mistake.

## Interview follow-ups

**Q1. Workflow or agent — how decide?** Least autonomy that works: variability, error cost, reversibility, audit needs, and evaluability drive the choice.

**Q2. What is the hybrid pattern?** Deterministic skeleton for governed steps, agentic pockets for exceptions and investigation, approvals at boundaries.

**Q3. How does evaluation differ?** Workflows: per-step tests. Agents: trajectory success rates, step efficiency, side-effect checks over many runs.

**Q4. What controls do agents need?** Budgets, least-privilege tools, approval gates, logging, and stop conditions.

**Q5. When is full autonomy justified?** Low error cost, reversible actions, high task variability, and proven trajectory reliability.

## Cheat sheet

- Least autonomy that solves the problem.
- Workflows: predictable, auditable, rigid. Agents: flexible, variable, costly to evaluate.
- Hybrid: deterministic skeleton, agentic exception handling.
- Budgets and approvals bound every loop.
- Evaluate agents on trajectories, not demos.
