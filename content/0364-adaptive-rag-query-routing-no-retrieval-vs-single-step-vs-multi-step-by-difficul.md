---
title: Adaptive RAG & query routing: no-retrieval vs single-step vs multi-step by difficulty
group: Latest — Dec 2026 update
order: 364
---

# Adaptive RAG & query routing: no-retrieval vs single-step vs multi-step by difficulty

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Adaptive RAG routes each query to the cheapest retrieval strategy capable of answering it well: no retrieval for questions the model can answer directly or that need no grounding, single-step retrieval for straightforward fact lookup, and multi-step/agentic retrieval for complex, multi-hop questions. A query classifier — rules, a small model, or the LLM itself — estimates difficulty and type, and the routing policy balances quality, latency and cost across the workload instead of applying one pipeline to every question.

## 2. Intuition
A hospital triage nurse does not send every patient for an MRI, nor treat chest pain with a leaflet. Most questions in most products are easy: greetings, definitions, single-fact lookups. Running full agentic retrieval on all of them burns money and latency; running naive retrieval on the hard tail produces the errors users remember. Adaptive routing is triage for questions — its quality depends entirely on sorting accuracy, and its economics come from the shape of the workload: a large easy majority subsidising careful treatment of the hard minority.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| No retrieval | Parametric answer for stable, general, low-risk questions; fastest and cheapest, silently stale. | See failure table in section 9 |
| Single-step retrieval | One retrieve-then-generate pass for straightforward factual lookup. | See failure table in section 9 |
| Multi-step retrieval | Iterative/agentic search reserved for multi-hop, comparative or high-stakes questions. | See failure table in section 9 |

### 3.1 No retrieval
Parametric answer for stable, general, low-risk questions; fastest and cheapest, silently stale. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Single-step retrieval
One retrieve-then-generate pass for straightforward factual lookup. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Multi-step retrieval
Iterative/agentic search reserved for multi-hop, comparative or high-stakes questions. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Adaptive RAG &amp; query routing: no-retrieval vs single-step vs multi-step by difficulty diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">No retrieval</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Single-step</tspan><tspan x="290" dy="15">retrieval</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Multi-step retrieval</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Classifier features: question length and structure, entity count, comparison/aggregation language, domain sensitivity, predicted retrieval confidence. Routes typically: direct answer (no retrieval), single-step hybrid RAG, multi-step/agentic RAG, sometimes tool/API or human escalation. Policies can be static thresholds or learned from outcome data — which route actually succeeded for similar queries. Fallback escalation matters: if single-step retrieval confidence is low, escalate to multi-step rather than answering weakly; routing is a first guess, not a prison.

```
expected cost = sum over routes P(route) x cost(route)
expected quality = sum over routes P(route) x quality(route | difficulty)
misrouting harm: hard->easy loses quality; easy->hard wastes cost/latency
classifier value = quality/cost of routed system
                   - best single-strategy system
route distribution drift: monitor P(route) over time; shifts signal
  user behaviour change or classifier decay
```

Evaluation is two-level: classifier accuracy against labelled difficulty, and end-to-end quality/cost of the routed system versus each single strategy. The second is what matters commercially. Guardrails: sensitive domains may mandate retrieval-with-citations regardless of classifier confidence — a "simple" medical or legal question still needs grounding. Latency budgets per route set user expectations; a question routed to multi-step should show research progress, not a frozen spinner.

## 6. Deep mechanism: what experts actually manage
Adaptive-RAG (Jeong et al.) trains a query-complexity classifier to choose among no retrieval, single-step and multi-step strategies. The production generalisation is a router whose features include predicted complexity, stakes, freshness need, user tier and latency budget — and whose errors are asymmetric: routing a hard question to no-retrieval produces a confident wrong answer, while routing an easy question to multi-step merely wastes money. Optimise the router for expected utility, not classification accuracy, and keep a labelled routing eval set with per-route outcome quality. Revisit thresholds as model capability improves: yesterday's multi-hop question may be today's single-step.

Retrieval quality is a systems property: corpus, parsing, indexing, ranking, synthesis and citation each cap the ceiling, and the binding constraint is rarely the generator. Expert practice measures each stage separately, slices by question type and evidence location, and prices ingestion and query-time compute against accuracy gained. The recurring PM error is buying a more capable model to compensate for evidence that never reached the context window.

## 7. Formal model (KaTeX)
$$
U(r\mid q)=P(\text{correct}\mid r,q)\,V-\lambda_c C_r-\lambda_t T_r,\quad r^*=\arg\max_r U(r\mid q)
$$

