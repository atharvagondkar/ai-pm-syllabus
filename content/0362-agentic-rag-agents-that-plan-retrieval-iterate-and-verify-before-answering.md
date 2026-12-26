---
title: Agentic RAG: agents that plan retrieval, iterate, and verify before answering
group: Latest — Dec 2026 update
order: 362
---
# Agentic RAG: agents that plan retrieval, iterate, and verify before answering

## Definition

Agentic RAG puts an agent in control of retrieval: instead of one retrieve-then-generate pass, the agent plans what information it needs, issues searches, judges whether results suffice, reformulates queries, follows references, possibly calls tools, and only then answers — verifying claims against gathered evidence. It trades the predictability and low latency of fixed pipelines for quality on complex, multi-hop, ambiguous questions where the right retrieval strategy cannot be known in advance.

## Intuition

A fixed RAG pipeline is a vending machine: insert question, receive top-k chunks, generate. Agentic RAG is a researcher: she reads the question, decides it has three parts, searches differently for each, notices a contradiction between sources, digs into the primary document, and writes the answer with receipts. Researchers are slower, costlier and occasionally wander down rabbit holes — which is why you send them the hard questions, not "what time does the office open?"

## Diagram

```text
agent plans retrieval --> search --> assess gaps --> search again
        ^                                               |
        +----------- verify before answering -----------+
```

## How it works / Formal theory

The loop: decompose question into information needs; retrieve per need (possibly across indexes/tools); assess sufficiency and conflicts; iterate with reformulated queries or deeper reads; synthesise with citations; self-verify claims against evidence. Controls make it a product rather than a research demo: retrieval/step budgets, stopping rules (sufficiency threshold, budget exhaustion, diminishing returns), per-step logging for audit, and fallback to a direct answer or honest insufficiency when evidence cannot be found.

```
success vs steps curve: quality gains flatten after k iterations;
  set budget near the knee, per question tier
cost per resolved question = total retrieval+generation cost / resolved
loop rate = questions hitting budget without sufficiency / total
sufficiency precision = "enough evidence" judgements confirmed correct
latency variance: p95/p50 ratio is the user-experience risk
```

Routing decides which questions deserve the agent: complexity classifiers, or escalation when single-pass retrieval confidence is low. Variance management is a PM concern — a system answering in 2 seconds usually and 90 seconds sometimes needs progress UX and expectations set per tier. Evaluation must compare against strong fixed pipelines (hybrid + rerank) on the same hard-question set; agentic retrieval that merely matches a good pipeline at 5× cost is a failed product decision, however impressive the trace looks.

## Worked example

Hypothetical: a regulatory-research assistant. Fixed hybrid RAG: 88% correct on single-hop questions, 52% on multi-hop questions requiring three-plus documents. Agentic RAG with 6-step budget: multi-hop correctness 74%, single-hop unchanged, but median latency 18s versus 2.5s and cost per question $0.21 versus $0.03. Routing sends only classifier-flagged complex questions (22% of volume) to the agent; the rest use the pipeline. Hypothetical blended result: overall correctness up 7 points, blended cost up 60%, p95 latency contained by tiered progress UX ("researching — usually under a minute"). Loop rate 3%, mostly questions the corpus cannot answer, now ending in explicit insufficiency reports.

## Comparisons & trade-offs

| Approach | Hard-question quality | Latency/cost | Predictability | Fits |
|---|---|---|---|---|
| Fixed RAG pipeline | Medium | Low, stable | High | Most questions |
| Agentic RAG | High | High, variable | Medium | Multi-hop, ambiguous |
| Adaptive routing | High where needed | Blended | Medium | Mixed workloads |
| Human research | Highest | Highest, slow | Medium | Highest stakes |
| Long-context corpus | Medium–high | High per query | High | Small corpora |

## Failure modes & traps

- **Retrieval loops:** reformulating forever, budget burned, no sufficiency judgement.
- **Wandering:** agent follows interesting tangents away from the actual question.
- **Cost variance shock:** a few questions consume 50× median cost without caps.
- **Evidence theatre:** many citations, none actually supporting the claims.
- **Beating a weak baseline:** compared against naive RAG, not the hybrid pipeline users already have.

## Interview follow-ups

**Q: When does agentic RAG earn its cost?** A: Multi-hop, ambiguous, cross-source questions where fixed retrieval demonstrably fails — routed selectively, with budgets and stopping rules.

**Q: How do you stop loops?** A: Step/token/time budgets, sufficiency thresholds, diminishing-returns detection, and honest insufficiency as a valid outcome.

**Q: How do you handle latency variance?** A: Tiered expectations, progress visibility showing research steps, and routing simple questions to the fast pipeline.

**Q: How do you evaluate it?** A: Hard-question eval sets against strong fixed-pipeline baselines; success versus steps/cost curves, loop rate, citation support rate.

**Q: Verification before answering — how?** A: Claim-by-claim check against gathered evidence, conflict surfacing, and refusal/qualification when support is thin.

## Operating notes

Operate agentic retrieval with budgets visible in product analytics: steps, searches and cost per question, sliced by route and outcome, so expensive tails are managed rather than discovered on invoices. Sample traces weekly to classify loops, wandering and evidence theatre, and feed those classes back into stopping rules and prompts. Set user expectations by tier — instant answer, researched answer — and honour them with progress states. Re-benchmark against the fixed pipeline after every model upgrade; agentic advantage shrinks as base retrieval and reasoning improve, and routing thresholds should follow the evidence.

## Cheat sheet

- Agent plans retrieval, iterates, judges sufficiency, verifies, then answers.
- Budgets and stopping rules are product features, not afterthoughts.
- Route hard questions to the agent; keep simple ones on fast pipelines.
- Compare against strong hybrid baselines on hard-question sets.
- Watch loop rate, cost per resolved question, latency variance.
