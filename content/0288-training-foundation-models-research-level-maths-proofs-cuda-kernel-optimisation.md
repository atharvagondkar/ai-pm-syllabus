---
title: Training foundation models, research-level maths/proofs, CUDA/kernel optimisation, novel architecture research, long cer
group: TRACK E — Interview and Career Execution
order: 288
---

# Training foundation models, research-level maths/proofs, CUDA/kernel optimisation, novel architecture research, long cer

Some topics sit outside the AI PM role's required depth: training foundation models from scratch, research-level mathematics and proofs, CUDA kernel optimisation, and novel architecture research. Recognising this boundary — what to understand conceptually, what to leave to specialists, and how to work credibly with the people who do it — is itself a professional skill. This page defines that boundary and the awareness level worth maintaining.

**Version check (December 2026).** No single version pins this topic; pin instead the scaling-law, architecture and kernel papers you cite, and re-verify GPU generations, precision formats and cloud prices before quoting them, because all three move quarterly.

Frontier capability is now bought, rented and occasionally built, and the PM who cannot separate a training-run decision from a serving decision will misprice both. The 2024-2026 shift is not simply bigger models: it is reasoning-time compute, synthetic data, distillation into small specialists, and kernel-level efficiency deciding what is economically shippable. Treat every claim in this area as a claim about a budget — parameters, tokens, FLOPs, memory bandwidth, wall-clock and dollars — and ask which budget is actually binding before accepting a roadmap date.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Training foundation models, research-level maths/proofs, CUDA/kernel optimisation, novel architecture research, long cer flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Data + compute</tspan><tspan x="85" dy="15">budget</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Training run</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Checkpoint</tspan><tspan x="395" dy="15">evals</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Distil / serve</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Training is a budget-allocation problem whose output only matters once distilled, evaluated and served inside a product cost envelope. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

AI PMs are hired for product judgement about model behaviour: capability, cost, latency, quality, and risk. Research scientists and ML systems engineers are hired for advancing the models and the infrastructure beneath them. Confusing the two produces two failure modes: PMs who cannot converse with specialists and therefore cannot scope or prioritise, and PMs who perform technical depth they do not have and lose credibility with exactly the partners they need. The target is informed respect — enough understanding to ask sharp questions and price trade-offs, without pretending to do the research.

Hold three budgets in your head at once. The statistical budget asks whether data and compute are balanced for the loss you want; the systems budget asks whether memory capacity and bandwidth let the hardware actually deliver those FLOPs; the product budget asks whether the resulting capability, latency and cost clear a user-visible bar. Most failed plans optimise one budget while silently violating another, so name the binding constraint first and revisit it whenever scale, precision or sequence length changes.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Scaling laws and compute-optimal allocation

Chinchilla-style laws relate loss to parameters, tokens and compute, and warn that many large models were under-trained. The PM translation: for a fixed budget, a smaller model trained on more tokens often beats a larger starved one, and inference cost then favours the smaller model for its whole life.

### Data as the real moat and bottleneck

Deduplication, filtering, mixture ratios, synthetic data and licence provenance decide quality more than marginal architecture tweaks. Budget for data engineering and legal review as first-class line items; a run poisoned by duplicated or unlicensed data is unrecoverable spend.

### Architecture research vs product engineering

Novel attention variants, mixture-of-experts routing and state-space hybrids are research bets with publication timelines. Product teams should adopt them after independent replication and serving support exist, and should price the option value honestly against a proven dense transformer.

### CUDA kernels and memory bandwidth

FlashAttention-style IO-aware kernels, fused operations and low-precision formats exist because HBM bandwidth, not arithmetic, is usually binding. A PM need not write kernels, but must know that sequence length, batch shape and precision choices change cost by multiples, not percentages.

### Post-training: SFT, preference optimisation, distillation

Instruction tuning, RLHF/DPO-style preference methods and distillation into small specialists convert a base model into a product behaviour. This is where most PM leverage sits: data quality, rubric design and eval gates here move user-visible quality more than another pre-training run.

### Certifications and research credentials

Long certificates and publication records signal depth for research roles but are weak proxies for product judgment. For an AI PM path, a shipped system with evals, cost maths and a written postmortem usually outranks credential accumulation; pursue credentials only when a target role explicitly screens for them.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
C \approx 6ND, \qquad L(N,D) = E + \frac{A}{N^{\alpha}} + \frac{B}{D^{\beta}}
$$

