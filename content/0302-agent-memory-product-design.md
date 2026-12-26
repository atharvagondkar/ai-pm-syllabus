---
title: Agent memory product design
group: Latest — Dec 2026 update
order: 302
---
# Agent memory product design

> L2. Context, memory & data products (2026)

## Definition

Agent memory is the persisted state an AI product carries across turns and sessions so it does not start from zero each time. It spans short-term working state (current task, open slots), episodic memory (what happened in past interactions), semantic memory (stable facts and preferences about the user or domain), and procedural memory (learned routines, templates, how this user likes work done). Product design questions dominate the technical ones: what gets written, who can see and edit it, how it decays, how conflicts resolve, and how poisoning — false memories planted by users, tools or attackers — is prevented.

## Intuition

Memory is what turns a clever stranger into a colleague — and what makes errors feel like betrayal. A human assistant who remembers your aisle-seat preference delights; one who confidently "remembers" a medical condition you never mentioned, or repeats a preference you revoked, destroys trust. The design goal is not maximum recall but correct, inspectable, revocable recall: memory the user can view, correct and delete, written only when the signal is strong enough.

## Diagram

```text
conversation --> extract facts --> memory store (scoped, expiring)
                                      |
   next session --> retrieve relevant + show/edit/delete controls
                                      |
                              personalised response
```

## How it works / Formal theory

A memory system has write, store, retrieve, and forget paths. Writes come from explicit user statements ("remember I prefer morning flights"), inferred signals (repeated choices), and task outcomes. Each memory should carry metadata: source, timestamp, confidence, scope (this workspace, this user, global), and expiry. Retrieval is usually embedding similarity plus recency and importance weighting, injected into context under a token budget. Forgetting is a feature: TTLs for volatile facts, decay for inferred preferences, hard deletion on request including derived summaries and embeddings.

A simple write policy:

```
write if explicit OR (repeated_signal >= 3 AND confidence >= 0.8 AND not sensitive)
retrieve score = similarity x recency_decay x importance x scope_match
```

Sensitive categories — health, finances, identity documents, precise location — need explicit consent, encryption, and often should never be inferred. User-visible controls are core UX: a memory page listing stored facts in plain language, edit/delete per item, pause memory, and "why did you say that?" provenance linking an answer to the memory used. Multi-user and enterprise settings add scope isolation: one employee's memory must never surface for another, and shared workspace memory needs ownership and moderation. Evaluation: recall precision (memories used that were correct and relevant), false-memory rate, correction rate by users, and task success lift versus no-memory baseline.

Memory also interacts with context engineering: retrieved memories compete for the same token budget as documents and history. Injecting twenty loosely related memories recreates context rot and can crowd out the actual task evidence. Cap memory injection, rank by task relevance, and prefer a small number of high-confidence items. When a memory and a fresh user statement conflict, the fresh statement wins and should trigger a memory update, not an argument. When two stored memories conflict, prefer explicit over inferred, newer over older, and surface the conflict if the stakes are high rather than silently choosing.

## Worked example

Hypothetical: a travel assistant adds memory. Explicit preferences (aisle seat, vegetarian meals, home airport) are stored with one-tap confirmation; inferred ones (prefers boutique hotels) require three consistent bookings before writing. In a hypothetical trial, repeat-booking time falls 38% and correction clicks are 2.1% of memory uses. The failure that matters: the agent inferred "travels with partner" from one shared itinerary and began suggesting couple packages after a breakup — a sensitive inference from weak signal. Fix: relationship and health-adjacent inferences are banned from automatic writing; inferred memories expire in 180 days unless reinforced; every memory shows its source ("from your March booking") with delete beside it.

## Comparisons & trade-offs

| Memory type | Stored content | Write trigger | Decay | Main risk |
|---|---|---|---|---|
| Working state | Current task slots | Every turn | End of task | Stale slots carried over |
| Episodic | Past events, outcomes | Task completion | Slow, summarised | Recalling sensitive episodes unprompted |
| Semantic | Facts, preferences | Explicit or repeated signal | TTL by volatility | False or outdated facts |
| Procedural | Routines, templates | Repeated workflow | Versioned | Automating a bad habit |
| Shared/workspace | Team knowledge | Curated contribution | Governed | Cross-user leakage, poisoning |

## Failure modes & traps

- **Memory poisoning:** malicious documents or other users plant false facts the agent later treats as trusted.
- **Confident false recall:** hallucinated memories presented as history; provenance links expose this.
- **Scope leakage:** personal memory surfacing in a work workspace or another user's session.
- **Zombie preferences:** revoked or outdated facts keep steering answers because deletion missed summaries/embeddings.
- **Creepy inference:** sensitive traits inferred from behaviour without consent.
- **Write-everything bloat:** storing transcripts wholesale makes retrieval noisy and privacy review impossible.

## Interview follow-ups

**Q1. Design memory for a banking assistant.** A: Explicit preferences and product holdings from authoritative systems, not inference; no inferred health/relationship data; visible memory page, per-item delete, short TTLs for volatile facts, audit log.

**Q2. When should the agent write a memory?** A: Explicit request always with confirmation; inference only after repeated strong signals, never for sensitive categories; show what was saved.

**Q3. User says "forget that." What must happen?** A: Delete source, summaries and embeddings, confirm completion, and stop using it immediately — including in the current session's context.

**Q4. How do you measure memory quality?** A: Task lift vs no-memory, false-memory and correction rates, memory-use precision, deletion compliance tests.

**Q5. Memory poisoning defence?** A: Source tagging, trust tiers (user-stated > system > tool > web), quarantine for untrusted writes, conflict surfacing.

## Cheat sheet

- Types: working, episodic, semantic, procedural — different write/decay rules each.
- Every memory: source, timestamp, confidence, scope, expiry.
- Explicit > repeated inference; never infer sensitive traits.
- Visible, editable, deletable memory is the trust feature.
- Fresh user statement beats stored memory; update, don't argue.
