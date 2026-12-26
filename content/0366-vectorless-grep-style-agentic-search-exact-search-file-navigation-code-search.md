---
title: Vectorless / grep-style agentic search: exact search, file navigation, code search
group: Latest — Dec 2026 update
order: 366
---

# Vectorless / grep-style agentic search: exact search, file navigation, code search

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Vectorless, grep-style agentic search lets an agent explore a corpus with exact-match tools — grep/ripgrep, file-tree navigation, symbol indexes, structured queries — instead of embedding-based retrieval. The agent forms hypotheses, searches for exact strings, reads files or records, follows references, and iterates. It excels where corpora are structured and vocabulary is precise — codebases, logs, configuration, legal clauses with defined terms — and where determinism and auditability matter: every found item is an exact match a human can reproduce.

## 2. Intuition
Searching a codebase by semantic similarity for "the function that validates tokens" returns things that feel related; grepping for `validateToken` returns the function, its callers, and its tests, exactly. Skilled engineers navigate code this way instinctively: names, references and directory structure are a map embeddings ignore. The same holds for contracts (defined terms are exact strings by design), logs (error codes), and datasets with IDs. Vectorless search bets that the corpus's own structure and vocabulary, wielded by an agent that iterates, beat approximate similarity.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Exact search (grep/ripgrep) | Literal and regex matching: perfect precision for identifiers, error codes, exact phrases; zero semantic recall. | See failure table in section 9 |
| File navigation | Directory structure, filenames and imports as a map the agent traverses like a human engineer. | See failure table in section 9 |
| Semantic search as complement | Embeddings for concept questions; exact search for symbol questions; hybrid routing by query type. | See failure table in section 9 |

### 3.1 Exact search (grep/ripgrep)
Literal and regex matching: perfect precision for identifiers, error codes, exact phrases; zero semantic recall. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 File navigation
Directory structure, filenames and imports as a map the agent traverses like a human engineer. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Semantic search as complement
Embeddings for concept questions; exact search for symbol questions; hybrid routing by query type. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Vectorless / grep-style agentic search: exact search, file navigation, code search diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Exact search</tspan><tspan x="95" dy="15">(grep/ripgrep)</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">File navigation</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Semantic search as</tspan><tspan x="485" dy="15">complement</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
The agent receives tools: list/tree, grep with regex and context lines, read file/record ranges, maybe AST/symbol lookup for code. Strategy is iterative hypothesis-testing: search broad, inspect hits, narrow, follow references, read surrounding context. No index to build or keep fresh — search runs over current files, so freshness is perfect and permissioning inherits filesystem/record ACLs. Costs shift from indexing infrastructure to agent steps: each search/read is a model turn, so step efficiency determines economics.

```
task success vs steps: exact search wins when vocabulary is precise
cost = steps x (model turn + tool output tokens)
recall risk: synonyms/paraphrase with no exact string to grep
precision advantage: hits are exact, reproducible, citable by line/record
freshness lag = 0 (search over live corpus); index cost = 0
```

Hybrid reality: many production systems combine both — embeddings for semantic discovery ("where is retry logic handled conceptually?"), grep for exact follow-up. Agent skill matters: good searchers write discriminating patterns, read context economically, and stop when evidence suffices; weak ones grep common words, drown in hits, and burn budgets. Tool design helps: result caps, context-line control, file-type filters, and hit counts before full output. Evaluation compares task success, steps and cost against vector baselines on the same corpus tasks.

## 6. Deep mechanism: what experts actually manage
Vectorless search exploits structure that embeddings destroy: exact identifiers, rare tokens, file paths, version strings. An agent with grep, glob and read tools performs iterative narrowing — search, inspect, refine — mirroring how engineers navigate unfamiliar codebases. It shines where corpora are already structured (code, configs, logs, legal clauses with numbering) and where freshness matters, since there is no index to go stale and no embedding pipeline to maintain. It fails on paraphrase, synonymy and cross-document synthesis. The expert pattern is routing: identifier-shaped queries to exact search, concept-shaped queries to vectors, and agent loops that can invoke both with results merged under one citation scheme.

Retrieval quality is a systems property: corpus, parsing, indexing, ranking, synthesis and citation each cap the ceiling, and the binding constraint is rarely the generator. Expert practice measures each stage separately, slices by question type and evidence location, and prices ingestion and query-time compute against accuracy gained. The recurring PM error is buying a more capable model to compensate for evidence that never reached the context window.

## 7. Formal model (KaTeX)
$$
\text{Precision}_{exact}\approx 1\ \text{for identifiers},\qquad \text{Recall}_{exact}=P(\text{query terms appear verbatim})
$$

