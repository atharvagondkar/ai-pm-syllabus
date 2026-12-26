---
title: When AI is not the answer: rules, workflow redesign, or no-build recommendations
group: Latest — Dec 2026 update
order: 426
---

# When AI is not the answer: rules, workflow redesign, or no-build recommendations

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Recommending against AI is the disciplined judgement that a customer's problem is better solved by deterministic rules, workflow redesign, conventional software or nothing at all. Deterministic automation fits stable, well-specified rules; workflow redesign fits problems caused by process structure rather than information processing; no-build fits cases where value cannot cover cost and risk at achievable quality. For a forward deployed PM, the willingness to make this call — with evidence — is a credibility asset that protects customer trust, deployment margins and the product's reputation.

## 2. Intuition
Vendors who sell AI for every problem train customers to discount their advice. The customer insisting on an agent for a rules-shaped problem is often really asking for the outcome — fewer errors, faster processing — and attaching it to the fashionable mechanism. An FDPM who demonstrates that forty lines of rules beat an agent on accuracy, cost and auditability earns the right to be believed when they later say a different problem genuinely needs a model. Saying no to the mechanism while saying yes to the outcome is the move.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Rules & deterministic automation | Stable, specifiable logic belongs in code, not in a model. | See failure table in section 9 |
| Workflow redesign | Fix the process first; automating a broken workflow scales the breakage. | See failure table in section 9 |
| No-build recommendation | Credibility asset: recommending against AI where it loses builds trust for where it wins. | See failure table in section 9 |

### 3.1 Rules & deterministic automation
Stable, specifiable logic belongs in code, not in a model. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Workflow redesign
Fix the process first; automating a broken workflow scales the breakage. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 No-build recommendation
Credibility asset: recommending against AI where it loses builds trust for where it wins. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="When AI is not the answer: rules, workflow redesign, or no-build recommendations diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Rules &amp;</tspan><tspan x="95" dy="15">deterministic</tspan><tspan x="95" dy="15">automation</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Workflow redesign</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">No-build</tspan><tspan x="485" dy="15">recommendation</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Assess fit on five dimensions. Determinism: can the correct output be specified as rules over structured inputs? If yes, rules win on cost, latency and auditability. Error cost: what happens when the system is wrong, and can quality reach the required threshold? Data readiness: does usable, accessible data exist, or is the real project data remediation? Value density: volume times unit saving versus build and run cost. Process structure: is the bottleneck information processing, or queueing, approvals and incentives that software alone cannot fix?

```
AI_fit_score = value_density x P(quality >= required_threshold) x adoption_probability
               - (build_cost + run_cost + error_cost_at_expected_quality)
compare against rules_cost and redesign_cost on the same outcome metric
```

Prototype cheaply to settle arguments: run rules and model on the same labelled sample and compare accuracy and cost per case. Present the comparison, recommend the winner, and where AI loses today, define the trigger — data volume, rule complexity, model improvement — that would flip the decision.

## 6. Deep mechanism: what experts actually manage
When AI is not the answer is a core FDPM judgement. Deterministic rules win where logic is stable, auditable and cheap to specify. Workflow redesign wins where steps exist only because of historical constraints — eliminating a step beats automating it. Data remediation wins where inputs are too broken for any model. No-build wins where volume is low, error cost is extreme without mitigations, or organisational readiness is absent. Making this recommendation with numbers — comparing rule-based, redesign and AI options on cost, quality, risk and maintenance — is how forward-deployed teams earn the trust that sells the right AI projects later. Vendors who only sell AI get routed around by smart customers.

Forward deployment converts product capability into customer outcomes inside real workflows, data and politics — then converts field evidence back into product. The dual mandate is the role: account outcome now, generalisable learning next, bespoke debt minimised always. Credibility comes from quantified baselines, honest no-build recommendations, eval-gated pilots and value attribution that survives customer finance. Titles vary; accountability split between outcome, build, roadmap and renewal is the thing to interrogate.

## 7. Formal model (KaTeX)
$$
\text{Choose } \arg\max_{option\in\{AI,rules,redesign,no\text{-}build\}} (\text{value}-\text{cost}-\text{risk})
$$

