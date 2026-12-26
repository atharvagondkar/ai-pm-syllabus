---
title: Post-training levers for PMs: RLHF, DPO, GRPO, distillation & synthetic data
group: Latest — Dec 2026 update
order: 403
---

# Post-training levers for PMs: RLHF, DPO, GRPO, distillation & synthetic data

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Post-training is everything done to a pretrained base model to shape behaviour: instruction tuning, preference optimisation (RLHF, DPO and variants), reinforcement learning with verifiable rewards (GRPO-class methods), distillation into smaller models, and training on synthetic data. For PMs, these are levers with different data requirements, costs, and risks, to be weighed against prompting and RAG before commissioning any training run.

## 2. Intuition
Pretraining is a broad education; post-training is job training. Prompting is handing the employee a checklist; RAG is giving them the company wiki; fine-tuning is months of supervised practice until the behaviour is habitual. Habits are powerful and expensive to change — choose them for stable, high-volume behaviours.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| RLHF / DPO / GRPO | Preference optimisation family: reward-model RL, direct preference pairs, group-relative policy optimisation for reasoning. | See failure table in section 9 |
| Distillation | Train a small model on a large model's outputs/reasoning; capability per dollar at serving time. | See failure table in section 9 |
| Synthetic data | Generated training/eval data: scale and coverage, with contamination and mode-collapse risks. | See failure table in section 9 |

