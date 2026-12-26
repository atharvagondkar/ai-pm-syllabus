---
title: Tokenisation (BPE), word embeddings to contextual embeddings
group: TRACK B — AI Product Management (core to frontier)
order: 98
---
# Tokenisation (BPE), word embeddings to contextual embeddings

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition

Tokenisation splits text into units (tokens) a model can process. Modern LLM tokenisers use subword algorithms — byte-pair encoding (BPE), WordPiece, SentencePiece/Unigram — learned from corpus statistics: frequent words become single tokens, rare words split into pieces, so vocabulary stays bounded (commonly tens of thousands to a few hundred thousand tokens; verify per model) with no unknown words. Word embeddings (word2vec, GloVe) assign one static vector per word type. Contextual embeddings (ELMo, BERT, GPT-style models) compute a vector per token occurrence, depending on surrounding context, so "bank" in "river bank" and "bank account" gets different representations.

## Intuition

Tokenisation is the model's alphabet and its billing unit. English averages roughly 4 characters or 0.75 words per token; code, numbers, and many non-English languages tokenise less efficiently, costing more and performing worse — a product equity issue. Subwords explain LLM quirks: struggling to count letters in a word (it sees chunks, not characters), arithmetic fragility (numbers split inconsistently), and why rare names get mangled. Contextual embeddings were the breakthrough that made one pre-trained model useful for almost every language task: meaning became a function of context, computed by transformer layers.

## How it works

BPE training: start with characters/bytes; repeatedly merge the most frequent adjacent pair; after N merges, the merge list defines tokenisation. Inference applies merges greedily by rank. Byte-level BPE (GPT family) guarantees any text is representable. Vocabulary size trades sequence length (larger vocab → fewer tokens, faster/cheaper) against embedding table size and rare-token under-training.

Static embeddings: word2vec (skip-gram/CBOW) and GloVe learned vectors from co-occurrence; one vector per word, polysemy conflated, out-of-vocabulary words unhandled. Contextual: transformer layers mix information across the sequence via attention; each layer's token vectors encode progressively more abstract context. Sentence/document embeddings pool token vectors or use dedicated embedding models trained contrastively for retrieval.

PM implications: context windows and pricing are in tokens — a 1,000-word document ≈ 1,300 English tokens, more in Hindi or Tamil script depending on tokeniser; latency scales with tokens generated; prompt design must budget tokens; multilingual products must test tokenisation cost/quality per language; structured data (JSON, IDs, account numbers) tokenises expensively and error-prone — validate formats in code, not by asking the model.

## Diagram

```text
        [Raw text (bytes/chars)]
            |
            v
        [BPE merges frequent pairs]
            |
            v
        [Subword tokens, bounded vocab]
            |
            v
        [Embeddings: static->contextual]
            |
            v
        [Model consumes token vectors]
```

## Worked example (hypothetical)

Hypothetical: a support copilot processes 2,000,000 conversations/month, average prompt+completion 1,800 tokens at a blended hypothetical $3 per million tokens = $10,800/month. Analysis shows 40% of prompt tokens are a static policy document pasted into every request. Moving to retrieval of only relevant policy sections cuts average prompt by 600 tokens: saving 2,000,000 × 600 × $3/1M = $3,600/month and reducing latency. Separately, Hindi conversations average 2.1× tokens of equivalent English with the chosen tokeniser — cost per resolved ticket is materially higher for Hindi users, informing model selection (a tokeniser with better Indic coverage) and pricing assumptions. Token economics is product economics.

## Comparisons & trade-offs

| Representation | Context-sensitive? | OOV handling | Typical use |
|---|---|---|---|
| Word-level + static embeddings | No | Fails on unseen words | Legacy NLP, small models |
| Subword tokenisation (BPE) | Input encoding only | Any text representable | All modern LLMs |
| Contextual embeddings (transformer) | Yes, per occurrence | Via subwords | Classification, extraction, generation |
| Sentence embeddings | Whole-text vector | Via subwords | Search, clustering, RAG |
| Character/byte models | Yes | Perfect | Research; long sequences costly |

## Failure modes & traps

- Budgeting context/cost in words or characters instead of tokens, per language.
- Expecting reliable letter-counting, spelling or arithmetic from subword models without tools.
- Pasting entire documents into prompts when retrieval would cut tokens and improve focus.
- Ignoring tokeniser differences when switching models: same text, different token counts and costs.
- Truncation silently cutting the end of long inputs — often where the question or latest message sits.

## Interview follow-ups

**Q: Why subword tokenisation?** A: It balances vocabulary size against coverage: common words are single tokens, rare words decompose into known pieces, nothing is truly out-of-vocabulary. The cost is quirks with characters, numbers and uneven efficiency across languages.

**Q: Static vs contextual embeddings?** A: Static gives one vector per word regardless of sense; contextual computes meaning from surroundings, which is why pre-trained transformers transfer across tasks. Sentence embeddings extend this to whole texts for retrieval.

**Q: How do tokens affect product decisions?** A: Pricing, latency, context limits, multilingual cost equity and prompt architecture (retrieval vs stuffing). I budget tokens per request like any other unit cost and monitor tokens per successful outcome.

**Q: Why do LLMs miscount letters?** A: They read subword chunks, not characters; "strawberry" may be three tokens with no explicit letter inventory. Tool use or character-aware prompting fixes specific cases; expecting native character reasoning is a category error.

A practical tokenisation audit for any LLM feature: measure tokens per request by language and by content type (prose, code, JSON, tables), identify the largest prompt components, and test truncation behaviour at context limits. Numbers, dates and identifiers deserve explicit tests, since inconsistent splitting undermines arithmetic and exact-match behaviour. When comparing models, normalise cost by task success rather than by token price alone — a tokeniser that represents your users' languages efficiently can outweigh a lower headline price per million tokens.

## Cheat sheet

- BPE merges frequent pairs; vocab ~30k–200k; English ≈ 0.75 words/token.
- Tokens = billing + latency + context unit; measure per language.
- Static embeddings: one vector/word. Contextual: vector per occurrence.
- Retrieval beats prompt-stuffing on cost, latency and focus.
- Numbers/IDs/JSON tokenise badly: validate in code.
