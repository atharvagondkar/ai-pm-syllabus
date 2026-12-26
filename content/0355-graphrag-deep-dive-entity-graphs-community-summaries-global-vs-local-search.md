---
title: GraphRAG deep dive: entity graphs, community summaries, global vs local search
group: Latest — Dec 2026 update
order: 355
---

# GraphRAG deep dive: entity graphs, community summaries, global vs local search

GraphRAG augments retrieval with a knowledge graph extracted from the corpus: entities and relationships are identified by an LLM during indexing, clustered into communities, and summarised at multiple levels. At query time, **local search** traverses the graph around specific entities for detailed questions, while **global search** reasons over community summaries to answer corpus-level, thematic questions ("what are the main risks across these reports?") that chunk retrieval cannot answer because no single chunk contains the answer.

**Version check (December 2026).** GraphRAG from Microsoft Research (Edge et al., arXiv 2404.16130, 2024): LLM-extracted entity graph, hierarchical Leiden communities, bottom-up community reports, map-reduce global search. Indexing is LLM-expensive; the open-source project is a research codebase — validate maintenance status before building on it.

Retrieval is no longer one technique with a vector database attached. By late 2026 the design space spans hybrid lexical-plus-dense search, graph and schema-constrained reasoning, cache-preloaded corpora, personal memory, table and API augmentation, and agentic search that plans its own retrieval — each fixing a different failure of naive chunk-and-embed RAG and each importing a different operational burden. The PM skill is matching the knowledge architecture to the question type, freshness, permission model and cost envelope, then proving the match with retrieval and answer evals rather than demos.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="GraphRAG deep dive: entity graphs, community summaries, global vs local search flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Extract</tspan><tspan x="85" dy="15">entities</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Build graph</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Community</tspan><tspan x="395" dy="15">summaries</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Local / global</tspan><tspan x="550" dy="15">search</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: GraphRAG builds an entity graph with community summaries for global sensemaking plus local entity search. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Vector RAG reads pages; GraphRAG also draws the map of who connects to whom and writes chapter summaries of each region. Ask "what did the contract say about termination?" and page retrieval wins. Ask "how are these forty companies, people and lawsuits interconnected, and what themes recur?" and you need the map. The catch is cartography is expensive: extracting entities, resolving duplicates, building communities and summarising them costs many LLM calls per document, and redrawing the map when documents change is the operational pain that decides real deployments.

Separate four questions that demos blur together: is the right evidence in the corpus, can the retriever find it, does the generator use it faithfully, and is the user allowed to see it? Each has a different fix and a different metric. Architectures in this family differ in where they spend computation — at indexing time, at query time, or in a cache — and in what structure they impose on knowledge before the model ever sees it.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Entity and relationship extraction

LLM extracts entities, relationships and claims from text units; mentions merged into a graph with descriptions.

### Community detection

Leiden algorithm partitions graph into hierarchical communities of closely related entities.

### Community reports

LLM-generated summaries per community, bottom-up, enabling corpus-level themes to be answered without reading everything.

### Global search

Map-reduce over community reports for sensemaking questions: themes, patterns, overall narrative across the corpus.

### Local search

Entity-anchored fan-out over graph neighbours, relationships and source text for specific questions.

### Cost and freshness

Indexing runs the corpus through an LLM; updates require re-extraction and re-summarisation. Dynamic community selection prunes global-search cost.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
\text{Global answer} = \text{Reduce}\big(\{\text{Map}(\text{community report}_i, q)\}\big), \qquad \text{index cost} \propto \text{corpus tokens} \times \text{extraction passes}
$$

GraphRAG spends compute at indexing time to answer global questions naive RAG cannot: the paper showed comprehensiveness and diversity gains on million-token corpora for sensemaking queries. The bill arrives in indexing cost and update friction.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Plan GraphRAG operations before the first index build: extraction cost per document, incremental update procedure, summary regeneration triggers, and ACL handling for blended summaries. Track entity-resolution quality with sampled duplicate audits, since graph value decays as fragmentation grows. Route queries by type and measure local versus global path quality separately in production, not only in offline evals. Revisit the build-versus-simplify decision annually against improving long-context and summary-tree alternatives; GraphRAG's advantage is real but not permanent, and its maintenance bill arrives every month regardless.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: an investigative-desk assistant over 12,000 leaked and public documents. Question analysis: 55% specific ("did X meet Y?"), 45% thematic ("what networks connect these firms?"). Vector RAG scores 82% on specific, 41% on thematic. GraphRAG local+global scores 80% specific, 68% thematic. Indexing costs a hypothetical USD 4,800 in LLM extraction plus engineering time; weekly document additions require incremental graph updates costing USD 300/week and a day of freshness lag. The desk ships GraphRAG because thematic questions are its differentiating work, routing factoids to the cheaper vector path. A hypothetical HR-policy corpus with 95% factoid questions reaches the opposite conclusion with the same technology.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: 2M-token policy corpus. Naive RAG answers specific clause questions well but fails 'what themes changed across regions this year'. GraphRAG indexing costs a large one-off LLM spend; global queries then answer from community reports at moderate per-query cost. If global questions are 5% of traffic, route only those to GraphRAG and keep hybrid search for the rest. Architecture by question class again.

## 5. Code and artefacts

