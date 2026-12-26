---
title: RAPTOR & hierarchical retrieval: summarisation trees for long documents
group: Latest — Dec 2026 update
order: 365
---

# RAPTOR & hierarchical retrieval: summarisation trees for long documents

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
RAPTOR (Recursive Abstractive Processing for Tree-Organized Retrieval) builds a hierarchical tree over a document collection: chunks are embedded, clustered, and summarised; summaries are embedded, clustered and summarised again, recursively, until a root summary remains. Retrieval can then draw from any level — leaf chunks for specific details, mid-level summaries for section themes, high-level summaries for whole-corpus questions — giving one index that serves both detail and overview questions over long documents.

## 2. Intuition
A long report needs both an index and a table of contents with chapter summaries. Flat chunk retrieval is only the index: it finds the page mentioning "churn" but cannot answer "what is this report's overall argument about churn?" RAPTOR builds the missing layers — summaries of clusters of passages, then summaries of summaries — so a thematic question retrieves the chapter-level digest while a specific question still lands on the exact paragraph. The tree is the product idea: match retrieval altitude to question altitude.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Tree construction | Chunk, embed, cluster, summarise; repeat recursively until one root summary remains. | See failure table in section 9 |
| Collapsed vs tree traversal | Search all levels at once (collapsed) or descend level by level; different recall/latency profiles. | See failure table in section 9 |
| Summary provenance | Every summary node must trace to leaf chunks so citations land on source text, not on a summary of a summary. | See failure table in section 9 |

### 3.1 Tree construction
Chunk, embed, cluster, summarise; repeat recursively until one root summary remains. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Collapsed vs tree traversal
Search all levels at once (collapsed) or descend level by level; different recall/latency profiles. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Summary provenance
Every summary node must trace to leaf chunks so citations land on source text, not on a summary of a summary. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="RAPTOR &amp; hierarchical retrieval: summarisation trees for long documents diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Tree construction</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Collapsed vs tree</tspan><tspan x="290" dy="15">traversal</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Summary provenance</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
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

## 6. Deep mechanism: what experts actually manage
RAPTOR (Sarthi et al.) recursively clusters chunks and summarises clusters, building a tree whose upper nodes capture document-level themes and lower nodes keep detail. Retrieval over the collapsed tree lets a thematic question match a summary node while a detail question matches a leaf — solving the flat-chunk problem where no single chunk contains the answer to 'what changed across this 300-page report'. Costs are real: summarisation spend at ingestion, staleness when leaves change (ancestors must be rebuilt), and summary hallucination risk compounding up the tree. Mitigate by citing leaves, verifying summary claims against children, and rebuilding only affected branches on update.

Retrieval quality is a systems property: corpus, parsing, indexing, ranking, synthesis and citation each cap the ceiling, and the binding constraint is rarely the generator. Expert practice measures each stage separately, slices by question type and evidence location, and prices ingestion and query-time compute against accuracy gained. The recurring PM error is buying a more capable model to compensate for evidence that never reached the context window.

## 7. Formal model (KaTeX)
$$
N_{nodes}\approx N_{leaf}\left(1+\frac{1}{b}+\frac{1}{b^2}+\cdots\right)=\frac{N_{leaf}\,b}{b-1}
$$

