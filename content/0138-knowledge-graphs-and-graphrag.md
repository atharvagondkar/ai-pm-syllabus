---
title: knowledge graphs and GraphRAG
group: TRACK B — AI Product Management (core to frontier)
order: 138
---
# Knowledge graphs and GraphRAG

## Definition

A knowledge graph represents entities (people, companies, products, accounts) as nodes and relationships (owns, works-for, depends-on, transacted-with) as edges, with properties on both. GraphRAG combines graph structure with retrieval-augmented generation: instead of retrieving only text chunks similar to the query, the system traverses relationships to gather connected entities and their source text, or uses community summaries built over graph clusters to answer global questions. It targets questions vector search handles poorly: multi-hop relationships, aggregations over a corpus, and "how are X and Y connected?"

## Intuition

Vector search finds pages that sound like your question. A knowledge graph is the corkboard with photos and string: it shows that the vendor, the subsidiary, and the sanctioned entity are connected through two hops, even though no single document says so. Some questions are about pages; others are about the string. GraphRAG reads both.

## How it works

Building the graph from text requires entity extraction and relation extraction — typically LLM-assisted — plus entity resolution: deciding that "J. Smith", "Jane Smith", and "jsmith@" are one node, while two different Jane Smiths are not. Extraction errors become graph facts, so provenance (which document asserted each edge, when, with what confidence) is essential. Graphs may also come from structured systems directly: CRM, org charts, transaction networks, product catalogues.

Query patterns split into local and global. Local GraphRAG starts from entities mentioned in the query, traverses neighbours within a few hops, and feeds connected entities plus their text chunks to the model. Global GraphRAG precomputes community detection over the graph and summarises each community, then answers corpus-wide questions ("main themes in customer complaints this quarter") from summaries — something top-k chunk retrieval cannot do, since no chunk contains the global answer.

```
build: extract entities/relations -> resolve duplicates -> graph + provenance
local query: entities in query -> traverse k hops -> nodes/edges + source chunks
global query: community summaries -> map-reduce answer over summaries
costs: extraction at ingestion, graph maintenance, traversal latency
```

Costs are substantial: LLM extraction over the corpus, resolution quality work, graph storage and updates as documents change, and evaluation difficulty. The PM test is whether your question distribution actually contains multi-hop or global questions at meaningful volume. For straightforward factoid retrieval over documents, well-tuned hybrid search plus reranking is cheaper and often better. Graph approaches earn their keep in investigations (fraud rings, beneficial ownership), impact analysis (what breaks if this service changes), and corpus-level synthesis.

## Diagram

```text
[Entities + relationships graph]
  +-- [Documents linked to nodes]
  +-- [Graph traversal retrieval]
  +-- [Vector search complements]
  +-- [Answer with path evidence]
```

## Worked example

Hypothetical: a compliance team investigates vendor risk. Vector RAG answers "What does Vendor X do?" well but fails "Which of our vendors share directors or addresses with sanctioned entities?" A graph built from vendor records, corporate registries, and contracts — entities resolved, edges with provenance — traverses two hops from sanctioned entities to vendors and surfaces three relationships no single document stated, each answer citing the edges and source documents. Hypothetical build cost: extraction and resolution took the majority of effort, and precision of entity resolution determined whether analysts trusted results. The graph complements, not replaces, document RAG for policy questions.

Graph quality work is unglamorous and decisive: sampling extracted edges for precision, auditing entity merges, and tracking how many answers cite graph paths that verify against source documents. Confidence scores on edges let the system hedge or exclude weak relationships rather than presenting extraction guesses as facts. Schema design — which entity and relation types exist — should follow the questions users actually ask, discovered from query logs and analyst interviews, not from an ontology exercise that models everything and answers nothing. Start narrow, prove value on one investigation workflow, then expand types.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Best for |
|---|---|---|---|
| Vector/hybrid RAG | Simple, cheap, strong factoids | No relationships, no global view | Document Q&A |
| Local GraphRAG | Multi-hop, connected evidence | Extraction/resolution cost | Investigations, impact analysis |
| Global GraphRAG | Corpus-wide synthesis | Summary freshness, build cost | Theme/trend questions |
| Structured graph queries | Precise, auditable | Needs clean structured data | CRM, transactions, org data |

## Failure modes & traps

- Extraction errors and bad entity resolution creating false relationships presented as fact.
- Building a graph because it is fashionable, for questions plain retrieval already answers.
- No provenance on edges, so analysts cannot verify or challenge connections.
- Graph staleness: documents update, edges do not, answers cite dead relationships.
- Traversal explosion: high-degree nodes flooding context with irrelevant neighbours.
- Evaluating only demo questions chosen to flatter graph traversal.

## Interview follow-ups

**Q1. When does GraphRAG beat vector RAG?** Multi-hop relationship questions and corpus-global synthesis, where the answer lives in connections or aggregates, not single passages.

**Q2. What is the hardest part of building one?** Entity resolution and extraction precision, with provenance per edge; graph quality caps answer trust.

**Q3. Local versus global GraphRAG?** Local traverses from query entities; global summarises graph communities for theme-level questions.

**Q4. How do you evaluate it?** Question sets split by type — factoid, multi-hop, global — comparing against strong hybrid RAG, with edge-level provenance checks.

**Q5. How do you keep it fresh?** Incremental extraction on document change, edge versioning with timestamps, and staleness monitoring.

## Cheat sheet

- Graph = entities + relationships + provenance per edge.
- Local GraphRAG: traverse from query entities. Global: community summaries.
- Entity resolution quality decides trust.
- Use for multi-hop/global questions; hybrid RAG for factoids.
- Extraction and maintenance costs are the price of admission.
