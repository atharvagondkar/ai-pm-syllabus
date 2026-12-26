---
title: Agentic RAG: agents that plan retrieval, iterate, and verify before answering
group: Latest — Dec 2026 update
order: 362
---

# Agentic RAG: agents that plan retrieval, iterate, and verify before answering

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Agentic RAG puts an agent in control of retrieval: instead of one retrieve-then-generate pass, the agent plans what information it needs, issues searches, judges whether results suffice, reformulates queries, follows references, possibly calls tools, and only then answers — verifying claims against gathered evidence. It trades the predictability and low latency of fixed pipelines for quality on complex, multi-hop, ambiguous questions where the right retrieval strategy cannot be known in advance.

## 2. Intuition
A fixed RAG pipeline is a vending machine: insert question, receive top-k chunks, generate. Agentic RAG is a researcher: she reads the question, decides it has three parts, searches differently for each, notices a contradiction between sources, digs into the primary document, and writes the answer with receipts. Researchers are slower, costlier and occasionally wander down rabbit holes — which is why you send them the hard questions, not "what time does the office open?"

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Retrieval planning | Decompose the question into sub-questions, entities and evidence needs before searching. | See failure table in section 9 |
| Iterative retrieval | Each round's findings rewrite the next query; stopping is a decision, not a default. | See failure table in section 9 |
| Verification before answering | Check coverage and contradiction explicitly; abstain or escalate when evidence is insufficient. | See failure table in section 9 |

### 3.1 Retrieval planning
Decompose the question into sub-questions, entities and evidence needs before searching. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Iterative retrieval
Each round's findings rewrite the next query; stopping is a decision, not a default. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Verification before answering
Check coverage and contradiction explicitly; abstain or escalate when evidence is insufficient. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Agentic RAG: agents that plan retrieval, iterate, and verify before answering diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Retrieval planning</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Iterative retrieval</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Verification before</tspan><tspan x="485" dy="15">answering</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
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

## 6. Deep mechanism: what experts actually manage
Agentic RAG turns retrieval into a control loop with state: open sub-questions, evidence collected, contradictions found, budget spent. The planner's job is to convert an underspecified question into evidence requirements; the retriever fills them; the verifier decides whether the requirement set is satisfied, needs another round, or cannot be satisfied from authorised sources. The expert distinction from a chatbot with a search tool is the explicit coverage state — without it, iteration is just repeated searching with rising cost and no principled stop. Cap rounds, tokens and wall-clock per query class, and log the plan so failures can be attributed to planning, retrieval or synthesis.

Retrieval quality is a systems property: corpus, parsing, indexing, ranking, synthesis and citation each cap the ceiling, and the binding constraint is rarely the generator. Expert practice measures each stage separately, slices by question type and evidence location, and prices ingestion and query-time compute against accuracy gained. The recurring PM error is buying a more capable model to compensate for evidence that never reached the context window.

## 7. Formal model (KaTeX)
$$
P(\text{correct})\approx P(\text{plan covers})\times P(\text{retrieve}\mid\text{plan})\times P(\text{synthesise}\mid\text{evidence})
$$

Multiplicative reliability: three stages at 95% each give about 86% end-to-end. Improving the weakest stage beats polishing the strongest.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a regulatory-research assistant. Fixed hybrid RAG: 88% correct on single-hop questions, 52% on multi-hop questions requiring three-plus documents. Agentic RAG with 6-step budget: multi-hop correctness 74%, single-hop unchanged, but median latency 18s versus 2.5s and cost per question USD 0.21 versus USD 0.03. Routing sends only classifier-flagged complex questions (22% of volume) to the agent; the rest use the pipeline. Hypothetical blended result: overall correctness up 7 points, blended cost up 60%, p95 latency contained by tiered progress UX ("researching — usually under a minute"). Loop rate 3%, mostly questions the corpus cannot answer, now ending in explicit insufficiency reports.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: single-shot RAG answers multi-hop policy questions at 61% with 1.0 retrieval rounds average. Agentic version: plan coverage 92%, per-hop retrieval 94%, synthesis given evidence 96%, giving 0.92 x 0.94 x 0.96 = 83.0% predicted, 81% observed. Cost: mean 2.7 rounds, latency p50 1.2s to 3.9s, cost/query USD 0.008 to USD 0.027. Routing only the 30% of queries classified multi-hop to the agent keeps blended cost at 0.7x0.008 + 0.3x0.027 = USD 0.0137/query while capturing most of the gain. If verification abstains on 4% and half of those would have been wrong, abstention is buying precision at a known recall price — state both numbers.

