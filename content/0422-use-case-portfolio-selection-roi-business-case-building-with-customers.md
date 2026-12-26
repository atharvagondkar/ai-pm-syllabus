---
title: Use-case portfolio selection & ROI/business-case building with customers
group: Latest — Dec 2026 update
order: 422
---

# Use-case portfolio selection & ROI/business-case building with customers

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Use-case portfolio selection is choosing which AI applications to pursue for a customer from a longer wish list, scoring each on business value, feasibility, data readiness, risk and generalisability to other customers. ROI or business-case building turns the chosen cases into numbers a finance owner can sign: baseline cost, expected improvement, implementation and running costs, payback period and sensitivity to adoption. For a forward deployed PM this is where credibility is earned — killing weak use cases early and sequencing strong ones so early wins fund later ambition.

## 2. Intuition
Customers arrive with twelve ideas, usually sorted by executive enthusiasm rather than value. Enthusiasm is a poor allocator: the glamorous customer-facing chatbot may save little, while unglamorous document intake quietly burns forty staff-hours a day. Portfolio thinking treats deployment capacity as investment capital — each use case is a bet with expected value, risk and time to payoff. The business case is not sales decoration; it is the contract against which production results will be judged, so assumptions must be explicit enough to be proven wrong.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Portfolio selection | Rank use cases by value, feasibility, data readiness, risk and strategic/generalisation value. | See failure table in section 9 |
| ROI/business case | Baseline, counterfactual, benefits, costs, ramp and sensitivity — co-built with customer finance. | See failure table in section 9 |
| Sequencing | Quick proof that funds credibility, then compounding use cases on shared platform assets. | See failure table in section 9 |

### 3.1 Portfolio selection
Rank use cases by value, feasibility, data readiness, risk and strategic/generalisation value. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 ROI/business case
Baseline, counterfactual, benefits, costs, ramp and sensitivity — co-built with customer finance. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Sequencing
Quick proof that funds credibility, then compounding use cases on shared platform assets. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Use-case portfolio selection &amp; ROI/business-case building with customers diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Portfolio selection</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">ROI/business case</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Sequencing</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Score candidates transparently. Value: volume x unit saving or revenue effect, adjusted for strategic importance. Feasibility: data readiness, integration effort, model capability on the actual task, regulatory constraints. Generalisability: will this capability serve other customers or teams? Risk: error cost, adoption resistance, dependency on customer-side changes. Sequence a portfolio: one fast, visible win to build trust; one high-value core case; defer or kill the rest with reasons recorded.

Build the ROI case with the customer's finance owner, not for them:

```
annual_benefit = volume x (baseline_unit_cost - new_unit_cost) x adoption_rate
                 + quality_gain_value + revenue_uplift
annual_cost    = platform_fees + inference_and_ops + human_review + amortised_build
payback_months = upfront_investment / (annual_benefit - annual_cost) x 12
expected_value = P(success) x annual_benefit - annual_cost   # compare across portfolio
```

Sensitivity-test adoption at half forecast and unit saving at 70% of estimate; a case that only works at full optimism is not a case. Track portfolio expected value, realised versus promised ROI, and kill rate — a zero kill rate signals selection is not happening.

## 6. Deep mechanism: what experts actually manage
Use-case portfolio selection balances value density, feasibility, data readiness, risk and generalisation: a slightly lower-ROI use case that builds reusable assets (identity, retrieval, evals) may beat a bespoke winner. Build the business case with customer operators and finance, not for them: baseline metrics from their systems, counterfactual (what happens without the project), benefit categories separated into cashable savings, capacity release, revenue and risk reduction, full costs including customer-side effort, ramp curve and sensitivity ranges. Co-ownership of assumptions is what survives the steering committee when results arrive. Kill criteria belong in the case from the start.

Forward deployment converts product capability into customer outcomes inside real workflows, data and politics — then converts field evidence back into product. The dual mandate is the role: account outcome now, generalisable learning next, bespoke debt minimised always. Credibility comes from quantified baselines, honest no-build recommendations, eval-gated pilots and value attribution that survives customer finance. Titles vary; accountability split between outcome, build, roadmap and renewal is the thing to interrogate.

