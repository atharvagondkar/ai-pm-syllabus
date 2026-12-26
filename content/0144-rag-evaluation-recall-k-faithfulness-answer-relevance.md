---
title: RAG evaluation (recall@k, faithfulness, answer relevance
group: TRACK B — AI Product Management (core to frontier)
order: 144
---
# RAG evaluation: recall@k, faithfulness, answer relevance

## Definition

RAG evaluation measures the retrieval and generation stages separately and together. Recall@k is the fraction of labelled relevant passages (or questions whose needed passage) appearing in the top k retrieved results. Faithfulness (groundedness) is the fraction of answer claims supported by retrieved context. Answer relevance is whether the answer addresses the question asked, completely and without irrelevant padding. Frameworks in the RAGAS style automate these with model judges, but the metrics matter more than the brand: each isolates a different failure class and a different fix.

## Intuition

Grading a researcher on three separate skills: did they find the right sources (recall), did they report only what sources say (faithfulness), and did they answer the question actually asked (relevance)? A single overall grade hides which skill failed. RAG evaluation keeps the three grades separate so improvement work goes to the right stage.

## How it works

Build a labelled evaluation set: real or realistic questions, gold relevant passages or gold answers, and slices by question type (factoid, multi-hop, identifier-heavy, unanswerable). Unanswerable questions are essential: correct behaviour is abstention, and faithfulness metrics alone reward confident invention from weak context.

```
recall@k        = relevant passages in top k / total relevant passages
context precision = relevant retrieved / total retrieved (signal density)
faithfulness    = supported claims / total claims in answer
answer relevance= judged fit between answer and question (completeness, focus)
also: abstention correctness, citation correctness, latency, cost per answer
```

Judge-based metrics need calibration: sample judge scores against human labels, check agreement, and watch for judge biases (verbosity, self-preference when judge and generator share a family). Deterministic checks complement judges: citation existence, exact values, format validity. Evaluate stages independently — retrieval changes judged by recall@k and context precision before end answers move — and end-to-end for release decisions.

Online evaluation closes the loop: thumbs feedback with reason codes, escalation rate, reformulation rate, sampled human audits, and drift monitoring as corpus and questions evolve. Offline sets must refresh from production failures or they become a museum of last year's problems.

## Diagram

```text
        [Golden Q + relevant passages]
            |
            v
        [Recall@k measured]
            |
            v
        [Faithfulness of claims]
            |
            v
        [Answer relevance judged]
            |
            v
        [Slice failures, fix, re-run]
```

## Worked example

Hypothetical: a support RAG system scores answer relevance 0.91 and faithfulness 0.88, but recall@5 is 0.74 — the ceiling is retrieval. Slicing shows identifier queries at recall@5 0.52 versus conceptual at 0.85. Hybrid search tuning and reranking lift recall@5 to 0.87; faithfulness then becomes the constraint at 0.89, addressed by claim-level citation requirements and abstention tuning. End answer accuracy rises from 72% to 85% across both fixes. Hypothetical numbers; stage-wise metrics told the team where to work, in what order.

Evaluation sets should mirror production difficulty, including messy phrasing, follow-up questions that depend on conversation context, and questions whose answer changed recently. Synthetic question generation can expand coverage cheaply, but synthetic questions skew toward what documents say plainly; real user questions probe gaps, ambiguities, and cross-document reasoning. Blend both, label provenance, and weight release decisions toward real-question performance. Report metrics with sample sizes and confidence intervals, especially for slices, so a two-point swing on forty questions is not mistaken for a breakthrough or a crisis.

## Comparisons & trade-offs

| Metric | Stage | Diagnoses | Blind spot |
|---|---|---|---|
| Recall@k | Retrieval | Missing evidence | Whether model uses it |
| Context precision | Retrieval | Distraction load | Answer quality |
| Faithfulness | Generation | Unsupported claims | Relevance to question |
| Answer relevance | Generation | Off-target/incomplete answers | Truth of claims |
| Abstention correctness | Both | Behaviour without evidence | Quality when evidence exists |

Cost and latency belong in the same report as quality. A reranker that adds three points of recall at double latency, or a judge ensemble that triples evaluation cost, may still be right — but the trade should be explicit and revisited as prices change. Track cost per answered question and p95 latency beside every quality metric in release reviews, so optimisation work balances all three rather than maximising accuracy in isolation.

## Failure modes & traps

- End-to-end accuracy only, with no stage metrics to direct fixes.
- No unanswerable questions, so hallucination under missing evidence goes unmeasured.
- Uncalibrated LLM judges whose biases become your quality bar.
- Eval sets frozen while corpus, policies, and users move on.
- Averages hiding slice failures: identifiers, languages, rare categories.
- Optimising faithfulness by making answers vacuous and irrelevant.

## Interview follow-ups

**Q1. Which RAG metrics do you track?** Recall@k and context precision for retrieval; faithfulness, answer relevance, citation correctness, and abstention for generation; cost and latency throughout.

**Q2. How do you build the eval set?** Real questions with gold passages/answers, sliced by type, including unanswerable cases, refreshed from production failures.

**Q3. How do you trust judge metrics?** Calibrate against human labels, monitor agreement, and pair with deterministic checks.

**Q4. Faithfulness high, users unhappy — why?** Possibly relevance or recall: faithful answers to the wrong question, or missing evidence forcing abstentions.

**Q5. Offline versus online evaluation?** Offline gates releases; online feedback, escalation, and audits detect drift and new failure classes.

## Cheat sheet

- Recall@k: evidence found. Faithfulness: claims supported. Relevance: question answered.
- Include unanswerable questions; measure abstention.
- Calibrate judges against humans; slice by question type.
- Stage metrics direct fixes; end-to-end gates releases.
- Refresh eval sets from production failures.
