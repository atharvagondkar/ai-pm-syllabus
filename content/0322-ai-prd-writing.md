---
title: AI PRD writing
group: Latest — Dec 2026 update
order: 322
---
# AI PRD writing

> L4. AI economics, strategy & governance (2026)

## Definition

An AI PRD specifies a probabilistic product: beyond problem, users and scope, it defines data requirements, eval plan and quality thresholds, autonomy envelope, fallbacks, guardrails, cost and latency budgets, human oversight, and launch gates. Where a classic PRD describes deterministic behaviour, an AI PRD describes acceptable behaviour distributions — what good looks like, how often, on which slices, what failure costs, and what the system does when unsure.

## Intuition

Engineers cannot build "smart assistant that handles refunds well." They can build to a spec that says: resolve refund-status queries with 90% verified success on a 600-case golden set, never issue refunds above ₹5,000 without approval, abstain and escalate on policy ambiguity, p95 latency under 3 seconds, cost per resolution under ₹25. The AI PRD converts vibes into testable commitments and surfaces the hard decisions — autonomy, risk, data rights — before code makes them implicitly.

## Diagram

```text
problem + users + non-goals
        |
        v
behaviour spec: examples, failure modes, eval thresholds
        |
        v
launch gates + rollback + cost/latency budgets
```

## How it works / Formal theory

Sections that earn their place. (1) Problem, users, jobs, non-goals, success metrics with guardrails. (2) Task specification: inputs, outputs, examples of good/bad behaviour, edge cases, languages/segments. (3) Data: sources, permissions, freshness, consent/training rights, retention, known gaps. (4) Model/agent design constraints: tools and their privilege levels, autonomy envelope (observe/suggest/prepare/act-within-bounds), human-in-the-loop points. (5) Evals: golden-set construction, slice thresholds, reliability (Pass^k where relevant), judge calibration, regression suite. (6) Guardrails and safety: policy rules, injection/exfiltration controls, approval gates, kill switch. (7) Fallbacks: low-confidence behaviour, tool failure, model outage, escalation UX with state handoff. (8) Budgets: cost per successful task, latency p50/p95, rate limits. (9) Launch plan: offline gate, shadow, canary, rollback triggers, monitoring dashboards. (10) Risks, open questions, decision log.

Write requirements as measurable statements:

```
MUST: >=90% verified success on golden set v3 (n=600), no high-risk slice <85%
MUST: 0 unauthorised money movements in red-team suite (n=200 attacks)
SHOULD: p95 first response <3s; cost/resolution < budget B at p90 usage
```

Examples are specifications: include 10–20 representative input/output pairs, including refusals and escalations, because teams align on examples faster than abstractions. Version the PRD with the eval set; when thresholds change, record why.

Collaboration pattern matters. Draft the PRD with engineering, data, design, risk/compliance and operations in the room for the autonomy, data and eval sections; late discovery that data rights or approval workflows do not exist is the classic AI schedule killer. Keep the document living but change-controlled: a decision log with dates and owners beats silent edits. Attach artefacts rather than pasting them — golden-set link, trace examples, cost model, threat model — each versioned. Finally, define done beyond launch: monitoring ownership, eval refresh cadence, incident process and the review date at which autonomy may expand or must contract based on evidence. An AI PRD that ends at ship date abandons the product at its riskiest moment.

## Worked example

Hypothetical: a PRD for a claims-intake agent specifies document extraction accuracy ≥96% field-level on 500 labelled claims, abstention when confidence is low, human review for all declines, no customer-facing decision language without approval, p95 processing under 60 seconds, cost per claim under a stated budget. During build, the eval gate catches accuracy of 91% on handwritten forms — a slice the PRD named explicitly — triggering a routing rule to human review for that slice rather than a launch delay for everything. The PRD's slice thresholds turned a potential quality incident into a scoped product decision, and its fallback section already defined the reviewer queue UX.

## Comparisons & trade-offs

| Element | Classic PRD | AI PRD addition |
|---|---|---|
| Behaviour spec | Deterministic flows | Behaviour distribution + examples |
| Acceptance | Feature checklist | Eval thresholds per slice |
| Data | Schema/integrations | Rights, freshness, consent, gaps |
| Risk | Edge cases | Autonomy envelope, guardrails, red-teaming |
| Fallback | Error states | Low-confidence, abstention, escalation |
| Economics | Infra estimate | Cost per success, latency budgets |
| Launch | Date + rollout | Eval gates, shadow, canary, rollback |

## Failure modes & traps

- **Vibe requirements:** "high accuracy" with no set, slice or threshold.
- **Autonomy by default:** agent authority never explicitly bounded.
- **Data assumed:** rights, permissions or freshness discovered missing mid-build.
- **No fallback design:** low confidence produces confident wrong answers.
- **Cost discovered at scale:** no per-success budget until the invoice arrives.
- **Launch-date gating:** shipping because the date arrived, evals be damned.

## Interview follow-ups

**Q1. How does an AI PRD differ from a classic PRD?** A: Behaviour distributions, eval thresholds, data rights, autonomy envelope, guardrails, fallbacks, cost/latency budgets, gated launch.

**Q2. Specify quality for an agent.** A: Golden set with slice floors, reliability runs, safety/red-team gates, online guardrails — all measurable.

**Q3. Autonomy envelope example?** A: Suggest and prepare freely, act within monetary/scope bounds, approval beyond, never for named irreversible actions.

**Q4. Fallback design?** A: Abstain/escalate on low confidence with state handoff; graceful degradation on tool/model failure.

**Q5. Who co-authors?** A: Engineering, data, design, risk/compliance, operations — early, for data/autonomy/eval sections.

## Cheat sheet

- Specify distributions: success thresholds per slice on a named golden set.
- Autonomy envelope, approval gates, kill switch — explicit.
- Data rights, freshness, retention before build starts.
- Fallbacks for low confidence, tool failure, outage.
- Cost per success and latency budgets; launch by eval gate, not date.
