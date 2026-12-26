---
title: RAG failure taxonomy (retrieval failure vs generation failure vs stale/unauthorised content
group: TRACK B — AI Product Management (core to frontier)
order: 140
---
# RAG failure taxonomy and debugging method

## Definition

A RAG failure taxonomy classifies wrong answers by where the pipeline broke: retrieval failures (the right passage was not found, ranked too low, or filtered out), context failures (right passage present but buried, truncated, or contradicted by stale or unauthorised content), generation failures (evidence present and clear, model still answers wrongly, blends sources, or ignores instructions), and data failures (the corpus itself is wrong, stale, duplicated, or missing the answer). The taxonomy matters because each class has a different owner and fix, and teams without one default to blaming — and swapping — the model.

## Intuition

When a dish tastes wrong, a good chef checks ingredients, recipe, and technique separately instead of buying a new stove. RAG debugging is the same discipline: was the right ingredient in the pantry (corpus), did the cook fetch it (retrieval), was it on the counter in view (context), and did they still burn it (generation)? Most teams discover their stove was fine and their pantry was full of expired goods.

## How it works

The debugging method starts from logged traces: query, rewritten query, retrieved chunks with scores, assembled context, answer, citations. For a sample of failures, label the first broken stage:

```
1. Does the corpus contain the answer, current and authorised?  No -> data/ingestion
2. Was it retrieved in top-k?                                    No -> retrieval
3. Was it prominent in context, uncontradicted?                  No -> context assembly
4. Did the model use it correctly with citations?                No -> generation
```

Retrieval failures subdivide: vocabulary mismatch (fix hybrid search, rewriting), chunking damage (answer split across chunks), embedding weakness on identifiers, over-aggressive filtering, reranker demotion. Context failures: too many passages diluting attention, lost-in-the-middle placement, stale versions contradicting current ones, truncation cutting the key passage. Generation failures: ignoring evidence for training memory, blending conflicting sources, arithmetic slips, citation decoration, refusing despite evidence, or answering despite absent evidence instead of abstaining. Data failures: missing documents, superseded policies, OCR corruption, permission errors in both directions.

Quantify before fixing: label 100–200 failures, get the class distribution, and attack the largest class first. A typical finding is that retrieval plus data dominate — often 60–80% — while generation, the class everyone debates, is the minority. Each fix then gets a targeted eval slice so improvements are proven, not asserted, and regression suites accumulate labelled failures permanently.

## Diagram

```text
        [Answer wrong: diagnose]
            |
            v
        [Retrieval missed evidence?]
            |
            v
        [Generation ignored evidence?]
            |
            v
        < Stale / unauthorised content? >
            |
            v
        [Fix layer, re-evaluate]
```

## Worked example

Hypothetical: an enterprise assistant's answer accuracy is 71%. Labelling 200 failures: 34% retrieval (right passage not in top-5, mostly identifier-heavy queries), 22% data (superseded policy versions indexed), 18% context (key passage buried among 12 retrieved), 16% generation (blending conflicting sources), 10% missing corpus content. Fixes in order: hybrid search tuning for identifiers, version supersession in ingestion, fewer passages with reranking and edge placement, conflict-flagging instructions. Accuracy rises to 86% over two iterations without changing the model. Hypothetical distribution; the method — label, count, fix largest class — is the transferable skill.

Taxonomy labelling needs consistency to be useful: a short labelling guide with examples per class, two labellers on a sample to check agreement, and adjudication for ambiguous cases. Track class distribution over time as a product health metric — a rising data-failure share after a source migration, or generation failures creeping up after a model upgrade, are early warnings that averages conceal. Share the distribution with stakeholders in place of anecdote-driven debate; it converts "the AI is bad" into a ranked, owned list of engineering work with expected impact per fix.

## Comparisons & trade-offs

| Failure class | Signature in trace | Typical fix | Owner |
|---|---|---|---|
| Data | Answer absent/stale/unauthorised in corpus | Ingestion, supersession, ACL sync | Data/platform |
| Retrieval | Right chunk missing from top-k | Hybrid, rewriting, chunking, rerank | Search |
| Context | Right chunk buried/contradicted | Fewer passages, ordering, labels | Context engineering |
| Generation | Evidence clear, answer wrong | Prompt, model, verification, abstention | AI product |

## Failure modes & traps

- Swapping models to fix retrieval or data problems, repeatedly.
- Debugging from answer text alone without retrieval and context logs.
- Fixing the most interesting failure class instead of the largest.
- No labelled failure set, so every fix is argued from anecdotes.
- Treating abstention as failure when evidence was genuinely absent.
- Fixes without regression slices, so one class improves while another regresses silently.

## Interview follow-ups

**Q1. How do you debug a wrong RAG answer?** Walk the trace: corpus contains it? retrieved? prominent in context? used correctly? First broken stage owns the fix.

**Q2. Which failures dominate in practice?** Usually retrieval and data — stale, duplicated, or missing content — ahead of generation.

**Q3. How do you prioritise fixes?** Label 100–200 failures, count classes, attack the largest, prove gains on targeted eval slices.

**Q4. What logging do you require?** Query, rewrite, retrieved chunks with scores, assembled context, answer, citations, user permission scope.

**Q5. When is the model actually the problem?** Evidence present, current, prominent — and the answer still blends, ignores, or invents. Then prompt, verification, or model changes apply.

## Cheat sheet

- Four classes: data, retrieval, context, generation. Label first broken stage.
- Log full traces or debugging is opinion.
- Count 100–200 failures; fix the largest class first.
- Retrieval + data usually dominate; model swaps rarely fix them.
- Every labelled failure joins the regression suite.
