---
title: How Transformers Work — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 100.1
---
# How Transformers Work — Complete Deep Dive

> B2. Deep learning, NLP, vision, speech foundations [P1/L2–L3] — the complete mechanics behind every modern LLM: tokens, attention, positional encoding, feed-forward networks, residuals, training, inference, and what all of it costs.

## Why this page exists

Almost every product decision in modern AI — context-window pricing, latency budgets, why retrieval usually beats stuffing a whole document into a prompt, why output tokens cost more than input tokens, why a model "forgets" the middle of a long contract — traces back to one architecture: the **Transformer**, introduced in Vaswani et al., *Attention Is All You Need* (2017). This page goes from first principles to the equations, a fully worked numerical example, working PyTorch code, and the product implications. If you can derive attention on a whiteboard and explain the KV cache to an engineer, you will hold your own in any AI PM interview loop.

**Notation used throughout.** $n$ = sequence length in tokens. $d_{model}$ (often just $d$) = width of the residual stream, the vector size each token carries through the network. $h$ = number of attention heads. $d_k$ = dimension of each head's queries and keys; typically $d_k = d_{model}/h$. $d_v$ = dimension of values, usually equal to $d_k$. $X \in \mathbb{R}^{n \times d_{model}}$ = the matrix of token representations entering a layer, one row per token. $L$ = number of layers (blocks). A typical mid-size LLM might have $d_{model} = 4096$, $h = 32$, $d_k = 128$, $L = 32$.

## 1. Tokens and embeddings: text becomes vectors

### 1.1 Tokenisation

A Transformer never sees characters or words. It sees **tokens**: integer IDs from a fixed vocabulary, produced by a subword tokeniser such as byte-pair encoding (BPE), WordPiece, or SentencePiece. Common words are single tokens; rare words split into pieces. "Tokenisation" might become `token` + `isation`; a long account number might split digit by digit or into arbitrary chunks, which is one reason LLMs are unreliable at arithmetic on raw digit strings and at tasks like counting letters.

Three product consequences follow immediately. First, **you pay per token, not per word** — roughly 0.75 English words per token as a rule of thumb, but code, JSON, tables, and non-English scripts tokenise far less efficiently, sometimes 2–4× more tokens for the same meaning. Second, the context window is a token budget shared by system prompt, history, retrieved documents, tool outputs, and the answer itself. Third, tokenisation artefacts are real failure modes: a model may treat `12345` and `123 45` as unrelated, and spelling or character-level tasks fight the representation.

### 1.2 Token embeddings

Each token ID indexes a row of a learned **embedding matrix** $E \in \mathbb{R}^{V \times d_{model}}$, where $V$ is vocabulary size (often 32k–256k). The token's initial representation is that row: a dense vector of $d_{model}$ numbers. During training, gradient descent moves these vectors so that tokens used in similar contexts end up with similar vectors — geometry encodes meaning. The embedding matrix alone can be a large share of a small model's parameters: $V = 128{,}000$ and $d_{model} = 4096$ gives about 524 million parameters before a single layer is counted.

Many models **tie weights**: the same matrix $E$ is reused (transposed) at the output to convert the final hidden state back into vocabulary logits. This saves parameters and often helps quality, because "tokens that mean similar things" and "tokens predicted in similar situations" are related facts.

Crucially, the embedding of a token is **context-free** at input: the vector for "bank" is identical in "river bank" and "bank account". Everything interesting in a Transformer is about making these vectors contextual, layer by layer, through attention. The output of the final layer for each position is a contextual representation; for a decoder, it is turned into a probability distribution over the next token.

### 1.3 The residual stream

It helps to picture the network as a **residual stream**: each token position owns a $d_{model}$-dimensional vector that flows from input to output, and each sub-layer (attention, then feed-forward) *reads* from the stream and *adds* an update back into it. Nothing is overwritten; information accumulates. This single design choice — additive updates plus normalisation — is what makes networks with 32, 64, or 100+ layers trainable at all, and it is why interpretability researchers talk about features "written into" and "read from" the stream.

## 2. Positional information: attention is order-blind

Self-attention, as defined below, is **permutation-equivariant**: shuffle the input tokens and the outputs shuffle identically. "Dog bites man" and "man bites dog" would produce the same set of vectors. Word order must therefore be injected explicitly. There are three main schemes.

### 2.1 Sinusoidal positional encoding (original)

The 2017 paper adds a fixed vector $PE(pos)$ to each token embedding, where each dimension pair oscillates at a different frequency:

$$
PE(pos, 2i) = \sin\left(\frac{pos}{10000^{2i/d_{model}}}\right), \qquad PE(pos, 2i+1) = \cos\left(\frac{pos}{10000^{2i/d_{model}}}\right)
$$

Low dimensions oscillate fast (changing every token), high dimensions slowly (changing over thousands of positions), so each position gets a unique "fingerprint" and the model can in principle compute relative offsets, because $\sin(a+b)$ is a linear function of $\sin a$ and $\cos a$. Worked mini-example with $d_{model} = 4$ at position 1: the denominators are $10000^{0} = 1$ and $10000^{2/4} = 100$, so $PE(1) = [\sin 1, \cos 1, \sin 0.01, \cos 0.01] \approx [0.8415,\ 0.5403,\ 0.0100,\ 1.0000]$.

### 2.2 Learned absolute embeddings

BERT and GPT-2 instead learned a positional embedding table, one vector per position up to a maximum length, added to the token embedding. Simple and effective within the trained length, but the model has literally no representation for position 1025 if it trained with 1024 — a hard context ceiling.

### 2.3 RoPE: rotary position embeddings (modern standard)

Most current LLMs (Llama, Mistral, Qwen, and many others) use **RoPE** (Su et al., 2021). Instead of adding position to the embedding, RoPE *rotates* each query and key vector by an angle proportional to its position, treating pairs of dimensions as 2D planes. For a pair $(x_1, x_2)$ at position $m$ with frequency $\theta$:

$$
\begin{pmatrix} x_1' \\ x_2' \end{pmatrix} = \begin{pmatrix} \cos m\theta & -\sin m\theta \\ \sin m\theta & \cos m\theta \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix}
$$

