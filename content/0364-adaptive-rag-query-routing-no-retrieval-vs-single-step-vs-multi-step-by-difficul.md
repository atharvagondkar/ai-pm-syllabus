---
title: Adaptive RAG & query routing: no-retrieval vs single-step vs multi-step by difficulty
group: Latest — Dec 2026 update
order: 364
---
# Adaptive RAG & query routing: no-retrieval vs single-step vs multi-step by difficulty

## Definition

Adaptive RAG routes each query to the cheapest retrieval strategy capable of answering it well: no retrieval for questions the model can answer directly or that need no grounding, single-step retrieval for straightforward fact lookup, and multi-step/agentic retrieval for complex, multi-hop questions. A query classifier — rules, a small model, or the LLM itself — estimates difficulty and type, and the routing policy balances quality, latency and cost across the workload instead of applying one pipeline to every question.

## Intuition

A hospital triage nurse does not send every patient for an MRI, nor treat chest pain with a leaflet. Most questions in most products are easy: greetings, definitions, single-fact lookups. Running full agentic retrieval on all of them burns money and latency; running naive retrieval on the hard tail produces the errors users remember. Adaptive routing is triage for questions — its quality depends entirely on sorting accuracy, and its economics come from the shape of the workload: a large easy majority subsidising careful treatment of the hard minority.

## Diagram

```text
query --> router by difficulty
            |-- simple factual --> no retrieval / direct answer
            |-- single-hop -----> one retrieval step
            +-- complex --------> multi-step agentic retrieval
```

## How it works / Formal theory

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

## Worked example

Hypothetical: an enterprise knowledge assistant, 100k queries/month. Workload analysis: 35% direct-answerable (definitions, how-to basics), 50% single-step, 15% multi-hop. Single strategy (hybrid RAG for all): correctness 84%, cost $0.045/query, p95 2.6s. Adaptive routing with 91% classifier accuracy and low-confidence escalation: correctness 88% (multi-hop slice improves via agentic route), blended cost $0.031/query, p95 2.2s for the majority with research-tier UX for the hard route. Misrouting analysis shows hard-to-easy errors cost most quality, so thresholds bias toward escalating borderline queries — spending a little cost to protect the error tail.

## Comparisons & trade-offs

| Strategy | Quality on hard Qs | Cost/latency | Complexity | Fits |
|---|---|---|---|---|
| No retrieval | Low, ungrounded | Lowest | Minimal | General knowledge chat |
| Single pipeline for all | Medium | Medium, uniform | Low | Homogeneous workloads |
| Adaptive routing | High where needed | Blended, optimised | Classifier + policies | Mixed real workloads |
| Agentic for all | High | Highest, variable | Medium | Research products |
| Human triage | Highest | Staffing | High | Regulated, low volume |

## Failure modes & traps

- **Confident misrouting:** hard question classified easy, answered ungrounded with full confidence.
- **Classifier decay:** user behaviour or corpus shifts; route distribution drifts unmonitored.
- **Grounding bypass:** sensitive questions routed to no-retrieval for cost, citations and compliance lost.
- **No escalation path:** low-confidence single-step results answered anyway instead of escalating.
- **Optimising cost only:** routing thresholds tuned to savings while quality tail quietly worsens.

## Interview follow-ups

**Q: How do you build the difficulty classifier?** A: Labelled queries by required strategy from outcome data, features from question structure/entities/domain, small model or rules first, calibrated thresholds biased against hard-to-easy errors.

**Q: How do you prove routing pays?** A: End-to-end quality and cost versus best single strategy on representative workload, sliced by difficulty.

**Q: What about questions that must always be grounded?** A: Policy overrides classifier: regulated/sensitive domains force retrieval with citations regardless of predicted ease.

**Q: Escalation after routing?** A: Low retrieval confidence or verifier failure escalates to a stronger route; routing is a prior, evidence updates it.

**Q: What do you monitor in production?** A: Route distribution, per-route quality/cost/latency, misrouting-attributed failures, drift alarms.

## Operating notes

Treat the router as a production classifier: versioned, monitored for drift, retrained on fresh outcome labels, and evaluated on misrouting harm rather than raw accuracy alone. Log route decisions with confidence so borderline bands can be audited and thresholds adjusted deliberately. Keep policy overrides — mandatory grounding domains, latency ceilings, cost caps — outside the classifier so they cannot be learned away. Report quality and cost per route in business reviews; adaptive routing only earns its complexity while the blended numbers beat the best single strategy, and that comparison should be re-run quarterly.

## Cheat sheet

- Triage questions: direct, single-step, multi-step — cheapest capable route.
- Classifier accuracy, especially hard-to-easy errors, decides value.
- Policy overrides force grounding in sensitive domains.
- Escalate on low confidence; routing is a prior, not a verdict.
- Monitor route distribution drift and per-route quality/cost.
