---
title: RAG evals, agent/trajectory evals, multimodal evals
group: TRACK B — AI Product Management (core to frontier)
order: 173
---

# RAG evals, agent/trajectory evals, multimodal evals

## Definition
These are evaluation specialisations for systems whose failures hide between components. RAG evals separately measure retrieval (did we fetch the right passages) and generation (did the answer use them faithfully). Agent/trajectory evals measure multi-step episodes: completion, step quality, tool correctness, harm, cost. Multimodal evals measure systems consuming or producing images, audio and documents, where perception errors and reasoning errors must be distinguished.

## Intuition
A single end-to-end score on a compound system is a fever reading without a diagnosis. The patient is unwell; you still do not know whether to prescribe antibiotics or surgery. Component evals are the diagnostic tests: each isolates one organ — retriever, generator, planner, tool layer, vision encoder — so fixes land where the fault is instead of where the argument is loudest.

## Diagram

```text
RAG: retrieval recall@k -> faithfulness of answer to sources
Agent: trajectory + final state;  Multimodal: perception + reasoning
Diagnose stage first: retrieval, generation, or perception failure?
```

## How it works / Formal theory
RAG: retrieval metrics include recall@k (fraction of needed passages in top k), precision@k and ranking quality such as MRR or nDCG where graded relevance exists. Generation metrics include faithfulness/groundedness (claims supported by retrieved context), answer relevance, and citation correctness. The diagnostic matrix matters: good retrieval plus unfaithful answer means generation or prompt work; poor retrieval plus fluent answer means the model is confabulating from memory — the dangerous cell, because output quality masks system failure until the corpus changes.

Agent evals, covered in depth earlier in this syllabus, add trajectory judging, harmful-action rate and cost/time distributions to state-verified completion. Multimodal evals add perception checks: OCR accuracy on documents, object/region grounding, chart reading, audio transcription word error rate by accent — each measured before reasoning over the perceived content, because a model cannot reason correctly over a misread number. Cross-modal consistency matters too: does the caption match the image, does the spoken answer match the displayed figures?

```
diagnose before fixing:
retrieval recall@5 = 0.92, faithfulness = 0.78  -> generation problem
retrieval recall@5 = 0.61, answer quality = 0.85 -> confabulation risk
perception WER = 18% on accented speech          -> fix ASR before prompts
```

Shared discipline across all three: stratified golden sets, slice reporting, calibrated judges, and harm weighting. What changes is where the instrumentation points.

## Worked example
Hypothetical: a document-QA product over insurance policies scores 76% answer correctness and the team debates a bigger model. Component evals: retrieval recall@5 is 0.94, faithfulness 0.81, and errors concentrate in tables — premium figures read from the wrong row. Perception check on table extraction: 71% cell accuracy on multi-page tables. The fix is table-aware parsing and citation-to-cell verification, not a model swap. Correctness rises to 88% at the same inference cost. The component view also prevents a classic waste: fine-tuning generation to compensate for retrieval or parsing faults, which bakes today's workaround into tomorrow's rigidity.

Budgeting component evals deserves a rule of thumb: instrument the component whose failure would be hardest to detect end-to-end. Retrieval failure masked by fluent generation, perception failure masked by plausible reasoning, and unsafe trajectory masked by successful completion are exactly the failures averages hide. If a component's faults are visible in final outcomes quickly and unambiguously, end-to-end measurement may suffice; where masking is possible, component evals are not optional refinement but the only honest signal.

## Comparisons & trade-offs
| Eval type | Isolates | Key metrics | Classic blind spot |
|---|---|---|---|
| RAG retrieval | Fetching | Recall@k, precision@k, MRR/nDCG | Fluent answers hiding poor retrieval |
| RAG generation | Using context | Faithfulness, citation correctness | Judging against context that was wrong |
| Agent trajectory | Step quality and safety | Completion, tool precision, harm, cost | Final-message grading |
| Multimodal perception | Seeing/hearing | OCR accuracy, WER, grounding | Reasoning blamed for perception errors |
| End-to-end only | Overall outcome | Task success | No diagnosis, fixes by opinion |

## Failure modes & traps
- **End-to-end score only:** every fix is a guess; teams upgrade models for parsing faults.
- **Faithfulness judged against retrieved context without checking retrieval:** faithful to the wrong passage scores well.
- **Citation presence counted, correctness ignored:** decorative citations that do not support the claim.
- **Perception unmeasured in multimodal systems:** reasoning prompts tuned to compensate for misread inputs.
- **Trajectory judged by final message:** fluent completion claims, nothing actually done.
- **Slice blindness:** table-heavy documents, accented speech or one language failing inside a healthy average.

## Interview follow-ups
**Q: RAG answers are wrong. First diagnostic?**
A: Split retrieval from generation: recall@k on labelled queries, faithfulness of answers to retrieved context. The cell of that matrix decides the fix.

**Q: Why is good answer quality with poor retrieval dangerous?**
A: The model is answering from memory; quality collapses when facts change or leave its training data, and citations become decoration.

**Q: How do multimodal evals differ?**
A: Perception is measured separately — OCR, transcription, grounding — before reasoning, plus cross-modal consistency. Otherwise fixes target the wrong layer.

**Q: Agent evals in one line?**
A: State-verified completion plus trajectory quality, tool correctness, harmful actions and cost/time distributions, over repeated runs.

**Q: What do all three share?**
A: Stratified golden sets, slice reporting, calibrated judges, harm weighting — and instrumentation pointed at components, not only outcomes.

## Cheat sheet
- Compound systems need component evals, not only end-to-end scores.
- RAG: recall@k for retrieval, faithfulness and citation correctness for generation.
- Good answers plus poor retrieval equals confabulation risk.
- Multimodal: measure perception before reasoning; check cross-modal consistency.
- Agents: completion, trajectory, harm, cost — repeated runs.
- Diagnose the failing layer before buying a bigger model.