The elegant property: the dot product between a query at position $m$ and a key at position $n$ then depends only on the **relative** offset $m - n$, not on absolute positions. Relative position is what language mostly cares about ("the previous noun", "three tokens back"), so RoPE generalises better and, with frequency-scaling tricks (NTK-aware scaling, YaRN), can be stretched to contexts far beyond training length — the mechanism behind many "now with 128k context" model updates. A related scheme, ALiBi, adds a distance penalty directly to attention scores. For a PM, the takeaway is that context extension is partly a positional-encoding engineering problem, and a model stretched beyond its trained length may degrade gracefully rather than fail loudly — which must be tested, not assumed.

## 3. Queries, keys, values: deriving Q, K, V

### 3.1 The retrieval intuition

Attention is differentiable information retrieval. Each token plays three roles simultaneously:

- **Query** $q$: "what am I looking for?" — a verb might query for its subject; a pronoun for its antecedent; a closing bracket for its opener.
- **Key** $k$: "what do I offer / advertise?" — the label other tokens match against.
- **Value** $v$: "what content do I contribute if selected?" — the payload that actually gets mixed into other tokens.

The database analogy is exact: queries match against keys to produce weights; weights combine values. Unlike a hard database lookup, the match is soft — every token contributes a little, weighted by relevance — which is what makes the whole thing differentiable and trainable end to end.

### 3.2 The derivation

Given input $X \in \mathbb{R}^{n \times d_{model}}$, three learned projection matrices produce Q, K, V:

$$
Q = X W_Q, \qquad K = X W_K, \qquad V = X W_V
$$

where $W_Q, W_K \in \mathbb{R}^{d_{model} \times d_k}$ and $W_V \in \mathbb{R}^{d_{model} \times d_v}$ per head. These matrices are the learned parameters: training discovers what each head should look for, advertise, and pass along. Because Q, K, V all come from the same sequence $X$, this is **self-attention**. In **cross-attention** (Section 9), queries come from one sequence and keys/values from another.

Why three separate projections rather than using $X$ directly? Because the three roles need different geometry. A token's key (how it is found) and its value (what it contributes) are different things: the word "it" wants to *find* a noun (query), be *found* as a pronoun (key), and *contribute* the referent's content once resolved (value). Separate projections let one $d_{model}$ vector serve all three roles in different subspaces, and let each head specialise in a different relationship type.

## 4. Scaled dot-product attention

### 4.1 The equation

$$
\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\left(\frac{Q K^{\top}}{\sqrt{d_k}} + M\right) V
$$

Step by step: $Q K^{\top}$ is an $n \times n$ matrix of match scores — entry $(i, j)$ is the dot product of token $i$'s query with token $j$'s key. Divide by $\sqrt{d_k}$ (explained next). Add a mask $M$ (zeros where attention is allowed, $-\infty$ where forbidden — future tokens in a decoder, padding tokens everywhere). Apply softmax **row-wise**, so each row becomes a probability distribution: how token $i$ distributes its attention over all tokens $j$. Multiply by $V$: each output row is a weighted average of value vectors. Output shape: $n \times d_v$ — same number of tokens, now context-enriched.

### 4.2 Why divide by $\sqrt{d_k}$?

This is the most-asked derivation in interviews, and it is simple statistics. Suppose the components of $q$ and $k$ are independent random variables with mean 0 and variance 1 (a reasonable picture at initialisation). The dot product $q \cdot k = \sum_{i=1}^{d_k} q_i k_i$ is a sum of $d_k$ independent terms, each with variance 1, so the sum has variance $d_k$ and standard deviation $\sqrt{d_k}$. With $d_k = 128$, raw scores would typically have magnitude around $\sqrt{128} \approx 11.3$, and the largest of thousands of scores would be far bigger. Feed numbers like 30 or 50 into softmax and it saturates: one weight becomes ≈1, the rest ≈0, and — critically — the gradient of softmax in that saturated regime is ≈0. The model could barely learn which tokens to attend to; attention would be born as a hard, frozen argmax.

Dividing by $\sqrt{d_k}$ restores the scores to roughly unit variance regardless of head dimension, keeping softmax in its responsive regime where gradients flow. That is the entire reason: **variance control so softmax gradients survive**. (Modern variants sometimes use learned temperature or QK-normalisation for the same purpose at very large scale, where attention logits can still grow during training — a real source of training instability in giant models.)

### 4.3 Softmax temperature intuition

Softmax converts scores to weights exponentially: a score advantage of 1 multiplies relative weight by $e \approx 2.72$; an advantage of 5 multiplies it by about 148. Attention is therefore naturally "spiky" — a few tokens dominate each row — but never fully hard, which preserves gradient flow to the losers. Note also that attention weights are **not explanations**: a high weight shows where information *could* flow, but the value vector's magnitude and downstream layers decide actual influence. Never promise a regulator that an attention map explains a decision.

## 5. Worked numerical example (every matrix computed)

Three tokens — call them A, B, C — with a toy $d_{model} = 2$ and one head with $d_k = d_v = 2$. We use a causal mask, as a decoder would.

Input embeddings and projection matrices:

$$
X = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{pmatrix}, \quad W_Q = \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}, \quad W_K = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \quad W_V = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}
$$

**Step 1 — project.** $Q = XW_Q$, $K = XW_K$, $V = XW_V$:

$$
Q = \begin{pmatrix} 1 & 0 \\ 0 & 2 \\ 1 & 2 \end{pmatrix}, \quad K = \begin{pmatrix} 1 & 1 \\ 0 & 1 \\ 1 & 2 \end{pmatrix}, \quad V = \begin{pmatrix} 2 & 0 \\ 0 & 1 \\ 2 & 1 \end{pmatrix}
$$

Check row 3 of $Q$: $[1,1] \cdot W_Q = [1 \times 1 + 1 \times 0,\ 1 \times 0 + 1 \times 2] = [1, 2]$. ✓

**Step 2 — scores.** $QK^{\top}$, then divide by $\sqrt{d_k} = \sqrt{2} \approx 1.414$:

