---
title: behaviour change → fine-tuning
group: TRACK B — AI Product Management (core to frontier)
order: 142
---
# Behaviour change: fine-tuning

## Definition

Fine-tuning further trains a pretrained model on curated examples to change its behaviour: output format, tone, classification judgement, domain style, tool-use patterns, or task skill. It is the right mechanism when the problem is how the model behaves, not what it knows — knowledge belongs in retrieval or context, live data in tools. Methods range from full fine-tuning (all weights) to parameter-efficient adapters such as LoRA, and preference tuning (DPO and relatives) that optimises for chosen over rejected outputs. For a PM, fine-tuning is a commitment: data curation, training, evaluation, and re-training on every model upgrade.

## Intuition

Prompting is giving an employee instructions each morning; fine-tuning is training them for a month until the behaviour is habit. Habits are consistent and cheap to run — no long briefings — but slow to change, and training on last year's procedures bakes in last year's mistakes. You train for stable, repeated behaviour; you brief for changing facts.

## How it works

The decision sequence matters. First exhaust prompting and context: few-shot examples, better instructions, retrieval. Fine-tune when behaviour must be highly consistent at volume, prompts have grown long and expensive, latency matters, or the judgement pattern is easier to show in thousands of examples than describe in rules. Classic wins: classification/extraction formats, brand tone, domain-specific summarisation, small models matching frontier quality on one task.

Data quality dominates outcomes. Examples need correct, consistent outputs in the exact production format, coverage of edge cases, and deduplication; a few thousand excellent examples usually beat a hundred thousand noisy ones. Hold out a test set never trained on, and evaluate against the prompted baseline on task quality, format validity, safety, and general capability regression — fine-tuning can cause catastrophic forgetting, degrading skills outside the training distribution.

```
fine-tune when: behaviour stable + volume high + examples available + prompt cost/latency hurts
avoid when: knowledge changes often (use RAG) or behaviour still being discovered (use prompts)
costs: data curation + training + eval + retraining per base-model upgrade + serving
```

Serving choices interact: fine-tuned open models you host; provider fine-tuning on closed models with limited control and export. LoRA adapters can be swapped per tenant or task on one base model, enabling personalisation without full copies. Preference tuning shapes style and refusal behaviour where paired comparisons are easier to collect than perfect demonstrations.

## Diagram

```text
        [Need behaviour/format change?]
            |
            v
        [Knowledge change -> RAG/tools]
            |
            v
        [Behaviour change -> fine-tune]
            |
            v
        < Train + evaluate regression >
            |
            v
        [Deploy versioned model]
```

## Worked example

Hypothetical: a claims-triage classifier runs 3 million calls/month with a 1,800-token few-shot prompt on a mid-tier model: 89% accuracy, hypothetical $0.012/call. Fine-tuning a small open model on 25,000 labelled claims (human-verified, edge cases over-sampled) yields 91.5% accuracy at $0.0015/call self-hosted, with format validity near 100% and latency down 60%. Payback on data curation and training arrives in weeks at that volume. The same project at 5,000 calls/month would never pay back — prompting wins. When claim categories change next year, retraining is budgeted as a known cost. Hypothetical numbers; volume and stability decide.

Fine-tuning programmes need data governance equal to their technical rigour. Training examples may contain personal or customer data, requiring consent basis, scrubbing, retention limits, and deletion handling — noting that removing one person's influence from trained weights is not reliably possible, which argues for excluding sensitive data from training sets by design. Dataset versioning, label provenance, and bias audits across user groups belong in the release checklist. A fine-tune that improves average accuracy while degrading a minority language or region slice is a product regression, however good the headline number looks.

## Comparisons & trade-offs

| Mechanism | Changes | Strength | Weakness |
|---|---|---|---|
| Prompting/few-shot | Behaviour per request | Fast iteration, no training | Token cost, inconsistency |
| Fine-tuning | Behaviour in weights | Consistent, cheap at volume, fast | Data cost, forgetting, retraining |
| RAG/context | Knowledge per request | Fresh, citable, permissionable | Retrieval failure modes |
| Preference tuning | Style/judgement preferences | Learns from comparisons | Reward hacking, subtle drift |

A staged path de-risks the investment: prototype with prompting, collect production examples and corrections, fine-tune a small model offline and compare honestly, then shadow-deploy before serving traffic. Each stage can stop the project cheaply if gains do not materialise. Correction data from human reviewers is especially valuable training material because it concentrates on exactly the cases the current system gets wrong, provided reviewer consistency is checked first.

## Failure modes & traps

- Fine-tuning to teach facts that change, then serving stale knowledge confidently.
- Training on noisy or inconsistent labels; the model learns the noise faithfully.
- No held-out test set, so training accuracy masquerades as quality.
- Catastrophic forgetting: the tuned model loses general or safety behaviour.
- Fine-tuning before product behaviour is settled, freezing a draft.
- Forgetting retraining cost when the base model is deprecated or upgraded.

## Interview follow-ups

**Q1. Fine-tuning versus RAG?** Behaviour change versus knowledge access. Stable format/judgement at volume: fine-tune. Changing facts with citations: RAG. Often both.

**Q2. When do you not fine-tune?** Low volume, unsettled behaviour, scarce quality data, or knowledge problems masquerading as behaviour problems.

**Q3. How much data do you need?** Quality over quantity: thousands of consistent, edge-covering examples with a clean held-out set beat bulk noise.

**Q4. What regressions do you check?** General capability, safety/refusal behaviour, and format validity alongside task accuracy, versus the prompted baseline.

**Q5. What is the total cost picture?** Curation, training, evaluation, serving, and retraining per base-model change — amortised over call volume.

## Cheat sheet

- Behaviour → fine-tune; knowledge → RAG; live data → tools.
- Exhaust prompting first; fine-tune for consistency at volume.
- Data quality and edge coverage dominate outcomes.
- Held-out test set; check forgetting and safety regressions.
- Budget retraining on every base-model upgrade.