Here $C$ is training compute in FLOPs, $N$ parameters, $D$ training tokens, and $L$ the loss with irreducible term $E$. The $6ND$ approximation counts forward plus backward passes. The decision content is the trade-off inside a fixed $C$: raising $N$ forces $D$ down, and the exponents say where the optimum sits. Always add serving cost over the model's life before declaring a run compute-optimal.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical scenario: engineering proposes a custom fine-tune versus a larger hosted model for document extraction. Tier-2 PM contribution: frame the decision — quality target 94% field accuracy on the golden set, cost ceiling per document, latency budget, data sensitivity constraints. Ask specialist questions: How much labelled data does the fine-tune need, and what does error analysis say about the remaining failures? What is the hosted model's accuracy at the same eval, and its cost at projected volume? What breaks when document formats drift, and who retrains? The PM owns the decision criteria, the eval, and the business case; specialists own training approach and serving optimisation. The decision — hosted model now, fine-tune when volume justifies it — is defensible in both product and technical reviews, without the PM claiming kernel-level expertise.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a team has $C = 1.2 \times 10^{22}$ FLOPs. Option A trains $N = 10^{10}$ parameters; then $D = C/(6N) = 1.2\times10^{22}/(6\times10^{10}) = 2\times10^{11}$ tokens, a tokens-per-parameter ratio of 20, near Chinchilla-optimal. Option B doubles $N$ to $2\times10^{10}$, halving $D$ to $10^{11}$ tokens (ratio 5) and doubling inference cost forever. Unless evals prove B better on the target tasks, A wins twice: better-trained and cheaper to serve. The PM artefact is this one-page budget with eval checkpoints, not a parameter-count headline.

## 5. Code and artefacts

```python
def tokens_for_budget(flops, params):
    return flops / (6 * params)          # C approx 6ND

def lifetime_cost(train_flops, params, queries, price_per_flop):
    infer_flops = 2 * params * queries   # rough forward-pass cost
    return (train_flops + infer_flops) * price_per_flop

for n in (7e9, 13e9, 70e9):
    d = tokens_for_budget(1.2e22, n)
    print(f"{n:.0e} params -> {d:.2e} tokens, ratio {d/n:.1f}")
```

The code is deliberately rough: its job is to force the allocation conversation before a run is approved. Real planning adds utilisation (model FLOPs utilisation rarely exceeds half of peak), checkpointing overhead, failed-run contingency and the serving term, which dominates once query volume is large. Ask engineering which of those terms they have measured rather than assumed.

## 6. Options, comparisons and trade-offs

| Depth | PM value | Risk |
| --- | --- | --- |
| No technical fluency | Cannot scope or prioritise AI work | Vendor/engineering capture |
| Tier 2 conversational fluency | Sharp questions, priced trade-offs | Must keep current as field moves |
| Performed research depth | Impresses non-specialists briefly | Credibility collapse with specialists |
| Genuine research background | Valuable in research-adjacent PM roles | May be pulled into non-PM work |

Trade-off: learning time allocation. Every hour on proof-level theory is an hour not spent on evals, users, or domain depth — the areas where PM differentiation actually occurs. Tier 2 maintenance through reading model releases, eval literature, and post-mortems gives most of the benefit at a fraction of the cost.

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Bluffing terminology** in technical reviews; specialists detect it instantly.
- **Under-scoping specialist work:** assuming training or optimisation is quick because demos are.
- **Over-specifying solutions:** dictating architecture instead of criteria and constraints.
- **Ignoring cost/latency physics:** roadmaps that assume frontier quality at small-model prices.
- **Targeting research roles** whose core requirement is publications or kernel work.
- **Neglecting Tier 2 currency:** last year's model landscape presented as current.
- **Dismissing research constraints** as engineering excuses rather than priced trade-offs.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Your decisions are portfolio decisions: build versus rent capability, which behaviours to post-train, what eval evidence justifies a larger run, and when distillation to a specialist beats a frontier call. Refuse plans stated only in parameters or benchmark points; require the budget table, data provenance, checkpoint eval plan, serving cost per successful task and the kill criteria if intermediate checkpoints miss.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Loss vs scaling-law prediction | Run is on the expected curve | Investigate data or optimisation if a checkpoint misses by a pre-agreed margin |
| Downstream eval slices | Capability users feel | No scale-up decision on aggregate benchmark alone |
| Model FLOPs utilisation | Hardware actually used | Below target means systems work beats more GPUs |
| Serving cost per successful task | Lifetime economics | Distil or reroute if frontier tier is not earning its premium |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: review checkpoint evals against scaling predictions at fixed compute fractions, with pre-agreed continue, adjust or kill criteria; audit data mixture and licence provenance before each major run; and re-price serving economics whenever precision, kernel or hardware choices change. Research programmes fail by drift — small unreviewed deviations compounding — so the cadence exists to force explicit decisions while they are still cheap.

