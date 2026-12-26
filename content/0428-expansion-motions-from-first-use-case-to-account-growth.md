---
title: Expansion motions: from first use case to account growth
group: Latest — Dec 2026 update
order: 428
---

# Expansion motions: from first use case to account growth

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Expansion motions are the deliberate growth of an account from a first proven use case to adjacent teams, workflows and budgets, using production evidence as the selling asset. In forward deployed work, landing is only the entry ticket: the economics of enterprise AI — deployment cost, support, platform fees — usually require expansion to reach healthy account margins, and customers themselves expand only when the first outcome is measured and believed. The FDPM's role is mapping where value can repeat, packaging proof, and partnering commercially without overselling readiness.

## 2. Intuition
The first use case buys credibility; expansion spends it. Each adjacent team asks the same question the first team asked — will this work on our cases, with our data, under our manager — but now there is internal evidence instead of vendor claims. The strongest expansion asset is a respected internal champion describing measured results to peers. The FDPM's craft is sequencing: adjacent workflows that reuse data pipelines, integrations and eval assets expand cheaply, while distant use cases restart discovery and should be priced and scheduled as new landings.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Land quality | First use case chosen for proof plus platform assets that make expansion cheap. | See failure table in section 9 |
| Expansion paths | Adjacent workflows, new departments, deeper autonomy, broader volume — sequenced by evidence. | See failure table in section 9 |
| Commercial motion | Expansion pricing, multi-year/platform agreements, executive sponsorship renewal. | See failure table in section 9 |

### 3.1 Land quality
First use case chosen for proof plus platform assets that make expansion cheap. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Expansion paths
Adjacent workflows, new departments, deeper autonomy, broader volume — sequenced by evidence. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Commercial motion
Expansion pricing, multi-year/platform agreements, executive sponsorship renewal. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Expansion motions: from first use case to account growth diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Land quality</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Expansion paths</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Commercial motion</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Map the account before pitching. Organisation: teams with similar workflows, budget owners, shared service centres. Workflow adjacency: same documents, same systems, same user population. Evidence package: outcome delta, adoption, net value and user testimony from the first deployment, stated with baselines. Renewal risk: unresolved issues, sponsor changes, budget cycles that expansion must not outrun. Sequence expansions by reuse and value, and re-run lightweight discovery per team — adjacency reduces effort, it does not eliminate workflow differences.

```
net_revenue_retention = (starting_ARR + expansion - contraction - churn) / starting_ARR
expansion_efficiency  = expansion_ARR / deployment_effort_weeks
reuse_ratio           = components_reused (data, integrations, evals) / total_components
```

Track net revenue retention, use cases per account, expansion cycle time and reuse ratio. Partner with sales and customer success on commercial structure while the FDPM owns readiness honesty: expanding into a team whose data or sponsor is not ready burns the credibility the first win created.

## 6. Deep mechanism: what experts actually manage
Expansion is earned by production proof and made cheap by platform reuse. Design the first use case to leave assets — identity integration, data pipelines, retrieval, evals, champion network — that cut marginal cost of the second and third. Map expansion paths explicitly: adjacent workflow, new department/region, autonomy deepening, volume scale; sequence by value density and readiness, with the customer's internal advocate co-owning the map. Commercially, convert proof into platform agreements with expansion pricing agreed while goodwill is high, avoiding per-use-case procurement resets. Guard against expansion that outruns support/quality capacity; a failed second deployment endangers the first.

Forward deployment converts product capability into customer outcomes inside real workflows, data and politics — then converts field evidence back into product. The dual mandate is the role: account outcome now, generalisable learning next, bespoke debt minimised always. Credibility comes from quantified baselines, honest no-build recommendations, eval-gated pilots and value attribution that survives customer finance. Titles vary; accountability split between outcome, build, roadmap and renewal is the thing to interrogate.

## 7. Formal model (KaTeX)
$$
\text{Expansion margin}= \text{incremental revenue}-\text{marginal delivery cost (after asset reuse)}
$$

Asset reuse is the expansion engine; track marginal delivery cost per successive use case.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: an agent proving value in one region's claims intake — cycle time down 38%, workflow share 76% — becomes the template for four other regions sharing the same document pipeline. Reuse ratio is 80%: only regional form variants and local champions are new. Suppose each regional expansion takes three weeks instead of the original ten, and account ARR grows from USD 300,000 to USD 950,000 over a year, net revenue retention above 300% before contraction. The FDPM sequences regions by sponsor strength, publishes the first region's measured results internally with its operations lead presenting, and defers a fifth region whose scanning quality would undermine the template until remediation is funded.

