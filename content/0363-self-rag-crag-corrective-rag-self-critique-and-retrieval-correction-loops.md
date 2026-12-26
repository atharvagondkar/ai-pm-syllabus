---
title: Self-RAG & CRAG (Corrective RAG): self-critique and retrieval correction loops
group: Latest — Dec 2026 update
order: 363
---

# Self-RAG & CRAG (Corrective RAG): self-critique and retrieval correction loops

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Self-RAG and Corrective RAG (CRAG) add self-critique to retrieval pipelines. **Self-RAG** trains or prompts the model to emit reflection judgements — is retrieval needed, are retrieved passages relevant, does the answer follow from them — and to retrieve or revise accordingly. **CRAG** inserts a retrieval evaluator that grades retrieved documents; if they are poor, it triggers corrective actions such as query rewriting, broader search, or web fallback before generation. Both attack the same failure: generating fluently from irrelevant or insufficient retrieved context.

## 2. Intuition
A careful researcher notices when the library gave her the wrong shelf and goes back to search again, rather than writing the essay from whatever landed on the desk. Standard RAG lacks that moment of noticing: retrieval returns something, generation proceeds, confidence is unaffected by evidence quality. Self-critique mechanisms install the noticing — a checkpoint that asks "does this evidence actually answer the question?" while there is still time to fix retrieval instead of apologising for the answer.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Self-RAG (trained reflection) | The generator emits reflection tokens deciding retrieve/relevant/supported/useful; needs fine-tuning. | See failure table in section 9 |
| CRAG (corrective wrapper) | An external evaluator grades retrieved docs; correct, ambiguous or incorrect triggers refine, supplement or web fallback. | See failure table in section 9 |
| Shared principle, different locus | Both grade evidence before trusting it; they differ in whether the critic lives inside the model or outside it. | See failure table in section 9 |

### 3.1 Self-RAG (trained reflection)
The generator emits reflection tokens deciding retrieve/relevant/supported/useful; needs fine-tuning. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 CRAG (corrective wrapper)
An external evaluator grades retrieved docs; correct, ambiguous or incorrect triggers refine, supplement or web fallback. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Shared principle, different locus
Both grade evidence before trusting it; they differ in whether the critic lives inside the model or outside it. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Self-RAG &amp; CRAG (Corrective RAG): self-critique and retrieval correction loops diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Self-RAG (trained</tspan><tspan x="95" dy="15">reflection)</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">CRAG (corrective</tspan><tspan x="290" dy="15">wrapper)</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Shared principle,</tspan><tspan x="485" dy="15">different locus</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Self-RAG in its original form fine-tunes the model with special reflection tokens governing retrieval decisions and critique of its own output segments; practical variants use prompted judges. CRAG keeps the generator fixed and adds a lightweight evaluator scoring document relevance, with three regimes: confident (proceed), ambiguous (refine retrieved text, keep key strips), incorrect (discard, rewrite query, search wider or externally). Thresholds on evaluator scores route between regimes, making threshold tuning a central product dial.

```
unsupported-claim rate = claims without evidence support / total claims
correction trigger precision = corrections that improved answer / corrections
correction recall = bad retrievals caught / bad retrievals present
added latency = evaluator + possible re-retrieval, on triggered queries
net value = error reduction x cost of error
            - (latency + compute + false-correction damage)
```

The evaluator's own accuracy caps the system: a judge that cannot tell relevant from irrelevant adds latency and random corrections. Calibration on labelled retrieval sets, per domain, is prerequisite work. False corrections hurt — discarding good evidence, rewriting a fine query into a worse one — so measure net answer quality, not trigger counts. Web fallback raises policy questions: source quality, permissions, and whether external content may enter a regulated answer at all.

## 6. Deep mechanism: what experts actually manage
Self-RAG (Asai et al.) trains reflection tokens — Retrieve, IsRel, IsSup, IsUse — so retrieval and critique are part of generation, with segment-level beam search scoring supportedness. CRAG (Yan et al.) keeps the generator frozen: a lightweight evaluator scores retrieved documents, strips irrelevant material via decompose-then-recompose, and falls back to web search when retrieval is judged incorrect. For a PM the choice is build economics: Self-RAG couples you to a fine-tuned model and retraining on domain shift; CRAG is a modular wrapper whose evaluator and thresholds you can tune, audit and swap — but adds a component whose own errors (false 'incorrect' verdicts triggering expensive fallback) must be measured.

Retrieval quality is a systems property: corpus, parsing, indexing, ranking, synthesis and citation each cap the ceiling, and the binding constraint is rarely the generator. Expert practice measures each stage separately, slices by question type and evidence location, and prices ingestion and query-time compute against accuracy gained. The recurring PM error is buying a more capable model to compensate for evidence that never reached the context window.

## 7. Formal model (KaTeX)
$$
\text{action}=\begin{cases}\text{use} & s\ge \tau_{hi}\\ \text{refine+supplement} & \tau_{lo}\le s<\tau_{hi}\\ \text{fallback} & s<\tau_{lo}\end{cases}
$$

