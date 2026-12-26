---
title: RAPTOR & hierarchical retrieval: summarisation trees for long documents
group: Latest — Dec 2026 update
order: 365
---
# RAPTOR & hierarchical retrieval: summarisation trees for long documents

## Definition

RAPTOR (Recursive Abstractive Processing for Tree-Organized Retrieval) builds a hierarchical tree over a document collection: chunks are embedded, clustered, and summarised; summaries are embedded, clustered and summarised again, recursively, until a root summary remains. Retrieval can then draw from any level — leaf chunks for specific details, mid-level summaries for section themes, high-level summaries for whole-corpus questions — giving one index that serves both detail and overview questions over long documents.

## Intuition

A long report needs both an index and a table of contents with chapter summaries. Flat chunk retrieval is only the index: it finds the page mentioning "churn" but cannot answer "what is this report's overall argument about churn?" RAPTOR builds the missing layers — summaries of clusters of passages, then summaries of summaries — so a thematic question retrieves the chapter-level digest while a specific question still lands on the exact paragraph. The tree is the product idea: match retrieval altitude to question altitude.

## Diagram

```text
chunks --> cluster + summarise --> summarise summaries (tree)
query --> retrieve at right tree level (detail or theme) --> answer
```

## How it works / Formal theory

Construction: chunk and embed; cluster chunks (soft clustering allows a chunk in multiple clusters, reflecting multiple themes); summarise each cluster with an LLM; embed summaries; repeat until few nodes remain. Retrieval options: tree traversal (descend from root choosing relevant branches) or collapsed-tree search (flatten all levels into one index, retrieve top-k across levels). Collapsed search is simpler and usually stronger; traversal is cheaper on huge trees. Update cost is the weakness: changing documents can invalidate clusters and summaries up the tree, forcing partial or full rebuilds.

```
indexing cost approx chunks x embedding
  + sum over levels (clusters x summarisation calls)
retrieval quality by question altitude:
  detail questions -> leaf chunks; thematic -> upper summaries
rebuild cost on update grows with tree height and cluster churn
summary faithfulness: upper levels compound lower-level errors
```

Compare against neighbours: parent–child chunking (retrieve small chunk, return larger parent context) solves context completeness, not thematic questions. GraphRAG builds entity/community structure for relational sensemaking at higher indexing cost. RAPTOR occupies a middle rung: thematic retrieval over long documents without entity extraction. Evaluation must slice detail versus thematic questions, and audit summary faithfulness — a fluent summary that subtly inverts a finding poisons every answer retrieved from that level.

## Worked example

Hypothetical: a research assistant over 300 long industry reports (average 80 pages). Flat hybrid RAG: detail questions 85% correct, thematic questions ("how is the sector's stance on X evolving?") 47%. RAPTOR index with three levels: detail 84% (unchanged), thematic 69%, because mid/high summaries capture cross-report themes. Indexing cost a hypothetical $1,900 in summarisation calls; monthly report additions trigger partial rebuilds costing $220 and a 6-hour freshness lag. The team accepts this for a research product where thematic questions are 40% of usage, and keeps flat retrieval for a separate policy-lookup tool where they are 3%.

## Comparisons & trade-offs

| Approach | Thematic Qs | Detail Qs | Indexing cost | Update pain |
|---|---|---|---|---|
| Flat chunk RAG | Weak | Strong | Low | Minimal |
| Parent–child chunking | Weak–medium | Strong, fuller context | Low | Minimal |
| RAPTOR | Strong | Strong | Medium–high | Tree rebuilds |
| GraphRAG | Strong, relational | Medium–strong | High | Graph + summaries |
| Precomputed topic summaries | Medium | Weak | Medium | Regeneration |

## Failure modes & traps

- **Summary compounding:** errors at lower levels baked into every summary above them.
- **Stale tree:** documents updated, summaries asserting superseded findings.
- **Altitude mismatch:** thematic summary retrieved for a detail question, vague answer with confident tone.
- **Cluster incoherence:** unrelated chunks clustered by superficial similarity, summary becomes mush.
- **Rebuild economics ignored:** update frequency makes tree maintenance costlier than the quality gain.

## Interview follow-ups

**Q: RAPTOR versus GraphRAG?** A: RAPTOR summarises clustered text hierarchically for thematic questions; GraphRAG extracts entities/relations for relational sensemaking. RAPTOR is cheaper to build, GraphRAG stronger on entity-network questions.

**Q: RAPTOR versus parent–child chunking?** A: Parent–child returns bigger context around a matched chunk; RAPTOR adds summary levels that answer questions no single chunk contains.

**Q: How do you handle updates?** A: Incremental re-clustering/re-summarisation where feasible, scheduled partial rebuilds, freshness labelling — and honest assessment of whether update rate kills the approach.

**Q: How do you evaluate summary faithfulness?** A: Sample summaries against source chunks for unsupported/inverted claims; slice answer quality by retrieval level.

**Q: Tree traversal or collapsed search?** A: Collapsed usually wins on quality and simplicity; traversal for very large trees where search cost matters.

## Operating notes

Schedule tree maintenance as an operational cost line: rebuild cadence, summarisation spend, freshness lag communicated to users where it matters. Audit summary faithfulness per level with sampled comparisons against source chunks, and track answer quality by retrieval level to catch altitude mismatch. Log which level served each answer; a drift toward upper-level summaries for detail questions signals index or routing problems. Reassess RAPTOR against parent–child chunking and GraphRAG as corpora and question mixes evolve, because the right rung changes with usage.

## Cheat sheet

- RAPTOR = recursive cluster-and-summarise tree over chunks; retrieve at any altitude.
- Detail questions use leaves; thematic questions use upper summaries.
- Indexing and rebuild costs are the price; update rate decides viability.
- Audit summary faithfulness — errors compound upward.
- Middle rung between flat RAG and GraphRAG for long-document themes.