$$
QK^{\top} = \begin{pmatrix} 1 & 0 & 1 \\ 2 & 2 & 4 \\ 3 & 2 & 5 \end{pmatrix}, \qquad \frac{QK^{\top}}{\sqrt{2}} \approx \begin{pmatrix} 0.707 & 0 & 0.707 \\ 1.414 & 1.414 & 2.828 \\ 2.121 & 1.414 & 3.536 \end{pmatrix}
$$

Check entry $(3,1)$: $q_3 \cdot k_1 = [1,2] \cdot [1,1] = 1 + 2 = 3$, and $3/\sqrt{2} \approx 2.121$. ✓

**Step 3 — causal mask.** Token $i$ may not attend to tokens after $i$, so entries above the diagonal become $-\infty$:

$$
\begin{pmatrix} 0.707 & -\infty & -\infty \\ 1.414 & 1.414 & -\infty \\ 2.121 & 1.414 & 3.536 \end{pmatrix}
$$

**Step 4 — row-wise softmax.** Row 1 has one legal entry, so its weight is 1. Row 2 has two equal scores, so weights are $0.5, 0.5$. Row 3: exponentiate (subtracting the max, 3.536, for numerical stability — softmax is shift-invariant): $e^{2.121-3.536} = e^{-1.414} \approx 0.243$, $e^{1.414-3.536} = e^{-2.121} \approx 0.120$, $e^{0} = 1$; sum $\approx 1.363$; dividing gives approximately $[0.178, 0.088, 0.734]$.

$$
A = \mathrm{softmax}(\cdot) \approx \begin{pmatrix} 1.000 & 0 & 0 \\ 0.500 & 0.500 & 0 \\ 0.178 & 0.088 & 0.734 \end{pmatrix}
$$

Each row sums to 1. Token C attends mostly to itself (0.734), somewhat to A (0.178), least to B (0.088) — exactly the soft retrieval behaviour we wanted.

**Step 5 — mix values.** Output $= A V$:

$$
AV \approx \begin{pmatrix} 1.000 & 0 & 0 \\ 0.500 & 0.500 & 0 \\ 0.178 & 0.088 & 0.734 \end{pmatrix} \begin{pmatrix} 2 & 0 \\ 0 & 1 \\ 2 & 1 \end{pmatrix} = \begin{pmatrix} 2.000 & 0.000 \\ 1.000 & 0.500 \\ 1.824 & 0.822 \end{pmatrix}
$$

Check output row 3: $0.178 \times [2,0] + 0.088 \times [0,1] + 0.734 \times [2,1] = [0.356 + 1.468,\ 0.088 + 0.734] = [1.824, 0.822]$. ✓ Token C's new representation is mostly its own value, blended with A's — context has flowed. In a real model this output passes through an output projection, is added back into the residual stream, and the whole block repeats dozens of times, each layer building more abstract features: syntax early, semantics and task structure later (roughly speaking).

<svg viewBox="0 0 900 380" role="img" aria-label="Attention diagram: tokens project to queries keys values, scores are scaled masked and softmaxed, then values are mixed" style="width:100%;height:auto;display:block;max-width:900px;margin:1rem auto">
<defs><marker id="arr1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<g font-family="sans-serif" font-size="16" fill="currentColor">
<rect x="20" y="150" width="130" height="80" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="85" y="185" text-anchor="middle">Tokens X</text><text x="85" y="208" text-anchor="middle" font-size="13">n × d_model</text>
<rect x="220" y="30" width="130" height="56" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="285" y="55" text-anchor="middle">Q = X·W_Q</text><text x="285" y="75" text-anchor="middle" font-size="13">what I seek</text>
<rect x="220" y="162" width="130" height="56" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="285" y="187" text-anchor="middle">K = X·W_K</text><text x="285" y="207" text-anchor="middle" font-size="13">what I offer</text>
<rect x="220" y="294" width="130" height="56" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="285" y="319" text-anchor="middle">V = X·W_V</text><text x="285" y="339" text-anchor="middle" font-size="13">what I give</text>
<rect x="440" y="90" width="190" height="80" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="535" y="122" text-anchor="middle">Scores Q·Kᵀ / √d_k</text><text x="535" y="146" text-anchor="middle" font-size="13">+ mask, then softmax</text>
<rect x="440" y="270" width="190" height="64" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="535" y="298" text-anchor="middle">Weighted sum</text><text x="535" y="320" text-anchor="middle" font-size="13">weights × V</text>
<rect x="720" y="150" width="150" height="80" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="795" y="185" text-anchor="middle">Output</text><text x="795" y="208" text-anchor="middle" font-size="13">contextual tokens</text>
<path d="M150 175 L215 70" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr1)"/>
<path d="M150 190 L215 190" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr1)"/>
<path d="M150 205 L215 315" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr1)"/>
<path d="M350 58 L435 115" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr1)"/>
<path d="M350 190 L435 145" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr1)"/>
<path d="M535 170 L535 265" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr1)"/>
<path d="M350 322 L435 305" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr1)"/>
<path d="M630 295 L715 205" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr1)"/>
</g></svg>

## 6. Multi-head attention

One attention head computes one weighted average — one type of relationship. Language needs many simultaneously: subject–verb agreement, pronoun resolution, matching brackets, copying a name mentioned earlier, attending to the previous token, attending to the instruction. **Multi-head attention** runs $h$ heads in parallel, each with its own $W_Q, W_K, W_V$ projections into a smaller subspace ($d_k = d_{model}/h$), then concatenates the head outputs and mixes them with an output projection $W_O$:

$$
\mathrm{MultiHead}(X) = \mathrm{Concat}(\mathrm{head}_1, \dots, \mathrm{head}_h)\, W_O, \qquad \mathrm{head}_i = \mathrm{Attention}(XW_Q^{(i)}, XW_K^{(i)}, XW_V^{(i)})
$$

With $d_{model} = 4096$ and $h = 32$, each head works in $d_k = 128$ dimensions; concatenated heads return to 4096. Total attention parameters per layer are about $4 d_{model}^2$ (Q, K, V, O projections) — for $d_{model} = 4096$, roughly 67 million per layer. Heads are not assigned roles; specialisation emerges from training. Interpretability work has found recognisable head types: previous-token heads, induction heads (which implement "find the last time this token appeared and copy what followed" — a core mechanism behind in-context learning), and name-mover heads. Pruning studies also show many heads are redundant at inference, yet the redundancy helps training.

