---
title: Tokenisation & Contextual Embeddings — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 98
---

# Tokenisation & Contextual Embeddings — Overview & Map

How text becomes model input and meaning: BPE tokenisation economics/equity, then static word embeddings to contextual Transformer representations.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Tokenisation & BPE | [Tokenisation & BPE](0098a-tokenisation-and-bpe.html) | Merges, fertility, token economics, special tokens |
| Word to Contextual Embeddings | [Word to Contextual Embeddings](0098b-word-to-contextual-embeddings.html) | Static→ELMo→BERT→sentence embeddings, pooling |

## Definition and intuition

Models do not read characters or words directly; they read **tokens**, discrete units drawn from a fixed vocabulary, each mapped to an integer id and then to a learned vector called an **embedding**. Tokenisation is the step that splits raw text into those units. Embedding is the step that gives each unit a position in a high-dimensional space where geometric closeness can encode similarity of meaning or usage.

The intuition is a compression-versus-coverage trade-off. A character vocabulary is tiny and can represent anything, but sequences become very long and the model must assemble spelling into meaning from scratch. A whole-word vocabulary gives short sequences for common words, but every unseen name, typo, or inflected form becomes an unknown token, and vocabularies explode for morphologically rich languages. Subword tokenisation, most commonly byte-pair encoding (BPE), sits between: frequent words stay whole, rare words split into familiar pieces, and nothing is truly unknown if the base alphabet covers the bytes.

Embeddings then evolved through three eras. **Static embeddings** such as word2vec and GloVe assign one vector per word type, so "bank" has the same representation in "river bank" and "bank account". **Contextual embeddings** from ELMo, BERT, and later Transformers compute a different vector for each occurrence, shaped by surrounding words through self-attention. **Sentence embeddings** pool or specially train representations of whole passages so that semantic search, clustering, and retrieval can compare texts by cosine similarity.

For an AI PM, tokenisation is not plumbing trivia. It determines API cost (you pay per token), effective context length, latency, and quality equity across languages: text in languages under-represented in tokeniser training splits into more tokens, costing more and fitting less into the same context window. Embedding choice determines whether search, deduplication, classification, and retrieval-augmented generation actually find the right material.

## Formal theory

BPE training starts with a base vocabulary, typically bytes or characters, and repeatedly merges the most frequent adjacent pair of symbols in a training corpus. After $M$ merges, the vocabulary contains the base symbols plus $M$ merged units, and encoding new text applies merges in learned order. Frequent strings such as "ing", "tion", or a common merchant name become single tokens; rare strings decompose into smaller pieces. Variants include WordPiece, which chooses merges by likelihood gain, and unigram tokenisation, which prunes a large candidate vocabulary to maximise corpus likelihood; SentencePiece implementations handle raw text without pre-splitting on spaces, important for languages and scripts where word boundaries differ.

A key measurement is **fertility**: the average number of tokens per word (or per character) for a language or domain. If English text averages $1.3$ tokens per word and another language averages $2.6$ under the same tokeniser, equivalent content costs roughly twice as many tokens, consumes twice the context, and often performs worse because meaning is fragmented across more pieces.

Static embeddings learn from co-occurrence. Skip-gram word2vec maximises the probability of context words given a centre word:

$$\max_{\theta}\sum_{t=1}^{T}\sum_{-c\le j\le c,\,j\ne0}\log P(w_{t+j}\mid w_t)$$

with $P(w_O\mid w_I)$ computed by softmax over the vocabulary, usually approximated by negative sampling. GloVe instead factorises a global co-occurrence matrix. Either way, distributional similarity emerges: words used in similar contexts land near each other, enabling analogies and nearest-neighbour inspection, but polysemy is collapsed into one vector.

Contextual models replace the lookup table with computation. In a Transformer layer, each token representation attends to others:

$$\text{Attention}(Q,K,V)=\text{softmax}\left(\frac{QK^{\top}}{\sqrt{d_k}}\right)V$$

