---
title: context compression/summarisation
group: TRACK B — AI Product Management (core to frontier)
order: 125
---
# Context compression/summarisation

## Definition

Context compression reduces the tokens needed to represent information for a model: summarising conversation history, condensing retrieved documents, extracting salient facts into structured state, or using smaller models to distil long inputs before a frontier model reasons over them. The goal is to preserve decision-relevant information while cutting cost, latency, and context rot. Compression is lossy by design, so the PM question is always what may safely be lost, for which task, and how you would notice if the wrong thing was dropped.

## Intuition

A good chief of staff does not forward you 400 emails; they send a one-page brief: decisions made, open questions, deadlines, and who owns what. The brief loses nuance, but you decide faster and better than drowning. Compression is that brief, produced automatically — and like a chief of staff, it needs instructions about what you always want preserved verbatim: numbers, names, commitments, and constraints.

## How it works

Techniques form a ladder. Truncation drops oldest turns — simple, brutal, sometimes fine. Rolling summarisation periodically replaces history with a summary plus recent verbatim turns. Structured state extraction maintains explicit slots (user goal, constraints, decisions, entities, open items) updated each turn, which is more reliable than free-prose summaries because omissions are visible as empty slots. Retrieval-over-history stores everything externally and fetches relevant fragments on demand. Document compression extracts relevant sentences or passages per query (contextual compression in RAG) instead of feeding whole chunks.

```
compression ratio = original tokens / compressed tokens   (e.g. 20K -> 2K = 10x)
quality check: task accuracy with compressed vs full context on golden set
preserve verbatim: numbers, IDs, dates, names, negations, commitments
```

What gets lost is predictable: exact wording, minority viewpoints, caveats, negations ("not approved" becomes "approved" in careless summaries), and rare details that later become crucial. Mitigations: instruct the compressor with a preservation list, keep source pointers so the main model can fetch originals, compress with a capable model (a weak summariser creates confident errors), and evaluate end-task quality rather than summary readability. Compression also interacts with caching: stable compressed prefixes cache well, compounding savings.

Costs must net out: summarisation calls themselves consume tokens, so compress when context will be reused across turns or is very long, not for one-shot short inputs.

## Diagram

```text
        [Long history/documents]
            |
            v
        [Summarise / extract key facts]
            |
            v
        [Keep IDs, amounts, decisions]
            |
            v
        [Compressed context to model]
            |
            v
        [Verify no critical loss]
```

## Worked example

Hypothetical: a support agent conversation averages 30 turns and 18K tokens of history resent every turn. At a hypothetical $2.50 per million input tokens and 500K conversations/month with 10 model calls each, history tokens dominate cost. Rolling structured-state compression — summary slots plus last 4 verbatim turns, about 2.5K tokens — cuts input cost per call by roughly 85% on the history portion. Golden-set task success moves from 88.0% to 87.4%, within noise, but error analysis shows two failures where a customer's earlier constraint ("never call before 9am") was dropped; adding a dedicated `constraints` slot that is never summarised away fixes that class. Hypothetical numbers; slot-based preservation is the durable lesson.

Compression choices should be visible in product behaviour where they affect trust. If an assistant summarises a long conversation, users benefit from knowing state was condensed and being able to inspect or correct the summary — the same memory page pattern that governs long-term memory. In regulated workflows, compressed state may need retention alongside originals for audit, which changes the cost calculation: you save model tokens, not storage. Design compression with the audit and correction story included, or the first disputed summary will force a redesign under incident pressure.

## Comparisons & trade-offs

| Technique | Strength | Weakness | Use when |
|---|---|---|---|
| Truncation | Free, simple | Loses early context silently | Short, low-stakes chats |
| Rolling summary | Compact, fluent | Caveats/negations lost | Long conversations |
| Structured state slots | Auditable, preserves key facts | Schema design effort | Agents, support, workflows |
| Retrieve-over-history | Nothing truly lost | Retrieval can miss | Very long histories, audit needs |
| Passage extraction | Query-focused | Needs good extractor | RAG over long documents |

## Failure modes & traps

- Summarising away negations, numbers, and commitments — the details that matter most.
- Compressing with the cheapest model and inheriting its errors as ground truth.
- No source pointers, so neither model nor human can verify the summary.
- Compressing one-shot short contexts where the summary call costs more than it saves.
- Summary drift over many rounds: each compression of a compression loses more, like photocopying photocopies.
- Evaluating summary quality by readability instead of downstream task success.

## Interview follow-ups

**Q1. When do you compress?** Long or reused context where token cost, latency, or rot measurably hurt — proven by ablation on the golden set.

**Q2. What must never be compressed away?** Numbers, IDs, dates, names, negations, constraints, and commitments; I keep those verbatim in structured slots.

**Q3. Summary versus structured state?** Slots are auditable and omission-visible; prose summaries are flexible but lossy in hidden ways. Often both: slots plus short narrative.

**Q4. How do you evaluate compression?** End-task accuracy and cost per success with compressed versus full context, plus targeted tests for preserved-detail recall.

**Q5. What about summary errors compounding?** Keep originals retrievable, re-derive state from sources periodically, and cap compression generations.

## Cheat sheet

- Compression is lossy: decide what may be lost, preserve the rest verbatim.
- Structured slots (goal, constraints, decisions, open items) beat prose alone.
- Ratio and quality both measured; end-task accuracy is the metric.
- Keep source pointers; compress with a capable model.
- Compress reused/long context, not one-shot short inputs.
