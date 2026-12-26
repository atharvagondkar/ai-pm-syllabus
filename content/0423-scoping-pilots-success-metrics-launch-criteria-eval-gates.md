---
title: Scoping pilots: success metrics, launch criteria & eval gates
group: Latest — Dec 2026 update
order: 423
---

# Scoping pilots: success metrics, launch criteria & eval gates

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Scoping a pilot means defining, before building, the users, data, workflow slice, ground-truth evaluation set, success metrics, eval gates and the launch, expand or kill criteria that will be judged at the end. For AI deployments the pilot is an experiment with commercial consequences: it must be small enough to run in weeks, realistic enough that results predict production, and instrumented enough that the decision afterwards is evidence-based. Ground truth — labelled examples judged by customer experts — is the pilot's foundation, because without it quality claims are opinions.

## 2. Intuition
A pilot is a contract disguised as a project. Both sides agree what will be tested, on whose data, against which thresholds, and what happens on success or failure. Without that agreement, pilots drift: scope expands, success gets redefined to whatever was achieved, and a pleasant demo substitutes for proof. The eval gate is the clause that protects everyone — the customer from buying a system that does not work on their cases, the vendor from endless free iteration, and users from a launch justified by enthusiasm.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Pilot scope | Bounded users, volume, workflow slice and duration; explicit non-goals. | See failure table in section 9 |
| Success metrics | Primary outcome, quality/eval gates, adoption and guardrail metrics with thresholds. | See failure table in section 9 |
| Launch criteria | Pre-agreed expand/stop/iterate decision rules and who decides, by when. | See failure table in section 9 |

### 3.1 Pilot scope
Bounded users, volume, workflow slice and duration; explicit non-goals. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Success metrics
Primary outcome, quality/eval gates, adoption and guardrail metrics with thresholds. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Launch criteria
Pre-agreed expand/stop/iterate decision rules and who decides, by when. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Scoping pilots: success metrics, launch criteria &amp; eval gates diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Pilot scope</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Success metrics</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Launch criteria</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Scope narrowly and realistically. Choose one workflow slice, a named user cohort, production-like data including exceptions, and a duration — often four to eight weeks — with milestones for data access, ground-truth creation, prototype, shadow evaluation and limited live use. Build ground truth with client experts: sample cases stratified by type and difficulty, label expected outputs or decisions, adjudicate disagreements, and freeze a held-out portion the team cannot tune against. Define metrics in layers: model quality (accuracy, faithfulness, escalation precision), workflow outcome (cycle time, cost per case), adoption (active users, completion rate) and guardrails (error severity, complaints, override rate).

```
eval_gate: quality >= threshold AND guardrail_breaches == 0 AND adoption >= floor
sample_size_for_quality: n cases so that CI width on pass rate <= agreed margin
   e.g. pass rate 90%, n=300 -> approx +/-3.4 points at 95% confidence
hill_climb: fix largest failure cluster -> re-eval on full set -> repeat until gate or kill date
```

Agree launch criteria (gate passed, support ready, training done), expand criteria (outcome delta at pilot scale) and kill criteria (gate missed after agreed iterations, data access blocked, adoption floor missed) in writing with the sponsor.

## 6. Deep mechanism: what experts actually manage
A pilot is an experiment with a decision attached. Scope bounds blast radius: named cohort, volume cap, workflow slice, duration, non-goals stated. Success metrics separate outcome (cycle time, resolution, revenue), quality gates (eval thresholds, severe-failure ceiling), adoption (eligible-work share actually using it) and guardrails (complaints, overrides, cost). Launch criteria pre-commit the expand/iterate/stop decision, decision owner and date; pilots without stop criteria become zombie deployments. Include operational readiness in criteria: support model, incident path, training completion. Price pilot learning honestly — a pilot that proves 'not yet' cheaply is a success.

Forward deployment converts product capability into customer outcomes inside real workflows, data and politics — then converts field evidence back into product. The dual mandate is the role: account outcome now, generalisable learning next, bespoke debt minimised always. Credibility comes from quantified baselines, honest no-build recommendations, eval-gated pilots and value attribution that survives customer finance. Titles vary; accountability split between outcome, build, roadmap and renewal is the thing to interrogate.

## 7. Formal model (KaTeX)
$$
\text{Expand iff outcome}\ge\tau_O\land quality\ge\tau_Q\land adoption\ge\tau_A\land guardrails\ ok
$$

