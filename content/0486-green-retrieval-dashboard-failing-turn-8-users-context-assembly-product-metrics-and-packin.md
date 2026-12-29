---
title: 'Green retrieval dashboard, failing turn-8 users: context-assembly product metrics and packing policy as a product decision'
group: Latest — Dec 2026 update
order: 486
---
# Green retrieval dashboard, failing turn-8 users: context-assembly product metrics and packing policy as a product decision

> L8. RAG family & knowledge architectures (2026)

## Definition

Context assembly is the stage after retrieval and reranking that packs selected chunks, chat history, system instructions, tool schemas and the question into one finite token window. Its product danger is invisibility: recall@k, MRR and faithfulness are usually measured before or around it, so the dashboard stays green while assembly silently drops the right chunk. History growth makes it worse — every turn consumes tokens that evidence used to get, so the same question, index and reranker can pass at turn 1 and fail at turn 8, exactly the seed observation. The PM owns the metrics that expose this (drop rate by rerank position, admitted vs skipped, post-assembly in-prompt recall, quality sliced by turn depth, history-replay pass rate) and owns packing policy as a product decision: skip-oversized versus stop-at-oversized decides which evidence the product silently withholds from the model, and therefore from the user.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; author claims are labelled unverified and are starting points, not authority. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

Think of the window as a suitcase packed in a fixed order: system prompt and tools go in first, then the growing transcript, and evidence gets whatever space remains. Early in a conversation there is room for six chunks; by turn 8 the transcript has eaten half the suitcase and only two fit — and nobody changed retrieval. Worse, the packing rule decides the failure shape. Skip an oversized top chunk and the suitcase fills with smaller, weaker evidence that looks complete; stop at the oversized chunk and the suitcase ships half-empty but honest. Users experience both as 'the assistant got worse the longer we talked', while every upstream metric insists nothing changed. That mismatch — green dashboard, failing users — is a measurement-boundary bug, and closing it is product work before it is engineering work.

## How it works / Formal framework

- **Demand drop-by-rank, rank 1-2 first.** For every request, which reranked chunks were admitted, which skipped, and why. Aggregate drop rate by rerank position; a sustained nonzero rank-1/2 drop rate means your best evidence is being withheld and should alert like an outage.
- **Add post-assembly in-prompt recall.** Fraction of expected/gold chunks present in the exact rendered prompt. The gap between recall@k (pre-assembly) and in-prompt recall (post-assembly) is assembly loss — the number that explains green-dashboard failures.
- **Slice everything by turn depth.** Correctness, citation presence, drop rate and evidence tokens at turns 1, 2-4, 5-8, 9+. Pooled averages hide the cliff because most sessions are short; the turn-depth curve is the product truth.
- **Own packing policy explicitly.** Skip-oversized (full budget, broken rank order, weak filler risk) vs stop-at-oversized (honest prefix, wasted space, one fat chunk starves the rest) vs extract/compress top chunks then pack. Choose per use case, log which fired, review sliced quality by policy.
- **Gate launches on assembly, not just retrieval.** History-replay eval pass rate, rank-1 drop ceiling at every depth, admitted-vs-skipped regression check. A model or prompt change that improves single-turn scores but steepens the turn-depth cliff does not ship.

The quantitative spine is:

$$\text{assembly loss}=\text{recall@}k-\text{in-prompt recall}\qquad \text{evidence budget}=\text{window}-\text{system/tools}-\text{history}-\text{question}-\text{output reserve}$$

History is the only term that grows every turn, so without a protected evidence floor the evidence budget is a shrinking residual. The PM question is never 'is retrieval good?' but 'how much of what retrieval found survives assembly, at what turn depth, for which users?'

## Diagram

```text
Retrieved + reranked chunks (recall@k measured here)
        |
        v
Context assembly: budget, packing policy, ordering
        |
        v
Rendered prompt actually sent (in-prompt recall here)
        |
        v
Answer + citations
        |
        v
Dashboard sliced by turn depth + drop-by-rank
```

## Worked example

