---
title: KAG (Knowledge Augmented Generation): schema-constrained graph + logical reasoning
group: Latest — Dec 2026 update
order: 356
---

# KAG (Knowledge Augmented Generation): schema-constrained graph + logical reasoning

KAG (Knowledge Augmented Generation) is a framework for professional-domain question answering that restructures knowledge into a schema-constrained graph mutually indexed with the original text, then reasons over it with logical-form-guided hybrid retrieval. Where GraphRAG extracts an open graph, KAG imposes a domain schema — defined entity types, relation types and attributes — and decomposes questions into logical steps (retrieve, reason, compute, compare) executed against graph and text together. It targets domains where vector similarity misses structure: medicine, law, finance, industrial maintenance.

**Version check (December 2026).** KAG is a specific framework from Ant Group's knowledge graph team (Liang et al., arXiv 2409.13731, 2024) built on OpenSPG — not a generic synonym for graph RAG. The paper reports multi-hop QA gains over RAG baselines; treat vendor-reported numbers as claims to reproduce on your domain.

Retrieval is no longer one technique with a vector database attached. By late 2026 the design space spans hybrid lexical-plus-dense search, graph and schema-constrained reasoning, cache-preloaded corpora, personal memory, table and API augmentation, and agentic search that plans its own retrieval — each fixing a different failure of naive chunk-and-embed RAG and each importing a different operational burden. The PM skill is matching the knowledge architecture to the question type, freshness, permission model and cost envelope, then proving the match with retrieval and answer evals rather than demos.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="KAG (Knowledge Augmented Generation): schema-constrained graph + logical reasoning flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Schema + graph</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Mutual indexing</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Logical</tspan><tspan x="395" dy="15">reasoning plan</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Grounded answer</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: KAG combines schema-constrained knowledge graphs with vector retrieval and logical-form-guided reasoning. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A similarity search over medical guidelines finds passages that *sound like* your question. A clinician reasons differently: identify the condition, check contraindications, apply dosage rules by weight and renal function, verify interactions. KAG tries to give the model that structured path: knowledge organised the way the profession organises it, questions decomposed into logical operations, and each step grounded in graph facts or source text. The schema is the price of admission — someone must define how the domain's knowledge is structured, and keep that definition current.

Separate four questions that demos blur together: is the right evidence in the corpus, can the retriever find it, does the generator use it faithfully, and is the user allowed to see it? Each has a different fix and a different metric. Architectures in this family differ in where they spend computation — at indexing time, at query time, or in a cache — and in what structure they impose on knowledge before the model ever sees it.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### LLM-friendly knowledge representation

Schema-constrained graph aligned to domain concepts, so extraction and reasoning respect professional semantics rather than free-form triples.

### Mutual indexing

Graph nodes and source chunks index each other, letting reasoning move between structured facts and original text evidence.

### Logical-form-guided reasoning

Questions decomposed into retrieval, sorting, computation and deduction steps executed over graph and text, addressing numeric, temporal and rule-based logic vector similarity misses.

### Knowledge alignment

Semantic reasoning aligns extracted knowledge with schema concepts, reducing entity ambiguity in professional domains.

### Hybrid retrieval

Vector search remains for textual evidence; graph reasoning adds multi-hop and constraint handling.

### Domain fit

Professional QA — government, health, finance — where expert rules and exact relations matter more than thematic summarisation.

## 3. How it works, formally

Knowledge construction: domain experts (or LLM-assisted extraction constrained by their schema) define entity/relation types; documents are parsed into graph instances aligned with text chunks, so every graph fact points back to source passages. Query processing: the question is decomposed into a logical form — sub-questions with operators such as retrieval, multi-hop traversal, numeric computation, temporal comparison and set operations. Hybrid reasoning executes steps over graph and text, feeding intermediate results forward, with the generator producing the final answer from the reasoning trace.

```
answer correctness approx P(decomposition correct)
  x product over steps P(step retrieval/reasoning correct)
schema coverage = domain concepts representable / concepts in corpus
maintenance cost = schema evolution + graph updates per document change
wins where: multi-hop, numeric, temporal or rule-heavy questions dominate
```

