---
title: Reusable playbooks, eval templates & deployment assets
group: Latest — Dec 2026 update
order: 430
---

# Reusable playbooks, eval templates & deployment assets

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Reusable playbooks, eval templates and deployment assets are the codified residue of forward deployed engagements: discovery guides, stakeholder maps, ground-truth and eval templates, integration patterns, security-review packs, training materials and rollout checklists that let each new deployment start further ahead. They convert individual expertise into organisational capability, compress time-to-first-value, and raise delivery margin. The craft is codifying at the right level — principles, templates and worked examples that adapt to context, rather than rigid scripts that break on contact with a different customer.

## 2. Intuition
The first deployment is exploration; the fifth should be execution. Without codification, every engagement repays the same tuition: rediscovering which questions surface blockers, rebuilding eval spreadsheets, rewriting security answers. Playbooks are how a forward deployed organisation compounds. But over-codification has its own failure mode — templates treated as compliance checklists, filled in without thinking, while the customer's actual exception pattern goes unexamined. Good assets encode judgement: what to look for, what good looks like, and where adaptation is expected.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Playbooks | Discovery, pilot, rollout, value-proof and handoff playbooks distilled from engagements. | See failure table in section 9 |
| Eval templates | Reusable eval specs, golden-set starters, judge rubrics per workflow archetype. | See failure table in section 9 |
| Deployment assets | Reference architectures, IaC modules, security-review packs, training kits. | See failure table in section 9 |

### 3.1 Playbooks
Discovery, pilot, rollout, value-proof and handoff playbooks distilled from engagements. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Eval templates
Reusable eval specs, golden-set starters, judge rubrics per workflow archetype. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Deployment assets
Reference architectures, IaC modules, security-review packs, training kits. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Reusable playbooks, eval templates &amp; deployment assets diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Playbooks</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Eval templates</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Deployment assets</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Build assets from real engagements, immediately after each phase while memory is fresh. Discovery playbook: stakeholder mapping, shadowing guides, data-inspection checklist, readout template. Eval templates: ground-truth sampling and labelling guides, metric definitions, gate criteria, failure-cluster taxonomy. Deployment assets: integration patterns per common system, identity and security-review packs, training decks by role, rollout and adoption dashboards. Each asset needs an owner, version, last-validated date and feedback channel from the field.

```
time_to_first_value_trend = weeks from kickoff to first measured outcome, per engagement
asset_reuse_rate          = engagements_using_asset / total_engagements
delivery_margin           = (services_revenue - delivery_cost) / services_revenue
playbook_freshness        = assets_validated_within_2_quarters / total_assets
```

Measure whether assets actually compress timelines; an unused playbook is documentation theatre. Incentivise contribution in performance reviews, rotate asset ownership to recent field practitioners, and retire assets that no longer match product or market reality.

## 6. Deep mechanism: what experts actually manage
Reusable assets convert individual FDPM heroics into organisational capability. Playbooks codify engagement phases with entry/exit criteria and artefacts; eval templates per workflow archetype (support resolution, document extraction, claims triage) cut quality-setup from weeks to days; deployment assets — reference architectures, infrastructure modules, security evidence packs, champion training kits — compress enterprise friction. Asset management needs ownership, versioning, field feedback loops and retirement of stale material; an unmaintained playbook library becomes misinformation. Measure asset reuse rate and cycle-time delta on engagements using them, and credit contributors — asset building must count in FDPM evaluation or it will not happen.

Forward deployment converts product capability into customer outcomes inside real workflows, data and politics — then converts field evidence back into product. The dual mandate is the role: account outcome now, generalisable learning next, bespoke debt minimised always. Credibility comes from quantified baselines, honest no-build recommendations, eval-gated pilots and value attribution that survives customer finance. Titles vary; accountability split between outcome, build, roadmap and renewal is the thing to interrogate.

## 7. Formal model (KaTeX)
$$
\text{Asset ROI}= \frac{\text{cycle time saved}\times\text{engagements}+\text{quality incidents avoided}}{\text{build}+\text{maintenance cost}}
$$

