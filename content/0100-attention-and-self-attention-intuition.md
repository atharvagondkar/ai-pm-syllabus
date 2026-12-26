---
title: attention and self-attention intuition
group: TRACK B — AI Product Management (core to frontier)
order: 100
---
# attention and self-attention intuition

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition

Attention is a mechanism for weighted information retrieval inside a neural network: a query vector expresses what a token is looking for, key vectors advertise what each token offers, and value vectors carry the content to be mixed. Scaled dot-product attention computes Attention(Q,K,V) = softmax(QKᵀ/√d_k)V. Self-attention applies this within one sequence — every token queries all tokens including itself. Multi-head attention runs several attention operations in parallel with different learned projections, letting the model track different relationship types (syntax, coreference, position) simultaneously. Causal masking in decoders prevents attending to future tokens during generation.

## Intuition

Think of a meeting where each person, before speaking, listens to everyone else with different intensity depending on relevance: the verb attends to its subject, the pronoun to the noun it replaces, "it" in "the trophy doesn't fit in the suitcase because it is too big" attends to trophy. Queries are questions, keys are labels on folders, values are folder contents; softmax turns match scores into weights summing to one, and the output is a weighted blend of contents. Stacked across layers and heads, these blends build contextual meaning. Attention weights are suggestive but not faithful explanations — high weight does not prove causal importance.

## How it works

Mechanics: input embeddings X projected to Q = XW_Q, K = XW_K, V = XW_V. Scores QKᵀ scaled by √d_k to keep softmax gradients healthy; mask applied (padding, causal); softmax row-wise; output = weights × V; heads concatenated and projected. Complexity O(n²d) for sequence length n — the root of context-window economics. Optimisations: FlashAttention (IO-aware exact attention, big speed/memory wins), grouped-query/multi-query attention (share K/V across heads, shrinking KV cache), sliding-window attention (attend locally), sparse/linear attention approximations.

Cross-attention: queries from one sequence, keys/values from another — how encoder–decoder models read the source while generating, and how multimodal models attend from text to image patches. Positional information enters via learned embeddings, sinusoidal encodings, or rotary embeddings (RoPE, now standard in LLMs, encoding relative position into Q/K rotations and extrapolating better to longer contexts).

Product relevance: context length limits, latency (prefill parallel, decode sequential), KV-cache memory per concurrent user, and failure modes like lost-in-the-middle (models attend less reliably to mid-context content) all trace back to attention mechanics. RAG design — chunk size, ordering, reranking — is applied attention management.

## Diagram

```text
        [Tokens -> Q, K, V projections]
            |
            v
        [Scores QK^T / sqrt(d_k)]
            |
            v
        [Mask + softmax weights]
            |
            v
        [Weighted sum of V]
            |
            v
        [Heads concat -> output]
```

## Worked example (hypothetical)

Hypothetical: a contract-QA assistant with 32k-token context. Cost/latency test: stuffing a full 28k-token contract into every query vs retrieving top-8 relevant clauses (~3k tokens). Attention compute scales roughly with n² during prefill: (28k)² vs (3k)² is ~87× the attention work, reflected in time-to-first-token (hypothetical 6.5s vs 0.4s) and per-query cost. Accuracy also favours retrieval in tests, because relevant clauses are not buried mid-context. The PM decision: retrieval-first architecture, full-context only for whole-document tasks (summarisation, cross-clause contradiction checks) where global attention is the point. Attention maths, not vendor marketing, sets the architecture.

## Comparisons & trade-offs

| Variant | Idea | Trade-off |
|---|---|---|
| Full self-attention | All pairs attend | Best quality; O(n²) cost |
| Multi-head | Parallel relationship types | More capacity; more compute |
| Grouped-query attention | Share K/V across head groups | Smaller KV cache; slight quality cost |
| Sliding-window | Attend to local window | Long context cheap; global links lost |
| FlashAttention | Exact, IO-optimised | Engineering win, no quality change |
| Cross-attention | Query one sequence, read another | Enables encoder–decoder/multimodal |

## Failure modes & traps

- Treating attention maps as explanations for compliance or debugging; they correlate, not prove.
- Stuffing maximum context by default: cost, latency and lost-in-the-middle all worsen.
- Ignoring KV-cache memory in capacity planning: concurrent long-context users exhaust GPU memory before compute.
- Assuming longer advertised context equals usable context; test needle-retrieval and reasoning at your actual lengths.
- Ordering retrieved chunks carelessly; position affects attention and answer quality.

## Interview follow-ups

**Q: Explain self-attention in one minute.** A: Each token asks a question (query), every token advertises a label (key) and offers content (value). Match scores become weights; each token's new representation is a weighted blend of everyone's content. Multiple heads do this for different relationship types, layers stack it into meaning.

**Q: Why is long context expensive?** A: Attention compares all token pairs — quadratic compute in prefill — and the KV cache storing keys/values grows linearly per user, eating GPU memory. Pricing and latency follow from that maths.

**Q: What is lost-in-the-middle and how do you design around it?** A: Models use information at the start/end of context more reliably than the middle. Mitigations: retrieve fewer, better chunks; place key content at edges; rerank; summarise; test with your documents rather than trusting context-size specs.

**Q: Causal masking — why?** A: During training, a decoder predicting token t must not see future tokens, or it learns to copy rather than predict. The mask enforces left-to-right generation, matching inference conditions.

One more intuition for multi-head attention: heads specialise during training without being assigned roles — some track syntactic dependencies, some positional patterns, some rare-token copying. Pruning studies show many heads can be removed with little loss, yet the redundancy aids training. For product purposes, the actionable points remain cost and context management: attention is why long prompts are expensive, why retrieval beats stuffing, why position of evidence matters, and why streaming output hides decode latency. Mechanics explain the economics; that is the level a PM must command.

## Cheat sheet

- Attention(Q,K,V) = softmax(QKᵀ/√d_k)V; Q asks, K advertises, V delivers.
- Multi-head = parallel relationship types; causal mask = no future peeking.
- O(n²) prefill + KV-cache memory drive context economics.
- FlashAttention/GQA/sliding-window are cost optimisations with different trade-offs.
- Attention weights ≠ faithful explanations.
