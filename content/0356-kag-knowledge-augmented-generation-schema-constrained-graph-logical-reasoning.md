---
title: KAG (Knowledge Augmented Generation): schema-constrained graph + logical reasoning
group: Latest — Dec 2026 update
order: 356
---
# KAG (Knowledge Augmented Generation): schema-constrained graph + logical reasoning

## Definition

KAG (Knowledge Augmented Generation) is a framework for professional-domain question answering that restructures knowledge into a schema-constrained graph mutually indexed with the original text, then reasons over it with logical-form-guided hybrid retrieval. Where GraphRAG extracts an open graph, KAG imposes a domain schema — defined entity types, relation types and attributes — and decomposes questions into logical steps (retrieve, reason, compute, compare) executed against graph and text together. It targets domains where vector similarity misses structure: medicine, law, finance, industrial maintenance.

## Intuition

A similarity search over medical guidelines finds passages that *sound like* your question. A clinician reasons differently: identify the condition, check contraindications, apply dosage rules by weight and renal function, verify interactions. KAG tries to give the model that structured path: knowledge organised the way the profession organises it, questions decomposed into logical operations, and each step grounded in graph facts or source text. The schema is the price of admission — someone must define how the domain's knowledge is structured, and keep that definition current.

## Diagram

```text
query --> schema-constrained graph reasoning (KAG)
              |  logical forms over domain graph + text chunks
              v
        answer with traceable reasoning path
```

## How it works / Formal theory

Knowledge construction: domain experts (or LLM-assisted extraction constrained by their schema) define entity/relation types; documents are parsed into graph instances aligned with text chunks, so every graph fact points back to source passages. Query processing: the question is decomposed into a logical form — sub-questions with operators such as retrieval, multi-hop traversal, numeric computation, temporal comparison and set operations. Hybrid reasoning executes steps over graph and text, feeding intermediate results forward, with the generator producing the final answer from the reasoning trace.

```
answer correctness approx P(decomposition correct)
  x product over steps P(step retrieval/reasoning correct)
schema coverage = domain concepts representable / concepts in corpus
maintenance cost = schema evolution + graph updates per document change
wins where: multi-hop, numeric, temporal or rule-heavy questions dominate
```

PM fit analysis: question taxonomy first. If users ask single-hop factoids, KAG is heavy machinery. If they ask "which of these patients on drug X with condition Y need dose adjustment, and by how much?" — multi-entity, rule-bound, numeric — schema-constrained reasoning beats similarity retrieval measurably. Costs are front-loaded: schema design with domain experts, extraction pipelines, graph maintenance as guidelines change. Governance is a strength: schema and rules are inspectable, versionable artefacts regulators can review, unlike embedding spaces.

## Worked example

Hypothetical: a clinical-guideline assistant for pharmacists. Baseline vector RAG: 68% correct on a 300-question eval weighted toward interaction/contraindication/dosage questions; errors concentrate on multi-hop cases where the retrieved passage mentions the drug but not the patient's condition. KAG implementation: schema covering drugs, conditions, interactions, dosage rules; logical decomposition per question. Hypothetical result: 84% correct overall, 91% on multi-hop slice, with reasoning traces pharmacists can audit. Costs: 6 weeks of pharmacist time on schema design, graph updates within 48 hours of guideline changes, per-query latency 4.5s versus 1.8s. The hospital accepts latency for correctness; a consumer symptom-checker with simpler questions would not.

## Comparisons & trade-offs

| Approach | Structure imposed | Multi-hop/numeric | Setup cost | Auditability |
|---|---|---|---|---|
| Vector RAG | None | Weak | Low | Citations only |
| GraphRAG | Open extracted graph | Medium | High indexing | Graph + summaries |
| KAG | Domain schema | Strong | Schema + graph build | Schema, traces, sources |
| Text-to-SQL | Relational schema | Strong on tabular | Semantic layer | Query inspection |
| Rule engine + LLM | Explicit rules | Strong, brittle | Rule authoring | Full |

## Failure modes & traps

- **Schema mismatch:** the schema cannot express a concept users ask about; answers fail structurally, not statistically.
- **Extraction errors into graph:** wrong relations become authoritative facts reasoning builds on.
- **Decomposition errors:** logical form misreads the question; flawless steps answer the wrong problem.
- **Maintenance neglect:** guidelines change, graph lags, confident outdated reasoning.
- **Over-engineering simple domains:** schema machinery for FAQ-grade questions.

## Interview follow-ups

**Q: KAG versus GraphRAG?** A: GraphRAG extracts an open graph for sensemaking; KAG imposes a professional schema and logical-form reasoning for rule/numeric/multi-hop correctness. Different question shapes, different tools.

**Q: When does KAG pay?** A: Regulated/professional domains with structured, multi-hop, numeric or temporal questions and audit requirements — and budget for schema design and maintenance.

**Q: What is the biggest cost?** A: Schema design with domain experts and keeping graph aligned as source knowledge changes; compute is secondary.

**Q: How do you evaluate it?** A: Question slices by reasoning type (single-hop, multi-hop, numeric, temporal), correctness plus trace auditability, against vector/hybrid baselines.

**Q: Failure mode unique to KAG?** A: Schema coverage gaps and extraction errors becoming authoritative graph facts — monitor both explicitly.

## Operating notes

Govern the schema as a living product artefact: versioned, reviewed by domain experts, with change logs that trigger graph re-extraction where definitions move. Monitor schema coverage by logging questions the logical form could not express; that log is the schema roadmap. Audit extracted graph facts against source passages on a sampling cadence, because extraction errors compound through reasoning steps. Keep reasoning traces available to professional users and auditors, and measure how often they overturn answers — overturn patterns reveal whether errors live in schema, extraction, decomposition or generation.

## Cheat sheet

- KAG = schema-constrained graph + text mutual indexing + logical-form reasoning.
- Built for professional domains: multi-hop, numeric, temporal, rule-heavy questions.
- Schema design/maintenance is the main cost and the main governance asset.
- Reasoning traces make answers auditable step by step.
- Overkill for single-hop factoid corpora.
