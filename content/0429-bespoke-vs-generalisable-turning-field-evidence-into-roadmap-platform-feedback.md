---
title: Bespoke vs generalisable: turning field evidence into roadmap & platform feedback
group: Latest — Dec 2026 update
order: 429
---

# Bespoke vs generalisable: turning field evidence into roadmap & platform feedback

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
The bespoke-versus-generalisable judgement decides which customer needs become product capability for everyone, which become configuration, and which stay one-off services work. Forward deployed PMs sit on the evidence stream: every deployment surfaces requests, workarounds and integration patterns. Turning that stream into roadmap input requires synthesis — frequency across customers, value, build and maintenance cost, strategic fit — rather than forwarding the loudest request. Done well, field evidence is the product team's highest-quality discovery source; done badly, the roadmap becomes a patchwork of single-customer features.

## 2. Intuition
Each customer believes their workflow is unique, and each is partly right. The FDPM's job is finding the shared skeleton under local variation: three insurers asking for different approval chains may all need configurable confidence-based routing. Building each chain bespoke triples maintenance; building the routing primitive once serves all three and the next ten. The discipline is distinguishing surface variation, which configuration should absorb, from structural patterns, which deserve platform investment, and true one-offs, which should be priced as services or declined.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Bespoke requests | Customer-specific needs: serve via configuration, extension points, or decline with rationale. | See failure table in section 9 |
| Generalisable evidence | Patterns repeated across accounts become roadmap/platform candidates with quantified demand. | See failure table in section 9 |
| Feedback mechanism | Structured field-to-core pipeline: evidence packs, demand counts, revenue at stake. | See failure table in section 9 |

### 3.1 Bespoke requests
Customer-specific needs: serve via configuration, extension points, or decline with rationale. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Generalisable evidence
Patterns repeated across accounts become roadmap/platform candidates with quantified demand. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Feedback mechanism
Structured field-to-core pipeline: evidence packs, demand counts, revenue at stake. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Bespoke vs generalisable: turning field evidence into roadmap &amp; platform feedback diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Bespoke requests</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Generalisable</tspan><tspan x="290" dy="15">evidence</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Feedback mechanism</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Classify every field request. Configuration: variation expressible in settings, prompts, thresholds or workflow rules — no code. Platform capability: pattern recurring across customers or segments with clear value. Bespoke: unique to one customer, justified only by contract value and priced accordingly. Decline: conflicts with product direction or economics. Evidence for promotion to platform: independent requests from multiple customers, quantified value, workaround cost in the field, and strategic alignment.

```
generalisability_score = customers_affected x avg_value_per_customer
                         / (build_cost + annual_maintenance_cost x years)
bespoke_burden         = maintenance_hours_on_customer_specific_code / total_engineering_hours
field_to_roadmap_rate  = platform_features_sourced_from_field / total_platform_features
```

Bring patterns to core PM and platform teams as evidence packs: customer quotes, frequency, measured workaround cost, proposed primitive, and what stays configuration. Track percentage of field requests generalised, bespoke maintenance burden and roadmap influence. Review bespoke inventory quarterly with sunset or productisation plans.

## 6. Deep mechanism: what experts actually manage
The bespoke-versus-generalisable line decides whether forward deployment builds a product or a consultancy. Classify each field need: configuration (existing flexibility), extension (customer-built on platform APIs), core candidate (repeated pattern, quantified demand), or decline (one-off that mortgages the roadmap). Evidence packs to core product include workflow context, frequency across accounts, revenue/retention at stake, workaround cost and proposed abstraction. Core owes field a disposition with rationale and timeline; silence teaches FDPMs to build shadow solutions. Track bespoke debt inventory with maintenance cost and retirement plan per item.

Forward deployment converts product capability into customer outcomes inside real workflows, data and politics — then converts field evidence back into product. The dual mandate is the role: account outcome now, generalisable learning next, bespoke debt minimised always. Credibility comes from quantified baselines, honest no-build recommendations, eval-gated pilots and value attribution that survives customer finance. Titles vary; accountability split between outcome, build, roadmap and renewal is the thing to interrogate.

## 7. Formal model (KaTeX)
$$
\text{Generalise if } \sum_{accounts} \text{value}_{account} > \text{build cost}+\text{maintenance}+\text{complexity tax}
$$