where $Q$, $K$, and $V$ are learned projections of the token representations and $d_k$ is the key dimension. Stacked layers let a token's vector absorb syntax, sense, and discourse role: "charged" near "card" and "₹499" differs from "charged" near "battery". The tokeniser and model are a matched pair: embeddings are trained for specific token ids, so swapping tokenisers without retraining destroys meaning.

Sentence embeddings derive one vector per passage, by mean-pooling token vectors, using a special classification token, or training with contrastive objectives that pull paraphrases together and push unrelated texts apart. Similarity is usually cosine:

$$\text{sim}(a,b)=\frac{a^{\top}b}{\|a\|\,\|b\|}$$

Pooling and training objective must match the task: a model trained for paraphrase similarity may rank legally distinct but topically similar clauses as near-duplicates, which is wrong for compliance retrieval.

## Worked example (hypothetical)

Suppose a hypothetical fintech assistant answers questions over 50,000 help-centre and policy documents, and a customer conversation averages 800 English words of input plus retrieved context. At fertility $1.3$ tokens per word, that is $800\times1.3=1{,}040$ tokens. The same content in a regional language at fertility $2.6$ is $800\times2.6=2{,}080$ tokens. At a hypothetical price of ₹0.20 per 1,000 input tokens, cost per conversation is about ₹0.21 in English versus ₹0.42 in the regional language: a 2× cost for equivalent service, before counting output tokens.

Context effects compound the inequity. With an 8,192-token window and 1,500 tokens reserved for system prompt and answer, 6,692 tokens remain for retrieved passages. If each policy passage is 400 words, English passages cost $400\times1.3=520$ tokens, so about $6{,}692/520\approx12$ passages fit. Regional-language passages cost $400\times2.6=1{,}040$ tokens, so only about $6$ fit. Fewer retrieved passages can mean lower answer coverage for exactly the users the product claims to serve equally. The PM response is measurable: report fertility, cost per resolved conversation, and answer quality sliced by language; consider tokenisers or models with better multilingual coverage; and set retrieval budgets in tokens, not passages, so the trade-off is explicit.

Embedding arithmetic matters too. If a query vector $a=(1,0)$ and a document vector $b=(0.8,0.6)$ are compared, $\|b\|=\sqrt{0.64+0.36}=1$, so cosine similarity is $0.8$. A second document $c=(0.6,0.8)$ scores $0.6$. Retrieval ranks $b$ first, but if the threshold for showing a citation is $0.75$, only $b$ qualifies; thresholds therefore control both relevance and how often the assistant must say it does not know.

## Comparisons

| Representation | Unit | Context-sensitive? | Strength | Weakness | Typical use |
| --- | --- | --- | --- | --- | --- |
| Character / byte tokens | Character or byte | Depends on model | No unknowns, tiny vocabulary | Very long sequences, spelling burden | Noisy text, code, rare scripts |
| BPE subwords | Frequent substrings | No, ids are fixed | Compact, open vocabulary, efficient | Fertility inequity, odd splits of numbers/names | LLM input/output, translation |
| Static embeddings (word2vec/GloVe) | Word type | No | Cheap, interpretable neighbours | Polysemy collapsed, OOV words | Lightweight classification, features |
| Contextual embeddings (BERT-style) | Token occurrence | Yes | Sense-aware, strong transfer | Heavier compute, pooling choices matter | Classification, NER, extraction |
| Sentence embeddings | Whole passage | Yes | Fast semantic search and clustering | Objective mismatch, threshold sensitivity | Retrieval, dedup, RAG, routing |

## How to choose and sequence

Measure fertility/cost by language/domain, pin tokeniser with model, match pooling to objective, evaluate judged domain tasks.

Concretely: measure tokens per word and per resolved task for each language, script, and document type you serve, including numbers, account identifiers, and merchant names, which often split unpredictably. Pin tokeniser version to model version in configuration and tests, because silent tokeniser changes shift cost and behaviour. For embeddings, build a judged evaluation set from real queries, including hard negatives that are topically similar but legally or financially distinct, and tune similarity thresholds on that set rather than copying defaults. Sequence from measurement to model choice: if fertility is the problem, a better multilingual tokeniser may beat a larger model; if retrieval misses are the problem, embedding objective and chunking matter more than raw dimension count.

