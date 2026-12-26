---
title: platform vs point solutions
group: TRACK B — AI Product Management (core to frontier)
order: 206
---
# platform vs point solutions

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Platform versus point solutions is the choice between building a broad AI platform — shared models, data, evals, guardrails and tooling serving many use cases — and focused point solutions that solve one workflow deeply. Platforms promise leverage and consistency; point solutions promise speed, depth and clear ROI. Most organisations need a sequence, not a side.

## Intuition
Platforms built before use cases exist become elegant infrastructure nobody uses. Point solutions built without shared foundations become a patchwork of inconsistent quality, duplicated cost and ungovernable risk. The tension is timing: prove value in points, extract platform from what repeats, and resist both premature abstraction and permanent fragmentation.

## Diagram

```text
Point solution (one workflow, deep) vs platform (many workflows, shared)
Platform wins when shared data/identity/evals compound across uses
```

## How it works / Formal theory
Assess with three questions. **Repetition**: how many use cases share the same capabilities — retrieval, extraction, guardrails, evals, human review? Shared needs justify platform investment. **Depth**: does winning require workflow-specific data, integrations and UX that a generic platform dilutes? **Governance**: do risk, regulation or brand require consistent controls across uses? A common maturity path: stage 1, point solutions with lightweight shared standards (gateway, eval format, logging); stage 2, platform team productises the repeated 70% with internal SLAs and developer experience; stage 3, platform enables new points in weeks. Vendor-side, the same choice appears as product strategy: horizontal platform (larger market, harder differentiation, longer sales) versus vertical point (clear ROI, faster wins, expansion path into adjacent workflows). Economics differ: platforms carry fixed cost amortised over use cases; points carry duplicated cost but direct revenue attribution. Measure platform success by use-case velocity and quality, never by platform features shipped.

```
build platform capability when: (# use cases × duplicated cost) > platform cost + coordination cost
and at least two real use cases already need it
```

## Worked example (hypothetical)
Hypothetical: an insurer builds three point solutions — claims triage, document extraction, agent copilot — each with its own retrieval, guardrails and evals. Duplicated spend is $600k yearly and quality is inconsistent; a regulator finding on one cannot be checked across others. They extract a platform: shared gateway, document pipeline, eval harness, review queue. Fourth use case (underwriting assistant) ships in 5 weeks instead of 5 months (hypothetical), reusing 70% of components. Points kept their workflow UX and domain data; the platform owned the repeated substrate.

## Comparisons & trade-offs
| Dimension | Platform | Point solution |
|---|---|---|
| Time to first value | Slow | Fast |
| Marginal use-case cost | Low after investment | Duplicated each time |
| Depth of workflow fit | Generic risk | Deep |
| Governance consistency | High | Fragmented |
| ROI attribution | Diffuse | Direct |
| Failure mode | Unused infrastructure | Ungovernable patchwork |

## Failure modes & traps
- **Platform-first vanity**: 18 months building for hypothetical use cases while competitors ship points that learn from users.
- **Lowest-common-denominator platform**: abstraction so generic every team builds workarounds.
- **Point-solution sprawl**: dozens of pilots, none production-grade, each a security and quality review.
- **Internal platform without customers**: no SLAs, no DX investment, adoption mandated rather than earned.
- **Vendor platform lock-in**: buying a platform whose roadmap and pricing then govern your product.

## Interview follow-ups
**Q: Platform or point solution first?** A: Point first to prove value and learn requirements, with shared standards from day one; platformise what demonstrably repeats across two or more production uses.
**Q: How do you fund a platform with diffuse ROI?** A: Chargeback or showback, velocity metrics for consuming teams, and duplicated-cost elimination; review against the counterfactual.
**Q: When should a vendor go platform?** A: When customers demand adjacent workflows, data compounds across them, and distribution supports longer sales; otherwise depth wins.
**Q: What belongs in the platform layer?** A: Gateway, identity/policy, retrieval and document pipelines, eval harness, guardrails, review queues, observability — not workflow UX or domain logic.

## Cheat sheet
- Prove value in points; extract platform from repetition.
- Platformise after two real use cases share a need.
- Platform owns substrate; points own workflow and domain data.
- Measure platform by consumer velocity and quality.
- Standards early (gateway, evals, logging) prevent sprawl.

## Metrics and rollout
Track duplicated-cost elimination, time-to-launch for new use cases, platform adoption share, consumer-team satisfaction, and quality consistency across points. Govern with a platform roadmap driven by consuming teams' needs, funded as product rather than overhead. Roll out platform capabilities incrementally behind the point solutions already in production, migrating one capability at a time with eval parity checks. Sunset point-level duplicates explicitly; a platform that coexists forever with the duplicates it replaced has added cost, not leverage.

## Sequencing and funding
Fund points from business outcomes and platform from the duplicated cost and velocity it demonstrably removes; mixing the budgets hides both. Set explicit platform adoption targets with dates, and sunset duplicated point-level components as platform equivalents reach parity. Staff the platform with product management and developer-experience skills, not only infrastructure engineers. For vendors, the platform-versus-point choice also shapes sales motion: points sell to workflow owners on ROI, platforms sell to technology leadership on consolidation — different buyers, cycles and proof points. Choosing consciously beats drifting into a platform story that point-solution evidence cannot support.

A useful test for platform readiness is the second-use-case test: when a second team independently builds the same capability, the platform case is proven; before that, it is speculation. Keep a visible backlog of candidate platform capabilities ranked by duplicated cost and risk, and promote from it as evidence arrives.
