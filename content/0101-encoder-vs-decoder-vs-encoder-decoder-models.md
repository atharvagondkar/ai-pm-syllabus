---
title: Encoder vs Decoder vs Encoder–Decoder Models — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 101
---

# Encoder vs Decoder vs Encoder–Decoder Models — Complete Deep Dive

Transformer architectures come in three families: encoder-only (BERT) reads whole input bidirectionally for understanding; decoder-only (GPT/Llama) generates left-to-right with causal masking; encoder-decoder (T5, original Transformer) encodes source, decodes target with cross-attention for transformation tasks like translation/summarisation. Choice determines task fit, inference cost, context use, fine-tuning strategy and product behaviour. Decoder-only dominance in LLMs reflects scaling/generation versatility, not universal superiority: encoders remain efficient classifiers/retrievers, encoder-decoders strong structured transformation. This lesson derives masking/objectives per family, compares latency/cost, task mapping, multimodal variants, and selection criteria for PMs evaluating model proposals.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Encoder is reader who sees whole page before answering questions about it. Decoder is writer producing next word given previous words, cannot peek future. Encoder-decoder is translator: read source fully, write target consulting source via cross-attention. Bidirectional context helps understanding (word meaning from both sides); causal constraint enables generation and next-token pretraining at scale. Product mapping: classify/extract/embed → encoder; generate/chat/code → decoder; transform input→output with source grounding → encoder-decoder or decoder with prompt/context, trade-offs measured.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Input sequence to Encoder bidirectional / Decoder causal to Cross-attention if both to Task output" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Input sequence</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Encoder</tspan><tspan x="240" dy="16">bidirectional /</tspan><tspan x="240" dy="16">Decoder causal</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Cross-attention</tspan><tspan x="395" dy="16">if both</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Task output</tspan></text>
</svg>

*Figure 1: The working flow for encoder vs decoder vs encoder-decoder models — Input sequence → Encoder bidirectional / Decoder causal → Cross-attention if both → Task output. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\text{Encoder: } h_i=f(x_1,\dots,x_T)\ \forall i \quad\text{(bidirectional attention)}$$

No causal mask; each representation uses full context. Pretrain masked LM; fine-tune classification/NER/retrieval heads. Inference one forward pass, parallel.

$$\text{Decoder: } P(x)=\prod_t P(x_t\mid x_{<t}), \quad \text{causal mask } j\le i$$

Autoregressive factorisation; pretrain next-token prediction. Generation sequential decode with KV cache; prompt understanding causal (later tokens see earlier, not reverse).

$$\text{Enc-Dec: } P(y\mid x)=\prod_t P(y_t\mid y_{<t}, \text{Enc}(x)) \ \text{via cross-attention}$$

Source encoded bidirectionally once, decoder generates target attending source. Natural translation/summarisation/ASR; two stacks parameters/complexity.

$$\text{Inference cost: encoder } O(T^2d)\text{ once; decoder generate } O(S\cdot(T+S)d)\text{ with KV cache}$$

Encoder classification cheap single pass. Decoder generation cost per output token, latency serial. Encoder-decoder encode once + decode serial.

$$\text{Objective: MLM vs CLM vs span corruption (T5)}$$

Pretraining objective shapes representation: masked bidirectional, causal generative, denoising seq2seq. Fine-tuning/instruction data adapts each family beyond original niche.

### Derivation / step-by-step reasoning

1. Mask matrices define families: encoder full attention, decoder triangular causal, encoder-decoder self-causal + cross full source.
2. Objective derivation: MLM conditional pseudo-likelihood, CLM exact sequence likelihood factorisation, T5 span-corruption seq2seq denoising.
3. Task head mapping: pooled encoder classification, token encoder NER, decoder generation/structured output, enc-dec transformation.
4. Cost/latency: encoder parallel single pass; decoder prefill parallel + decode serial KV; enc-dec encode parallel + decode serial cross-attention.
5. Scaling history: decoder-only unified tasks via prompting/in-context learning, data/compute scaling, instruction tuning — versatility outweighed bidirectional efficiency for general assistants.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Encoder-only strengths

