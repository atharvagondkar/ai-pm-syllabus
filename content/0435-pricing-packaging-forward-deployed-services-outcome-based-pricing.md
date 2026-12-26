---
title: Pricing & packaging forward-deployed services; outcome-based pricing
group: Latest — Dec 2026 update
order: 435
---

# Pricing & packaging forward-deployed services; outcome-based pricing

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Pricing and packaging forward deployed services is structuring how deployment work is charged — fixed-fee pilots, platform subscription plus services, time-and-materials, or outcome-based pricing tied to measured results — while protecting delivery margin and sharing risk appropriately. Deployment value is proven only in production, yet costs are incurred from week one, so packaging must bridge that gap: enough commitment from the customer to fund serious work, enough risk-sharing to make buying rational, and margins that survive realistic delivery effort.

## 2. Intuition
Forward deployed services sit awkwardly between software and consulting. Priced as pure consulting, they cap margin and signal that value is hours; priced as pure software, they ignore that each deployment consumes scarce expert capacity. Outcome-based pricing sounds aligned but transfers risks the vendor does not control — customer data quality, adoption effort, sponsor attention — onto the vendor's P&L. The craft is matching price structure to uncertainty: fixed fees where scope is knowable, staged commitments where value must be proven, outcome components only where measurement and control are genuine.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Services pricing models | Time-and-materials, fixed-fee phases, subscription/platform, outcome-based — risk allocation differs. | See failure table in section 9 |
| Outcome-based pricing | Fees tied to verified business outcomes; baselines, attribution and caps/floors negotiated. | See failure table in section 9 |
| Packaging | Discovery, pilot, deployment, optimisation and platform bundles with clear boundaries. | See failure table in section 9 |

### 3.1 Services pricing models
Time-and-materials, fixed-fee phases, subscription/platform, outcome-based — risk allocation differs. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Outcome-based pricing
Fees tied to verified business outcomes; baselines, attribution and caps/floors negotiated. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Packaging
Discovery, pilot, deployment, optimisation and platform bundles with clear boundaries. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Pricing &amp; packaging forward-deployed services; outcome-based pricing diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Services pricing</tspan><tspan x="95" dy="15">models</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Outcome-based</tspan><tspan x="290" dy="15">pricing</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Packaging</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Design packages by phase. Paid discovery/pilot: fixed fee, bounded scope, success criteria, fee creditable against production contract to reward progression. Platform plus services: subscription for software, deployment fee scaled by complexity — integrations, data readiness, deployment model — with margin targets per engagement. Outcome-based: a base fee covering delivery cost plus a variable component on measured outcome delta, with baseline, measurement method, caps and floors agreed contractually. Time-and-materials only for genuinely exploratory work with burn-rate transparency.

```
engagement_margin = (fees - delivery_cost) / fees          # target band set by policy
outcome_fee       = share x max(0, measured_outcome_delta - baseline)  capped and floored
risk_adjustment   = price uplift for data, adoption and timeline risks outside vendor control
break_even_scope  = fixed_fee / blended_daily_cost          # days the fee actually funds
```

Price risk explicitly: poor data readiness, air-gapped deployment, compressed timelines and weak sponsor access all raise delivery cost or failure probability. Track services gross margin, outcome-pricing win rate, write-offs and pilot-to-production conversion by package type.

## 6. Deep mechanism: what experts actually manage
Forward-deployed services pricing allocates risk and shapes behaviour. Time-and-materials suits uncertain discovery but rewards hours. Fixed-fee phases suit bounded deliverables with scope discipline. Platform/subscription bundles deployment with product, smoothing revenue and aligning expansion. Outcome-based pricing ties fees to verified results — strongest alignment, hardest attribution: baselines, counterfactual method, measurement window, case-mix guards, caps/floors and dispute process must be contractual. Packaging clarity prevents scope bleed: discovery, pilot, production deployment and continuous optimisation as named packages with entry/exit criteria. Price from value and delivery cost jointly; discounting services to win product deals destroys the delivery capacity the product needs to succeed.

Forward deployment converts product capability into customer outcomes inside real workflows, data and politics — then converts field evidence back into product. The dual mandate is the role: account outcome now, generalisable learning next, bespoke debt minimised always. Credibility comes from quantified baselines, honest no-build recommendations, eval-gated pilots and value attribution that survives customer finance. Titles vary; accountability split between outcome, build, roadmap and renewal is the thing to interrogate.

## 7. Formal model (KaTeX)
$$
\text{Outcome fee}= \text{base fee}+ \text{share}\times\max(0,\ \text{verified value}-\text{threshold}),\ \text{capped}
$$