Justify asset investment by reuse across engagements; single-use 'assets' are project documents.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a forward deployed team compares its first and fifth insurance deployments. The first took eleven weeks to first measured outcome, with eval design improvised and security review consuming four weeks. By the fifth, discovery follows a playbook surfacing data-access needs in week one, ground-truth templates cut labelling setup from days to hours, and the security pack answers most questionnaire items pre-emptively. Time-to-first-value falls to five weeks, delivery margin rises as senior hours shift from reinvention to judgement, and quality gates are more consistent. The assets did not remove customer-specific discovery; they removed repeated invention around it.

Asset creation should be budgeted inside engagements, not treated as spare-time work. Reserve a small percentage of deployment capacity — for example half a day per phase — for codifying what was learned while context is fresh. Managers who squeeze every hour into billable delivery get short-term utilisation and long-term reinvention. Review asset contributions in retrospectives with the same seriousness as customer outcomes, because they determine whether the organisation's capability grows with its headcount or merely its costs.

Distribution matters as much as creation. Assets buried in a wiki nobody searches during a live engagement might as well not exist. Link them from the project templates, onboarding paths and tooling where work actually starts, and track which assets are opened during engagements. Search analytics and reuse data reveal gaps — repeated questions in internal channels are unmet asset demand — and should drive the next codification priorities.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: support-agent playbook plus eval template built over two engagements (120 hours). Next five engagements: discovery-to-pilot cycle falls 6 weeks to 3.5 weeks, eval setup 3 weeks to 4 days, security review pack reuse cuts questionnaire cycle 40%. Asset ROI strongly positive by third reuse. Maintenance: named owner, quarterly review, field changelog. FDPM performance reviews include asset contributions, ending the heroics-only incentive.

## 9. Comparisons, trade-offs and failure modes
| Asset type | Contents | Value |
| --- | --- | --- |
| Discovery playbook | Stakeholder map, shadowing guide, data checklist | Faster, deeper first two weeks |
| Eval templates | Sampling, labelling, gates, failure taxonomy | Consistent quality evidence |
| Integration patterns | Per-system connectors, identity setup | Predictable engineering estimates |
| Security-review pack | Data flows, controls, questionnaire answers | Shorter procurement cycles |
| Training & rollout kit | Role training, champion guide, dashboards | Adoption without reinvention |
| Business-case template | Baseline, ROI model, sensitivity tables | Finance-ready value cases |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Playbook as script | **Playbook as script:** rigid steps followed while customer reality diverges unnoticed. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Write-only assets | **Write-only assets:** created for completeness, never used or measured for reuse. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Stale templates | **Stale templates:** last year's product and compliance answers shipped to this year's review. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Hero knowledge hoarding | **Hero knowledge hoarding:** expertise staying in individuals because contribution is unrewarded. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Over-templating judgement | **Over-templating judgement:** checklists replacing the diagnostic thinking they were meant to support. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Playbook as script:** rigid steps followed while customer reality diverges unnoticed.
- **Write-only assets:** created for completeness, never used or measured for reuse.
- **Stale templates:** last year's product and compliance answers shipped to this year's review.
- **Hero knowledge hoarding:** expertise staying in individuals because contribution is unrewarded.
- **Over-templating judgement:** checklists replacing the diagnostic thinking they were meant to support.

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
| asset reuse rate | Directly tied to playbooks and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cycle time with vs without assets | Directly tied to eval templates and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| eval setup time | Directly tied to deployment assets and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| asset staleness/owner coverage | Directly tied to playbooks and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| contributor credit in reviews | Directly tied to eval templates and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Make the fifth deployment twice as fast as the first.** A: Codify discovery, eval, integration, security and training assets from early engagements with owners and freshness dates; measure time-to-first-value and reuse; keep adaptation points explicit.

**Q: What belongs in an eval template?** A: Sampling strategy, labelling guide, metric and gate definitions, failure taxonomy and hill-climbing procedure, with worked examples.

**Q: How do you keep playbooks alive?** A: Field feedback channels, quarterly validation, contribution recognised in reviews, retirement of stale assets.

**Q: How do you prove assets work?** A: Time-to-first-value trend, reuse rate and delivery margin across successive engagements.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for reusable playbooks, eval templates & deployment assets and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Codify discovery, evals, integrations, security, training, business cases.
- Assets encode judgement and adaptation points, not rigid scripts.
- Every asset: owner, version, last-validated date, feedback channel.
- Measure time-to-first-value trend, reuse rate, delivery margin.
- Reward contribution; retire stale assets quarterly.
- Split the bundle: Playbooks; Eval templates; Deployment assets — own and measure each separately.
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