## 7. Formal model (KaTeX)
$$
ROI=\frac{\sum_t \frac{B_t-C_t}{(1+r)^t}}{\sum_t \frac{C_t}{(1+r)^t}},\qquad \text{payback when cumulative }B\ge C
$$

Discounted benefits over costs with ramp; present payback and sensitivity, not a single ROI point estimate.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a logistics customer proposes twelve use cases. Scoring shows invoice-matching automation first: 60,000 invoices monthly, 9 minutes manual handling at USD 28/hour loaded, so baseline cost is about USD 252,000/month. An agent resolving 75% with 2 minutes review on the rest cuts handling cost by roughly 65%, saving near USD 164,000/month before platform fees of USD 25,000. Payback on a USD 180,000 deployment is under two months even at half adoption. A customer chatbot ranks lower: high visibility but deflection estimates are speculative and error cost is reputational. You sequence invoice matching, then shipment-exception triage reusing the same document pipeline, and kill four cases explicitly with the sponsor's agreement.

Portfolio reviews should recur quarterly, because value and feasibility shift as data improves, models change and early deployments reveal true adoption. A use case killed in January may become viable after the document pipeline built for another case exists. Recording kill reasons makes revival principled rather than political, and gives the sponsor a visible trail showing capacity followed evidence instead of whoever argued loudest in a given month.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical portfolio of 9 candidate use cases scored on value/feasibility/data/risk/generalisation. Top pick: invoice exception handling — 180,000 invoices/year, 14 min exception handling on 18% of invoices, loaded cost USD 28/hour gives baseline exception cost 32,400 exceptions x 14/60 hours x USD 28 = about USD 211,700/year, plus late-payment penalties USD 96,000. Agent target: 60% exception automation, benefit about 0.60 x USD 307,700 = USD 184,600/year at run cost USD 52,000/year. With USD 95,000 implementation cost, payback lands around month 9 under base-case ramp, month 13 under pessimistic ramp. A flashier customer-facing chatbot scored lower on data readiness and risk; sequenced third. Finance co-signed assumptions; quarterly benefit tracking against them.

## 9. Comparisons, trade-offs and failure modes
| Criterion | Question it answers | Evidence source |
| --- | --- | --- |
| Value | Volume x unit saving or revenue effect? | Baseline measurement, finance owner |
| Feasibility | Data ready, integrable, model capable? | Data inspection, prototype |
| Error cost | What happens when it is wrong? | Process risk review |
| Adoption | Will users and owners actually change? | Champion strength, incentives |
| Generalisability | Reusable for other teams/customers? | Pattern match across accounts |
| Time to value | Weeks to measurable outcome? | Delivery estimate with dependencies |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Enthusiasm ranking | **Enthusiasm ranking:** executive favourite first regardless of value or feasibility. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Baseline-free ROI | **Baseline-free ROI:** savings claimed without measuring current unit cost and volume. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Adoption assumed at 100% | **Adoption assumed at 100%:** benefits modelled as if every user switches on day one. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Hidden customer costs | **Hidden customer costs:** integration, data cleaning and change management excluded from the case. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| No kills | **No kills:** portfolio only grows; weak cases consume the capacity strong ones need. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Enthusiasm ranking:** executive favourite first regardless of value or feasibility.
- **Baseline-free ROI:** savings claimed without measuring current unit cost and volume.
- **Adoption assumed at 100%:** benefits modelled as if every user switches on day one.
- **Hidden customer costs:** integration, data cleaning and change management excluded from the case.
- **No kills:** portfolio only grows; weak cases consume the capacity strong ones need.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Sponsor demands bespoke feature | Classify config/extension/core/decline with demand evidence | Roadmap mortgaged to one account |
| Pilot quality passes, adoption stalls | Change management, incentives, routing defaults | More model work for an organisational problem |
| Value claim challenged by finance | Counterfactual, cashable vs capacity split, ranges | Inflated attribution destroying trust |
| Expansion pressure before proof | Gate on outcome/quality/adoption; protect first deployment | Second failure endangering the first |