Exact search trades recall for precision deterministically; its recall ceiling is set by vocabulary overlap between question and corpus.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a codebase assistant for a 2M-line monorepo. Vector RAG baseline: 58% of "where/how is X implemented" tasks answered correctly with right file references; embeddings stale within days of refactors. Agentic grep with symbol tools: 79% correct, median 7 steps, cost USD 0.14/task versus USD 0.05, freshness perfect, citations are exact file:line references engineers trust. Semantic questions ("which modules handle payments conceptually?") remain weaker, so the shipped product routes: conceptual discovery to embeddings, precise location/usage questions to grep-agent, with the agent able to invoke both. Hypothetical blended success 84%.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical internal code assistant: 55% of questions contain an exact symbol/error code, 45% are conceptual. Vector-only: 71% overall (88% conceptual, 57% symbol). Grep-agent only: 74% (52% conceptual, 92% symbol). Routed hybrid: 0.55x0.92 + 0.45x0.88 = 90.2% before routing errors; 87% observed. Indexing cost drops to near zero for the exact path, and a code change is searchable immediately versus a 15-minute embedding pipeline lag. Latency: grep rounds average 3.2 tool calls; cap and cache directory listings or p95 latency doubles.

## 9. Comparisons, trade-offs and failure modes
| Approach | Exactness | Semantic recall | Freshness | Cost profile |
|---|---|---|---|---|
| Vector RAG | Approximate | Strong | Index lag | Index + cheap queries |
| Grep-style agent | Exact, reproducible | Weak on paraphrase | Perfect | Steps x model turns |
| Hybrid agent | Exact + semantic | Strong | Mostly current | Highest capability, complex |
| IDE symbol index | Exact for code structure | None | Near-real-time | Index maintenance |
| Full-text search (BM25) | Keyword-exact | Medium | Index lag | Cheap queries |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Vocabulary mismatch | **Vocabulary mismatch:** user concept has no exact string in corpus; grep finds nothing, agent flails. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Hit flooding | **Hit flooding:** grepping common terms returns thousands of matches, context drowns. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Step inefficiency | **Step inefficiency:** weak search strategy burns budget before reaching evidence. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Missing the unnamed | **Missing the unnamed:** logic implemented without the expected keyword (synonyms, generated code). | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Permission surprises | **Permission surprises:** agent greps across directories users cannot access if tool ACLs are sloppy. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Vocabulary mismatch:** user concept has no exact string in corpus; grep finds nothing, agent flails.
- **Hit flooding:** grepping common terms returns thousands of matches, context drowns.
- **Step inefficiency:** weak search strategy burns budget before reaching evidence.
- **Missing the unnamed:** logic implemented without the expected keyword (synonyms, generated code).
- **Permission surprises:** agent greps across directories users cannot access if tool ACLs are sloppy.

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
| accuracy by query shape | Directly tied to exact search (grep/ripgrep) and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| tool calls per answer | Directly tied to file navigation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| index staleness lag | Directly tied to semantic search as complement and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| exact-match hit rate | Directly tied to exact search (grep/ripgrep) and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| fallback-to-vector rate | Directly tied to file navigation and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Operating notes
Invest in search tooling as product surface: hit-count previews, context controls, symbol indexes and result caps determine agent step efficiency more than prompt wording. Log search patterns that return zero or flooding results; both are tooling and guidance feedback. Maintain ACL enforcement inside search tools and test it with restricted accounts. Benchmark the grep agent against vector baselines after major corpus changes — refactors, documentation rewrites — since vocabulary precision is the assumption the whole approach rests on, and it can decay without anyone noticing.

## 14. Interview questions with model answers and follow-ups
**Q: When does grep beat embeddings?** A: Structured corpora with precise vocabulary — code, logs, contracts, IDs — where exactness, freshness and reproducible citations matter.

**Q: When does it fail?** A: Paraphrase-heavy, conceptual questions over unstructured prose where no exact string exists to search.

**Q: How do you control step cost?** A: Discriminating-pattern guidance, hit-count previews, result caps, step budgets, and routing semantic questions to embeddings.

**Q: Hybrid design?** A: Embeddings for discovery, grep/symbol tools for precise location and verification, agent chooses per sub-question.

**Q: How do you evaluate against vector RAG?** A: Same task set, success with correct references, steps, cost per success, freshness sensitivity after corpus changes.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for vectorless / grep-style agentic search and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 16. Cheat sheet
- Exact search + file navigation + iteration, no embedding index.
- Wins on code/logs/contracts: precise vocabulary, perfect freshness, citable hits.
- Loses on paraphrase/conceptual questions; hybrid routing is the production answer.
- Cost lives in agent steps; tool design and search strategy decide economics.
- ACLs inherit from corpus access controls — enforce them in tools.
- Split the bundle: Exact search (grep/ripgrep); File navigation; Semantic search as complement — own and measure each separately.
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