## Failure modes

- **Fertility inequity:** under-represented languages and scripts cost more tokens, fit less context, and answer worse; averages hide this unless metrics are sliced by language.
- **Number and identifier fragmentation:** amounts, dates, account numbers, and IFSC-style codes split into pieces that models miscount or transpose, a serious risk in financial text. Test arithmetic and copying on realistic formats.
- **Tokeniser–model mismatch:** using one model's tokeniser with another's embeddings produces garbage that can look superficially fluent in downstream generation.
- **Polysemy collapse:** static embeddings conflate senses ("charge", "interest", "settlement"), degrading classification and search in finance where these words are load-bearing.
- **Pooling mismatch:** mean-pooling token vectors from a model never trained for sentence similarity yields embeddings where everything looks similar; use models trained for the retrieval objective.
- **Threshold brittleness:** cosine cut-offs tuned on one corpus fail on another; small embedding-model upgrades shift score distributions and silently change what retrieval returns.
- **Chunking artefacts:** splitting documents mid-clause separates conditions from obligations, so retrieved passages support wrong answers even with good embeddings.
- **Vocabulary leakage of sensitive strings:** frequent names or identifiers becoming single tokens can memorise personal data in tokeniser training corpora; govern training data accordingly.

## Interview follow-ups

**1. Why not just use whole words or characters?**
Whole words fail on unseen names, typos, and inflections, and vocabularies explode. Characters never fail but make sequences long and force the model to learn spelling-to-meaning. Subwords balance sequence length, vocabulary size, and open-vocabulary coverage.

**2. Your Hindi-speaking users cost twice as much per conversation. What do you do?**
Measure fertility by language to confirm tokenisation is the cause, then evaluate models/tokenisers with stronger multilingual training, set token-based retrieval budgets, and report cost and quality per language so the inequity is a tracked product metric, not an anecdote.

**3. Static or contextual embeddings for transaction categorisation?**
Contextual if narratives are ambiguous ("transfer to bank" vs "river bank" is trivial, but "charge reversal" vs "service charge" is not) and volume supports the compute; static or TF-IDF baselines are cheap and surprisingly strong when merchant strings are stable. Bake off on labelled transactions sliced by category rarity.

**4. Retrieval returns plausible but wrong policy clauses. Tokenisation, embeddings, or chunking?**
Check all three: hard-negative evaluation reveals embedding objective mismatch, chunk inspection reveals separated conditions, and fertility checks reveal truncated context. Fix the layer the evidence indicts; raising top-K alone adds noise and cost.

**5. Can you upgrade the embedding model without re-indexing?**
No. Vectors from different models live in different spaces, so stored document embeddings must be recomputed and thresholds recalibrated, with dual-index or shadow evaluation during migration.

## Cheat sheet

- Tokens are the model's real input; words and characters are human conveniences.
- BPE merges frequent pairs; frequent strings become single tokens, rare ones split.
- Fertility (tokens per word) drives cost, context fit, and language equity.
- Static embeddings: one vector per word type; contextual: one vector per occurrence via attention.
- Sentence embeddings need pooling and training matched to the retrieval objective.
- Cosine similarity thresholds are product decisions; tune them on judged domain data.
- Pin tokeniser to model; re-index and recalibrate when embeddings change.

## Sources

- Sennrich et al., BPE (2016): [https://arxiv.org/abs/1508.07909](https://arxiv.org/abs/1508.07909)
- Devlin et al., BERT (2019): [https://arxiv.org/abs/1810.04805](https://arxiv.org/abs/1810.04805)
- Mikolov et al., word2vec (2013): [https://arxiv.org/abs/1301.3781](https://arxiv.org/abs/1301.3781)
