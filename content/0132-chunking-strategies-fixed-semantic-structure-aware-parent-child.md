---
title: chunking strategies (fixed, semantic, structure-aware, parent–child)
group: TRACK B — AI Product Management (core to frontier)
order: 132
---
# Chunking strategies: fixed, semantic, structure-aware, parent–child

## Definition

Chunking splits documents into passages for embedding, indexing, and retrieval. Fixed chunking cuts every N tokens with some overlap. Semantic chunking cuts where meaning shifts, detected by embedding dissimilarity between adjacent sentences. Structure-aware chunking respects document anatomy — headings, paragraphs, tables, code blocks, clauses. Parent–child chunking indexes small child chunks for precise matching but returns the larger parent section to the model for context. Chunking decides what retrieval can find and what the model can read; it is one of the highest-leverage, least glamorous choices in a RAG product.

## Intuition

Tearing a book into pages for a card catalogue: cut mid-sentence and cards are useless; one card per chapter and the catalogue matches everything vaguely. You want cards that each contain one complete idea, labelled with where they came from, and a way to fetch the surrounding chapter when a card looks right. That is chunking, plus metadata, plus parent–child retrieval.

## How it works

Fixed-size chunking (for example 512 tokens, 10–20% overlap) is simple and predictable, but slices through tables, lists, and arguments. Overlap reduces boundary losses at the cost of duplicate content in the index and in retrieved context. Semantic chunking embeds sentences and cuts at similarity drops; it produces coherent passages but variable sizes, extra compute, and thresholds that need tuning per corpus. Structure-aware chunking parses headings, sections, tables, and lists, chunking within sections and attaching the heading path as metadata or prepended context — usually the best default for enterprise documents, which have structure worth respecting.

Parent–child (small-to-big) resolves the precision/context tension: embed small chunks (128–256 tokens) so matching is sharp, but hand the model the parent section (1,000–2,000 tokens) so it sees definitions, caveats, and surrounding logic. Sentence-window retrieval is a variant: match one sentence, return its neighbours.

```
chunk size trade: smaller -> sharper matching, less context per hit, more chunks
                  larger  -> richer context, diluted embeddings, more token cost
overlap: 10-20% typical; metadata always: doc id, heading path, date, permissions
evaluate: recall@k and answer accuracy per strategy on labelled queries
```

Tables and code need special handling: keep tables whole or convert rows to text with headers repeated; never split a table mid-row. Chunk metadata — source, section, effective date, access control list, language — is as important as chunk text, because filtering and citation depend on it. Contextual enrichment, prepending a short generated description of where the chunk sits in its document, measurably improves retrieval for chunks that are ambiguous alone ("the limit is 5,000" — limit of what?).

## Diagram

```text
        [Document parsed with structure]
            |
            v
        [Chunk: fixed/semantic/parent]
            |
            v
        [Metadata attached per chunk]
            |
            v
        [Embed + index chunks]
            |
            v
        [Retrieve child, return parent]
```

## Worked example

Hypothetical: policy manuals chunked fixed at 512 tokens give recall@5 of 74% and frequent answers missing the exception clause in the next chunk. Structure-aware chunking by section with heading paths, parent–child return of the full section, and tables kept intact lifts recall@5 to 88% and answer accuracy from 69% to 84% on 400 labelled questions, at similar token cost because fewer, better parents replace many overlapping fragments. Index size falls 30% when overlap is removed. Hypothetical numbers; respecting document structure is the reliable win.

Chunking decisions should be revisited when content or questions change. A corpus that gains tables, code, or transcripts needs new parsers and strategies per type, routed by document classification at ingestion. Chunk size interacts with the embedding model too: models trained on short passages degrade on long chunks regardless of their stated context limit. Keep a chunking experiment harness — labelled questions, recall and answer metrics, index size, latency — so strategy changes are measured decisions. What wins on policy manuals may lose on support tickets; per-corpus tuning is normal, not inconsistency.

## Comparisons & trade-offs

| Strategy | Strength | Weakness | Best for |
|---|---|---|---|
| Fixed + overlap | Simple, uniform | Cuts meaning, duplicates | Quick baselines, plain text |
| Semantic | Coherent passages | Tuning, variable size, compute | Unstructured prose |
| Structure-aware | Respects headings/tables | Needs good parsers | Enterprise documents |
| Parent–child | Precise match + rich context | More index complexity | Default for quality RAG |

## Failure modes & traps

- Chunking before parsing properly, so headers, footers, and page numbers pollute every chunk.
- Splitting tables and lists mid-structure, destroying the information retrieval needs.
- No metadata on chunks, making permission filtering and citations impossible.
- Overlap so large the index and context fill with near-duplicates.
- One chunk size for every document type, from tweets to treaties.
- Tuning chunking by intuition instead of recall@k and answer accuracy.

## Interview follow-ups

**Q1. How do you choose chunk size?** By experiment: recall@k and answer accuracy across sizes on labelled queries, weighing token cost; parent–child often beats any single size.

**Q2. Why parent–child?** Small chunks match precisely; parent sections give the model definitions and caveats. It separates retrieval granularity from reading granularity.

**Q3. How do you handle tables?** Keep them whole or serialise rows with headers; never split mid-row; test retrieval on table questions explicitly.

**Q4. What metadata rides on chunks?** Source, heading path, date/version, permissions, language — filtering and citations depend on it.

**Q5. Semantic chunking worth it?** For unstructured prose sometimes; for structured enterprise docs, structure-aware usually wins with less tuning.

## Cheat sheet

- Chunking caps retrieval quality; test it, do not guess it.
- Structure-aware + parent–child is the strong default.
- Overlap 10–20% if fixed; tables/code kept whole.
- Metadata per chunk: source, headings, date, permissions.
- Evaluate recall@k and answer accuracy per strategy.