Four-condition gate agreed before pilot start; renegotiating thresholds mid-pilot requires written rationale.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a six-week pilot for contract-review assistance at a law firm. Week 1 secures data access and selects 40 lawyers; weeks 1-2 build ground truth from 350 historical contracts labelled by senior associates, with 100 held out. Weeks 3-4 prototype and hill-climb: initial clause-extraction accuracy is 84%, failure analysis shows scanned annexes dominate errors, OCR fixes lift accuracy to 92%. Week 5 runs shadow mode on live matters; week 6 limited live use with human approval. The gate — 90% extraction accuracy, zero missed high-risk clauses in held-out set, lawyer time per contract down 30% — is met on quality and time, so expansion proceeds with the annex workflow still human-checked.

Pilot staffing matters as much as pilot scope: name a customer-side owner with authority to unblock data and users, a vendor delivery lead, and the expert labellers whose time is the scarcest resource. Put their hours in the plan explicitly. A pilot that assumes unlimited expert time for ground truth and feedback will slip silently, and the slip will be misread as product weakness rather than resourcing failure.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical pilot charter: 2 support teams, 8 weeks, password/account workflows only. Gates: resolution without escalation at least 45%, severe errors under 0.5%, agent adoption at least 70% of eligible chats, CSAT not below baseline minus 2 points. Result: resolution 52%, severe 0.3%, adoption 64% (one team under-trained), CSAT flat. Decision per charter: iterate two weeks on training/routing, then expand — adoption gate did its job by surfacing change management, not model, as the constraint.

## 9. Comparisons, trade-offs and failure modes
| Pilot element | Weak version | Strong version |
| --- | --- | --- |
| Scope | Whole department, all document types | One workflow slice, named cohort |
| Data | Clean samples provided by sponsor | Production-like, exceptions included |
| Ground truth | Vendor-judged demo outputs | Expert-labelled, held-out portion frozen |
| Success metric | User satisfaction quotes | Quality + outcome + adoption + guardrails |
| Duration | Open-ended | 4-8 weeks, dated milestones |
| End decision | Roll forward by default | Launch / expand / kill criteria pre-agreed |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Demo pilot | **Demo pilot:** curated cases, no ground truth, success declared by applause. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Scope creep | **Scope creep:** new use cases added mid-pilot until nothing is proven well. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Tuning on the test set | **Tuning on the test set:** iterating against the same examples used for the gate, inflating quality estimates. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Data-access delay | **Data-access delay:** pilot clock running while security approvals for real data stall; make access a week-one milestone with an owner. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| No kill criteria | **No kill criteria:** failing pilots zombie on, consuming capacity and credibility. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Demo pilot:** curated cases, no ground truth, success declared by applause.
- **Scope creep:** new use cases added mid-pilot until nothing is proven well.
- **Tuning on the test set:** iterating against the same examples used for the gate, inflating quality estimates.
- **Data-access delay:** pilot clock running while security approvals for real data stall; make access a week-one milestone with an owner.
- **No kill criteria:** failing pilots zombie on, consuming capacity and credibility.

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
| pilot gate attainment | Directly tied to pilot scope and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| adoption of eligible work | Directly tied to success metrics and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| severe-failure rate | Directly tied to launch criteria and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| decision date adherence | Directly tied to pilot scope and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| support readiness checklist | Directly tied to success metrics and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Design a six-week pilot that can actually prove value.** A: One workflow slice, named cohort, expert-labelled ground truth with held-out set, layered metrics, shadow then limited live use, and written launch/expand/kill gates agreed with the sponsor upfront.

**Q: How large must the ground-truth set be?** A: Large enough that confidence intervals around the gate threshold are decision-useful; a few hundred stratified cases usually beats thousands of easy ones.

**Q: Pilot misses the gate narrowly — extend or kill?** A: Check failure clusters: a fixable dominant cluster justifies one bounded extension; diffuse errors or missed adoption floors argue for kill or rescope.

**Q: Who labels ground truth?** A: Customer experts, with adjudication of disagreements; vendor-only labels do not persuade the customer or predict production.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for scoping pilots and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Pilot = bounded experiment: users, data, ground truth, gates, kill criteria in writing.
- Ground truth expert-labelled, stratified, partly held out from tuning.
- Metrics in layers: quality, outcome, adoption, guardrails.
- Hill-climb largest failure cluster, re-eval on full set each iteration.
- 4-8 weeks; data access is a week-one milestone with an owner.
- Split the bundle: Pilot scope; Success metrics; Launch criteria — own and measure each separately.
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
