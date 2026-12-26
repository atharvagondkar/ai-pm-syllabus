---
title: Vectorless / grep-style agentic search: exact search, file navigation, code search
group: Latest — Dec 2026 update
order: 366
---
# Vectorless / grep-style agentic search: exact search, file navigation, code search

## Definition

Vectorless, grep-style agentic search lets an agent explore a corpus with exact-match tools — grep/ripgrep, file-tree navigation, symbol indexes, structured queries — instead of embedding-based retrieval. The agent forms hypotheses, searches for exact strings, reads files or records, follows references, and iterates. It excels where corpora are structured and vocabulary is precise — codebases, logs, configuration, legal clauses with defined terms — and where determinism and auditability matter: every found item is an exact match a human can reproduce.

## Intuition

Searching a codebase by semantic similarity for "the function that validates tokens" returns things that feel related; grepping for `validateToken` returns the function, its callers, and its tests, exactly. Skilled engineers navigate code this way instinctively: names, references and directory structure are a map embeddings ignore. The same holds for contracts (defined terms are exact strings by design), logs (error codes), and datasets with IDs. Vectorless search bets that the corpus's own structure and vocabulary, wielded by an agent that iterates, beat approximate similarity.

## Diagram

```text
agent --> grep / exact search / file navigation (no vectors)
              |  precise for code, IDs, exact phrases
              v
        read matching files --> answer with file:line citations
```

## How it works / Formal theory

The agent receives tools: list/tree, grep with regex and context lines, read file/record ranges, maybe AST/symbol lookup for code. Strategy is iterative hypothesis-testing: search broad, inspect hits, narrow, follow references, read surrounding context. No index to build or keep fresh — search runs over current files, so freshness is perfect and permissioning inherits filesystem/record ACLs. Costs shift from indexing infrastructure to agent steps: each search/read is a model turn, so step efficiency determines economics.

```
task success vs steps: exact search wins when vocabulary is precise
cost = steps x (model turn + tool output tokens)
recall risk: synonyms/paraphrase with no exact string to grep
precision advantage: hits are exact, reproducible, citable by line/record
freshness lag = 0 (search over live corpus); index cost = 0
```

Hybrid reality: many production systems combine both — embeddings for semantic discovery ("where is retry logic handled conceptually?"), grep for exact follow-up. Agent skill matters: good searchers write discriminating patterns, read context economically, and stop when evidence suffices; weak ones grep common words, drown in hits, and burn budgets. Tool design helps: result caps, context-line control, file-type filters, and hit counts before full output. Evaluation compares task success, steps and cost against vector baselines on the same corpus tasks.

## Worked example

Hypothetical: a codebase assistant for a 2M-line monorepo. Vector RAG baseline: 58% of "where/how is X implemented" tasks answered correctly with right file references; embeddings stale within days of refactors. Agentic grep with symbol tools: 79% correct, median 7 steps, cost $0.14/task versus $0.05, freshness perfect, citations are exact file:line references engineers trust. Semantic questions ("which modules handle payments conceptually?") remain weaker, so the shipped product routes: conceptual discovery to embeddings, precise location/usage questions to grep-agent, with the agent able to invoke both. Hypothetical blended success 84%.

## Comparisons & trade-offs

| Approach | Exactness | Semantic recall | Freshness | Cost profile |
|---|---|---|---|---|
| Vector RAG | Approximate | Strong | Index lag | Index + cheap queries |
| Grep-style agent | Exact, reproducible | Weak on paraphrase | Perfect | Steps x model turns |
| Hybrid agent | Exact + semantic | Strong | Mostly current | Highest capability, complex |
| IDE symbol index | Exact for code structure | None | Near-real-time | Index maintenance |
| Full-text search (BM25) | Keyword-exact | Medium | Index lag | Cheap queries |

## Failure modes & traps

- **Vocabulary mismatch:** user concept has no exact string in corpus; grep finds nothing, agent flails.
- **Hit flooding:** grepping common terms returns thousands of matches, context drowns.
- **Step inefficiency:** weak search strategy burns budget before reaching evidence.
- **Missing the unnamed:** logic implemented without the expected keyword (synonyms, generated code).
- **Permission surprises:** agent greps across directories users cannot access if tool ACLs are sloppy.

## Interview follow-ups

**Q: When does grep beat embeddings?** A: Structured corpora with precise vocabulary — code, logs, contracts, IDs — where exactness, freshness and reproducible citations matter.

**Q: When does it fail?** A: Paraphrase-heavy, conceptual questions over unstructured prose where no exact string exists to search.

**Q: How do you control step cost?** A: Discriminating-pattern guidance, hit-count previews, result caps, step budgets, and routing semantic questions to embeddings.

**Q: Hybrid design?** A: Embeddings for discovery, grep/symbol tools for precise location and verification, agent chooses per sub-question.

**Q: How do you evaluate against vector RAG?** A: Same task set, success with correct references, steps, cost per success, freshness sensitivity after corpus changes.

## Operating notes

Invest in search tooling as product surface: hit-count previews, context controls, symbol indexes and result caps determine agent step efficiency more than prompt wording. Log search patterns that return zero or flooding results; both are tooling and guidance feedback. Maintain ACL enforcement inside search tools and test it with restricted accounts. Benchmark the grep agent against vector baselines after major corpus changes — refactors, documentation rewrites — since vocabulary precision is the assumption the whole approach rests on, and it can decay without anyone noticing.

## Cheat sheet

- Exact search + file navigation + iteration, no embedding index.
- Wins on code/logs/contracts: precise vocabulary, perfect freshness, citable hits.
- Loses on paraphrase/conceptual questions; hybrid routing is the production answer.
- Cost lives in agent steps; tool design and search strategy decide economics.
- ACLs inherit from corpus access controls — enforce them in tools.