```python
# Indexing (offline, expensive):
#   text units -> extract entities/relationships/claims
#   -> merge graph -> Leiden communities -> community reports
def answer(question, graphrag, hybrid):
    if is_global_sensemaking(question):
        return graphrag.global_search(question)   # map-reduce reports
    if mentions_known_entity(question):
        return graphrag.local_search(question)    # entity fan-out
    return hybrid.search(question)                # default path
```

Routing by question class contains GraphRAG cost to where it wins. Validate extraction quality on your corpus: entity errors compound into graph and summary errors with confident presentation.

## 6. Options, comparisons and trade-offs

| Approach | Global/thematic Qs | Specific Qs | Indexing cost | Freshness |
|---|---|---|---|---|
| Vector RAG | Weak | Strong | Low | Easy, incremental |
| GraphRAG local | Medium | Strong | High | Graph updates needed |
| GraphRAG global | Strong | Weak–medium | High | Summaries go stale |
| RAPTOR trees | Medium–strong | Medium | Medium | Tree rebuilds |
| Long-context | Medium | Medium | None | Reload per query |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Blended-score decisions:** averaging factoid and thematic quality hides where GraphRAG wins and loses.
- **Entity-resolution debt:** duplicate/fragmented nodes quietly destroy traversal quality.
- **Stale summaries:** documents update, community summaries keep asserting last quarter's themes.
- **ACL leakage via summaries:** blended summaries expose content users may not see in source documents.
- **Indexing-cost surprise:** extraction calls per chunk make large-corpus builds a budget event.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Approve GraphRAG only with measured global-question demand, indexing budget and update strategy. Compare against hierarchical summarisation and long-context baselines at equal cost.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Global-question answer quality | Sensemaking value | Human-rated comprehensiveness and diversity |
| Indexing cost and refresh lag | Operational burden | Per corpus update cycle |
| Extraction precision audit | Graph quality | Sampled entity and relationship checks |
| Route share to global search | Cost containment | Only sensemaking queries pay |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: monitor retrieval recall, faithfulness, freshness lag and permission tests continuously; review unanswered-question clusters with content owners monthly; and re-run architecture ablations when corpus, embedding model or question mix changes materially. Knowledge products rot from the corpus inward, so freshness and gap analytics deserve the same meeting time as answer quality.

Decision checklist for this topic:

- Verify global-question answer quality — sensemaking value; enforce: human-rated comprehensiveness and diversity.
- Verify indexing cost and refresh lag — operational burden; enforce: per corpus update cycle.
- Verify extraction precision audit — graph quality; enforce: sampled entity and relationship checks.
- Verify route share to global search — cost containment; enforce: only sensemaking queries pay.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. GraphRAG or hybrid search?**

Model answer: Hybrid for specific fact retrieval; GraphRAG for corpus-wide sensemaking where community summaries earn indexing cost. Route by question class and measure both.

Follow-up to expect: Failure mode? Extraction errors and stale communities presented confidently.

**Q2. Corpus updates hourly. GraphRAG fit?**

Model answer: Poor without incremental indexing strategy; freshness lag and re-extraction cost dominate. Prefer hybrid plus summarisation layers with cheaper updates.

Follow-up to expect: Hybrid design? Graph layer refreshed daily, fresh documents via hybrid search meanwhile.

### Rapid-fire follow-ups

**Q: GraphRAG versus vector RAG for enterprise search?** A: Slice questions first. Mostly factoid with strict ACLs/freshness: vector/hybrid. Substantial thematic/sensemaking load over a relatively stable corpus: GraphRAG earns its indexing cost.

**Q: Local versus global search?** A: Local traverses entity neighbourhoods plus chunks for specific questions; global map-reduces community summaries for corpus-level themes.

**Q: What breaks first operationally?** A: Freshness and permissions — updating graphs/summaries incrementally and filtering blended summaries by user rights.

**Q: How do you evaluate it fairly?** A: Separate factoid and thematic eval sets, compare per slice against vector baseline, include indexing/maintenance cost in the decision.

**Q: Cheaper alternatives for thematic questions?** A: RAPTOR-style summary trees, precomputed topic summaries, or long-context over curated subsets — each with its own freshness trade-off.

## 10. Practice problems with solutions

**Problem 1.** Question: 'What are the main risk themes across all reports?' Search mode?

Solution: Global search over community reports.

**Problem 2.** Question: 'Who owns the payments escalation policy?' Mode?

Solution: Local or hybrid search; global map-reduce is wasteful.

**Problem 3.** Indexing cost doubles with corpus growth. Controls?

Solution: Route share limits, dynamic community selection, cheaper extraction models with quality gates.

## 11. Cheat sheet

- GraphRAG = entity graph + community summaries; local search for specifics, global for themes.
- Wins on sensemaking questions; ties/trails on factoids — always slice evals.
- Indexing cost and freshness maintenance are the real price.
- Entity resolution quality caps traversal value.
- Blended summaries complicate ACLs; plan permissions before building.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Entity and relationship extraction, Community detection, Community reports, Global search, Local search, Cost and freshness); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Edge et al., From Local to Global: A GraphRAG Approach to Query-Focused Summarization: [https://arxiv.org/abs/2404.16130](https://arxiv.org/abs/2404.16130)
- Microsoft, GraphRAG project: [https://github.com/microsoft/graphrag](https://github.com/microsoft/graphrag)
- Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks: [https://arxiv.org/abs/2005.11401](https://arxiv.org/abs/2005.11401)