AI competes against non-AI options in the same arithmetic; sometimes it should lose.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a customer wants an agent to validate supplier invoices against purchase orders. Inspection shows 92% of invoices match structured PO data exactly; mismatches follow a handful of patterns — tax rounding, partial deliveries, currency conversion. A rules engine handles the structured majority at near-zero marginal cost with perfect auditability, while an agent adds cost and probabilistic errors to a deterministic task. You recommend rules for matching, reserving AI for the genuinely unstructured residue: reading emailed invoice attachments and extracting fields. Suppose rules cover 92% at USD 0.01 per invoice and extraction handles the rest at USD 0.20, versus USD 0.35 for agent-everything with lower accuracy. The customer gets the outcome cheaper, and trust rises.

Commercial framing helps the conversation land: position the recommendation as protecting the customer's budget for problems where AI genuinely differentiates, and offer to redirect the same investment there. Document the decision and flip trigger in the account plan so a future sponsor change does not reopen the debate from scratch. Internally, ensure sales compensation does not punish honest no-build calls, or the behaviour will not survive contact with quota pressure.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: customer requests AI agent for address-change processing. Analysis: 96% of cases follow 14 deterministic rules; volume 8,000/year; AI build+run USD 120,000/year with error risk on regulated data. Rules automation: USD 18,000 build, near-zero run cost, fully auditable. Recommendation: rules now, AI only for the 4% exception queue later if volume grows. Customer expands the relationship into two larger AI use cases, citing the honesty. The no-build call was the best sales move available.

## 9. Comparisons, trade-offs and failure modes
| Situation | Right answer | Why |
| --- | --- | --- |
| Stable rules, structured data | Deterministic automation | Cheaper, exact, auditable |
| Bottleneck is queues/approvals | Workflow redesign | AI speeds the wrong step |
| Unstructured input, judgement needed | AI with eval gates | Rules cannot express the task |
| Low volume, low unit value | No-build / manual | Value cannot cover run cost |
| Data unusable or inaccessible | Data remediation first | Model cannot fix absent inputs |
| Error cost extreme, quality unproven | Human process + AI assist | Autonomy risk exceeds benefit |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Agent-washing | **Agent-washing:** dressing a rules problem in agent clothing to chase budget or fashion. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Automating a broken process | **Automating a broken process:** faster execution of steps that should not exist. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Ignoring the residue | **Ignoring the residue:** rules for the structured majority, forgetting the unstructured tail still needs handling. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| No-build without alternative | **No-build without alternative:** refusing without offering the cheaper mechanism or a flip trigger. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Quality threshold denial | **Quality threshold denial:** promising autonomy where achievable accuracy cannot meet error-cost requirements. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Agent-washing:** dressing a rules problem in agent clothing to chase budget or fashion.
- **Automating a broken process:** faster execution of steps that should not exist.
- **Ignoring the residue:** rules for the structured majority, forgetting the unstructured tail still needs handling.
- **No-build without alternative:** refusing without offering the cheaper mechanism or a flip trigger.
- **Quality threshold denial:** promising autonomy where achievable accuracy cannot meet error-cost requirements.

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
| options compared per recommendation | Directly tied to rules & deterministic automation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| rule vs AI cost/quality | Directly tied to workflow redesign and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| workflow steps eliminated | Directly tied to no-build recommendation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| no-build recommendations made | Directly tied to rules & deterministic automation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| trust/expansion after no-build | Directly tied to workflow redesign and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Customer insists on an agent where rules suffice — handle it.** A: Prototype both on the same labelled sample, compare accuracy, cost per case and auditability, recommend rules for the structured majority and AI for the unstructured residue, with a stated flip trigger.

**Q: When is no-build the right recommendation?** A: When value density cannot cover build and run cost at realistic adoption, or data and process prerequisites are absent.

**Q: Does recommending against AI hurt the relationship?** A: It builds credibility that converts later; track trust and renewal after pushback.

**Q: How do you assess AI fit quickly?** A: Determinism, error cost, data readiness, value density and process structure, scored against rules and redesign alternatives.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for when ai is not the answer and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Fit test: determinism, error cost, data readiness, value density, process structure.
- Rules win structured, stable tasks; AI wins unstructured judgement tasks.
- Compare mechanisms on the same labelled sample and outcome metric.
- Say no to the mechanism, yes to the outcome, with a flip trigger.
- Credibility from honest no-build calls compounds into expansion.
- Split the bundle: Rules & deterministic automation; Workflow redesign; No-build recommendation — own and measure each separately.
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