Two efficiency variants matter commercially. **Multi-query attention (MQA)** shares one K and one V head across all query heads; **grouped-query attention (GQA)** shares each K/V head across a group of query heads (e.g. 32 query heads, 8 KV heads). Because inference must cache K and V for every past token (Section 11), shrinking KV heads shrinks memory and bandwidth proportionally with modest quality cost. When a vendor quotes a model's KV-head count, they are quoting your serving cost.

## 7. The feed-forward network: where knowledge lives

After attention mixes information *between* tokens, a **feed-forward network (FFN)** processes each token *independently* — the same small MLP applied position-wise:

$$
\mathrm{FFN}(x) = W_2\, \sigma(W_1 x + b_1) + b_2
$$

Classically $W_1$ expands $d_{model}$ to $d_{ff} \approx 4 d_{model}$ (4096 → 16384), a nonlinearity $\sigma$ is applied, and $W_2$ projects back. Modern models use gated variants. **GELU** (Gaussian error linear unit), $\mathrm{GELU}(x) = x\,\Phi(x)$ where $\Phi$ is the standard normal CDF, is a smooth ReLU used in BERT/GPT-style models. **SwiGLU** (used in Llama and most current open models) splits the expansion into two branches — a gate passed through the SiLU/Swish function $\mathrm{SiLU}(x) = x\,\sigma(x)$, multiplied element-wise with a value branch:

$$
\mathrm{SwiGLU}(x) = W_{down}\big(\mathrm{SiLU}(W_{gate} x) \odot (W_{up} x)\big)
$$

SwiGLU has three matrices instead of two, so $d_{ff}$ is reduced to keep parameters comparable: with $d_{model} = 4096$ and $d_{ff} = 11008$, SwiGLU has $3 \times 4096 \times 11008 \approx 135$ million parameters per layer, versus $2 \times 4096 \times 16384 \approx 134$ million for classic GELU FFN. Either way, the FFN holds roughly **two-thirds of a layer's parameters** (attention $\approx 4d^2$, FFN $\approx 8d^2$). Research on model editing (ROME and successors) localises much factual recall — "Paris is the capital of France" — in FFN weights, which is why the slogan goes: **attention moves information; the FFN stores and transforms it**. It is also why mixture-of-experts models sparsify the FFN: keep many expert FFNs, activate a few per token, and total knowledge capacity grows faster than per-token compute.

## 8. Residual connections and LayerNorm

### 8.1 Residuals

Each sub-layer's output is **added** to its input: $x \leftarrow x + \mathrm{SubLayer}(x)$. This gives gradients a direct highway back through dozens of layers (the gradient of the identity path is 1, so signals neither vanish nor explode as easily), and lets each layer learn a *refinement* rather than a full replacement representation. A layer that learns nothing useful can approach the identity function — depth becomes safe to add.

### 8.2 LayerNorm and RMSNorm

**Layer normalisation** rescales each token vector to zero mean and unit variance across its $d_{model}$ features, then applies learned scale and shift ($\gamma, \beta$):

$$
\mathrm{LayerNorm}(x) = \gamma \odot \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} + \beta
$$

**RMSNorm**, now standard in LLMs, drops the mean-centring and the shift, normalising only by root-mean-square: $x / \sqrt{\mathrm{mean}(x^2) + \epsilon}$, times a learned scale. Cheaper, equally effective in practice.

### 8.3 Pre-norm vs post-norm

The original Transformer used **post-norm**: $x \leftarrow \mathrm{Norm}(x + \mathrm{SubLayer}(x))$. Modern LLMs use **pre-norm**: $x \leftarrow x + \mathrm{SubLayer}(\mathrm{Norm}(x))$, with a final norm before the output head. Pre-norm keeps the residual stream itself unnormalised, giving cleaner gradient flow and much more stable training of deep stacks without delicate learning-rate warmup. If an interviewer asks "what changed between the 2017 paper and Llama?", pre-norm RMSNorm, RoPE, SwiGLU, and GQA are the headline answers — the skeleton is identical, the fittings are better.

<svg viewBox="0 0 900 460" role="img" aria-label="Pre-norm transformer block: input flows through norm, multi-head attention, residual add, norm, SwiGLU feed-forward, residual add, to output" style="width:100%;height:auto;display:block;max-width:900px;margin:1rem auto">
<defs><marker id="arr2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<g font-family="sans-serif" font-size="16" fill="currentColor">
<rect x="330" y="395" width="240" height="48" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="450" y="425" text-anchor="middle">Input tokens + position</text>
<rect x="360" y="330" width="180" height="42" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="450" y="357" text-anchor="middle">RMSNorm</text>
<rect x="300" y="258" width="300" height="52" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="450" y="281" text-anchor="middle">Multi-head self-attention</text>
<text x="450" y="301" text-anchor="middle" font-size="13">causal mask in a decoder</text>
<circle cx="450" cy="228" r="17" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="450" y="234" text-anchor="middle" font-size="19">+</text>
<rect x="360" y="158" width="180" height="42" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="450" y="185" text-anchor="middle">RMSNorm</text>
<rect x="300" y="88" width="300" height="52" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="450" y="111" text-anchor="middle">Feed-forward (SwiGLU)</text>
<text x="450" y="131" text-anchor="middle" font-size="13">per token, ~2/3 of parameters</text>
<circle cx="450" cy="60" r="17" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="450" y="66" text-anchor="middle" font-size="19">+</text>
<text x="450" y="28" text-anchor="middle">To next block × L layers</text>
<path d="M450 395 L450 376" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr2)"/>
<path d="M450 330 L450 314" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr2)"/>
<path d="M450 258 L450 249" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr2)"/>
<path d="M450 211 L450 204" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr2)"/>
<path d="M450 158 L450 144" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr2)"/>
<path d="M450 88 L450 81" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr2)"/>
<path d="M450 43 L450 34" stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#arr2)"/>
<path d="M360 419 L190 419 L190 228 L429 228" stroke="currentColor" stroke-width="2" fill="none" stroke-dasharray="6 5" marker-end="url(#arr2)"/>
<text x="178" y="330" text-anchor="middle" font-size="13" transform="rotate(-90 178 330)">residual stream</text>
<path d="M540 179 L710 179 L710 60 L471 60" stroke="currentColor" stroke-width="2" fill="none" stroke-dasharray="6 5" marker-end="url(#arr2)"/>
<text x="722" y="125" text-anchor="middle" font-size="13" transform="rotate(-90 722 125)">residual stream</text>
</g></svg>

