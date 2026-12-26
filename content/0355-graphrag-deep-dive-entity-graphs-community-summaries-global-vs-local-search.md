---
title: GraphRAG deep dive: entity graphs, community summaries, global vs local search
group: Latest — Dec 2026 update
order: 355
---
# GraphRAG deep dive: entity graphs, community summaries, global vs local search

## Definition

GraphRAG augments retrieval with a knowledge graph extracted from the corpus: entities and relationships are identified by an LLM during indexing, clustered into communities, and summarised at multiple levels. At query time, **local search** traverses the graph around specific entities for detailed questions, while **global search** reasons over community summaries to answer corpus-level, thematic questions ("what are the main risks across these reports?") that chunk retrieval cannot answer because no single chunk contains the answer.

## Intuition

Vector RAG reads pages; GraphRAG also draws the map of who connects to whom and writes chapter summaries of each region. Ask "what did the contract say about termination?" and page retrieval wins. Ask "how are these forty companies, people and lawsuits interconnected, and what themes recur?" and you need the map. The catch is cartography is expensive: extracting entities, resolving duplicates, building communities and summarising them costs many LLM calls per document, and redrawing the map when documents change is the operational pain that decides real deployments.

## Diagram

```text
documents --> entities + relations --> knowledge graph
                                          |  community summaries
        global question ------------------+--> map-reduce answer
        local question --> neighbourhood of named entities
```

## How it works / Formal theory

Indexing pipeline: chunk documents, extract entities/relationships/claims with an LLM, merge duplicate entities, build the graph, detect communities (e.g. Leiden clustering), generate community summaries bottom-up. Query paths: local search combines graph neighbourhood traversal with chunk retrieval around matched entities; global search map-reduces over community summaries, scoring partial answers and synthesising. Hybrid products route by question type: specific/factual to vector or local, thematic/aggregate to global.

```
indexing cost approx docs x chunks x extraction calls
                + communities x summarisation calls
global query cost approx community summaries scanned (map-reduce)
value case: share of questions that are global/thematic
  x quality lift on those questions
  > indexing + freshness maintenance cost
freshness lag = time for a changed document to reflect
  in graph + affected community summaries
```

PM evaluation must slice by question type: GraphRAG typically ties or slightly trails vector RAG on specific factoid questions while winning clearly on global sensemaking. Reporting one blended score hides the entire decision. Entity resolution quality caps everything — if "J. Smith", "John Smith" and "Smith, John" remain three nodes, traversal fragments. Privacy and permissions are harder than in vector stores: community summaries blend content across documents, so per-user ACL filtering of a precomputed summary is genuinely difficult.

## Worked example

Hypothetical: an investigative-desk assistant over 12,000 leaked and public documents. Question analysis: 55% specific ("did X meet Y?"), 45% thematic ("what networks connect these firms?"). Vector RAG scores 82% on specific, 41% on thematic. GraphRAG local+global scores 80% specific, 68% thematic. Indexing costs a hypothetical $4,800 in LLM extraction plus engineering time; weekly document additions require incremental graph updates costing $300/week and a day of freshness lag. The desk ships GraphRAG because thematic questions are its differentiating work, routing factoids to the cheaper vector path. A hypothetical HR-policy corpus with 95% factoid questions reaches the opposite conclusion with the same technology.

## Comparisons & trade-offs

| Approach | Global/thematic Qs | Specific Qs | Indexing cost | Freshness |
|---|---|---|---|---|
| Vector RAG | Weak | Strong | Low | Easy, incremental |
| GraphRAG local | Medium | Strong | High | Graph updates needed |
| GraphRAG global | Strong | Weak–medium | High | Summaries go stale |
| RAPTOR trees | Medium–strong | Medium | Medium | Tree rebuilds |
| Long-context | Medium | Medium | None | Reload per query |

## Failure modes & traps

- **Blended-score decisions:** averaging factoid and thematic quality hides where GraphRAG wins and loses.
- **Entity-resolution debt:** duplicate/fragmented nodes quietly destroy traversal quality.
- **Stale summaries:** documents update, community summaries keep asserting last quarter's themes.
- **ACL leakage via summaries:** blended summaries expose content users may not see in source documents.
- **Indexing-cost surprise:** extraction calls per chunk make large-corpus builds a budget event.

## Interview follow-ups

**Q: GraphRAG versus vector RAG for enterprise search?** A: Slice questions first. Mostly factoid with strict ACLs/freshness: vector/hybrid. Substantial thematic/sensemaking load over a relatively stable corpus: GraphRAG earns its indexing cost.

**Q: Local versus global search?** A: Local traverses entity neighbourhoods plus chunks for specific questions; global map-reduces community summaries for corpus-level themes.

**Q: What breaks first operationally?** A: Freshness and permissions — updating graphs/summaries incrementally and filtering blended summaries by user rights.

**Q: How do you evaluate it fairly?** A: Separate factoid and thematic eval sets, compare per slice against vector baseline, include indexing/maintenance cost in the decision.

**Q: Cheaper alternatives for thematic questions?** A: RAPTOR-style summary trees, precomputed topic summaries, or long-context over curated subsets — each with its own freshness trade-off.

## Operating notes

Plan GraphRAG operations before the first index build: extraction cost per document, incremental update procedure, summary regeneration triggers, and ACL handling for blended summaries. Track entity-resolution quality with sampled duplicate audits, since graph value decays as fragmentation grows. Route queries by type and measure local versus global path quality separately in production, not only in offline evals. Revisit the build-versus-simplify decision annually against improving long-context and summary-tree alternatives; GraphRAG's advantage is real but not permanent, and its maintenance bill arrives every month regardless.

## Cheat sheet

- GraphRAG = entity graph + community summaries; local search for specifics, global for themes.
- Wins on sensemaking questions; ties/trails on factoids — always slice evals.
- Indexing cost and freshness maintenance are the real price.
- Entity resolution quality caps traversal value.
- Blended summaries complicate ACLs; plan permissions before building.