PM fit analysis: question taxonomy first. If users ask single-hop factoids, KAG is heavy machinery. If they ask "which of these patients on drug X with condition Y need dose adjustment, and by how much?" — multi-entity, rule-bound, numeric — schema-constrained reasoning beats similarity retrieval measurably. Costs are front-loaded: schema design with domain experts, extraction pipelines, graph maintenance as guidelines change. Governance is a strength: schema and rules are inspectable, versionable artefacts regulators can review, unlike embedding spaces.

The quantitative core can be written compactly:

$$
\text{Answer} = \text{Execute}\big(\text{plan}(q) = [\text{retrieve}, \text{sort}, \text{compute}, \text{deduce}]\big) \; \text{over graph} + \text{text}
$$

KAG's bet: professional questions have logical structure that similarity search ignores. Schema and reasoning plans convert that structure into executable steps, at the cost of schema design and graph construction expertise.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Govern the schema as a living product artefact: versioned, reviewed by domain experts, with change logs that trigger graph re-extraction where definitions move. Monitor schema coverage by logging questions the logical form could not express; that log is the schema roadmap. Audit extracted graph facts against source passages on a sampling cadence, because extraction errors compound through reasoning steps. Keep reasoning traces available to professional users and auditors, and measure how often they overturn answers — overturn patterns reveal whether errors live in schema, extraction, decomposition or generation.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a clinical-guideline assistant for pharmacists. Baseline vector RAG: 68% correct on a 300-question eval weighted toward interaction/contraindication/dosage questions; errors concentrate on multi-hop cases where the retrieved passage mentions the drug but not the patient's condition. KAG implementation: schema covering drugs, conditions, interactions, dosage rules; logical decomposition per question. Hypothetical result: 84% correct overall, 91% on multi-hop slice, with reasoning traces pharmacists can audit. Costs: 6 weeks of pharmacist time on schema design, graph updates within 48 hours of guideline changes, per-query latency 4.5s versus 1.8s. The hospital accepts latency for correctness; a consumer symptom-checker with simpler questions would not.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: eligibility question requiring age threshold, residency duration and income cap across three documents. Vector RAG retrieves relevant passages but botches the conjunction. KAG-style schema graph with reasoning plan evaluates each condition explicitly and cites evidence per condition. Accuracy on rule-heavy slices is where KAG must prove itself against hybrid baselines.

## 5. Code and artefacts

```python
plan = planner.decompose(question)   # logical form
# e.g. [retrieve(applicant.age), retrieve(residency_years),
#       compute(age >= 60 and residency >= 5), deduce(eligible)]
for step in plan:
    step.result = execute(step, graph=kg, text_index=chunks)
answer = generate(question, plan.results, require_citations=True)
```

Plan execution over graph plus text with per-step evidence. Schema design is the long pole: budget domain-expert time and extraction validation before expecting reasoning gains.

## 6. Options, comparisons and trade-offs

| Approach | Structure imposed | Multi-hop/numeric | Setup cost | Auditability |
|---|---|---|---|---|
| Vector RAG | None | Weak | Low | Citations only |
| GraphRAG | Open extracted graph | Medium | High indexing | Graph + summaries |
| KAG | Domain schema | Strong | Schema + graph build | Schema, traces, sources |
| Text-to-SQL | Relational schema | Strong on tabular | Semantic layer | Query inspection |
| Rule engine + LLM | Explicit rules | Strong, brittle | Rule authoring | Full |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Schema mismatch:** the schema cannot express a concept users ask about; answers fail structurally, not statistically.
- **Extraction errors into graph:** wrong relations become authoritative facts reasoning builds on.
- **Decomposition errors:** logical form misreads the question; flawless steps answer the wrong problem.
- **Maintenance neglect:** guidelines change, graph lags, confident outdated reasoning.
- **Over-engineering simple domains:** schema machinery for FAQ-grade questions.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Evaluate KAG-style approaches where rule, numeric and temporal logic dominate errors. Demand reproduction on your professional QA set against hybrid and GraphRAG baselines, including schema maintenance cost.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Multi-hop and rule-heavy slice accuracy | KAG value proposition | Against hybrid baseline |
| Schema coverage and extraction precision | Graph quality | Domain-expert audit samples |
| Reasoning plan validity rate | Logic reliability | Step-level error classification |
| Graph build and update cost | Operational burden | Per corpus change cycle |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: monitor retrieval recall, faithfulness, freshness lag and permission tests continuously; review unanswered-question clusters with content owners monthly; and re-run architecture ablations when corpus, embedding model or question mix changes materially. Knowledge products rot from the corpus inward, so freshness and gap analytics deserve the same meeting time as answer quality.

