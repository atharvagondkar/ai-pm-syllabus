---
title: Training foundation models, research-level maths/proofs, CUDA/kernel optimisation, novel architecture research, long cer
group: TRACK E — Interview and Career Execution
order: 288
---
# Training foundation models, research-level maths/proofs, CUDA/kernel optimisation, novel architecture research, long cer

## Definition

Some topics sit outside the AI PM role's required depth: training foundation models from scratch, research-level mathematics and proofs, CUDA kernel optimisation, and novel architecture research. Recognising this boundary — what to understand conceptually, what to leave to specialists, and how to work credibly with the people who do it — is itself a professional skill. This page defines that boundary and the awareness level worth maintaining.

## Intuition

AI PMs are hired for product judgement about model behaviour: capability, cost, latency, quality, and risk. Research scientists and ML systems engineers are hired for advancing the models and the infrastructure beneath them. Confusing the two produces two failure modes: PMs who cannot converse with specialists and therefore cannot scope or prioritise, and PMs who perform technical depth they do not have and lose credibility with exactly the partners they need. The target is informed respect — enough understanding to ask sharp questions and price trade-offs, without pretending to do the research.

## Diagram

```text
Own: evals, model selection, cost/latency, launch gates
Converse: training stages, scaling, context -- do not fake research depth
```

## How it works

Maintain three tiers of knowledge:

```
Tier 1 - Own it:      eval design, model selection, cost/latency trade-offs,
                      data quality, launch gates, error analysis
Tier 2 - Converse:    training stages (pretraining, instruction tuning,
                      preference optimisation), scaling behaviour, context
                      limits, quantisation, serving basics, fine-tuning vs RAG
Tier 3 - Recognise:   novel architectures, proof-level theory, kernel
                      optimisation, distributed-training internals,
                      research-level optimisation mathematics
```

Tier 2 fluency has concrete content. Know what pretraining produces and why instruction tuning changes behaviour; why preference optimisation (RLHF, DPO and successors) trades helpfulness against harmlessness; what scaling laws imply for capability-versus-cost planning; why inference cost is dominated by memory bandwidth and KV cache; what quantisation does to quality; and when fine-tuning beats retrieval. That is enough to evaluate vendor claims, plan roadmaps around model generations, and understand engineering estimates.

Working with specialists: bring problem framing, user evidence, eval criteria, and business constraints; ask about uncertainty, failure modes, and what evidence would change their recommendation. Never bluff in technical reviews — "I do not know; walk me through the implication for latency" builds more standing than a misused term. If a role genuinely requires research depth, it is a different job family; recognising that in targeting saves everyone time.

## Worked example (hypothetical)

Hypothetical scenario: engineering proposes a custom fine-tune versus a larger hosted model for document extraction. Tier-2 PM contribution: frame the decision — quality target 94% field accuracy on the golden set, cost ceiling per document, latency budget, data sensitivity constraints. Ask specialist questions: How much labelled data does the fine-tune need, and what does error analysis say about the remaining failures? What is the hosted model's accuracy at the same eval, and its cost at projected volume? What breaks when document formats drift, and who retrains? The PM owns the decision criteria, the eval, and the business case; specialists own training approach and serving optimisation. The decision — hosted model now, fine-tune when volume justifies it — is defensible in both product and technical reviews, without the PM claiming kernel-level expertise.

## Comparisons & trade-offs

| Depth | PM value | Risk |
| --- | --- | --- |
| No technical fluency | Cannot scope or prioritise AI work | Vendor/engineering capture |
| Tier 2 conversational fluency | Sharp questions, priced trade-offs | Must keep current as field moves |
| Performed research depth | Impresses non-specialists briefly | Credibility collapse with specialists |
| Genuine research background | Valuable in research-adjacent PM roles | May be pulled into non-PM work |

Trade-off: learning time allocation. Every hour on proof-level theory is an hour not spent on evals, users, or domain depth — the areas where PM differentiation actually occurs. Tier 2 maintenance through reading model releases, eval literature, and post-mortems gives most of the benefit at a fraction of the cost.

## Failure modes & traps

- **Bluffing terminology** in technical reviews; specialists detect it instantly.
- **Under-scoping specialist work:** assuming training or optimisation is quick because demos are.
- **Over-specifying solutions:** dictating architecture instead of criteria and constraints.
- **Ignoring cost/latency physics:** roadmaps that assume frontier quality at small-model prices.
- **Targeting research roles** whose core requirement is publications or kernel work.
- **Neglecting Tier 2 currency:** last year's model landscape presented as current.
- **Dismissing research constraints** as engineering excuses rather than priced trade-offs.

## Interview follow-ups

**Q: "How technical are you?"**
Model answer: precise tiering — own evals and model selection, converse on training and serving, defer on research internals — with an example of each.

**Q: "Explain how instruction tuning changes a base model."**
Model answer: base model predicts text; instruction tuning on demonstration data teaches it to follow instructions and adopt assistant behaviour; preference optimisation then shapes which responses are favoured.

**Q: "When would you fine-tune instead of using retrieval?"**
Model answer: behaviour and format consistency, latency or cost at scale, and stable task definitions favour fine-tuning; changing knowledge and citation needs favour retrieval.

**Q: "What drives inference cost?"**
Model answer: model size, token volume, memory bandwidth for KV cache, batching efficiency, and latency targets — hence cost per task, not per call, is the planning unit.

**Q: "How do you work with research scientists?"**
Model answer: bring problem, evidence, eval criteria, and constraints; ask about uncertainty and falsifying evidence; never bluff.

## Cheat sheet

- Own: evals, model selection, cost/latency, launch gates, error analysis.
- Converse: training stages, scaling, quantisation, serving, fine-tune vs RAG.
- Recognise and defer: novel architectures, proofs, CUDA/kernel work.
- Bring criteria and constraints to specialists; ask what would change their mind.
- Never bluff terminology; informed questions build standing.
- Allocate learning time where PM differentiation actually happens.