With branching factor b (chunks per cluster), total nodes are a geometric series: b=8 gives about 1.14x leaf count — storage is cheap; summarisation calls are the real cost.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a research assistant over 300 long industry reports (average 80 pages). Flat hybrid RAG: detail questions 85% correct, thematic questions ("how is the sector's stance on X evolving?") 47%. RAPTOR index with three levels: detail 84% (unchanged), thematic 69%, because mid/high summaries capture cross-report themes. Indexing cost a hypothetical USD 1,900 in summarisation calls; monthly report additions trigger partial rebuilds costing USD 220 and a 6-hour freshness lag. The team accepts this for a research product where thematic questions are 40% of usage, and keeps flat retrieval for a separate policy-lookup tool where they are 3%.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: 200 reports x 400 chunks = 80,000 leaves. b=10: level-1 summaries 8,000, level-2 800, level-3 80; 8,880 summarisation calls at USD 0.02 = USD 178 ingestion. Thematic-question accuracy 52% to 79%; detail questions unchanged at 84%. Update cost: one changed leaf invalidates 3 ancestors, so a 1% daily leaf churn means roughly 800 leaf updates plus about 2,300 summary rebuilds if done naively per leaf — batch by branch to cut that by an order of magnitude. If documents update hourly, tree maintenance may erase the benefit; flat retrieval plus query-time synthesis wins.

## 9. Comparisons, trade-offs and failure modes
| Approach | Thematic Qs | Detail Qs | Indexing cost | Update pain |
|---|---|---|---|---|
| Flat chunk RAG | Weak | Strong | Low | Minimal |
| Parent–child chunking | Weak–medium | Strong, fuller context | Low | Minimal |
| RAPTOR | Strong | Strong | Medium–high | Tree rebuilds |
| GraphRAG | Strong, relational | Medium–strong | High | Graph + summaries |
| Precomputed topic summaries | Medium | Weak | Medium | Regeneration |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Summary compounding | **Summary compounding:** errors at lower levels baked into every summary above them. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Stale tree | **Stale tree:** documents updated, summaries asserting superseded findings. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Altitude mismatch | **Altitude mismatch:** thematic summary retrieved for a detail question, vague answer with confident tone. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Cluster incoherence | **Cluster incoherence:** unrelated chunks clustered by superficial similarity, summary becomes mush. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Rebuild economics ignored | **Rebuild economics ignored:** update frequency makes tree maintenance costlier than the quality gain. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Summary compounding:** errors at lower levels baked into every summary above them.
- **Stale tree:** documents updated, summaries asserting superseded findings.
- **Altitude mismatch:** thematic summary retrieved for a detail question, vague answer with confident tone.
- **Cluster incoherence:** unrelated chunks clustered by superficial similarity, summary becomes mush.
- **Rebuild economics ignored:** update frequency makes tree maintenance costlier than the quality gain.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Evidence location unknown | Instrument question/evidence taxonomy first | Building the wrong modality pipeline |
| Recall@k low, groundedness high | Fix ingestion/ranking before model upgrade | Paying model prices for retrieval failures |
| Recall high, correctness low | Synthesis, context ordering, citation discipline | More retrieval volume worsening distraction |
| Accuracy up, cost/query up faster | Route by difficulty; cache stable prefixes | Unit economics invert at scale |

## 11. Code / artefact