Classification, NER/extraction, retrieval embeddings, reranking, intent/sentiment: bidirectional understanding, fast single-pass, smaller models, calibrated heads. BERT/RoBERTa/DeBERTa, modern embedding encoders.

**Product implication.** Default encoder for understanding tasks at volume; LLM decoder overkill cost/latency often.

**Watch out.** Using giant decoder LLM for high-volume classification encoder solves cheaper/better calibrated.

### Decoder-only strengths

Generation, chat, code, reasoning, tool use, in-context learning, unified task interface via prompts. Causal LM scaling + instruction/RLHF alignment ecosystem.

**Product implication.** Default decoder for open-ended generation/agents; structured outputs constrained decoding.

**Watch out.** Expecting decoder embeddings/classification efficiency equal purpose-trained encoder without evaluation.

### Encoder-decoder strengths

Translation, summarisation, ASR, document transformation where source grounding/alignment matters; encoder reads source bidirectionally, decoder generates. T5/Whisper/BART families.

**Product implication.** Evaluate enc-dec for transformation quality/cost vs decoder prompting, especially multilingual/ASR.

**Watch out.** Assuming decoder-only always superior; task-specific bake-off decides.

### Multimodal variants

Vision encoder + decoder LLM (image caption/VQA), Whisper audio encoder-decoder, CLIP dual encoders retrieval. Modality encoders project into language space.

**Product implication.** Architecture diagram required vendor multimodal claims: encoders, fusion, decoder, training data.

**Watch out.** 'Multimodal model' claim without modality-specific evaluation slices.

### Fine-tuning and adaptation

Encoder fine-tune heads/full; decoder instruction/LoRA; enc-dec task fine-tune. Data needs, catastrophic forgetting, evaluation per family.

**Product implication.** Adaptation cost/data compared task bake-off, not architecture fashion.

**Watch out.** Full fine-tune decoder for classification label set encoder head learns from hundreds examples.

### Serving economics

Encoder batch throughput high, latency low. Decoder output-token serial cost dominates. Enc-dec encode amortised if multiple outputs/source reused.

**Product implication.** Cost per task at volume/latency SLA in selection criteria.

**Watch out.** Per-token pricing comparison ignoring encoder single-pass task cost.

## 4. Worked numerical example

Tasks: (A) classify 10M support tickets/day into 20 intents; (B) draft replies; (C) translate tickets EN↔Hindi; (D) semantic search tickets.

1. A encoder classifier: single forward pass, batch GPU throughput high, calibrated softmax, cost/ticket tiny. Decoder LLM per ticket slower/costlier, parsing/guardrails extra.
2. B decoder LLM generation with retrieval/context, human approval; output tokens drive cost/latency.
3. C encoder-decoder translation model or decoder LLM bake-off quality/cost/language slices; source grounding/alignment evaluated.
4. D bi-encoder embeddings + ANN + cross-encoder rerank; decoder LLM not retrieval engine itself.
5. Portfolio architecture: specialised encoders + decoder generator + retrieval cascade, each family where economics/quality win.

