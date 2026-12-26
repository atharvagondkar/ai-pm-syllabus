---
title: encoder vs decoder vs encoder–decoder models
group: TRACK B — AI Product Management (core to frontier)
order: 101
---
# encoder vs decoder vs encoder–decoder models

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition

Encoder-only models (BERT, RoBERTa, DeBERTa, modern embedding models) read the full input bidirectionally and produce contextual representations, used for classification, extraction, ranking and embeddings. Decoder-only models (GPT family, Llama, Claude, Gemini-class LLMs) generate text left-to-right with causal attention, predicting the next token; they now dominate general-purpose AI products. Encoder–decoder models (original Transformer, T5, BART, Whisper) encode an input sequence and decode an output sequence with cross-attention, suiting transformation tasks: translation, summarisation, speech-to-text.

## Intuition

Encoders are readers: they see the whole page at once and answer questions about it. Decoders are writers: they produce one word at a time, each conditioned on everything before. Encoder–decoders are translators: read fully in one language/modality, write in another. The industry's centre of gravity moved to decoder-only because next-token prediction at scale turned out to be a universal interface — classification, extraction and reasoning can all be phrased as generation — and one model serving everything simplifies product architecture, even when a small encoder would be cheaper for a narrow task.

## How it works

Encoder-only: bidirectional attention (no causal mask), pre-trained with masked-language modelling (predict hidden tokens) or contrastive objectives for embeddings. Inference is one parallel pass — fast and cheap. Fine-tune a classification head on labelled data, or use embeddings for retrieval. Typical sizes: tens to hundreds of millions of parameters; run on CPU/small GPU; latency milliseconds.

Decoder-only: causal attention, pre-trained on next-token prediction over trillions of tokens, then instruction-tuned and preference-aligned. Generation is sequential: prefill processes the prompt in parallel, decode emits tokens one by one using the KV cache. Costs scale with input+output tokens; latency has time-to-first-token plus per-token rate. Capabilities: open-ended generation, few-shot learning via prompting, tool use, reasoning traces.

Encoder–decoder: encoder reads input bidirectionally; decoder generates with cross-attention to encoder outputs. Strong where input and output differ structurally and input must be fully understood before output begins: translation, summarisation, ASR (Whisper: audio encoder, text decoder). Training objectives include span corruption (T5) and denoising (BART).

Selection logic: fixed label set + labelled data + high volume → encoder classifier. Open-ended output, instructions, dialogue → decoder LLM. Structured transformation with paired training data → encoder–decoder or decoder with fine-tuning. Hybrid architectures are common: encoder embeddings for retrieval, decoder LLM for generation, small encoder classifiers as guardrails.

## Diagram

```text
[Architecture choice]
  +-- [Encoder-only: understand (BERT)]
  +-- [Decoder-only: generate (GPT)]
  +-- [Encoder-decoder: transform (T5)]
  +-- [Match task shape]
```

## Worked example (hypothetical)

Hypothetical: ticket intent classification, 5,000,000 tickets/month, 42 intents, 300,000 labelled examples. Option A, fine-tuned encoder (110M params): hypothetical accuracy 94.1%, latency 18ms, cost ~$0.02 per 1,000 tickets → $100/month compute. Option B, frontier decoder LLM prompted per ticket: accuracy 93.4%, latency 900ms, cost ~$1.80 per 1,000 → $9,000/month. Option C, small decoder fine-tuned: accuracy 94.6%, cost $0.35 per 1,000. The PM ships A for routing, uses the LLM only for drafting replies where generation is the product, and revisits if intents change faster than retraining cycles allow. Architecture choice is unit economics plus change rate, not fashion.

## Comparisons & trade-offs

| Family | Attention | Strength | Weakness | Examples |
|---|---|---|---|---|
| Encoder-only | Bidirectional | Fast, cheap, accurate classification/embeddings | Cannot generate | BERT, BGE embeddings |
| Decoder-only | Causal | General generation, prompting, reasoning | Sequential decode cost/latency | GPT, Llama, Claude |
| Encoder–decoder | Bidirectional + cross | Transformation tasks, ASR | Two stacks; less general ecosystem | T5, BART, Whisper |

## Failure modes & traps

- Using a frontier LLM for high-volume fixed-label classification an encoder does cheaper and faster.
- Expecting encoder models to generate or follow instructions; wrong tool family.
- Fine-tuning a decoder when prompting suffices, or prompting forever when fine-tuning would cut cost 10×.
- Ignoring decode latency in UX design: streaming output is a product requirement for chat.
- Assuming decoder-only won everywhere: embeddings, rerankers, ASR and guardrail classifiers remain encoder/encoder–decoder strongholds.

## Interview follow-ups

**Q: Why did decoder-only models take over?** A: Next-token prediction at scale yields general capability and a universal text interface; prompting replaces per-task training; one model simplifies products. Encoders still win narrow, high-volume understanding tasks on cost/latency.

**Q: Classification at scale: encoder or LLM?** A: With labelled data and fixed intents, a fine-tuned encoder is typically cheaper, faster and as accurate. LLM prompting wins when labels are scarce, intents change weekly, or reasoning over context is required. Often cascade: encoder first, LLM for low-confidence cases.

**Q: Where do encoder–decoder models still matter?** A: Speech recognition (Whisper), translation, and structured transformation with paired data. Cross-attention to a fully-encoded input suits those tasks; decoder-only models increasingly compete but have not erased the niche.

**Q: How does architecture affect latency design?** A: Encoders: single parallel pass, milliseconds. Decoders: prefill plus sequential decode — design for streaming, time-to-first-token budgets and output-length control. That difference shapes UX and cost.

Hybrid cascades deserve emphasis because they are how production systems usually look: an encoder classifies and routes, embeddings retrieve, a decoder generates, another small encoder acts as guardrail classifier on inputs and outputs. Each component is chosen for its cost/latency/quality point, and the interfaces between them — schemas, confidence thresholds, fallbacks — are where reliability is won. Interview answers that propose one giant model for every sub-task signal inexperience; answers that decompose by task family and volume signal production judgement.

## Cheat sheet

- Encoder = read/understand; decoder = write/generate; encoder–decoder = transform.
- Fixed labels + volume → encoder. Open output → decoder LLM. ASR/translation → enc–dec strong.
- Hybrid stacks (retrieve with encoder, generate with decoder) are the norm.
- Decode is sequential: stream output, budget tokens, watch KV cache.
- Choose on accuracy × cost × latency × change rate.