Commercial packaging should evolve with expansion: early use cases may price per deployment or per user, while mature multi-team accounts suit platform agreements with volume tiers and outcome components. Renegotiating structure at expansion moments is easier than mid-contract, and aligning price with measured value protects both sides. Watch concentration risk as well — an account growing to a large share of revenue deserves explicit executive sponsorship and succession planning for key relationships on both sides.

Internal storytelling matters too. Expansion wins inside a customer create reference value for similar accounts, with permission, and field patterns for the roadmap. Capture the before-and-after numbers, the champion's account of what changed, and the deployment assets reused, while the evidence is fresh. That material shortens the next landing in the same industry, which is how account growth and new-logo growth reinforce each other rather than competing for the same pod capacity.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical account: first use case (invoice exceptions) live in 14 weeks, USD 180,000 annual contract. Reused identity/retrieval/eval assets cut second use case (vendor onboarding docs) delivery to 7 weeks; third (contract clause extraction) to 5 weeks. Account grows to USD 640,000 ARR over 18 months with delivery cost per use case falling 58%. Expansion map co-owned with customer sponsor; each step gated on prior value proof. Land-and-expand worked because land was engineered for expand.

## 9. Comparisons, trade-offs and failure modes
| Expansion path | Reuse | Risk | Typical cycle |
| --- | --- | --- | --- |
| Same workflow, new team/region | High: pipeline, evals, training | Local workflow variants | Weeks |
| Adjacent workflow, same data | Medium: data and integrations | New outcome definition | 1-2 months |
| New workflow, same sponsor | Low-medium | Fresh discovery needed | Pilot-length |
| New division, new sponsor | Low | Credibility does not transfer automatically | New landing |
| Platform upsell (autonomy, volume) | High | Quality gates at higher autonomy | Contract cycle |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Expanding on demo evidence | **Expanding on demo evidence:** selling adjacency before production outcomes are measured and believed. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Credibility transfer assumption | **Credibility transfer assumption:** assuming one division's win persuades another with different politics and data. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Readiness blindness | **Readiness blindness:** expanding into teams without sponsor, data access or workflow fit to hit a quarter target. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Neglecting renewal risk | **Neglecting renewal risk:** growth motions while the original deployment's issues fester. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Template rigidity | **Template rigidity:** forcing the first deployment's design onto teams whose workflow genuinely differs. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Expanding on demo evidence:** selling adjacency before production outcomes are measured and believed.
- **Credibility transfer assumption:** assuming one division's win persuades another with different politics and data.
- **Readiness blindness:** expanding into teams without sponsor, data access or workflow fit to hit a quarter target.
- **Neglecting renewal risk:** growth motions while the original deployment's issues fester.
- **Template rigidity:** forcing the first deployment's design onto teams whose workflow genuinely differs.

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
| marginal delivery time per use case | Directly tied to land quality and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| asset reuse rate | Directly tied to expansion paths and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| account ARR growth | Directly tied to commercial motion and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| expansion gate attainment | Directly tied to land quality and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| support load per expansion | Directly tied to expansion paths and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Turn a successful pilot into a multi-team rollout.** A: Publish measured outcomes with internal champions presenting, map adjacent teams by workflow and data reuse, sequence by sponsor strength, run lightweight discovery per team, and gate each expansion on readiness.

**Q: How do you choose the next use case in an account?** A: Score value, reuse ratio, sponsor strength and data readiness; prefer adjacency that compounds existing assets.

**Q: Sales wants expansion before value is proven — response?** A: Show the evidence gap, propose the measurement milestone that unlocks expansion, and protect credibility that future revenue depends on.

**Q: Metrics for expansion health?** A: Net revenue retention, use cases per account, expansion cycle time, reuse ratio and renewal risk indicators.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for expansion motions and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Land with measured outcome; expand on internal evidence, not vendor claims.
- Adjacency and reuse ratio determine expansion cost and speed.
- Map budget owners, sponsors and renewal risk before pitching growth.
- Lightweight discovery per new team; templates adapt, not dictate.
- Track NRR, use cases per account, expansion cycle time, reuse.
- Split the bundle: Land quality; Expansion paths; Commercial motion — own and measure each separately.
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
