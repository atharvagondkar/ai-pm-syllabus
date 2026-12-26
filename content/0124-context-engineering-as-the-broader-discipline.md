---
title: context engineering as the broader discipline
group: TRACK B — AI Product Management (core to frontier)
order: 124
---
# Context engineering as the broader discipline

## Definition

Context engineering is designing everything that enters the model's context window for a given request: system instructions, conversation history, retrieved documents, tool results, user profile, memory, examples, and their order, length, freshness, and authority. Prompt design writes the instruction; context engineering decides what evidence and state surround it. It includes organisational knowledge questions — which document is authoritative when two conflict, what internal names mean, who owns a policy — because the model cannot resolve authority it was never told about.

## Intuition

A judge decides well when the court presents the right exhibits, in a sensible order, with hearsay excluded and the governing statute on top. Dump the entire evidence locker on the bench and even a good judge flounders. Context engineering is courtroom preparation for every single request, automated: selecting, ordering, and labelling exhibits so the model's reasoning starts from the best possible state.

## How it works

The context window is a budget. Every token spent on stale history or irrelevant documents is a token unavailable for evidence, and — because of context rot — actively degrades attention to what matters. A typical allocation: system/policy instructions first (highest authority), then task definition, then retrieved evidence with source labels and dates, then recent conversation turns, then the current request last where recency helps. Critical constraints are often repeated near the end.

Authority and freshness must be explicit. Tag each source with origin, owner, and updated date; state precedence rules ("the 2026 policy supersedes the 2024 handbook; if sources conflict, follow the newer and flag the conflict"). Without this, models average contradictory sources into a confident wrong answer. Organisational knowledge — acronyms, product codenames, team ownership, escalation paths — belongs in a maintained glossary or retrieved from authoritative systems, not assumed from training data.

Selection is dynamic: retrieval decides which documents enter; summarisation compresses history; tool results are trimmed to relevant fields; user profile facts are included only when relevant and consented. Each inclusion should pass a test: does this token raise the probability of a correct, useful answer enough to justify its cost and distraction risk?

```
context = system(policy, precedence rules) + glossary + retrieved evidence
        + memory/profile (relevant, consented) + recent turns + current request
budget: allocate tokens by value; measure answer quality vs context composition
```

Observability closes the loop: log the assembled context (privacy permitting) for sampled requests so failures can be diagnosed as selection errors, ordering errors, authority errors, or genuine model errors. Most "model hallucinations" in enterprise products turn out to be context failures: the right document never entered, or the wrong version did.

## Diagram

```text
+----------------------------+
| System policy + precedence |
  +-------------------------+
  | Glossary + user profile |
    +--------------------+
    | Retrieved evidence |
      +----------------------+
      | Tools + memory state |
        +----------------------------+
        | Assembled context -> model |
        +----------------------------+
```

## Worked example

Hypothetical: an internal HR assistant answers leave-policy questions wrongly 18% of the time. Diagnosis from logged contexts: retrieval returns both the 2024 and 2026 policies, the model blends them, and a long chat history about a different topic distracts it. Fixes: filter retrieval to current versions only, tag sources with effective dates, add a precedence instruction, cap history to the last 6 turns with a summary of earlier ones, and inject a glossary entry for an internal leave code. Error rate falls to 4% on the golden set, average context shrinks from 14K to 6K tokens, and cost per answer halves. No model change was needed — the context was the bug. Hypothetical numbers, typical pattern.

## Comparisons & trade-offs

| Lever | Gain | Cost/risk |
|---|---|---|
| More retrieved documents | Higher recall of evidence | Distraction, rot, token cost |
| Longer history | Continuity, fewer repeats | Stale assumptions, privacy exposure |
| Rich user profile | Personalisation | Consent, creepiness, wrong inferences |
| Strict source filtering | Authority, freshness | May exclude the one needed doc |
| Summarised state | Compact, focused | Summary errors become ground truth |

## Failure modes & traps

- Treating context as a dumping ground: full histories, entire documents, raw tool payloads.
- No authority/freshness labels, so conflicting sources get averaged.
- Internal jargon and codenames the model must guess at.
- Profile or memory injected without relevance filtering or consent.
- Instructions buried under data, where position effects weaken them.
- No context logging, making failures undiagnosable and debates opinion-based.

## Interview follow-ups

**Q1. Prompt engineering versus context engineering?** Prompting writes the instruction; context engineering designs the whole information state — selection, order, authority, freshness, budget — around it.

**Q2. How do you handle conflicting sources?** Label origin and date, state precedence rules, filter superseded versions at retrieval, and instruct the model to flag conflicts rather than blend.

**Q3. How do you decide what enters context?** Value per token: evidence and constraints first, history summarised, profile only when relevant and consented — validated by ablation on the golden set.

**Q4. How do you debug a wrong answer?** Inspect the logged assembled context first: was the right evidence present, current, and prominent? Most failures are selection or authority errors.

**Q5. What organisational knowledge must you supply?** Authoritative sources and owners, glossary of internal terms, precedence rules, and escalation paths — maintained as data, not hope.

## Cheat sheet

- Context = instructions + evidence + memory + history + request, budgeted.
- Label authority and freshness; state precedence explicitly.
- Order: policy first, evidence labelled, request last; repeat key constraints.
- Log assembled contexts; diagnose selection vs model errors.
- Ablate context components on the golden set; keep what earns its tokens.