Aggregate cross-account value must clear build plus lifetime complexity cost; single-account enthusiasm is insufficient.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: three customers request variants of document-approval logic. Customer A wants dual approval above a value threshold, B wants approval by document type, C wants escalation after 48 hours. Built separately, each is a small feature with permanent maintenance. Synthesised, they are one configurable routing-rules engine: conditions on value, type and age, actions approve, escalate or dual-approve. Suppose the engine costs six engineer-weeks versus two weeks each bespoke — equal build cost, but one maintenance surface and a sellable capability for future customers. The FDPM's evidence pack shows request frequency, workaround hours in each deployment and the primitive design; core PM prioritises it next quarter.

Timing is part of the judgement. A pattern seen twice may warrant a configurable workaround now and platform investment when a third customer confirms it; building the full primitive on first sighting wastes capacity, while waiting for perfect evidence leaves field teams maintaining hacks. Set explicit promotion triggers — number of independent requests, workaround hours per month, revenue attached — so the decision is revisited on evidence rather than re-argued from preference each quarter.

Communication back to customers closes the loop. When a field request becomes platform capability, tell the originating customers; when it stays bespoke or is declined, explain the reasoning and alternatives. Customers who see their evidence shape the product invest more in the relationship, share better data and tolerate honest refusals. Silence, by contrast, teaches them that requests disappear into a void and encourages escalation through commercial channels.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: one bank demands a bespoke approval-chain feature. Field evidence pack shows 6 of 9 enterprise accounts need approval chains with different shapes — generalisable as configurable policy engine. Core builds it; bespoke estimate 6 weeks for one account becomes 9 weeks platform feature serving six, closing two expansions. Conversely, a single customer's legacy report format is handled by extension API, not core. Both decisions documented with demand counts; bespoke debt inventory stays flat while account count grows.

## 9. Comparisons, trade-offs and failure modes
| Category | Signal | Treatment |
| --- | --- | --- |
| Configuration | Variation in thresholds, prompts, rules | Settings, no code, customer-owned |
| Platform capability | Recurring pattern, multiple customers | Roadmap feature, evidence pack |
| Bespoke | Unique, high contract value | Services-priced, sunset plan |
| Decline | Off-strategy or uneconomic | Honest no with alternatives |
| Workaround pattern | Field teams hacking around a gap | Investigate: often hidden platform need |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Loudest-customer roadmap | **Loudest-customer roadmap:** single-account requests promoted without frequency or value evidence. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Bespoke accumulation | **Bespoke accumulation:** one-offs never reviewed, maintenance burden quietly consuming platform capacity. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Over-generalising early | **Over-generalising early:** building a flexible platform for a pattern seen once. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Configuration sprawl | **Configuration sprawl:** settings so complex that configuration becomes untested code. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Evidence-free forwarding | **Evidence-free forwarding:** passing raw requests to core PM without synthesis or quantification. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Loudest-customer roadmap:** single-account requests promoted without frequency or value evidence.
- **Bespoke accumulation:** one-offs never reviewed, maintenance burden quietly consuming platform capacity.
- **Over-generalising early:** building a flexible platform for a pattern seen once.
- **Configuration sprawl:** settings so complex that configuration becomes untested code.
- **Evidence-free forwarding:** passing raw requests to core PM without synthesis or quantification.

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
| bespoke debt inventory/cost | Directly tied to bespoke requests and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| field evidence packs submitted/dispositioned | Directly tied to generalisable evidence and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| config vs core vs decline mix | Directly tied to feedback mechanism and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cross-account demand counts | Directly tied to bespoke requests and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| shadow-solution count (target 0) | Directly tied to generalisable evidence and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Three customers ask for variants of one feature — decide.** A: Synthesise the shared primitive, check frequency and value, propose configurable platform capability with an evidence pack, and keep true variation in configuration.

**Q: When is bespoke acceptable?** A: When contract value covers build plus maintenance, it does not distort architecture, and a sunset or productisation review is scheduled.

**Q: How do you influence core roadmap from the field?** A: Evidence packs — frequency, quantified workaround cost, customer voices, proposed primitive — not anecdote forwarding.

**Q: Metrics for this judgement?** A: Percentage of requests generalised, bespoke maintenance burden, field-to-roadmap rate and reuse across deployments.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for bespoke vs generalisable and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Classify: configuration, platform capability, bespoke, decline.
- Surface variation goes to configuration; structural patterns to platform.
- generalisability_score weighs customers x value against build plus maintenance.
- Evidence packs, not anecdotes, move core roadmap.
- Review bespoke inventory quarterly; sunset or productise.
- Split the bundle: Bespoke requests; Generalisable evidence; Feedback mechanism — own and measure each separately.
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
