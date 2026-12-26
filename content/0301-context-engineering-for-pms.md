---
title: Context engineering for PMs
group: Latest — Dec 2026 update
order: 301
---
# Context engineering for PMs

> L2. Context, memory & data products (2026)

## Definition

Context engineering is deciding what information enters a model's context window for each call — system instructions, retrieved documents, tool results, conversation history, user state, examples — in what order, with what freshness and authority, and what gets compacted or dropped. It replaces naive "prompt engineering" for real products: the prompt is one line item in a budget. PMs own the policy questions: which sources are authoritative, how stale data may be, whose data may appear, and how quality degrades as context fills (context rot).

## Intuition

The context window is a desk, not a warehouse. Piling every document on it does not make the model smarter; relevant items get buried, contradictory versions compete, and attention dilutes — empirically, models use information at the start and end of long contexts better than the middle. A good PM treats context like a newsroom front page: few items, ranked, dated, sourced, with the most authoritative version unmistakable.

## Diagram

```text
system prompt + tools + memory + retrieved docs + history
        |        (selected, ordered, compressed)
        v
   context window  -->  model  -->  output / tool call
        ^                                  |
        +--------- observations -----------+
```

## How it works / Formal theory

A context budget allocates tokens across components:

```
total = system + instructions + retrieved + history + tool_results + reserve_for_output
```

Design levers: (1) Selection — retrieval, filtering by permission and recency, deduplication. (2) Ordering — instructions first, key evidence near the question, freshest last where appropriate. (3) Authority labelling — tag sources (policy doc v12, user statement, tool output, web page) so the model weights them correctly and treats tool/web content as data, not instruction. (4) Freshness — timestamps and TTLs; a price from yesterday must not answer today's question. (5) Compaction — summarise history into structured state (goals, decisions, open items) rather than raw transcript; summarisation loses detail, so keep pointers to source. (6) Examples — few-shot cases chosen for similarity to the current task. Context rot: as irrelevant tokens grow, accuracy on the relevant fact falls and cost/latency rise; measure quality against context size, not just model choice. Caching stable prefixes (system + policy) cuts cost; volatile content goes after the cache boundary.

## Worked example

Hypothetical: a support agent stuffs 40 retrieved articles (60k tokens) into every call; answer accuracy on a golden set is 71%, cost a hypothetical $0.11/call. The PM re-ranks to top 5 chunks with dates and source tags, compacts history to a 300-token state summary, and moves policy text into a cached prefix. Context falls to about 9k tokens, accuracy rises to 83%, cost falls to $0.03 (hypothetical). The gain came from removing context, not adding it: duplicate and superseded refund policies had been contradicting each other mid-window. A freshness rule — policy chunks older than the latest version date are excluded — removed a whole class of wrong answers.

Testing context policy deserves its own eval discipline. Hold the model constant and vary one context decision at a time — top-k, ordering, authority labels, compaction style — measuring accuracy, cost and latency on the golden set. Ablations routinely show that a cheaper context recipe beats a model upgrade, and they give PMs evidence for roadmap trade-offs. Production monitoring should track context composition per request (tokens by component, source ages, cache hit rate) so quality regressions can be traced to a retrieval or freshness change. Treat context recipes as versioned product artefacts with owners and changelogs, reviewed like pricing or policy changes, because their blast radius is comparable.

## Comparisons & trade-offs

| Strategy | Quality effect | Cost/latency | Risk | When it wins |
|---|---|---|---|---|
| Stuff everything | Rot, contradictions | Highest | Stale/unauthorised data leaks in | Tiny corpora, prototypes |
| Top-k retrieval + rerank | Focused evidence | Moderate | Missed chunk = wrong answer | Most RAG products |
| Structured state + summaries | Coherent long tasks | Low | Summary loses nuance | Agents, long conversations |
| Tool-on-demand fetching | Fresh, minimal | Extra round trips | Tool errors mid-task | Volatile data: prices, status |
| Cached stable prefix | Same quality | Much cheaper | Stale if policy changes silently | High-volume, stable instructions |

## Failure modes & traps

- **Context rot:** more tokens, worse answers; teams blame the model instead of the pile.
- **Authority inversion:** a web page or tool result overrides system policy because it arrived last and loudest.
- **Stale-as-current:** undated chunks answering time-sensitive questions.
- **Permission bleed:** retrieval ignoring ACLs puts another customer's data in context.
- **Compaction amnesia:** summaries dropping constraints ("never offer refunds over ₹X") mid-task.
- **Cache poisoning by change:** policy updated but cached prefix serves the old version.

## Interview follow-ups

**Q1. Answer quality dropped after adding more documents. Why?** A: Context rot and contradictions; I would rerank, dedupe, date-filter, shrink to top-k, and evaluate accuracy versus context size.

**Q2. How do you handle conflicting sources?** A: Authority hierarchy with labels and version dates; authoritative source wins, conflict surfaced to user when material.

**Q3. Long agent task, context filling up?** A: Structured state compaction — goal, decisions, constraints, artefacts — with source pointers; keep constraints verbatim.

**Q4. Cost optimisation?** A: Cache stable prefix, retrieve less but better, route simple calls to small models, fetch volatile data via tools only when needed.

**Q5. Security angle?** A: Permission-aware retrieval, treat retrieved/tool content as untrusted data, never let it outrank system instructions.

## Cheat sheet

- Context is a budget: system + retrieved + history + tools + output reserve.
- Rank, date, label authority; dedupe; exclude superseded versions.
- Fresh data via tools; stable policy in cached prefix.
- Compact history into structured state, keep constraints verbatim.
- Measure accuracy vs context size — rot is real and measurable.