## 9. Encoder, decoder, encoder–decoder, and masks

The same block assembles into three families:

| Family | Attention | Sees future? | Trained to | Examples | Product use |
|---|---|---|---|---|---|
| Encoder-only | Bidirectional self-attention | Yes | Masked-token prediction | BERT, embedding models | Classification, search embeddings, reranking |
| Decoder-only | Causal (masked) self-attention | No | Next-token prediction | GPT, Llama, Claude-class LLMs | Generation, chat, code, agents |
| Encoder–decoder | Encoder bidirectional; decoder causal + cross-attention | Encoder yes, decoder no | Generate output given input | Original Transformer, T5, Whisper | Translation, speech-to-text, summarisation |

**Masked (causal) attention** is what makes a decoder honest: position $i$ cannot attend to positions after $i$, enforced by adding $-\infty$ above the diagonal before softmax (Step 3 of the worked example). Without it, training to predict the next token would be trivial copying. **Padding masks** hide pad tokens in batched sequences of unequal length. **Cross-attention** lets a decoder query an encoder's output: $Q$ from decoder states, $K$ and $V$ from encoder states — how a translation model reads the French sentence while writing English, and how multimodal models let text tokens read image patches. Decoder-only models won the general-purpose race largely because one objective (next-token prediction) on one stack scales cleanly and handles every task as text completion; encoders remain the right tool for embeddings and classification, where seeing the whole input at once is an advantage and generation is not needed.

## 10. Training: next-token prediction and cross-entropy

### 10.1 The objective

A decoder LLM is trained on one task: given tokens $x_1 \dots x_t$, predict $x_{t+1}$. The final hidden state at each position passes through the output head (often the tied embedding matrix) to produce **logits** $z$ over the vocabulary; softmax turns logits into probabilities $p$; the loss is **cross-entropy** against the true next token:

$$
\mathcal{L} = -\frac{1}{T} \sum_{t=1}^{T} \log p_\theta(x_{t+1} \mid x_1 \dots x_t)
$$

Mini-example: logits $[2, 1, 0]$ over a 3-token vocabulary give probabilities $e^2, e^1, e^0$ normalised: $[0.665, 0.245, 0.090]$. If the true next token is the first, loss $= -\log 0.665 \approx 0.408$ nats. A perfect confident prediction has loss 0; uniform guessing over $V$ tokens has loss $\log V$. **Perplexity** is $e^{\mathcal{L}}$ — loosely, the effective number of equally-likely choices the model is torn between at each step.

### 10.2 Teacher forcing and parallelism

Training uses **teacher forcing**: the model is fed the true prefix, not its own guesses, and thanks to the causal mask, *every* position's prediction is computed in a single parallel forward pass — a sequence of length $n$ yields $n$ training signals at once. This parallelism, impossible in recurrent models, is the core reason Transformers scaled: GPUs are fed dense matrix multiplications over whole sequences. Gradients flow backward through softmax, attention, FFNs, and embeddings; AdamW updates all parameters; trillions of tokens later, grammar, facts, reasoning patterns, and style have been compressed into weights — all as side effects of next-token prediction. Instruction tuning and preference optimisation (RLHF/DPO) afterwards reshape behaviour, but they ride on this pre-trained foundation and typically use far less data.

### 10.3 Scaling intuition

Loss falls predictably (roughly as power laws) with parameters, data, and compute — the **scaling laws** that justified billion-dollar training runs. The practical PM translation: capability is bought with compute in a fairly forecastable way, data quality shifts the curve, and post-training plus inference-time compute (reasoning tokens, tool use, retrieval) are now additional levers on the same trade-off surface.

## 11. Inference: prefill, decode, and the KV cache

### 11.1 Two very different phases

Generation is **autoregressive**: produce one token, append it, repeat. Serving splits into two phases with opposite hardware profiles. **Prefill** processes the whole prompt in parallel (like training), computing keys and values for every prompt token; its cost grows quadratically with prompt length because of the $n \times n$ attention matrix, and it determines **time to first token (TTFT)**. **Decode** then generates tokens one at a time; each step is a small matrix–vector workload that must stream the model's weights and the KV cache from GPU memory, so decode is **memory-bandwidth-bound**, not compute-bound. Decode speed (tokens/second, or time per output token) is roughly capped by memory bandwidth divided by bytes read per token — which is why quantisation (fewer bytes per weight) speeds generation, and why output tokens are priced higher than input tokens: input is parallel and compute-efficient, output is serial and bandwidth-hungry.

### 11.2 The KV cache

Naively, generating token $n+1$ would recompute keys and values for all $n$ previous tokens at every layer. But past tokens' K and V never change (causal masking guarantees their representations do not depend on future tokens), so we **cache** them. Each decode step computes Q, K, V only for the new token, appends K and V to the cache, and attends over the cached history. This converts per-step attention from $O(n^2)$ recomputation to $O(n)$ work for the new query against $n$ cached keys — still, cumulative attention work over generating $n$ tokens is $O(n^2 d)$, and prefill is $O(n^2 d)$ in one shot. Attention's quadratic term never disappears; the cache only avoids cubic blow-up.

Cache memory per sequence is exact arithmetic every AI PM should be able to do:

$$
\text{KV bytes} = 2 \times L \times h_{kv} \times d_k \times n \times \text{bytes per element}
$$