**Interpretation.** Architecture selection is task/economics portfolio decision. Decoder-only for generation, encoders for understanding/retrieval, encoder-decoder for transformation — bake-off on your data.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# Family selection sketch by task (bake-off on judged data decides)
tasks = {
 "intent_classification_10M_day": "encoder-only (BERT-like) + softmax head",
 "reply_drafting": "decoder-only LLM + RAG + human approval",
 "translation": "encoder-decoder vs decoder LLM bake-off",
 "semantic_search": "bi-encoder embeddings + cross-encoder rerank",
 "ner_extraction": "encoder token classification / decoder structured output",
}
for task, arch in tasks.items(): print(task, "->", arch)
# Evaluate: quality slices, latency p99, cost/task, calibration, failure modes.
```

- Bake-off same judged set, latency/cost constraints, segment/language slices per family.
- Encoder calibration/thresholding for classification decisions; decoder structured-output validation.
- Hybrid portfolio integration/logging/versioning governed as system.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Family | Attention | Pretrain | Best tasks | Cost profile |
|---|---|---|---|---|
| Encoder-only | Bidirectional | Masked LM | Classify/NER/embed/rerank | Single pass, cheap |
| Decoder-only | Causal | Next-token | Generate/chat/code/agents | Serial output tokens |
| Encoder-decoder | Bi + causal + cross | Denoising/seq2seq | Translate/summarise/ASR | Encode once + decode |
| Dual encoder | Separate towers | Contrastive | Retrieval matching | ANN scale |
| Cross-encoder | Joint pair | Relevance | Reranking | Per-pair expensive |

Map task to family by output type, context direction, volume/latency/cost, then bake-off. Unified decoder convenience versus specialised efficiency is quantified trade-off, not ideology.

### Diagnostics checklist

Before trusting any result on encoder vs decoder vs encoder-decoder models, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Decoder for everything.** Cost/latency/calibration waste on understanding tasks. Encoder bake-off.

**Encoder generation expectation.** Bidirectional encoder not autoregressive generator. Decoder/enc-dec for generation.

**Mask confusion.** Causal/bidirectional mismatch leakage or lost context. Architecture audit.

**Benchmark-only selection.** Domain/language/volume economics ignored. Judged bake-off.

**Multimodal claim vagueness.** No modality slices/architecture. Require diagram+evaluations.

## 8. PM decisions, metrics and launch judgment

- Task-family mapping in architecture proposals.
- Bake-off quality/latency/cost/calibration/slices same judged set.
- Portfolio hybrid design where families complement.
- Volume economics: cost/task at production scale.
- Migration/version governance per component.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present encoder vs decoder vs encoder-decoder models as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Encoder vs decoder masking?**

Encoder bidirectional full context understanding; decoder causal past-only generation. Objective MLM vs next-token.

**Q2. Why decoder-only dominates LLMs?**

Unified generation/prompting/in-context learning, scaling data/compute, instruction alignment ecosystem. Not universal task superiority.

**Q3. Encoder-decoder still relevant?**

Translation/summarisation/ASR transformation source grounding; Whisper/T5 evidence. Bake-off vs decoder.

**Q4. Classify 10M/day architecture?**

Encoder classifier single-pass batch, calibrated; decoder LLM cost/latency/parsing overkill unless labels fluid/few-shot.

**Q5. Cross-attention role?**

Decoder queries attend encoder source keys/values, aligning generated target to source content.

## 10. Practice problems with solutions

**Problem 1.** NER extraction family default?

**Solution.** Encoder token classification; decoder structured alternative bake-off.

**Problem 2.** Chat agent family?

**Solution.** Decoder-only causal generation + tools.

**Problem 3.** Translation source grounding mechanism?

**Solution.** Encoder bidirectional + decoder cross-attention.

**Problem 4.** Retrieval first stage?

**Solution.** Bi-encoder embeddings ANN.

**Problem 5.** Encoder inference passes for classification?

**Solution.** One parallel forward pass.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Encoder | Bidirectional understand, MLM |
| Decoder | Causal generate, next-token |
| Enc-Dec | Encode source, cross-attend decode |
| Economics | Encoder cheap pass, decoder serial tokens |
| Portfolio | Specialised + generator hybrid |
| Selection | Judged bake-off quality/cost/latency |

## 12. Mastery check

You have mastered encoder vs decoder vs encoder-decoder models when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Vaswani et al., Attention Is All You Need (2017): [https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)
- Devlin et al., BERT (2019): [https://arxiv.org/abs/1810.04805](https://arxiv.org/abs/1810.04805)
- Radford et al., GPT / Improving Language Understanding by Generative Pre-Training (2018): [https://openai.com/research/language-unsupervised](https://openai.com/research/language-unsupervised)
- Raffel et al., T5 / Exploring Transfer Learning with Unified Text-to-Text (2020): [https://arxiv.org/abs/1910.10683](https://arxiv.org/abs/1910.10683)
