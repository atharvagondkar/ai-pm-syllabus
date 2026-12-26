---
title: measuring AI ROI honestly (attribution, counterfactuals)
group: TRACK B — AI Product Management (core to frontier)
order: 211
---
# measuring AI ROI honestly (attribution, counterfactuals)

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Measuring AI ROI honestly means estimating the causal value an AI feature creates — revenue, cost saved, risk reduced — net of all costs, against a credible counterfactual of what would have happened without it. It resists the common inflations: counting gross time saved as cash, attributing all improvement to AI, and ignoring inference, review and failure costs.

## Intuition
AI business cases are easy to inflate because benefits are vivid (hours saved, tickets deflected) and costs are diffuse (inference, human review, errors, governance). Honest ROI is a discipline of counterfactuals: compared with what, measured how, over what period, including which costs. Without that discipline, portfolios fill with features that demo well and return nothing.

## Diagram

```text
Benefits (evidenced, counterfactual) - total cost of ownership
  divided by TCO = net ROI; time saved x realisation factor (<=1)
```

## How it works / Formal theory
Build the calculation in layers. **Benefits**: time saved × loaded cost × realisation factor (saved minutes become value only if redeployed or headcount avoided — apply a haircut, often 30–60%); revenue uplift from conversion or retention with attribution method stated; risk reduction as expected-loss change. **Costs**: build and maintenance, inference at actual usage, human review and correction time, error remediation, governance and eval operations, change management. **Counterfactual methods**, strongest first: randomised holdout/A-B test; staggered rollout difference-in-differences; matched cohorts; before-after with seasonality controls; vendor benchmarks last. Beware selection bias (enthusiastic teams adopt first), novelty effects, and Goodharting the metric (deflection up, satisfaction down). Report ROI as a range with assumptions, payback period, and sensitivity to adoption and inference price. Separate leading indicators (usage, acceptance rate) from lagging value (cost per case, revenue), and pre-register the measurement plan before launch so success criteria cannot drift.

```
net ROI = (realised benefits − total cost of ownership) ÷ total cost of ownership
time-saved value = minutes saved × loaded rate × realisation factor (≤1, evidenced)
```

## Worked example (hypothetical)
Hypothetical: AI drafts support replies. Vendor claim: 5 minutes saved × 100,000 replies × $0.50/minute = $250k yearly. Honest measurement: randomised holdout shows handle time down 18% (not the claimed 40%), edit time included; realisation factor 0.5 because staffing unchanged but backlog cleared; inference $28k, review overhead $12k, build amortisation $40k. Realised benefit ≈ $250k × (18/40) × 0.5 ≈ $56k against $80k cost — negative in year one. Decision: expand to higher-volume queues and renegotiate pricing, or stop. The honest number changed the decision; the vendor number would have scaled a loss.

## Comparisons & trade-offs
| Method | Credibility | Effort | Weakness |
|---|---|---|---|
| Randomised holdout | Highest | Medium | Needs volume, patience |
| Staggered rollout DiD | High | Medium | Rollout order bias |
| Matched cohorts | Medium | Medium | Unobserved differences |
| Before–after | Low–medium | Low | Seasonality, confounders |
| Vendor benchmark / survey | Low | Low | Inflation, self-report bias |

## Failure modes & traps
- **Minutes-to-money alchemy**: every saved minute booked as cash with no realisation evidence.
- **Gross deflection**: tickets "deflected" that return angrier through another channel.
- **Cost amnesia**: inference, review, errors and governance excluded from the denominator.
- **Attribution theft**: AI credited for improvements from process changes, staffing or seasonality.
- **Survivor reporting**: successful pilots publicised, failed ones quietly dropped from the portfolio average.

## Interview follow-ups
**Q: How do you prove an AI feature's ROI?** A: Pre-registered measurement with holdout or staggered rollout, total cost including inference and review, realisation haircuts on time saved, reported as a range.
**Q: Executives want a single ROI number. Response?** A: Give the range, the key assumptions and what would change the answer; a false-precision point estimate is how bad portfolios happen.
**Q: Time saved but no headcount change — value?** A: Only if redeployed to measurable output: backlog, quality, growth capacity. Otherwise it is convenience, priced accordingly.
**Q: When do you kill an AI feature on ROI?** A: When honest measurement shows negative return with no credible path via adoption, cost or pricing changes — pre-agreed thresholds make this easier.

## Cheat sheet
- Counterfactual first: holdout > staggered > matched > before-after.
- Haircut time saved by realisation factor; include all costs.
- Inference, review, errors, governance belong in the denominator.
- Pre-register success criteria; report ranges with assumptions.
- Deflection without satisfaction is cost-shifting, not value.

## Metrics and rollout
Maintain a portfolio ROI register with method, assumptions and realised-versus-forecast tracking per initiative; review quarterly and publish misses as visibly as wins. Roll out measurement with the feature — holdouts and instrumentation are launch requirements, not afterthoughts. Tie continued funding to measured value gates. Over time, forecast accuracy itself becomes a managed metric, improving every subsequent business case.

## Portfolio-level honesty
Individual ROI claims aggregate into portfolio decisions, so apply consistent methods across initiatives: same realisation factors, same cost categories, same attribution standards. Track forecast versus realised value and publish the calibration; teams that consistently overclaim should face higher evidence bars. Include option value explicitly where learning or position justifies near-term negative return, rather than inflating benefits to hide it. Sunset reviews matter: features whose ROI decays as usage patterns or model prices change should be repriced, rescoped or retired. Honest measurement is ultimately a capital-allocation system, directing spend toward AI that demonstrably pays.

A practical reporting template fits one page: benefit definition and counterfactual method, realised benefit with realisation factor, full cost breakdown, net ROI range, payback period, and the two assumptions that most move the answer. If a team cannot fill that page, the ROI claim is not ready for a funding decision.