Decision checklist for this topic:

- Verify loss vs scaling-law prediction — run is on the expected curve; enforce: investigate data or optimisation if a checkpoint misses by a pre-agreed margin.
- Verify downstream eval slices — capability users feel; enforce: no scale-up decision on aggregate benchmark alone.
- Verify model flops utilisation — hardware actually used; enforce: below target means systems work beats more gpus.
- Verify serving cost per successful task — lifetime economics; enforce: distil or reroute if frontier tier is not earning its premium.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Should we train our own foundation model?**

Model answer: Almost never at PM scope: compare the full lifetime cost — data, run, failures, post-training, serving, talent — against renting frontier capability and spending the difference on proprietary data, evals and distribution. Train only when a measured capability gap, data-residency constraint or unit-economics proof survives that comparison.

Follow-up to expect: What evidence would change your mind? A checkpoint-level eval gap on your tasks plus serving maths that still wins after utilisation and contingency.

**Q2. Why do kernel and precision choices matter to a PM?**

Model answer: Because they set the feasible product: context length, latency, batch economics and price. IO-aware attention and FP8-style inference can change cost per token by multiples, which changes pricing and which features are viable. I would ask which resource is binding — compute, memory capacity or bandwidth — before approving capacity.

Follow-up to expect: How would you verify a claimed 3x speedup? Same model, same sequence and batch shape, quality evals at the new precision, and p95 latency under production-like load.

### Rapid-fire follow-ups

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

## 10. Practice problems with solutions

**Problem 1.** A run uses $N=7\times10^9$, $D=1.4\times10^{11}$. Estimate $C$ and the token ratio.

Solution: $C\approx6ND=6\times7\times10^9\times1.4\times10^{11}=5.88\times10^{21}$ FLOPs; ratio $D/N=20$, roughly compute-optimal by Chinchilla heuristics.

**Problem 2.** Inference will serve $10^{12}$ tokens over the model life. Compare forward FLOPs for 7B vs 70B.

Solution: Forward cost is about $2N$ per token: $1.4\times10^{22}$ vs $1.4\times10^{23}$ FLOPs. The 10x serving gap usually dwarfs one-off training differences, favouring distillation.

**Problem 3.** A vendor claims a novel architecture halves cost. Your first three checks?

Solution: Independent replication, serving-stack support at your sequence lengths, and quality evals on your slices at equal cost — not equal parameters.

## 11. Cheat sheet

- Own: evals, model selection, cost/latency, launch gates, error analysis.
- Converse: training stages, scaling, quantisation, serving, fine-tune vs RAG.
- Recognise and defer: novel architectures, proofs, CUDA/kernel work.
- Bring criteria and constraints to specialists; ask what would change their mind.
- Never bluff terminology; informed questions build standing.
- Allocate learning time where PM differentiation actually happens.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Scaling laws and compute-optimal allocation, Data as the real moat and bottleneck, Architecture research vs product engineering, CUDA kernels and memory bandwidth, Post-training, Certifications and research credentials); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Hoffmann et al., Training Compute-Optimal Large Language Models (Chinchilla): [https://arxiv.org/abs/2203.15556](https://arxiv.org/abs/2203.15556)
- Kaplan et al., Scaling Laws for Neural Language Models: [https://arxiv.org/abs/2001.08361](https://arxiv.org/abs/2001.08361)
- Dao et al., FlashAttention: [https://arxiv.org/abs/2205.14135](https://arxiv.org/abs/2205.14135)
