---
title: Post-training levers for PMs: RLHF, DPO, GRPO, distillation & synthetic data
group: Latest — Dec 2026 update
order: 403
---
# Post-training levers for PMs: RLHF, DPO, GRPO, distillation & synthetic data

> L12. Latest model & product landscape (2026)

## Definition
Post-training is everything done to a pretrained base model to shape behaviour: instruction tuning, preference optimisation (RLHF, DPO and variants), reinforcement learning with verifiable rewards (GRPO-class methods), distillation into smaller models, and training on synthetic data. For PMs, these are levers with different data requirements, costs, and risks, to be weighed against prompting and RAG before commissioning any training run.

## Intuition
Pretraining is a broad education; post-training is job training. Prompting is handing the employee a checklist; RAG is giving them the company wiki; fine-tuning is months of supervised practice until the behaviour is habitual. Habits are powerful and expensive to change — choose them for stable, high-volume behaviours.

## Diagram

```text
base model --> instruction tuning --> preference opt.
               (RLHF / DPO / GRPO) --> distillation to small model
  each lever: data + eval + maintenance cost vs per-request saving
```

## How it works / Formal theory
The lever ladder by commitment: prompting (instant, reversible, per-request token cost), RAG (fresh knowledge, retrieval complexity), fine-tuning on demonstrations (supervised fine-tuning; teaches format and style reliably, knowledge less so), preference optimisation (DPO: learn from chosen/rejected pairs directly; RLHF: train a reward model from preferences, then optimise against it with RL — more moving parts, historically strong for open-ended quality), GRPO-class RL with verifiable rewards (maths/code correctness checked automatically; drives reasoning gains), and distillation (train a small model on a large model's outputs; capability per dollar at serving time). Data quality dominates quantity: a few thousand clean, representative, deduplicated examples usually beat a hundred thousand noisy ones, and preference pairs must reflect the actual product rubric. Synthetic data scales generation but risks model collapse and inherited blind spots if unfiltered; mix real data, filter by verifiers/judges with calibration, and hold out human-labelled evals. Every post-training run is a model version: eval for target-task gain, regression on general ability (catastrophic forgetting), safety behaviour, and slice effects before release. PM decision criteria: behaviour stability (will requirements change next month?), volume (training cost amortised over how many requests?), latency/cost saving from a smaller distilled model, data availability and rights, and whether prompting/RAG already reach the quality bar.

```
train if: volume × (per-request saving + quality value) > data + training + eval + maintenance
distillation saving example: frontier $0.09/task → distilled $0.012/task at 95% of quality
```

## Worked example
Hypothetical: a ticket-classification feature runs 2M requests/month on a frontier model at $0.02/request ($40,000/month) with long classification prompts. Prompting already achieves 91% accuracy. The team distils: frontier model labels 60,000 representative tickets, humans audit a sample (label agreement 94%), a small model fine-tunes on the cleaned set and reaches 90.2% accuracy at $0.0015/request. Monthly saving ≈ $37,000 against a one-off data/training/eval cost of $18,000 — payback under a month. Regression evals check rare categories and a new-language slice; two weak categories route back to the frontier model. When taxonomy changes quarterly, retraining is scheduled as routine maintenance, not a crisis.

## Comparisons & trade-offs
| Lever | Data needed | Cost profile | Best for | Risk |
|---|---|---|---|---|
| Prompting | Examples only | Per-request tokens | Fast iteration, changing requirements | Prompt bloat, inconsistency |
| RAG | Corpus + index | Retrieval infra | Fresh/private knowledge | Retrieval misses |
| SFT fine-tuning | Thousands of demos | Training + maintenance | Stable format/style/task behaviour | Forgetting, stale behaviour |
| DPO/RLHF | Preference pairs | Data + training complexity | Tone, helpfulness, refusal balance | Reward hacking, sycophancy |
| GRPO/verifiable RL | Checkable tasks | Compute-heavy | Reasoning, code, maths | Narrow optimisation |
| Distillation | Teacher outputs | Training once, cheap serving | High-volume cost/latency | Student ceiling, inherited errors |

## Failure modes & traps
- **Training before prompting:** commissioning fine-tuning for a problem a better prompt or retrieval fixes this week.
- **Noisy data at scale:** quantity worship; label errors teach confidently wrong behaviour.
- **Forgetting regressions:** target task improves, general/safety behaviour degrades unmeasured.
- **Synthetic echo chamber:** model trained on unfiltered own outputs amplifies blind spots.
- **Stale behaviour lock-in:** fine-tuned model cannot adapt when policy/taxonomy changes; retraining cadence is a product commitment.

Governance follows training data: rights and consent for customer data used in fine-tuning, retention of training sets, and the ability to delete a customer's contribution — or retrain without it — belong in contracts before the first run. Evaluation independence matters too: teams that train on judge-approved synthetic data must keep human-labelled holdouts untouched, or reported gains measure agreement with the judge rather than user value. Budget for the second run, not just the first: taxonomy changes, policy updates, and model upgrades make retraining a recurring line item.

## Interview follow-ups
**Q: Prompt, RAG, or fine-tune?** A: Prompt for behaviour you are still discovering, RAG for knowledge that changes, fine-tune/distil for stable high-volume behaviour where unit economics or consistency justify training and maintenance.
**Q: DPO versus RLHF?** A: DPO learns directly from preference pairs, simpler and stable; RLHF's reward model plus RL can squeeze more on open-ended quality at higher complexity — data quality matters more than the choice.
**Q: When does distillation pay?** A: High volume, stable task, teacher quality sufficient: saving per request × volume versus data/training/eval/retraining costs.
**Q: Synthetic data risks?** A: Inherited errors, diversity collapse, contamination of evals; filter with verifiers, mix real data, hold out human evals.
**Q: How do you validate a post-trained model?** A: Target-task gain, general-ability and safety regression suites, slice analysis, then gated rollout with version attribution.

## Cheat sheet
- Ladder: prompt → RAG → SFT → preference optimisation → verifiable RL → distillation.
- Data quality over quantity; preference pairs must match the product rubric.
- Train when volume × saving beats data+training+eval+maintenance.
- Every run is a model version: target gain plus forgetting/safety regressions.
- Synthetic data needs filtering and human-held-out evals.