s is the evaluator's retrieval-quality score; thresholds tau trade answer quality against fallback cost and latency. Tune them on labelled retrieval outcomes, not vibes.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a customer-support knowledge assistant. Baseline hybrid RAG: unsupported-claim rate 9%, mostly when retrieval returns near-miss articles for new product features. CRAG-style evaluator with tuned thresholds: 18% of queries trigger correction (query rewrite plus wider search), unsupported claims fall to 4.5%, correction precision 78%. Latency p95 rises 700ms on triggered queries only. A Self-RAG-style prompted self-check on generation catches a further slice of unsupported claims but adds false alarms on correct answers, so it is kept as a flag for human review rather than an automatic rewrite. Hypothetical net: correctness up 5 points, cost per answer up 22%, support escalations down.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical CRAG deployment: evaluator sends 68% of queries straight through, 21% to refinement, 11% to web fallback. Fallback costs USD 0.04 and 2.8s extra; refinement USD 0.006. Blended added cost = 0.21x0.006 + 0.11x0.04 = USD 0.0057/query. Accuracy on the fallback slice rises 34% to 72%; overall accuracy 74% to 82%. But audit shows 3 of the 11 fallback points were evaluator false alarms where internal docs were actually sufficient — tightening tau_lo recovers most of that spend. Report evaluator precision/recall for the 'incorrect' class as a first-class metric.

## 9. Comparisons, trade-offs and failure modes
| Mechanism | Checkpoint | Fixes | Cost | Risk |
|---|---|---|---|---|
| Standard RAG | None | — | Lowest | Fluent answers, wrong evidence |
| CRAG evaluator | After retrieval | Bad retrieval, via correction | Evaluator + re-retrieval | False corrections |
| Self-RAG reflection | During generation | Retrieval need, support | Training or judge calls | Self-agreement bias |
| Agentic RAG | Throughout | Strategy-level failures | Highest | Loops, variance |
| Human review | After generation | Anything | Staffing, latency | Capacity |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Uncalibrated evaluator | **Uncalibrated evaluator:** thresholds copied from a paper; corrections fire randomly in your domain. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| False-correction damage | **False-correction damage:** good evidence discarded, query rewritten into a worse one. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Self-agreement | **Self-agreement:** model judging its own output with the same blind spots that produced it. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Web fallback leakage | **Web fallback leakage:** external, unvetted content entering regulated answers via correction path. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Latency on every query | **Latency on every query:** critique machinery running where retrieval was already reliable. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Uncalibrated evaluator:** thresholds copied from a paper; corrections fire randomly in your domain.
- **False-correction damage:** good evidence discarded, query rewritten into a worse one.
- **Self-agreement:** model judging its own output with the same blind spots that produced it.
- **Web fallback leakage:** external, unvetted content entering regulated answers via correction path.
- **Latency on every query:** critique machinery running where retrieval was already reliable.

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
| evaluator precision/recall (incorrect class) | Directly tied to self-rag (trained reflection) and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| fallback rate | Directly tied to crag (corrective wrapper) and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| accuracy by action taken | Directly tied to shared principle, different locus and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| added latency p95 | Directly tied to self-rag (trained reflection) and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost per corrected answer | Directly tied to crag (corrective wrapper) and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Operating notes
Calibrate the evaluator like a model in its own right: labelled retrieval-quality sets per domain, threshold sweeps against net answer quality, and drift monitoring as corpora change. Log correction triggers with before/after answers so false-correction damage is measurable rather than anecdotal. Gate web fallback by domain policy and label external evidence distinctly in citations. Review triggered-query latency separately from overall p95, since critique costs concentrate there. If correction precision falls below the level where net quality improves, disable correction automatically and alert — a self-critique loop that harms answers is worse than none.

## 14. Interview questions with model answers and follow-ups
**Q: Self-RAG versus CRAG?** A: Self-RAG builds reflection into the generator (trained tokens or prompted critique); CRAG adds an external retrieval evaluator with corrective re-search. CRAG is usually easier to retrofit.

**Q: When does self-critique pay?** A: When retrieval failure is a measured, material error source and errors are costly enough to fund evaluator latency and false corrections.

**Q: How do you tune thresholds?** A: Labelled retrieval-quality sets, sweep thresholds against net answer quality and trigger precision, per domain.

**Q: What metrics prove it works?** A: Unsupported-claim rate, correction precision/recall, net correctness versus baseline, added latency on triggered queries.

**Q: Risks of web fallback?** A: Source quality, policy/permission violations, and provenance confusion; gate it by domain and label external evidence.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for self-rag & crag (corrective rag) and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 16. Cheat sheet
- Self-RAG: reflection on retrieval need, relevance and support, inside generation.
- CRAG: evaluator grades retrieval; corrects via rewrite/wider/external search.
- Evaluator calibration and threshold tuning decide net value.
- Measure net answer quality — false corrections are real damage.
- Trigger critique where retrieval failure is measured, not everywhere.
- Split the bundle: Self-RAG (trained reflection); CRAG (corrective wrapper); Shared principle, different locus — own and measure each separately.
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