(the 2 is for K and V). Example: $L = 32$ layers, $h_{kv} = 8$ KV heads (GQA), $d_k = 128$, context $n = 8192$, bf16 at 2 bytes: $2 \times 32 \times 8 \times 128 \times 8192 \times 2 = 1{,}073{,}741{,}824$ bytes $= 1$ GiB **per concurrent sequence**. Fifty concurrent long-context users need 50 GiB of cache alone, before weights. This is why GQA, KV-cache quantisation, paged attention (vLLM's PagedAttention, which manages cache like virtual memory), prefix caching (reusing cache for shared system prompts), and sliding-window attention exist — and why "just raise the context limit" is a capacity-planning decision, not a config tweak.

### 11.3 Complexity summary

Per layer, for sequence length $n$ and width $d$: projections and FFN cost $O(n d^2)$ (linear in $n$, quadratic in width — dominates at short contexts); attention scores and mixing cost $O(n^2 d)$ (dominates at long contexts); naive attention memory is $O(h n^2)$ for the score matrix, which **FlashAttention** avoids by tiling the computation and never materialising the full matrix — exact same maths, far less memory traffic, large speedups. Crossover intuition: attention compute exceeds projection compute roughly when $n$ exceeds a few times $d$; at $n = 128$k with $d = 4096$, attention utterly dominates prefill, which is why long-context TTFT hurts and why prompt caching and retrieval are economic necessities, not optimisations.

## 12. Context windows and their failure modes

The **context window** is the maximum $n$ the model can attend over — set by positional encoding, training length, and serving memory. Three caveats belong in every product spec. First, **advertised ≠ usable**: models often degrade well before the limit ("context rot"), especially on reasoning over many documents; test needle-retrieval and task accuracy at your real lengths. Second, **lost in the middle**: information at the start and end of a long context is used more reliably than information buried centrally — order retrieved chunks deliberately, put key instructions and evidence at the edges, and prefer fewer, better chunks. Third, attention is not memory: nothing persists between calls unless you re-send it (paying prefill again, unless prefix-cached) or store it externally. Product "memory" features are retrieval systems wearing a trench coat.

## 13. Code: a minimal pre-norm block in PyTorch

This is a complete, runnable miniature of the modern decoder block — RMSNorm, multi-head causal attention with RoPE omitted for brevity (noted where it would go), SwiGLU FFN, residuals. Real implementations add RoPE rotation of Q/K, GQA head sharing, fused kernels, and dropout-free inference paths.

```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F

class RMSNorm(nn.Module):
    def __init__(self, d, eps=1e-6):
        super().__init__()
        self.weight = nn.Parameter(torch.ones(d))
        self.eps = eps
    def forward(self, x):
        rms = torch.rsqrt(x.pow(2).mean(dim=-1, keepdim=True) + self.eps)
        return x * rms * self.weight

class Attention(nn.Module):
    def __init__(self, d_model, n_heads):
        super().__init__()
        assert d_model % n_heads == 0
        self.n_heads, self.d_k = n_heads, d_model // n_heads
        self.wq = nn.Linear(d_model, d_model, bias=False)
        self.wk = nn.Linear(d_model, d_model, bias=False)
        self.wv = nn.Linear(d_model, d_model, bias=False)
        self.wo = nn.Linear(d_model, d_model, bias=False)
    def forward(self, x):                      # x: (batch, n, d_model)
        B, n, d = x.shape
        def split(t):                          # -> (batch, heads, n, d_k)
            return t.view(B, n, self.n_heads, self.d_k).transpose(1, 2)
        q, k, v = split(self.wq(x)), split(self.wk(x)), split(self.wv(x))
        # RoPE would rotate q and k here, by position.
        # Scaled dot-product attention with causal mask built in:
        out = F.scaled_dot_product_attention(q, k, v, is_causal=True)
        out = out.transpose(1, 2).contiguous().view(B, n, d)
        return self.wo(out)

class SwiGLU(nn.Module):
    def __init__(self, d_model, d_ff):
        super().__init__()
        self.gate = nn.Linear(d_model, d_ff, bias=False)
        self.up   = nn.Linear(d_model, d_ff, bias=False)
        self.down = nn.Linear(d_ff, d_model, bias=False)
    def forward(self, x):
        return self.down(F.silu(self.gate(x)) * self.up(x))

class Block(nn.Module):                        # pre-norm decoder block
    def __init__(self, d_model=512, n_heads=8, d_ff=1408):
        super().__init__()
        self.norm1, self.attn = RMSNorm(d_model), Attention(d_model, n_heads)
        self.norm2, self.ffn  = RMSNorm(d_model), SwiGLU(d_model, d_ff)
    def forward(self, x):
        x = x + self.attn(self.norm1(x))       # attention sub-layer + residual
        x = x + self.ffn(self.norm2(x))        # FFN sub-layer + residual
        return x

# Sanity check: 2 sequences, 16 tokens, d_model 512
block = Block()
y = block(torch.randn(2, 16, 512))
print(y.shape)                                 # torch.Size([2, 16, 512])
print(sum(p.numel() for p in block.parameters()))  # ~3.2M params in one block
```

Note what is *not* in the code: no recurrence, no convolution, no position-specific weights. Stack 32 of these blocks between an embedding table and an output head, train on next-token cross-entropy, and you have the skeleton of every frontier LLM. The manual version of attention — scores, mask, softmax, weighted sum — is exactly Steps 2–5 of the worked example; `F.scaled_dot_product_attention` is the fused, FlashAttention-backed kernel that production uses.

## 14. Why attention won: RNNs and CNNs compared

| Dimension | RNN / LSTM | CNN (for sequences) | Transformer |
|---|---|---|---|
| How context flows | Step-by-step hidden state | Local kernels, stacked for reach | Direct all-pairs attention |
| Path length between distant tokens | $O(n)$ steps — gradients fade | $O(\log n)$ with dilated stacks | $O(1)$ — one attention hop |
| Training parallelism | None across time (sequential) | Full | Full |
| Compute per layer | $O(n d^2)$ | $O(n k d^2)$, kernel size $k$ | $O(n^2 d + n d^2)$ |
| Memory at inference | $O(d)$ state — tiny | $O(n d)$ activations | KV cache $O(L h_{kv} d_k n)$ |
| Long-range exact recall | Poor; state is a bottleneck | Indirect | Excellent; direct addressing |
| Weakness | Vanishing gradients, slow training | Needs depth for global context | Quadratic cost in $n$ |

RNNs compress the past into a fixed-size state — an information bottleneck that strangles long-range dependencies and forces sequential training, so GPUs idle. CNNs parallelise but see only local windows per layer. Attention pays quadratic compute to buy $O(1)$ path length and full parallelism — a trade that looked expensive in 2017 and looks inspired in the era of massive parallel hardware. The quadratic bill is now the industry's central cost problem, which is why state-space models (Mamba) and hybrid architectures keep challenging attention for very long contexts: linear-time sequence mixing with a compressed state, trading exact recall for efficiency. A PM should know the frontier is "attention where recall matters, cheaper mixing where it doesn't", not a settled monoculture.

## 15. Failure modes and traps

- **Hallucination is architectural, not a bug to patch.** The objective rewards plausible next tokens, not truth. Fluency and factuality are different axes; grounding (retrieval, tools, citations), constrained decoding, and verification layers are product responsibilities.
- **Attention weights ≠ explanation.** Do not sell attention maps as audit trails for regulated decisions.
- **Context stuffing.** Max-length prompts raise TTFT quadratically, dilute attention (lost-in-the-middle), and cost more per query — while often scoring *worse* than tight retrieval. Measure; do not assume more context is better.
- **Ignoring the KV cache in capacity plans.** Concurrency × context length × cache-per-token is frequently the binding GPU-memory constraint, ahead of weights.
- **Tokenisation surprises.** Numbers, IDs, code, tables, and Indic scripts tokenise inefficiently; cost models built on English prose underestimate production spend. Always measure tokens on real payloads.
- **Position extrapolation.** A model fine-tuned or RoPE-stretched to 128k may silently degrade at 60k. Evaluate at deployment lengths with deployment-like documents.
- **Repetition and degeneration.** Greedy decoding can loop; sampling temperature trades determinism for diversity. For extraction and classification, temperature 0 (or structured outputs) is usually right; for brainstorming, it is not.
- **Prompt-order sensitivity.** Same content, different order, different answer — because attention is position-aware. Pin ordering in prompts and regression-test it.
- **Assuming bigger context removes the need for data architecture.** Permissions, freshness, and provenance still require retrieval design; a context window is not a database.

## 16. PM implications: cost, latency, and design levers

**Cost model.** Per-request cost ≈ input tokens × input price + output tokens × output price, with output typically 3–5× pricier per token because decode is serial and bandwidth-bound. Levers, in rough order of impact: retrieve less but better context; cache shared prefixes (system prompts, few-shot examples, static documents); route easy queries to smaller models; cap output length and use structured outputs to stop rambling; batch offline workloads; quantise or use GQA/sliding-window models when self-hosting.

**Latency model.** User-perceived latency = TTFT (prefill; grows with prompt length, superlinearly at long context) + output tokens × time-per-output-token (decode; grows slowly with context as the KV cache lengthens). Streaming hides decode latency but not TTFT. For voice agents and autocomplete, TTFT budgets of a few hundred milliseconds force short prompts, small models, or speculative decoding; for document analysis, a 5-second TTFT with a thorough answer is fine. Spec the two numbers separately — "fast" is not a requirement.

**Architecture choices the mechanics dictate.** RAG versus long-context is an attention-economics question (Section 11.3), not a fashion choice. Fine-tuning changes weights (behaviour, format, style); retrieval changes context (facts, freshness, permissions) — confusing the two wastes quarters. Encoder models remain cheaper and better for embeddings, classification, and reranking; do not run a frontier decoder where a 100M-parameter encoder wins on cost and latency. Agent loops multiply everything: each step re-sends growing history, so token budgets, context compression, and step caps are product requirements, not engineering details.

**Vendor questions that expose real understanding.** What is the KV-head count and cache per token? Is prefix caching supported and how is it priced? What are TTFT and decode rate at *our* prompt/output lengths, under concurrency? How was long context achieved — trained natively or RoPE-stretched — and what do needle tests show at 50% and 90% of the window? Which tokeniser, and what is our measured tokens-per-document on real data? Answers to these predict your bill and your p95 latency better than any benchmark chart.

## 17. Interview questions with model answers and follow-ups

**Q1: Explain how a Transformer works in two minutes.** A: Text is split into tokens, each embedded as a vector. Stacks of identical blocks refine these vectors: multi-head self-attention lets each token pull information from relevant other tokens (queries match keys, values get mixed), and a feed-forward network transforms each token independently, with residual connections and normalisation keeping the deep stack trainable. Positional information (RoPE in modern models) tells attention about order. A decoder is trained to predict the next token with cross-entropy; generation repeats that prediction one token at a time, reusing a KV cache. Follow-up — *where does knowledge live?* Mostly in FFN weights; attention routes information to where it is needed.

**Q2: Why divide by $\sqrt{d_k}$ in attention?** A: Dot products of $d_k$-dimensional unit-variance vectors have variance $d_k$; unscaled, scores grow with dimension, softmax saturates, and gradients vanish. Scaling restores unit variance so softmax stays responsive. Follow-up — *what if $d_k$ is small?* Scaling matters less; the correction is exactly calibrated to dimension.

**Q3: What is the KV cache and why does it matter commercially?** A: Cached keys/values for past tokens so decode computes only the new token's Q/K/V and attends over history. It turns generation from quadratic recomputation per step into linear, but consumes memory proportional to layers × KV heads × head dim × context × concurrency — often the binding serving constraint. Follow-up — *how do you shrink it?* GQA/MQA, cache quantisation, sliding-window attention, prefix sharing, paged memory management.

**Q4: Why are output tokens priced higher than input tokens?** A: Input (prefill) is parallel, compute-bound matrix multiplication; output (decode) is serial, one token at a time, memory-bandwidth-bound. Same token count, far worse hardware utilisation. Follow-up — *product lever?* Shorter, structured outputs; streaming for perceived latency; smaller models for drafting (speculative decoding).

**Q5: Encoder vs decoder vs encoder–decoder — when each?** A: Encoder (bidirectional) for understanding tasks — embeddings, classification, reranking. Decoder (causal) for generation and general-purpose LLMs. Encoder–decoder for transduction with a distinct input — translation, speech recognition. Follow-up — *why did decoder-only win?* One objective, one stack, scales cleanly, every task as completion; in-context learning emerged from scale.

**Q6: A stakeholder wants to stuff 200k tokens of contracts into every query "because the model supports it". Response?** A: Prefill cost and TTFT grow superlinearly, lost-in-the-middle degrades accuracy, and per-query cost explodes; propose retrieval of relevant clauses with citations, reserve full-context for whole-document tasks, and A/B on accuracy, latency, and cost per resolved query. Follow-up — *when is stuffing right?* Small static corpora with prefix caching, cross-document contradiction checks, summarisation — where global attention is the point.

**Q7: What changed between the 2017 Transformer and a modern LLM?** A: Pre-norm RMSNorm instead of post-norm LayerNorm, RoPE instead of sinusoidal positions, SwiGLU instead of ReLU FFN, GQA for KV-cache economy, FlashAttention kernels, no biases in most projections, and vastly more data/compute plus instruction tuning. The block skeleton is unchanged. Follow-up — *why pre-norm?* Cleaner gradient flow through the residual stream; stable deep training.

**Q8: How would you cut our LLM bill by 40% without hurting quality?** A: Measure tokens by component first. Then: tighten retrieval (fewer, reranked chunks), enable prefix caching, route by difficulty to smaller models, cap and structure outputs, cache deterministic responses, batch offline jobs, and re-evaluate quality on a golden set at each step. Follow-up — *what do you refuse to cut?* Evaluation coverage and the context that carries permissions/freshness — cheap and wrong is not cheap.

## 18. Practice problems (with solutions)

**P1.** A head has $d_k = 64$. Queries and keys have unit-variance components. What is the standard deviation of raw scores, and what divisor does attention apply? **Solution:** Variance of the dot product is $d_k = 64$, so standard deviation is 8; attention divides by $\sqrt{64} = 8$, restoring unit variance.

**P2.** Model: $L = 40$, $h_{kv} = 8$, $d_k = 128$, bf16 cache, context 16384. KV cache per sequence? **Solution:** $2 \times 40 \times 8 \times 128 \times 16384 \times 2$ bytes $= 2{,}684{,}354{,}560$ bytes $\approx 2.5$ GiB per sequence. Ten concurrent users: 25 GiB of cache.

**P3.** In the worked example, what would token C's output be *without* the causal mask — and why is that illegal in a decoder? **Solution:** Row 3 is unchanged (C is last; nothing to mask), so output stays $[1.824, 0.822]$. The mask changes rows 1–2: unmasked, A and B would attend to future tokens, leaking the answer during training and breaking the match with left-to-right generation.

**P4.** Logits for the next token are $[1, 3, 2]$; the true token is the second. Compute the loss. **Solution:** Softmax: $e^1 \approx 2.718$, $e^3 \approx 20.086$, $e^2 \approx 7.389$; sum $\approx 30.193$; $p_{true} \approx 20.086/30.193 \approx 0.665$; loss $= -\log 0.665 \approx 0.408$ nats; perplexity $\approx 1.50$.

**P5.** Prompt length doubles from 8k to 16k tokens. Roughly what happens to prefill attention compute and to KV-cache size? **Solution:** Attention compute scales as $n^2$, so about 4× (projections/FFN only 2×, so total prefill grows between 2× and 4×, closer to 4× at long context). KV cache scales linearly: exactly 2×.

**P6.** $d_{model} = 2048$, $h = 16$. Head dimension? Attention parameters per layer (ignoring GQA and biases)? **Solution:** $d_k = 2048/16 = 128$. Parameters $\approx 4 d_{model}^2 = 4 \times 2048^2 \approx 16.8$ million per layer.

## 19. Cheat sheet

- Pipeline: tokens → embeddings (+ position via RoPE) → L × [RMSNorm → multi-head causal attention → residual → RMSNorm → SwiGLU FFN → residual] → final norm → logits → softmax.
- Attention: $\mathrm{softmax}(QK^{\top}/\sqrt{d_k} + M)V$; Q = seek, K = advertise, V = contribute; $\sqrt{d_k}$ keeps softmax gradients alive.
- Multi-head: parallel relationship types; $d_k = d_{model}/h$; GQA shrinks the KV cache.
- FFN: per-token MLP, ~2/3 of parameters, where much factual knowledge sits; SwiGLU is the modern form.
- Residuals + pre-norm: why 100-layer stacks train.
- Training: next-token cross-entropy, teacher forcing, full parallelism; perplexity $= e^{\text{loss}}$.
- Inference: prefill parallel/quadratic (TTFT), decode serial/bandwidth-bound (tokens/sec); KV cache $= 2 L h_{kv} d_k n \times$ bytes.
- Complexity: attention $O(n^2 d)$ compute; projections/FFN $O(n d^2)$; FlashAttention fixes memory, not asymptotics.
- Product laws: output tokens cost more; long context is a capacity decision; retrieval usually beats stuffing; advertised context ≠ usable context; attention weights ≠ explanations.

## Sources

- Vaswani et al., *Attention Is All You Need* (2017) — https://arxiv.org/abs/1706.03762
- Jay Alammar, *The Illustrated Transformer* — https://jalammar.github.io/illustrated-transformer/
- Hugging Face Transformers documentation — https://huggingface.co/docs/transformers/
- Su et al., *RoFormer: Enhanced Transformer with Rotary Position Embedding* (2021) — https://arxiv.org/abs/2104.09864
- Shazeer, *GLU Variants Improve Transformer* (2020) — https://arxiv.org/abs/2002.05202
- Ainslie et al., *GQA: Training Generalized Multi-Query Transformer Models* (2023) — https://arxiv.org/abs/2305.13245
- Dao et al., *FlashAttention* (2022) — https://arxiv.org/abs/2205.14135
- Liu et al., *Lost in the Middle* (2023) — https://arxiv.org/abs/2307.03172