Decision checklist for this topic:

- Verify multi-hop and rule-heavy slice accuracy — kag value proposition; enforce: against hybrid baseline.
- Verify schema coverage and extraction precision — graph quality; enforce: domain-expert audit samples.
- Verify reasoning plan validity rate — logic reliability; enforce: step-level error classification.
- Verify graph build and update cost — operational burden; enforce: per corpus change cycle.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. KAG versus GraphRAG?**

Model answer: KAG: schema-constrained graph plus logical reasoning for professional rule-heavy QA. GraphRAG: extracted entity graph plus community summaries for global sensemaking. Different failure classes, different costs.

Follow-up to expect: Generic 'graph RAG' claims? Ask which system, which schema, which evidence.

**Q2. Schema design cost too high. Alternatives?**

Model answer: Hybrid search with structured metadata, TAG for tabular logic, or narrower schema for highest-value question classes.

Follow-up to expect: Signal schema pays? Errors concentrated in logic and relations, not retrieval.

### Rapid-fire follow-ups

**Q: KAG versus GraphRAG?** A: GraphRAG extracts an open graph for sensemaking; KAG imposes a professional schema and logical-form reasoning for rule/numeric/multi-hop correctness. Different question shapes, different tools.

**Q: When does KAG pay?** A: Regulated/professional domains with structured, multi-hop, numeric or temporal questions and audit requirements — and budget for schema design and maintenance.

**Q: What is the biggest cost?** A: Schema design with domain experts and keeping graph aligned as source knowledge changes; compute is secondary.

**Q: How do you evaluate it?** A: Question slices by reasoning type (single-hop, multi-hop, numeric, temporal), correctness plus trace auditability, against vector/hybrid baselines.

**Q: Failure mode unique to KAG?** A: Schema coverage gaps and extraction errors becoming authoritative graph facts — monitor both explicitly.

## 10. Practice problems with solutions

**Problem 1.** Question needs date arithmetic plus eligibility rules. Architecture candidate?

Solution: KAG-style logical reasoning or TAG/API computation; pure vector RAG likely fumbles logic.

**Problem 2.** Extraction precision 70% into schema graph. Consequence?

Solution: Reasoning over wrong facts with confidence; fix extraction and validation first.

**Problem 3.** Vendor quotes paper F1 gains. Your response?

Solution: Reproduce on your domain set with baselines and cost accounting.

## 11. Cheat sheet

- KAG = schema-constrained graph + text mutual indexing + logical-form reasoning.
- Built for professional domains: multi-hop, numeric, temporal, rule-heavy questions.
- Schema design/maintenance is the main cost and the main governance asset.
- Reasoning traces make answers auditable step by step.
- Overkill for single-hop factoid corpora.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (LLM-friendly knowledge representation, Mutual indexing, Logical-form-guided reasoning, Knowledge alignment, Hybrid retrieval, Domain fit); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Liang et al., KAG: Boosting LLMs in Professional Domains via Knowledge Augmented Generation: [https://arxiv.org/abs/2409.13731](https://arxiv.org/abs/2409.13731)
- OpenSPG, KAG project: [https://github.com/OpenSPG/KAG](https://github.com/OpenSPG/KAG)
- Edge et al., From Local to Global: A GraphRAG Approach: [https://arxiv.org/abs/2404.16130](https://arxiv.org/abs/2404.16130)