Choose route r maximising value V of correctness minus weighted cost C and latency T. High-stakes queries raise V and justify expensive routes.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: an enterprise knowledge assistant, 100k queries/month. Workload analysis: 35% direct-answerable (definitions, how-to basics), 50% single-step, 15% multi-hop. Single strategy (hybrid RAG for all): correctness 84%, cost USD 0.045/query, p95 2.6s. Adaptive routing with 91% classifier accuracy and low-confidence escalation: correctness 88% (multi-hop slice improves via agentic route), blended cost USD 0.031/query, p95 2.2s for the majority with research-tier UX for the hard route. Misrouting analysis shows hard-to-easy errors cost most quality, so thresholds bias toward escalating borderline queries — spending a little cost to protect the error tail.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical traffic: 45% simple, 40% lookup, 15% complex. Always-multi-step: USD 0.030/query, 88% correct. Adaptive routing with 90% router accuracy: blended cost 0.45x0.004 + 0.40x0.010 + 0.15x0.030 = USD 0.0103/query, 86.5% correct. Cost per correct answer falls from USD 0.0341 to USD 0.0119. The 1.5-point accuracy loss concentrates in complex queries misrouted to single-step; adding a stakes feature that forces multi-step for regulated topics recovers 0.9 points for USD 0.001/query. That trade — stated numerically — is the PM decision.

## 9. Comparisons, trade-offs and failure modes
| Strategy | Quality on hard Qs | Cost/latency | Complexity | Fits |
|---|---|---|---|---|
| No retrieval | Low, ungrounded | Lowest | Minimal | General knowledge chat |
| Single pipeline for all | Medium | Medium, uniform | Low | Homogeneous workloads |
| Adaptive routing | High where needed | Blended, optimised | Classifier + policies | Mixed real workloads |
| Agentic for all | High | Highest, variable | Medium | Research products |
| Human triage | Highest | Staffing | High | Regulated, low volume |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Confident misrouting | **Confident misrouting:** hard question classified easy, answered ungrounded with full confidence. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Classifier decay | **Classifier decay:** user behaviour or corpus shifts; route distribution drifts unmonitored. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Grounding bypass | **Grounding bypass:** sensitive questions routed to no-retrieval for cost, citations and compliance lost. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| No escalation path | **No escalation path:** low-confidence single-step results answered anyway instead of escalating. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Optimising cost only | **Optimising cost only:** routing thresholds tuned to savings while quality tail quietly worsens. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Confident misrouting:** hard question classified easy, answered ungrounded with full confidence.
- **Classifier decay:** user behaviour or corpus shifts; route distribution drifts unmonitored.
- **Grounding bypass:** sensitive questions routed to no-retrieval for cost, citations and compliance lost.
- **No escalation path:** low-confidence single-step results answered anyway instead of escalating.
- **Optimising cost only:** routing thresholds tuned to savings while quality tail quietly worsens.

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
| router accuracy by class | Directly tied to no retrieval and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| accuracy per route | Directly tied to single-step retrieval and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| misroute cost matrix | Directly tied to multi-step retrieval and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| blended cost/query | Directly tied to no retrieval and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| latency by route | Directly tied to single-step retrieval and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Operating notes
Treat the router as a production classifier: versioned, monitored for drift, retrained on fresh outcome labels, and evaluated on misrouting harm rather than raw accuracy alone. Log route decisions with confidence so borderline bands can be audited and thresholds adjusted deliberately. Keep policy overrides — mandatory grounding domains, latency ceilings, cost caps — outside the classifier so they cannot be learned away. Report quality and cost per route in business reviews; adaptive routing only earns its complexity while the blended numbers beat the best single strategy, and that comparison should be re-run quarterly.

## 14. Interview questions with model answers and follow-ups
**Q: How do you build the difficulty classifier?** A: Labelled queries by required strategy from outcome data, features from question structure/entities/domain, small model or rules first, calibrated thresholds biased against hard-to-easy errors.

**Q: How do you prove routing pays?** A: End-to-end quality and cost versus best single strategy on representative workload, sliced by difficulty.

**Q: What about questions that must always be grounded?** A: Policy overrides classifier: regulated/sensitive domains force retrieval with citations regardless of predicted ease.

**Q: Escalation after routing?** A: Low retrieval confidence or verifier failure escalates to a stronger route; routing is a prior, evidence updates it.

**Q: What do you monitor in production?** A: Route distribution, per-route quality/cost/latency, misrouting-attributed failures, drift alarms.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for adaptive rag & query routing and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 16. Cheat sheet
- Triage questions: direct, single-step, multi-step — cheapest capable route.
- Classifier accuracy, especially hard-to-easy errors, decides value.
- Policy overrides force grounding in sensitive domains.
- Escalate on low confidence; routing is a prior, not a verdict.
- Monitor route distribution drift and per-route quality/cost.
- Split the bundle: No retrieval; Single-step retrieval; Multi-step retrieval — own and measure each separately.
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