## 9. Comparisons, trade-offs and failure modes
| Approach | Hard-question quality | Latency/cost | Predictability | Fits |
|---|---|---|---|---|
| Fixed RAG pipeline | Medium | Low, stable | High | Most questions |
| Agentic RAG | High | High, variable | Medium | Multi-hop, ambiguous |
| Adaptive routing | High where needed | Blended | Medium | Mixed workloads |
| Human research | Highest | Highest, slow | Medium | Highest stakes |
| Long-context corpus | Medium–high | High per query | High | Small corpora |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Retrieval loops | **Retrieval loops:** reformulating forever, budget burned, no sufficiency judgement. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Wandering | **Wandering:** agent follows interesting tangents away from the actual question. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Cost variance shock | **Cost variance shock:** a few questions consume 50× median cost without caps. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Evidence theatre | **Evidence theatre:** many citations, none actually supporting the claims. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Beating a weak baseline | **Beating a weak baseline:** compared against naive RAG, not the hybrid pipeline users already have. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Retrieval loops:** reformulating forever, budget burned, no sufficiency judgement.
- **Wandering:** agent follows interesting tangents away from the actual question.
- **Cost variance shock:** a few questions consume 50× median cost without caps.
- **Evidence theatre:** many citations, none actually supporting the claims.
- **Beating a weak baseline:** compared against naive RAG, not the hybrid pipeline users already have.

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
| plan coverage rate | Directly tied to retrieval planning and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| rounds/query distribution | Directly tied to iterative retrieval and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| verification abstention rate | Directly tied to verification before answering and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| accuracy by hop count | Directly tied to retrieval planning and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost per correct answer | Directly tied to iterative retrieval and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Operating notes
Operate agentic retrieval with budgets visible in product analytics: steps, searches and cost per question, sliced by route and outcome, so expensive tails are managed rather than discovered on invoices. Sample traces weekly to classify loops, wandering and evidence theatre, and feed those classes back into stopping rules and prompts. Set user expectations by tier — instant answer, researched answer — and honour them with progress states. Re-benchmark against the fixed pipeline after every model upgrade; agentic advantage shrinks as base retrieval and reasoning improve, and routing thresholds should follow the evidence.

## 14. Interview questions with model answers and follow-ups
**Q: When does agentic RAG earn its cost?** A: Multi-hop, ambiguous, cross-source questions where fixed retrieval demonstrably fails — routed selectively, with budgets and stopping rules.

**Q: How do you stop loops?** A: Step/token/time budgets, sufficiency thresholds, diminishing-returns detection, and honest insufficiency as a valid outcome.

**Q: How do you handle latency variance?** A: Tiered expectations, progress visibility showing research steps, and routing simple questions to the fast pipeline.

**Q: How do you evaluate it?** A: Hard-question eval sets against strong fixed-pipeline baselines; success versus steps/cost curves, loop rate, citation support rate.

**Q: Verification before answering — how?** A: Claim-by-claim check against gathered evidence, conflict surfacing, and refusal/qualification when support is thin.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for agentic rag and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 16. Cheat sheet
- Agent plans retrieval, iterates, judges sufficiency, verifies, then answers.
- Budgets and stopping rules are product features, not afterthoughts.
- Route hard questions to the agent; keep simple ones on fast pipelines.
- Compare against strong hybrid baselines on hard-question sets.
- Watch loop rate, cost per resolved question, latency variance.
- Split the bundle: Retrieval planning; Iterative retrieval; Verification before answering — own and measure each separately.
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
