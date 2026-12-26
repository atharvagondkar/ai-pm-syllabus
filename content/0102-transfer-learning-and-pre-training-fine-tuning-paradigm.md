---
title: transfer learning and pre-training/fine-tuning paradigm
group: TRACK B — AI Product Management (core to frontier)
order: 102
---
# transfer learning and pre-training/fine-tuning paradigm

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition

Transfer learning reuses knowledge from a model trained on one task/domain to improve performance on another, typically with far less labelled data. The dominant paradigm: pre-train a large model on broad self-supervised objectives (next-token prediction, masked modelling, image-text contrastive learning), then adapt it via prompting (no weight updates), parameter-efficient fine-tuning (LoRA adapters), full fine-tuning on task data, or retrieval augmentation. Foundation models are pre-trained models intended as bases for many downstream adaptations.

## Intuition

Nobody teaches a new analyst language, arithmetic and world knowledge before their first task; you hire for general capability and train on your specifics. Pre-training is the general education — expensive, done once by labs with huge compute — and adaptation is onboarding. This inverted ML economics: capability is bought/rented via APIs or open weights, and the PM's scarce resources move to evaluation data, workflow integration and guardrails. The risk also inverts: you inherit the base model's biases, gaps and licence terms, and your differentiation must live in data, workflow and distribution rather than the model itself.

## How it works

Adaptation ladder, cheapest first. Prompting/few-shot: instructions plus examples in context; zero training, instant iteration, per-request token cost, behaviour can drift with model version changes. Retrieval augmentation: inject relevant documents at inference; updates knowledge without training. LoRA/PEFT: train small adapter matrices (often <1% of parameters) on task data; cheap, swappable per customer/task, base model frozen. Full fine-tuning: update all weights; maximum task fit and style control, highest cost and catastrophic-forgetting risk. Continued pre-training: train further on domain corpus (legal, medical, code) before fine-tuning; justified only with large domain data and budget.

Decision factors: labelled data volume/quality, latency/cost targets (fine-tuned small model often beats prompted giant on both), behaviour stability requirements, data privacy (fine-tuning on sensitive data vs sending prompts to an API), update frequency (knowledge that changes daily belongs in retrieval, not weights), and evaluation rigour — every adaptation needs a golden dataset to prove improvement over the prompted baseline.

Catastrophic forgetting and alignment tax: aggressive fine-tuning can degrade general capability and safety behaviour; evaluate broadly, not only on the target task. Licence and data-provenance terms for open-weight models constrain commercial use and distillation; read them before building on a base.

## Diagram

```text
        [Pre-train on broad data]
            |
            v
        [Adapt: prompt / fine-tune]
            |
            v
        [Evaluate on target task]
            |
            v
        [Guardrails + monitoring]
            |
            v
        [Update base model carefully]
```

## Worked example (hypothetical)

Hypothetical: a bank wants compliant drafting of customer letters. Baseline: frontier LLM with a detailed prompt and retrieved policy clauses — hypothetical quality score 82/100 on a 500-case golden set, cost $0.045/letter, occasional tone/format slips. LoRA fine-tune of an open 8B model on 20,000 approved historical letters: quality 88/100, cost $0.004/letter self-hosted, format compliance near-perfect, but knowledge of new policy must come via retrieval since weights freeze at training date. Full fine-tune of a larger model: quality 89/100 at 6× training cost — marginal gain, rejected. Decision: LoRA + retrieval + guardrail classifier, golden-set regression tests on every adapter or base-model change. The ladder was climbed only as far as evidence justified.

## Comparisons & trade-offs

| Adaptation | Cost to adopt | Per-request cost | Knowledge freshness | Behaviour control |
|---|---|---|---|---|
| Prompting | Minutes | Highest (long prompts) | Via retrieval | Moderate; version-sensitive |
| RAG | Days (index pipeline) | Medium | Excellent | Grounded, citable |
| LoRA fine-tune | Days + labelled data | Low (small model possible) | Frozen at training | High for style/format |
| Full fine-tune | Weeks, GPU budget | Low–medium | Frozen | Highest; forgetting risk |
| Continued pre-training | Large compute + corpus | Low–medium | Frozen | Domain depth |

## Failure modes & traps

- Fine-tuning to inject facts that change; weights are a bad database — use retrieval.
- No golden dataset, so "the fine-tune feels better" replaces measurement.
- Training on low-quality historical outputs, faithfully reproducing past mistakes at scale.
- Ignoring base-model licence, data residency and version-deprecation risk.
- Catastrophic forgetting: task score up, safety/general capability down, discovered by users.
- Prompting a giant model forever at high volume when a fine-tuned small model cuts cost 10×.

## Interview follow-ups

**Q: Prompt, RAG or fine-tune — how do you decide?** A: By what is missing. Missing knowledge that changes → RAG. Missing behaviour/format/style → fine-tune (LoRA first). Missing neither → prompt. Always against a golden-set baseline, considering per-request cost at volume and update cadence.

**Q: What data do you need to fine-tune well?** A: Hundreds to tens of thousands of high-quality input-output examples matching production distribution, plus a held-out golden set. Quality beats quantity; deduplicate, filter errors, and include edge cases and refusals you want preserved.

**Q: Risks of building on a foundation model?** A: Version changes altering behaviour, pricing/limit changes, inherited bias, licence constraints, data-privacy exposure via APIs. Mitigations: pin versions, regression evals, abstraction layer over providers, contractual terms, exit plan to open weights.

**Q: When is pre-training your own model justified?** A: Rarely: unique data at massive scale, strategic control requirements, and compute budget in the tens of millions plus the team to run it. For most products, adaptation of existing bases wins on time and cost.

## Cheat sheet

- Pre-train once (general capability), adapt cheaply (prompt → RAG → LoRA → full FT).
- Facts in retrieval, behaviour in weights, instructions in prompts.
- Golden dataset before adaptation; prove lift over prompted baseline.
- Fine-tuned small models often beat prompted giants on cost/latency.
- Watch forgetting, licence, version drift and data privacy.
