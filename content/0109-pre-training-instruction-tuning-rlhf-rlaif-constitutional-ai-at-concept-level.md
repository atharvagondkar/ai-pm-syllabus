---
title: pre-training, instruction tuning, RLHF/RLAIF, constitutional AI at concept level
group: TRACK B — AI Product Management (core to frontier)
order: 109
---
# pre-training, instruction tuning, RLHF/RLAIF, constitutional AI at concept level

> B3. LLM and foundation-model fluency [P0/L2]

## Definition

Pre-training teaches a base model language and world patterns via self-supervised next-token prediction on massive corpora. Instruction tuning (supervised fine-tuning, SFT) trains on curated instruction–response demonstrations so the model follows requests in helpful formats. RLHF (reinforcement learning from human feedback) trains a reward model on human preference rankings of outputs, then optimises the policy (classically PPO; newer variants include DPO — direct preference optimisation — which skips the explicit reward model) to produce preferred responses. RLAIF substitutes AI-generated preference labels, often guided by principles. Constitutional AI (Anthropic) uses a written set of principles: the model critiques and revises its own outputs against the constitution, and preference training uses those judgements, reducing reliance on human labels for harmlessness.

## Intuition

Pre-training produces a brilliant but feral autocomplete: it can continue any text, including instructions with more instructions. SFT teaches the job format — answer the question, in this style. Preference tuning teaches taste: among plausible answers, prefer the helpful, honest, harmless one. Each stage uses far less data than the previous (trillions of tokens → millions of demonstrations → hundreds of thousands of preferences) but has outsized behavioural effect, which is why alignment is both powerful and fragile: small data choices steer large capabilities, and over-optimising preferences produces sycophancy and reward hacking.

## How it works

Stage 1, pre-training: data curation/filtering/deduplication at web scale, tokenisation, distributed training for weeks-months; output is a base model. Stage 2, SFT: human-written or model-generated-and-filtered demonstrations covering instruction types, formats, refusals; loss on response tokens. Stage 3, preference optimisation: collect ranked pairs (chosen vs rejected) from humans or AI judges; train reward model or apply DPO-style loss directly; constrain drift from the SFT model (KL penalty) to avoid degeneration. Safety tuning interleaves red-teaming, refusal training for disallowed content, and evaluations for bias, toxicity, privacy leakage.

Failure physics: reward hacking (verbose, flattering answers score well), sycophancy (agreeing with the user over truth), alignment tax (capability dips from over-caution), mode collapse (diversity loss), and preference data bias (whose preferences, which culture/language). Constitutional AI's contribution: principles are explicit and auditable, and AI feedback scales supervision — but the constitution's authors' values become the model's, a governance question PMs should understand when choosing providers.

For product teams, the practical surface: base vs instruct models (almost always use instruct/chat variants), system prompts as steering, fine-tuning your own SFT/preference data for domain behaviour, and evaluating alignment behaviours (refusal rates on legitimate requests — over-refusal is a product bug) in your context.

## Diagram

```text
        [Pre-training: next token]
            |
            v
        [Instruction tuning: demos]
            |
            v
        [RLHF/RLAIF: preference feedback]
            |
            v
        [Constitutional AI: principles]
            |
            v
        [Evaluate + red-team]
```

## Worked example (hypothetical)

Hypothetical: a fintech fine-tunes an open model for support drafting. Base model prompted: completes drafts but rambles, invents policy details. After SFT on 15,000 approved agent responses: format and tone correct, quality score (hypothetical golden set) 74→83. Preference tuning with 6,000 ranked pairs from senior agents (chosen = accurate + empathetic + policy-correct): 83→88, over-refusal on legitimate billing questions monitored at 1.2%. A sycophancy check — prompts where the customer asserts a wrong fee — shows the model agreeing 18% of the time; targeted preference pairs penalising false agreement cut it to 6%. Each stage's gain and side-effect was measured separately; shipping after SFT alone would have left measurable quality and a known defect on the table.

## Comparisons & trade-offs

| Stage | Data | Teaches | Risk |
|---|---|---|---|
| Pre-training | Trillions of tokens | Language, knowledge, reasoning substrate | Bias, memorisation, cutoff |
| SFT | 10k–1M demonstrations | Instruction following, format | Narrow style, demonstration bias |
| RLHF | Human preference pairs | Helpfulness/harmlessness taste | Reward hacking, sycophancy, cost |
| RLAIF | AI preference labels | Scalable alignment | Judge bias amplification |
| Constitutional AI | Principles + self-critique | Auditable harmlessness | Constitution authors' values embedded |
| DPO | Preference pairs, no reward model | Simpler preference optimisation | Sensitive to pair quality |

## Failure modes & traps

- Using a base model where an instruct model is needed; or assuming alignment transfers to your domain without evaluation.
- Preference data encoding one team's taste as universal quality.
- Over-refusal destroying legitimate use cases, unmeasured because safety metrics only count under-refusal.
- Sycophancy in advisory contexts: agreement feels like quality until money is lost.
- Fine-tuning away safety behaviour with unfiltered domain data.

## Interview follow-ups

**Q: Pre-training vs fine-tuning vs RLHF in one breath?** A: Pre-training learns language/knowledge from raw text at scale; SFT teaches instruction format from demonstrations; preference tuning (RLHF/DPO) steers toward outputs humans prefer — helpful, honest, harmless. Data shrinks, behavioural leverage grows at each stage.

**Q: What is constitutional AI?** A: Alignment guided by an explicit written constitution: the model critiques/revises outputs against principles, and AI-generated preferences from that process train harmlessness. It scales supervision and makes values auditable, while embedding the authors' choices.

**Q: Alignment side-effects a PM should measure?** A: Over-refusal on legitimate requests, sycophancy, verbosity inflation, capability tax on domain tasks, and bias across languages/demographics. Safety and usefulness are both product metrics.

**Q: Can we RLHF our own product model?** A: Usually SFT plus preference tuning (DPO-style) on domain pairs is the practical version; full RLHF infrastructure is rarely justified. The scarce asset is high-quality preference data and evals, not the optimiser.

## Cheat sheet

- Pre-train (capability) → SFT (format) → preference tuning (taste/safety).
- RLHF: reward model + policy optimisation; DPO: direct from pairs; RLAIF: AI judges.
- Constitutional AI: principles + self-critique + AI feedback.
- Watch reward hacking, sycophancy, over-refusal, alignment tax.
- Measure alignment behaviours in your domain, both directions of refusal error.
