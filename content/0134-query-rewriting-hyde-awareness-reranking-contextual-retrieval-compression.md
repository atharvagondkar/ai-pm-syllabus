---
title: query rewriting, HyDE awareness, reranking, contextual retrieval/compression
group: TRACK B — AI Product Management (core to frontier)
order: 134
---
# Query rewriting, HyDE, reranking, contextual retrieval/compression

## Definition

These are retrieval-quality techniques applied around the initial search. Query rewriting reformulates the user's query — expanding acronyms, resolving references from conversation, generating sub-queries — before searching. HyDE (hypothetical document embeddings) asks a model to draft a hypothetical answer, embeds that draft, and searches with it, bridging vocabulary gaps. Reranking reorders initial candidates with a more precise model, typically a cross-encoder. Contextual retrieval enriches chunks with situating context before embedding; contextual compression extracts only the query-relevant parts of retrieved passages before they enter the model's context.

## Intuition

A researcher does not type your rambling question verbatim into the archive. They translate it into the archive's vocabulary, imagine what the right document would say, pull a pile of candidates, then read the pile properly and keep the best pages, highlighting the relevant paragraphs. Each technique automates one of those researcher moves.

## How it works

Query rewriting shines in conversation: "What about for contractors?" becomes "leave policy eligibility for contractors" using history. It also expands internal acronyms via glossary, splits multi-part questions into sub-queries searched in parallel, and generates keyword variants for BM25 alongside the semantic query. Risks: rewriting away the user's precise terms (clause numbers, names) — keep the original query in the mix — and added latency.

HyDE exploits the fact that a hypothetical answer resembles real answer documents more than the question does. The draft need not be correct; its vocabulary and structure pull retrieval toward the right neighbourhood. It helps vague, conceptual queries and hurts precise ones, and costs a generation call per query.

Reranking is usually the largest single quality gain. First-stage retrieval (BM25 + vectors) optimises recall over millions of chunks; a cross-encoder then reads query and candidate together — full attention between them — and scores relevance precisely for the top 20–100. It is too slow for the whole corpus and ideal for the shortlist.

```
query -> rewrite/expand (+ original) -> hybrid retrieve top 50-100
      -> cross-encoder rerank -> top 5-10 -> contextual compression
      -> model context with citations
measure each stage: recall@100 (stage 1), precision@5 after rerank, answer accuracy
```

Contextual retrieval prepends a short generated blurb to each chunk before embedding ("This chunk is from the 2026 leave policy, section on contractors..."), fixing chunks that are ambiguous alone. Contextual compression then trims retrieved passages to relevant sentences, cutting tokens and distraction. Both cost model calls — at ingestion for the former, per query for the latter — so apply where measured gains justify them.

## Diagram

```text
        [User query]
            |
            v
        [Rewrite / HyDE expansion]
            |
            v
        [Hybrid retrieval]
            |
            v
        [Rerank top candidates]
            |
            v
        [Compress context for model]
```

## Worked example

Hypothetical: an HR assistant's recall@5 is 76%. Conversational query rewriting lifts it to 82% by resolving follow-up references. Adding cross-encoder reranking over top-50 candidates lifts precision@5 sharply and answer accuracy from 71% to 83%. Contextual chunk enrichment adds 2 more points on ambiguous policy chunks. HyDE helps conceptual questions (+4 points on that slice) but hurts clause-number queries, so it is routed only to queries without identifiers. Latency grows from 0.8s to 1.6s p50; the team accepts it for answer quality and caches rewrites for repeated questions. Hypothetical numbers; staged measurement is the method.

These techniques compose, but each adds a failure surface that needs monitoring. Rewriting can drift intent; rerankers can systematically demote a document type; compression can remove caveats. Stage-wise dashboards — rewrite acceptance, candidate recall, rerank movement, compression ratio, final answer quality — let teams attribute regressions to the stage that changed. Caching helps where queries repeat, but cache keys must include permission scope and corpus version, or yesterday's authorised answer leaks into today's different context. Latency budgets per stage keep quality work honest about user-facing cost.

## Comparisons & trade-offs

| Technique | Gain | Cost/risk | Apply when |
|---|---|---|---|
| Query rewriting | Resolves references, expands terms | Latency, drift from intent | Conversational search |
| HyDE | Bridges vocabulary gaps | Generation cost, precise-query harm | Vague conceptual queries |
| Reranking | Large precision gain | Compute per candidate | Almost always in production |
| Contextual retrieval | Fixes ambiguous chunks | Ingestion-time model calls | Chunk-heavy corpora |
| Contextual compression | Fewer tokens, less distraction | May cut needed caveats | Long passages |

## Failure modes & traps

- Rewriting that drops exact identifiers, names, or negations from the original query.
- HyDE drafts containing invented specifics that pull retrieval toward fiction.
- Reranking too few candidates, so the right passage never reaches the reranker.
- Compression trimming away exceptions and caveats, leaving the rule without its limits.
- Stacking every technique without stage-wise measurement, paying latency for no gain.
- Evaluating only end answers, unable to tell which stage helped or hurt.

## Interview follow-ups

**Q1. Which technique gives the most gain first?** Usually reranking, then conversational query rewriting; I measure stage-wise recall and precision to decide.

**Q2. When does HyDE hurt?** Precise queries with identifiers or rare terms, where the hypothetical draft dilutes exact signals; route it selectively.

**Q3. How do you keep rewriting faithful?** Always search the original query too, preserve identifiers and negations, and eval rewrite quality on labelled conversations.

**Q4. Contextual retrieval versus compression?** Enrichment at ingestion fixes ambiguous chunks; compression at query time trims passages. Different stages, complementary.

**Q5. How do you budget latency?** Allocate per stage, cache rewrites, rerank bounded candidate counts, and trade techniques by measured gain per millisecond.

## Cheat sheet

- Rewrite for conversation; keep original query in the mix.
- HyDE: embed a hypothetical answer; route away from precise queries.
- Rerank top 50–100 with a cross-encoder: biggest precision lever.
- Contextual enrichment fixes ambiguous chunks at ingestion.
- Measure recall@100, precision@5, answer accuracy per stage.
