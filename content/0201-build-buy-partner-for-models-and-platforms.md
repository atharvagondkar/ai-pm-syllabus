---
title: build/buy/partner for models and platforms
group: TRACK B — AI Product Management (core to frontier)
order: 201
---
# build/buy/partner for models and platforms

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Build/buy/partner for AI is the sourcing decision for models and platforms: build proprietary capability, buy vendor products or APIs, or partner for distribution, data or regulated capability. The decision balances speed, differentiation, cost at scale, data control, vendor risk and the organisation's actual ability to operate what it builds.

## Intuition
Build what differentiates and what you must control; buy what is commodity and fast-moving; partner where someone else owns distribution, licence or data you cannot replicate quickly. The classic errors are symmetric: building a mediocre in-house model to feel sovereign, or renting the core of your product from a vendor who can raise prices, deprecate the model, or become your competitor.

## Diagram

```text
Need capability -> build (control, cost) / buy API (speed) / partner
Decide on differentiation, data sensitivity, volume, time-to-market
```

## How it works / Formal theory
Score each layer of the stack separately — foundation model, fine-tuning, retrieval, evals, guardrails, orchestration, UX — because the right answer differs per layer. Criteria: **differentiation** (does owning this win customers?), **speed** (time to value), **total cost** (build + operate + talent versus licence + inference at forecast volume), **data control** (training use, residency, deletion), **risk** (lock-in, deprecation, provider viability), **capability** (can you hire and retain the team?). Use real-options thinking: buying now preserves the option to build later when volume or differentiation justifies it; building now burns the option. Contract terms are product decisions: price-change caps, model-version pinning and deprecation notice, data-use prohibitions, audit rights, exit assistance and data export. Hybrid patterns dominate in practice: buy the frontier model, build the eval sets and workflow, partner for distribution. Revisit on triggers: volume thresholds where inference spend exceeds build cost, quality gaps, vendor incidents, regulatory change.

```
build if: differentiation high AND volume × margin justifies fixed cost AND team exists
buy if: commodity, fast-moving, speed matters, exit is credible
partner if: counterpart owns licence, data or distribution you lack
```

## Worked example (hypothetical)
Hypothetical: a lender needs document-understanding for loan applications: 2M documents yearly. Vendor API at $0.08/document = $160k yearly, live in 6 weeks, accuracy 96%. Building: two ML engineers plus platform time, ~$450k first year, 6 months, uncertain accuracy, but marginal cost near $0.01/document at scale and full data control. Decision: buy now with version pinning, data-use prohibition and export rights; build the eval set and correction loop in-house; revisit building when volume passes 6M documents or accuracy requirements exceed vendor capability. Speed and optionality beat sovereignty at current scale.

## Comparisons & trade-offs
| Option | Speed | Control | Cost shape | Main risk |
|---|---|---|---|---|
| Build | Slow | Full | Fixed, talent-heavy | Mediocre quality, key-person loss |
| Buy API/product | Fast | Contractual | Variable, scales with use | Lock-in, price/deprecation shocks |
| Partner | Medium | Shared | Revenue share | Misaligned incentives, dependency |
| Open-weight self-host | Medium | High | Infra + ops | Ops burden, capability lag |

## Failure modes & traps
- **Sovereignty theatre**: building commodity capability badly while competitors ship.
- **Core rented, no exit**: product depends on one vendor's model behaviour with no abstraction, evals or fallback.
- **TCO fantasy**: comparing licence fees against build salaries while ignoring operations, on-call, and talent retention.
- **Data terms unread**: vendor training on your data, unclear residency or deletion, discovered during audit.
- **Partner as strategy substitute**: partnership announcements replacing product and distribution work.

## Interview follow-ups
**Q: When would you build your own model?** A: When the capability differentiates, volume makes unit economics work, data control demands it, and the team exists to operate it — rarely for general foundation capability.
**Q: How do you avoid vendor lock-in while buying?** A: Abstraction layer, portable eval sets, version pinning, export rights, multi-provider readiness tested in practice, and contractual deprecation notice.
**Q: Build vs buy for evals?** A: Build the eval sets and quality judgement — that is proprietary knowledge — buy tooling around them.
**Q: What triggers revisiting the decision?** A: Volume/cost thresholds, quality ceiling, vendor risk events, regulation, or capability shifts that change differentiation.

## Cheat sheet
- Decide per stack layer, not once for "AI".
- Build differentiation and control points; buy commodity speed; partner for licence/data/distribution.
- Compare total cost at forecast volume, including operations and talent.
- Contract terms are product: data use, version pinning, exit, price caps.
- Buying now preserves the build option; set revisit triggers.

## Metrics and rollout
Track per-vendor spend, quality against your evals, incident and deprecation history, and switching-cost estimate updated annually. Maintain a tested fallback for critical paths — an untested exit plan is a hope. Roll out sourcing changes behind the abstraction layer with eval gates, so swapping providers is an experiment with measured quality, cost and latency rather than a migration project. Report build/buy outcomes honestly: time-to-value achieved, unit cost versus forecast, and whether differentiation materialised.

## Negotiation and portfolio view
Sourcing decisions interact: concentrating volume with one vendor buys discounts and support but raises concentration risk; spreading across vendors preserves leverage and fallback at the cost of complexity. Negotiate with evidence — your eval results, forecast volume, and a credible alternative are worth more than relationship talk. Include roadmap transparency, incident SLAs and model-change notification in agreements, not only price. Review the sourcing portfolio annually against capability shifts: yesterday's buy may become today's build as volume grows, and yesterday's build may become a commodity to retire. The decision is a portfolio to rebalance, not a one-time verdict.