Base covers delivery cost; variable share rewards verified value above threshold; cap protects customer budget.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a deployment's value — claims cycle-time reduction — is provable only after production adoption. You package a USD 60,000 fixed-fee pilot with gate criteria, creditable against year-one platform fees; production pricing is USD 240,000 annual platform plus USD 90,000 deployment services; an outcome component pays 10% of measured handling-cost savings above baseline, capped at USD 120,000 annually, with baseline and measurement audited jointly. Suppose delivery cost runs USD 150,000 against USD 330,000 first-year fees before outcome payments, margin near 55%, and the outcome component aligns expansion incentives without betting the engagement on adoption the customer controls.

Discount governance should treat services and platform as one economic system. Waiving deployment fees to win a logo may be rational if expansion probability and reference value justify it, but the decision should be explicit, time-bounded and recorded against account economics rather than discovered in margin reports. Similarly, outcome components should be reviewed after the first measurement cycle to confirm baselines and attribution still reflect reality as volumes and case mix evolve.

Packaging also shapes customer behaviour. Paid pilots attract committed sponsors and expert labellers; free pilots attract curiosity. Minimum terms encourage adoption investment; monthly cancellability invites half-hearted rollout. Designing packages with these behavioural effects in mind — not only margin arithmetic — is part of the FDPM's commercial craft and a differentiator interviewers and customers both recognise.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical engagement pricing: discovery fixed USD 45,000; pilot fixed USD 120,000 with gate criteria; production platform USD 38,000/month plus outcome share 12% of verified savings above USD 500,000/year, capped at USD 400,000/year. Verified savings year one USD 1.15M gives outcome fee USD 78,000. Customer finance accepts because baseline and attribution were co-built; vendor margin protected by base fee. Pure outcome pricing without base was rejected by both sides as uninsurable variance.

## 9. Comparisons, trade-offs and failure modes
| Package | Wins when | Risk allocation |
| --- | --- | --- |
| Fixed-fee pilot | Bounded scope, proof needed | Vendor bears estimation risk within scope |
| Platform + services | Production deployment, known complexity | Shared; complexity priced in services fee |
| Outcome-based component | Measurable baseline, vendor influence real | Vendor shares outcome risk, capped/floored |
| Time-and-materials | Exploratory, unknowable scope | Customer bears effort risk |
| Free pilot | Rarely; strategic logo with strict bounds | Vendor bears all; weak customer commitment |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Free pilots | **Free pilots:** no customer commitment, scarce pod capacity consumed, weak conversion signal. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Outcome pricing without control | **Outcome pricing without control:** vendor paid on results driven by customer adoption and data it does not govern. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Unpriced complexity | **Unpriced complexity:** air-gapped, integration-heavy deployments sold at standard services fees. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Margin-blind discounting | **Margin-blind discounting:** services fees waived to close platform deals, destroying delivery economics. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Baseline disputes | **Baseline disputes:** outcome fees without pre-agreed measurement method and audit rights. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Free pilots:** no customer commitment, scarce pod capacity consumed, weak conversion signal.
- **Outcome pricing without control:** vendor paid on results driven by customer adoption and data it does not govern.
- **Unpriced complexity:** air-gapped, integration-heavy deployments sold at standard services fees.
- **Margin-blind discounting:** services fees waived to close platform deals, destroying delivery economics.
- **Baseline disputes:** outcome fees without pre-agreed measurement method and audit rights.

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
| margin by pricing model | Directly tied to services pricing models and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| verified value vs fees | Directly tied to outcome-based pricing and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| scope bleed incidents | Directly tied to packaging and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| attribution disputes | Directly tied to services pricing models and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| package attach/expansion rate | Directly tied to outcome-based pricing and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Price a deployment where value is proven only in production.** A: Fixed-fee gated pilot creditable to production, platform plus complexity-priced services, and a capped outcome component on jointly measured delta above an agreed baseline.

**Q: When is outcome-based pricing wise?** A: When baseline is measurable, vendor influence on the outcome is real, and caps, floors and audit rights bound the risk.

**Q: How do you protect services margin?** A: Price complexity and risk explicitly, track margin per engagement, and refuse unpriced scope through change control.

**Q: Why charge for pilots?** A: Commitment filters seriousness, funds expert capacity and makes gate criteria commercially meaningful.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for pricing & packaging forward-deployed services; outcome-based pricing and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Packages: fixed-fee pilot, platform + services, outcome component, T&M for exploration.
- Match structure to uncertainty; share only risks you influence.
- Outcome fees need baseline, measurement method, caps, floors, audit rights.
- Price complexity: data readiness, deployment model, timeline, sponsor access.
- Track services margin, write-offs, pilot conversion by package.
- Split the bundle: Services pricing models; Outcome-based pricing; Packaging — own and measure each separately.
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