## 11. Code / artefact

```python
# Engagement scorecard: outcome, learning and debt reviewed together
def engagement_review(account):
    return {
        "outcome_vs_baseline": account.attributable_delta(),   # vs counterfactual
        "quality_gates": account.eval_gate_status(),          # per slice
        "adoption_share": account.eligible_work_share(),
        "unit_economics": account.margin_per_outcome(),
        "generalisable_assets": account.assets_shipped_to_core(),
        "bespoke_debt": account.bespoke_inventory(),          # items + maintenance cost
        "risks": account.open_risks(),                        # data, politics, capacity
        "next_decision": account.next_gate(),                 # expand / iterate / stop / handoff
    }
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| portfolio score by use case | Directly tied to portfolio selection and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| baseline metric provenance | Directly tied to roi/business case and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| benefit realisation vs case | Directly tied to sequencing and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| payback tracking | Directly tied to portfolio selection and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| kill-criteria status | Directly tied to roi/business case and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Customer wants twelve use cases — sequence and justify three.** A: Score value, feasibility, data readiness, error cost and generalisability with the sponsor; pick a fast win, a high-value core case and a reusable platform case; kill or defer the rest with recorded reasons.

**Q: How do you build an ROI case finance trusts?** A: Co-own baseline and assumptions with their finance owner, show payback and sensitivity at half adoption, include customer-side costs.

**Q: When do you kill a use case?** A: When expected value is negative under realistic adoption, data cannot be made ready, or error cost exceeds benefit at achievable quality.

**Q: What if the sponsor insists on the glamorous case first?** A: Price the opportunity cost, propose a bounded pilot with kill criteria, and protect capacity for the high-value case.

**Q: How do you prove value in production?** A: Baseline from systems of record, defensible counterfactual, sustained production window, cashable versus capacity benefits separated, finance co-signed assumptions.

**Q: When do you recommend not building AI?** A: When rules, workflow redesign or data fixes beat AI on value/cost/risk in the same arithmetic — stated with numbers and an alternative path.

**Q: How do you balance one customer against the product?** A: Outcome for the account, evidence pack for the core: cross-account demand, revenue at stake, workaround cost, proposed abstraction; bespoke debt inventoried and retired.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Baseline cycle time 10 days; post-agent 7 days; control group improved 10 to 9 days. Attributable gain?

**Solution.** Observed gain 3 days minus counterfactual gain 1 day = 2 days attributable. Value = 2 days x volume x agreed unit value.

**Problem 2.** Pilot gates: outcome pass, quality pass, adoption 40% versus 70% gate. Expand?

**Solution.** No. Iterate on adoption causes (training, incentives, routing) with re-gate date; expansion would scale non-use.

**Problem 3.** Bespoke feature: 5 weeks build, one account, maintenance 0.5 day/month. Core candidate?

**Solution.** Only if cross-account demand evidence emerges. Otherwise configuration/extension or decline with rationale and alternative.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for use-case portfolio selection & roi/business-case building with customers and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Score value, feasibility, data readiness, error cost, adoption, generalisability.
- annual_benefit uses adoption-adjusted savings; payback and expected value compare cases.
- Sensitivity at half adoption is mandatory, not pessimism.
- Co-build baselines with customer finance; include customer-side costs.
- A healthy portfolio has a visible kill rate.
- Split the bundle: Portfolio selection; ROI/business case; Sequencing — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Palantir careers — https://www.palantir.com/uk/careers/ (primary; Delta = Forward Deployed Software Engineer, Echo = Deployment Strategist, Dev = platform software engineer).
- Ode with Anthropic, Forward Deployed Product Manager posting (Nov 2026, mirrored) — https://earlysignal.dev/jobs/forward-deployed-product-manager-sfny-ode-with-anthropic-18rpxorjon5o9 (role scope: prototype, data, evals, architecture trade-offs, kickoff-to-outcome ownership; verify live posting).
- Title caution: FDPM is newer and far less standardised than FDE; always verify accountability split in the actual posting/org design rather than trusting the label.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