```python
# Stage-wise measurement: never debug RAG from end-to-end score alone
def evaluate_rag(cases, retriever, generator, k=8):
    rows = []
    for case in cases:
        docs = retriever.search(case.question, k=k, acl=case.acl)
        recall = len(set(case.gold_doc_ids) & {d.id for d in docs}) / len(case.gold_doc_ids)
        answer = generator.answer(case.question, docs)
        rows.append({
            "slice": case.slice,                 # e.g. table / chart / multi-hop
            "recall_at_k": recall,
            "grounded": check_claims(answer, docs),      # per-claim support
            "citation_precision": check_citations(answer, docs),
            "correct": judge(case, answer),
            "cost_usd": answer.cost_usd,
            "latency_s": answer.latency_s,
        })
    return summarise_by_slice(rows)  # report worst slice, not only the mean
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| thematic vs detail accuracy | Directly tied to tree construction and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| summary faithfulness audit | Directly tied to collapsed vs tree traversal and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| rebuild cost per update | Directly tied to summary provenance and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| nodes retrieved by level | Directly tied to tree construction and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| ingestion USD/document | Directly tied to collapsed vs tree traversal and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Operating notes
Schedule tree maintenance as an operational cost line: rebuild cadence, summarisation spend, freshness lag communicated to users where it matters. Audit summary faithfulness per level with sampled comparisons against source chunks, and track answer quality by retrieval level to catch altitude mismatch. Log which level served each answer; a drift toward upper-level summaries for detail questions signals index or routing problems. Reassess RAPTOR against parent–child chunking and GraphRAG as corpora and question mixes evolve, because the right rung changes with usage.

## 14. Interview questions with model answers and follow-ups
**Q: RAPTOR versus GraphRAG?** A: RAPTOR summarises clustered text hierarchically for thematic questions; GraphRAG extracts entities/relations for relational sensemaking. RAPTOR is cheaper to build, GraphRAG stronger on entity-network questions.

**Q: RAPTOR versus parent–child chunking?** A: Parent–child returns bigger context around a matched chunk; RAPTOR adds summary levels that answer questions no single chunk contains.

**Q: How do you handle updates?** A: Incremental re-clustering/re-summarisation where feasible, scheduled partial rebuilds, freshness labelling — and honest assessment of whether update rate kills the approach.

**Q: How do you evaluate summary faithfulness?** A: Sample summaries against source chunks for unsupported/inverted claims; slice answer quality by retrieval level.

**Q: Tree traversal or collapsed search?** A: Collapsed usually wins on quality and simplicity; traversal for very large trees where search cost matters.

**Q: How do you attribute a wrong answer to retrieval versus generation?** A: Check whether gold evidence was in context: absent means ingestion/ranking; present but unused or misread means synthesis/context design. Report the split weekly; it decides where the next engineering month goes.

**Q: What is your stopping rule for added retrieval complexity?** A: Pre-commit accuracy-per-dollar and latency budgets per slice. When a technique's slice gain costs more than the value of a correct answer in that segment, stop and route around it.

**Q: How do permissions change your architecture?** A: Authorisation inside retrieval (pre-filter), never prompt instructions. Test with canary documents per tenant and measure quality parity for restricted users.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 15. Practice problems with solutions
**Problem 1.** Recall@8 is 0.82 and synthesis accuracy given evidence is 0.93. Estimate end-to-end ceiling.

**Solution.** About 0.82 x 0.93 = 0.76, before citation/UX losses. Raising synthesis to 0.97 gains about 3 points; raising recall to 0.92 gains about 9 points. Fund retrieval first.

**Problem 2.** A technique lifts overall accuracy 2 points but table-question accuracy falls 6 points. Ship?

**Solution.** Not without slice analysis: if table questions are high-value or growing, the aggregate hides a regression in the segment that matters. Gate on worst-slice floors.

**Problem 3.** Ingestion cost doubles to add a modality used by 3% of queries. Justify or reject?

**Solution.** Compute cost per additional correct answer in that slice and compare with answer value and alternatives (on-demand parsing, summaries). Small slice plus high cost usually means selective ingestion.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for raptor & hierarchical retrieval and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 16. Cheat sheet
- RAPTOR = recursive cluster-and-summarise tree over chunks; retrieve at any altitude.
- Detail questions use leaves; thematic questions use upper summaries.
- Indexing and rebuild costs are the price; update rate decides viability.
- Audit summary faithfulness — errors compound upward.
- Middle rung between flat RAG and GraphRAG for long-document themes.
- Split the bundle: Tree construction; Collapsed vs tree traversal; Summary provenance — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 17. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks, NeurIPS 2020 (arXiv:2005.11401).
- Asai et al., Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection, ICLR 2024 (arXiv:2310.11511).
- Yan et al., Corrective Retrieval Augmented Generation, 2024 (arXiv:2401.15884).
- Sarthi et al., RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval, ICLR 2024 (arXiv:2401.18059).
- Jeong et al., Adaptive-RAG: Learning to Adapt Retrieval-Augmented LLMs through Question Complexity, 2024 (arXiv:2403.14403).
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
