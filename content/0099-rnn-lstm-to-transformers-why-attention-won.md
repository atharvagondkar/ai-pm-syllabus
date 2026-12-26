---
title: RNN/LSTM to Transformers (why attention won)
group: TRACK B — AI Product Management (core to frontier)
order: 99
---
# RNN/LSTM to Transformers (why attention won)

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition

Recurrent neural networks (RNNs) process sequences step by step, maintaining a hidden state that summarises the past: h_t = f(h_{t−1}, x_t). LSTMs and GRUs added gating mechanisms to preserve information over longer spans, mitigating vanishing gradients. Transformers (2017, "Attention Is All You Need") dropped recurrence entirely: self-attention lets every token directly attend to every other token in parallel, with positional encodings supplying order. Attention won because it parallelises training on GPUs, captures long-range dependencies in one hop, and scales predictably with data, parameters and compute.

## Intuition

An RNN reads like a person with a small notebook, updating notes word by word; by the end of a long contract, early clauses are faded summaries. Attention is like laying the whole document on a table and letting each word look directly at every other word, weighting what matters: the pronoun finds its noun, the verb finds its subject, however far apart. The price is quadratic cost — attention computation grows with sequence length squared — which is why context windows, KV caches and efficient-attention variants dominate LLM engineering economics.

## How it works

RNN limits: sequential computation cannot parallelise across time steps, so training on long sequences is slow; gradients through many steps vanish or explode; the fixed-size hidden state is an information bottleneck (early encoder–decoder models compressed whole sentences into one vector; attention was first added to relieve exactly this). LSTMs (1997) extended effective memory to hundreds of steps and powered a decade of translation, speech and forecasting.

Transformer block: multi-head self-attention (parallel attention with different learned projections), feed-forward network, residual connections, layer normalisation; stacked tens to hundreds of layers. Training parallelises across positions; inference for decoder models is autoregressive (one token at a time, KV cache reusing past computations). Scaling laws (Kaplan, Chinchilla) showed loss falls predictably as power laws in parameters, data and compute — turning model development into an investment curve PMs and executives could plan around. Architectures then specialised: encoder-only (BERT) for understanding, decoder-only (GPT) for generation, encoder–decoder (T5) for transformation tasks.

Where recurrence survives: streaming/state-space models (Mamba-style) and hybrid architectures target long-context efficiency; RNN-like state updates also suit some time-series and on-device settings. But the default assumption for language, vision (ViT) and multimodal models is transformer-family.

## Diagram

```text
        [RNN: step-by-step hidden state]
            |
            v
        [LSTM/GRU: gating helps memory]
            |
            v
        [Transformer: attention, parallel]
            |
            v
        [Scale + data favour attention]
            |
            v
        [Encoder/decoder specialisations]
```

## Worked example (hypothetical)

Hypothetical: a translation feature for support chats, sentences up to 200 tokens. An LSTM system trains sequentially: each sequence needs 200 dependent steps, GPU utilisation poor, long sentences degrade as early context fades (hypothetical quality score drops 18% beyond 60 tokens). A transformer system trains in parallel across positions, quality holds across lengths, and one pre-trained multilingual model replaces twelve language-pair LSTMs. Costs shift: training becomes a large parallel compute bill; inference cost is dominated by attention over context and generated tokens, managed via caching and model-size choice. The PM trade: far better quality and one platform to maintain, against higher per-request compute that must be priced into the feature.

## Comparisons & trade-offs

| Property | RNN/LSTM | Transformer |
|---|---|---|
| Processing | Sequential per step | Parallel across positions (training) |
| Long-range dependency | Through many steps; fades | Direct attention, one hop |
| Training speed on GPU | Poor utilisation | Excellent |
| Cost vs length n | O(n) steps | O(n²) attention compute/memory |
| Streaming/low-memory | Natural state update | KV cache grows with context |
| Scaling behaviour | Plateaus earlier | Predictable scaling laws |

## Failure modes & traps

- Assuming attention means understanding; it is learned weighted averaging, powerful but not grounded reasoning.
- Ignoring quadratic context cost: doubling context can quadruple attention compute without optimisations.
- Forgetting positional information: without position encoding, attention is order-blind.
- Choosing transformer scale without data/compute budget discipline; scaling laws punish under-trained giant models (Chinchilla: roughly 20 tokens per parameter as a compute-optimal guide).
- Dismissing simpler sequence models for tiny, streaming or ultra-low-latency problems where they still fit.

## Interview follow-ups

**Q: Why did transformers replace LSTMs?** A: Parallel training on GPUs, direct long-range dependencies via attention, and predictable scaling with compute/data. LSTMs were sequential, bottlenecked by hidden state, and faded over long contexts.

**Q: What is the transformer's main weakness?** A: Quadratic attention cost in sequence length, driving context-window limits, KV-cache memory and inference cost. Efficient attention, caching, sliding windows and state-space hybrids attack this.

**Q: What are scaling laws and why should a PM care?** A: Loss improves as predictable power laws with parameters, data and compute. They turn capability planning into economics: given a compute budget, there is an optimal model/data balance, and returns diminish predictably.

**Q: When might you still use an RNN/state-space model?** A: Streaming inputs with strict memory/latency limits, very long sequences where quadratic attention is prohibitive, or small time-series problems. Architecture follows constraints, not fashion.

The historical arc also teaches a product lesson: architectures win on ecosystem fit — hardware parallelism, scaling behaviour, tooling, talent — not only on benchmark quality. LSTMs were adequate for many sequence tasks; transformers aligned with GPUs and internet-scale data, so investment compounded there. When evaluating newer architectures (state-space, hybrid, mixture-of-experts), a PM should ask the same questions: what hardware does it favour, how does quality scale with compute, how mature is serving tooling, and what happens to cost at our sequence lengths and volumes?

## Cheat sheet

- RNN: sequential hidden state; LSTM gates extend memory; both bottleneck long context.
- Attention: every token looks at every token; parallel training, O(n²) cost.
- Positional encoding supplies order; KV cache speeds decoder inference.
- Scaling laws: loss ~ power law in params/data/compute; Chinchilla ≈ 20 tokens/param.
- Encoder = understand, decoder = generate, encoder–decoder = transform.
