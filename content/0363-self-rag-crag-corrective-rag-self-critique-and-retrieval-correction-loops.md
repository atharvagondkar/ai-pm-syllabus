---
title: Self-RAG & CRAG (Corrective RAG): self-critique and retrieval correction loops
group: Latest — Dec 2026 update
order: 363
---
# Self-RAG & CRAG (Corrective RAG): self-critique and retrieval correction loops

## Definition

Self-RAG and Corrective RAG (CRAG) add self-critique to retrieval pipelines. **Self-RAG** trains or prompts the model to emit reflection judgements — is retrieval needed, are retrieved passages relevant, does the answer follow from them — and to retrieve or revise accordingly. **CRAG** inserts a retrieval evaluator that grades retrieved documents; if they are poor, it triggers corrective actions such as query rewriting, broader search, or web fallback before generation. Both attack the same failure: generating fluently from irrelevant or insufficient retrieved context.

## Intuition

A careful researcher notices when the library gave her the wrong shelf and goes back to search again, rather than writing the essay from whatever landed on the desk. Standard RAG lacks that moment of noticing: retrieval returns something, generation proceeds, confidence is unaffected by evidence quality. Self-critique mechanisms install the noticing — a checkpoint that asks "does this evidence actually answer the question?" while there is still time to fix retrieval instead of apologising for the answer.

## Diagram

```text
retrieve --> grade relevance (CRAG) / self-critique (Self-RAG)
    |  weak? rewrite query, widen sources, or abstain
    v
generate --> check groundedness --> answer or retry
```

## How it works / Formal theory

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

## Worked example

Hypothetical: a customer-support knowledge assistant. Baseline hybrid RAG: unsupported-claim rate 9%, mostly when retrieval returns near-miss articles for new product features. CRAG-style evaluator with tuned thresholds: 18% of queries trigger correction (query rewrite plus wider search), unsupported claims fall to 4.5%, correction precision 78%. Latency p95 rises 700ms on triggered queries only. A Self-RAG-style prompted self-check on generation catches a further slice of unsupported claims but adds false alarms on correct answers, so it is kept as a flag for human review rather than an automatic rewrite. Hypothetical net: correctness up 5 points, cost per answer up 22%, support escalations down.

## Comparisons & trade-offs

| Mechanism | Checkpoint | Fixes | Cost | Risk |
|---|---|---|---|---|
| Standard RAG | None | — | Lowest | Fluent answers, wrong evidence |
| CRAG evaluator | After retrieval | Bad retrieval, via correction | Evaluator + re-retrieval | False corrections |
| Self-RAG reflection | During generation | Retrieval need, support | Training or judge calls | Self-agreement bias |
| Agentic RAG | Throughout | Strategy-level failures | Highest | Loops, variance |
| Human review | After generation | Anything | Staffing, latency | Capacity |

## Failure modes & traps

- **Uncalibrated evaluator:** thresholds copied from a paper; corrections fire randomly in your domain.
- **False-correction damage:** good evidence discarded, query rewritten into a worse one.
- **Self-agreement:** model judging its own output with the same blind spots that produced it.
- **Web fallback leakage:** external, unvetted content entering regulated answers via correction path.
- **Latency on every query:** critique machinery running where retrieval was already reliable.

## Interview follow-ups

**Q: Self-RAG versus CRAG?** A: Self-RAG builds reflection into the generator (trained tokens or prompted critique); CRAG adds an external retrieval evaluator with corrective re-search. CRAG is usually easier to retrofit.

**Q: When does self-critique pay?** A: When retrieval failure is a measured, material error source and errors are costly enough to fund evaluator latency and false corrections.

**Q: How do you tune thresholds?** A: Labelled retrieval-quality sets, sweep thresholds against net answer quality and trigger precision, per domain.

**Q: What metrics prove it works?** A: Unsupported-claim rate, correction precision/recall, net correctness versus baseline, added latency on triggered queries.

**Q: Risks of web fallback?** A: Source quality, policy/permission violations, and provenance confusion; gate it by domain and label external evidence.

## Operating notes

Calibrate the evaluator like a model in its own right: labelled retrieval-quality sets per domain, threshold sweeps against net answer quality, and drift monitoring as corpora change. Log correction triggers with before/after answers so false-correction damage is measurable rather than anecdotal. Gate web fallback by domain policy and label external evidence distinctly in citations. Review triggered-query latency separately from overall p95, since critique costs concentrate there. If correction precision falls below the level where net quality improves, disable correction automatically and alert — a self-critique loop that harms answers is worse than none.

## Cheat sheet

- Self-RAG: reflection on retrieval need, relevance and support, inside generation.
- CRAG: evaluator grades retrieval; corrects via rewrite/wider/external search.
- Evaluator calibration and threshold tuning decide net value.
- Measure net answer quality — false corrections are real damage.
- Trigger critique where retrieval failure is measured, not everywhere.