Hypothetical worked example (illustrative numbers only). A support copilot shows recall@10 of 0.93, faithfulness 0.91 and 87% thumbs-up. Session sampling tells another story: correct cited answers run 89% at turns 1-2, 84% at turns 3-4, 72% at turns 5-8 and 61% at turn 9+, but only 18% of sessions reach turn 5, so pooled quality reads about 85% and the dashboard stays green. Once assembly manifests land, rank-1 drop rate is 0.2% at turn 1 rising to 5.1% at turn 8+, and admitted evidence falls from roughly 3,400 to 1,900 tokens as history grows. The PM sets the gate from this: turn-8 correctness within 5 points of turn 1 and rank-1 drop under 1% at every depth on a history-replay set, pauses the pending prompt launch until manifests are visible, and funds an evidence floor plus history compaction before any reranker tuning. The lesson is sequencing: instrument the blind stage, protect the floor, then optimise.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Retrieval metrics only | Simple, standard, comparable | Blind after reranking; turn-8 failure invisible | Never alone for multi-turn products |
| Assembly metrics + turn-depth slices | Explains green-dashboard failures; gateable | Needs manifest logging and replay evals | Any conversational RAG launch |
| Bigger window as the fix | Delays the cliff, no code change | Raises cost/latency, still silent when it cliffs | Short sessions, as a bridge only |
| User feedback only | Real user signal | Sparse, biased to early turns and angry users | Complement, never the instrument |

Faithfulness can stay high while assembly fails, because the answer is faithful to whatever weaker chunks survived. Only stage-boundary metrics — retrieved, reranked, assembled, cited — show where evidence died.

## Failure modes & traps

- Reporting pooled quality when most sessions are short; the turn-depth cliff averages away.
- Treating packing policy as an engineering detail instead of a decision about which evidence users never see.
- Shipping a model/prompt change into a known blind spot, making the next regression unattributable.
- Announcing a bigger context window as the fix without drop-by-rank visibility; the cliff moves, it does not disappear.
- Letting thumbs-up rate stand in for quality when ratings cluster in early, easy turns.

## Interview follow-ups

**1. Engineering says retrieval is fine. What do you ask for?**
The assembly manifest for failing sessions: included/dropped chunk IDs with rank and reason, section token totals, and the rendered prompt. Then drop-by-rank sliced by turn depth. If they cannot produce it, that is the first ticket.

**2. What is your launch gate for a multi-turn RAG change?**
History-replay correctness at turn 8 within an agreed delta of turn 1, rank-1/2 drop rate under a ceiling at every depth, no admitted-vs-skipped regression, cost per successful task within guardrail.

**3. Skip-oversized or stop-at-oversized — which do you pick?**
It depends on corpus homogeneity and failure cost: skip with a relevance floor plus span extraction for top chunks in heterogeneous corpora; stop for homogeneous, high-trust evidence where weak filler is worse than less evidence. Either way, log and slice by policy.

**4. Leadership wants the model upgrade shipped this week. Your move?**
Quantify the blind spot from session sampling, propose manifest logging as a days-not-quarters prerequisite, and offer staged rollout by segment with citation caveats if the deadline is immovable. Document residual risk.

**5. How do you know the fix worked?**
Before/after turn-depth curve and drop-by-rank from an A/B randomised by conversation, not by turn, with early-turn quality as a guardrail so the evidence floor does not starve turn 1.

## Mastery check

- Define in-prompt recall, drop-by-rank and admitted-vs-skipped precisely enough for engineering to implement.
- Explain why pooled metrics hide turn-depth failure and design the sliced dashboard.
- Defend a packing-policy choice as a product decision with logging and review cadence.
- Write launch/no-launch criteria that include assembly gates.

## Sources

- Shyam Sundar D, 2026-12-28, seed post on context assembly after the last retrieval metric — https://lnkd.in/p/dKj3vxh8 (author claims unverified)
- Hasan Javed, 2026-11-23, admitted-vs-skipped chunks under token budgets — https://www.linkedin.com/posts/hasanjaved1_aiengineering-systemarchitecture-rag-activity-7530556842247188480-QYFc (author claims unverified)
- Re-verify fast-changing vendor, library and pricing claims against primary documentation; treat reported numbers as author claims until replicated on your own corpus and model.