### 3.1 RLHF / DPO / GRPO
Preference optimisation family: reward-model RL, direct preference pairs, group-relative policy optimisation for reasoning. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Distillation
Train a small model on a large model's outputs/reasoning; capability per dollar at serving time. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Synthetic data
Generated training/eval data: scale and coverage, with contamination and mode-collapse risks. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Post-training levers for PMs: RLHF, DPO, GRPO, distillation &amp; synthetic data diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">RLHF / DPO / GRPO</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Distillation</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Synthetic data</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
The lever ladder by commitment: prompting (instant, reversible, per-request token cost), RAG (fresh knowledge, retrieval complexity), fine-tuning on demonstrations (supervised fine-tuning; teaches format and style reliably, knowledge less so), preference optimisation (DPO: learn from chosen/rejected pairs directly; RLHF: train a reward model from preferences, then optimise against it with RL — more moving parts, historically strong for open-ended quality), GRPO-class RL with verifiable rewards (maths/code correctness checked automatically; drives reasoning gains), and distillation (train a small model on a large model's outputs; capability per dollar at serving time). Data quality dominates quantity: a few thousand clean, representative, deduplicated examples usually beat a hundred thousand noisy ones, and preference pairs must reflect the actual product rubric. Synthetic data scales generation but risks model collapse and inherited blind spots if unfiltered; mix real data, filter by verifiers/judges with calibration, and hold out human-labelled evals. Every post-training run is a model version: eval for target-task gain, regression on general ability (catastrophic forgetting), safety behaviour, and slice effects before release. PM decision criteria: behaviour stability (will requirements change next month?), volume (training cost amortised over how many requests?), latency/cost saving from a smaller distilled model, data availability and rights, and whether prompting/RAG already reach the quality bar.

```
train if: volume × (per-request saving + quality value) > data + training + eval + maintenance
distillation saving example: frontier USD 0.09/task → distilled USD 0.012/task at 95% of quality
```

## 6. Deep mechanism: what experts actually manage
Post-training levers differ in data needs, cost and what behaviour they move. SFT teaches format and task shape. RLHF optimises a learned reward from human preferences; DPO optimises preference pairs directly without a separate reward model; GRPO-style methods use group-relative rewards, prominent in reasoning-model training with verifiable rewards. Distillation transfers a teacher's behaviour into a cheaper student, bounded by teacher quality and data coverage. Synthetic data scales coverage of rare cases but can amplify teacher blind spots and contaminate evals if generated from eval-like prompts. PM decisions: which behaviour gap justifies which lever, data rights and provenance, eval gates per checkpoint, and rollback if alignment tax appears on other slices.

Frontier capabilities arrive as dials, not magic: compute budget, model tier, modality and autonomy each trade quality against cost, latency and risk. Product advantage comes from routing and packaging these dials per task and segment, with evals mapping the exchange rates. The failure pattern is uniform maximum capability — dearest, slowest, sometimes least accurate — or uniform minimum capability that wastes the frontier where it would differentiate.

## 7. Formal model (KaTeX)
$$
\mathcal{L}_{DPO}=-\log\sigma\left(\beta\log\frac{\pi_\theta(y_w|x)}{\pi_{ref}(y_w|x)}-\beta\log\frac{\pi_\theta(y_l|x)}{\pi_{ref}(y_l|x)}\right)
$$

DPO increases the margin between preferred y_w and dispreferred y_l relative to a reference policy; beta controls deviation strength.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a ticket-classification feature runs 2M requests/month on a frontier model at USD 0.02/request (USD 40,000/month) with long classification prompts. Prompting already achieves 91% accuracy. The team distils: frontier model labels 60,000 representative tickets, humans audit a sample (label agreement 94%), a small model fine-tunes on the cleaned set and reaches 90.2% accuracy at USD 0.0015/request. Monthly saving ≈ USD 37,000 against a one-off data/training/eval cost of USD 18,000 — payback under a month. Regression evals check rare categories and a new-language slice; two weak categories route back to the frontier model. When taxonomy changes quarterly, retraining is scheduled as routine maintenance, not a crisis.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: support tone/format failures 18% of eval. SFT on 4,000 curated examples cuts to 9%. DPO on 12,000 preference pairs from production edits cuts to 5.5% but refusal rate rises 1.8 points (alignment tax on borderline requests) — caught by slice eval, mitigated with refusal-boundary pairs. Distilling the tuned model into a smaller student retains 96% of quality at 38% serving cost. Total programme USD 46,000 including labelling; payback via escalation reduction in 5 weeks. Each lever was justified by a measured failure class, not applied as ritual.

## 9. Comparisons, trade-offs and failure modes
| Lever | Data needed | Cost profile | Best for | Risk |
|---|---|---|---|---|
| Prompting | Examples only | Per-request tokens | Fast iteration, changing requirements | Prompt bloat, inconsistency |
| RAG | Corpus + index | Retrieval infra | Fresh/private knowledge | Retrieval misses |
| SFT fine-tuning | Thousands of demos | Training + maintenance | Stable format/style/task behaviour | Forgetting, stale behaviour |
| DPO/RLHF | Preference pairs | Data + training complexity | Tone, helpfulness, refusal balance | Reward hacking, sycophancy |
| GRPO/verifiable RL | Checkable tasks | Compute-heavy | Reasoning, code, maths | Narrow optimisation |
| Distillation | Teacher outputs | Training once, cheap serving | High-volume cost/latency | Student ceiling, inherited errors |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Training before prompting | **Training before prompting:** commissioning fine-tuning for a problem a better prompt or retrieval fixes this week. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Noisy data at scale | **Noisy data at scale:** quantity worship; label errors teach confidently wrong behaviour. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Forgetting regressions | **Forgetting regressions:** target task improves, general/safety behaviour degrades unmeasured. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Synthetic echo chamber | **Synthetic echo chamber:** model trained on unfiltered own outputs amplifies blind spots. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Stale behaviour lock-in | **Stale behaviour lock-in:** fine-tuned model cannot adapt when policy/taxonomy changes; retraining cadence is a product commitment. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Training before prompting:** commissioning fine-tuning for a problem a better prompt or retrieval fixes this week.
- **Noisy data at scale:** quantity worship; label errors teach confidently wrong behaviour.
- **Forgetting regressions:** target task improves, general/safety behaviour degrades unmeasured.
- **Synthetic echo chamber:** model trained on unfiltered own outputs amplifies blind spots.
- **Stale behaviour lock-in:** fine-tuned model cannot adapt when policy/taxonomy changes; retraining cadence is a product commitment.

Governance follows training data: rights and consent for customer data used in fine-tuning, retention of training sets, and the ability to delete a customer's contribution — or retrain without it — belong in contracts before the first run. Evaluation independence matters too: teams that train on judge-approved synthetic data must keep human-labelled holdouts untouched, or reported gains measure agreement with the judge rather than user value. Budget for the second run, not just the first: taxonomy changes, policy updates, and model upgrades make retraining a recurring line item.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Capability demo impresses, unit cost unknown | Price per successful task by segment before roadmap commitment | Feature that cannot be sold profitably |
| Quality gain concentrated in hard slice | Route budget to hard slice; keep easy slice cheap | Uniform spend, diluted gain |
| New modality/model announced | Eval on own slices versus incumbent; migration cost counted | Churn without customer value |
| Autonomy increase proposed | Mandates, approvals, audit and liability design first | Capability outrunning authority |

## 11. Code / artefact

```python
# Route by predicted difficulty/stakes; measure the exchange rate per slice
def route(task, budget_table):
    difficulty = predict_difficulty(task)        # calibrated classifier
    stakes = task.stakes                         # regulated / financial / casual
    tier = budget_table.select(difficulty, stakes)
    result = run(task, model=tier.model, thinking_budget=tier.budget,
                 tools=tier.tools, approval=tier.approval_required)
    log(task, tier, result.quality_signals, result.cost_usd, result.latency_s)
    return result

# Weekly: re-estimate accuracy/cost/latency per tier and slice;
# move thresholds only through eval gates, never by anecdote.
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| failure-class rate before/after | Directly tied to rlhf / dpo / grpo and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| alignment-tax slices | Directly tied to distillation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| student vs teacher quality gap | Directly tied to synthetic data and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| data provenance/rights status | Directly tied to rlhf / dpo / grpo and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost per quality point gained | Directly tied to distillation and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Prompt, RAG, or fine-tune?** A: Prompt for behaviour you are still discovering, RAG for knowledge that changes, fine-tune/distil for stable high-volume behaviour where unit economics or consistency justify training and maintenance.
**Q: DPO versus RLHF?** A: DPO learns directly from preference pairs, simpler and stable; RLHF's reward model plus RL can squeeze more on open-ended quality at higher complexity — data quality matters more than the choice.
**Q: When does distillation pay?** A: High volume, stable task, teacher quality sufficient: saving per request × volume versus data/training/eval/retraining costs.
**Q: Synthetic data risks?** A: Inherited errors, diversity collapse, contamination of evals; filter with verifiers, mix real data, hold out human evals.
**Q: How do you validate a post-trained model?** A: Target-task gain, general-ability and safety regression suites, slice analysis, then gated rollout with version attribution.

**Q: How do you price a capability dial?** A: Map quality/cost/latency curves per segment, package tiers around willingness to pay for outcomes, and protect margin with routing and fair-use bands.

**Q: What evidence justifies adopting a new model/modality?** A: Slice-level eval gains on production-shaped tasks, total cost per success, latency, risk review and migration/rollback plan — not benchmark headlines.

**Q: Where does human approval belong?** A: Proportional to irreversibility, amount and error cost; deterministic policy enforcement outside the model, with approval UX measured for fatigue.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Thinking budget x4 lifts hard-slice accuracy 84 to 89%, easy slice flat. Routing decision?

**Solution.** Allocate high budget only to predicted-hard tasks; blended gain retained at fraction of cost. Validate difficulty classifier calibration.

**Problem 2.** Outcome pricing at USD 1.00/resolution, success 55%, serve cost USD 0.42/chat. Margin?

**Solution.** Revenue per chat = 0.55; margin before support/risk = USD 0.13/chat. Sensitivity to success rate and case mix decides viability.

**Problem 3.** Local model quality -5 points, cloud cost avoided USD 0.008/request, privacy-sensitive segment. Default?

**Solution.** Local-first for that segment if quality floor holds and escalation path exists; segment defaults may legitimately differ.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for post-training levers for pms and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Ladder: prompt → RAG → SFT → preference optimisation → verifiable RL → distillation.
- Data quality over quantity; preference pairs must match the product rubric.
- Train when volume × saving beats data+training+eval+maintenance.
- Every run is a model version: target gain plus forgetting/safety regressions.
- Synthetic data needs filtering and human-held-out evals.
- Split the bundle: RLHF / DPO / GRPO; Distillation; Synthetic data — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Rafailov et al., Direct Preference Optimization, NeurIPS 2023 (arXiv:2305.18290).
- Shao et al., DeepSeekMath / Group Relative Policy Optimization, 2024 (arXiv:2402.03300).
- Fedus et al., Switch Transformers, JMLR 2022 (arXiv:2101.03961) — sparse MoE routing.
- Verify current model capabilities, pricing and protocol/payment standards against provider primary documentation before committing; this layer changes fastest.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
