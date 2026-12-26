---
title: Agent memory product design
group: Latest — Dec 2026 update
order: 302
---

# Agent memory product design

Agent memory is the persisted state an AI product carries across turns and sessions so it does not start from zero each time. It spans short-term working state (current task, open slots), episodic memory (what happened in past interactions), semantic memory (stable facts and preferences about the user or domain), and procedural memory (learned routines, templates, how this user likes work done). Product design questions dominate the technical ones: what gets written, who can see and edit it, how it decays, how conflicts resolve, and how poisoning — false memories planted by users, tools or attackers — is prevented.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Agent memory product design flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Capture</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Consolidate</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Retrieve</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Forget /</tspan><tspan x="550" dy="15">correct</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Agent memory is a product: what is captured, consolidated, retrieved, corrected and forgotten — under user control. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Memory is what turns a clever stranger into a colleague — and what makes errors feel like betrayal. A human assistant who remembers your aisle-seat preference delights; one who confidently "remembers" a medical condition you never mentioned, or repeats a preference you revoked, destroys trust. The design goal is not maximum recall but correct, inspectable, revocable recall: memory the user can view, correct and delete, written only when the signal is strong enough.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Memory types

Working, episodic, semantic and profile memory serve different purposes with different retention and consent rules. One undifferentiated vector store serves none of them well.

### Write policy

What earns storage: explicit user statements, inferred preferences, task outcomes. Inference needs confidence thresholds and correction paths, or memory becomes confident fiction.

### Consolidation

Merging, deduplicating and resolving conflicts over time, with provenance. Contradictory memories must surface, not silently overwrite.

### Retrieval into context

Relevance, recency and importance ranking — the Generative Agents triad — plus permission scoping per user, workspace and purpose.

### Forgetting and deletion

Expiry, user deletion that actually propagates to indexes and backups, and purpose limitation. Deletion is a compliance feature and a trust feature.

### Memory UX

Show users what is remembered, let them edit and pin, and explain when memory influenced an answer. Invisible memory feels like surveillance.

## 3. How it works, formally

A memory system has write, store, retrieve, and forget paths. Writes come from explicit user statements ("remember I prefer morning flights"), inferred signals (repeated choices), and task outcomes. Each memory should carry metadata: source, timestamp, confidence, scope (this workspace, this user, global), and expiry. Retrieval is usually embedding similarity plus recency and importance weighting, injected into context under a token budget. Forgetting is a feature: TTLs for volatile facts, decay for inferred preferences, hard deletion on request including derived summaries and embeddings.

A simple write policy:

```
write if explicit OR (repeated_signal >= 3 AND confidence >= 0.8 AND not sensitive)
retrieve score = similarity x recency_decay x importance x scope_match
```

Sensitive categories — health, finances, identity documents, precise location — need explicit consent, encryption, and often should never be inferred. User-visible controls are core UX: a memory page listing stored facts in plain language, edit/delete per item, pause memory, and "why did you say that?" provenance linking an answer to the memory used. Multi-user and enterprise settings add scope isolation: one employee's memory must never surface for another, and shared workspace memory needs ownership and moderation. Evaluation: recall precision (memories used that were correct and relevant), false-memory rate, correction rate by users, and task success lift versus no-memory baseline.

Memory also interacts with context engineering: retrieved memories compete for the same token budget as documents and history. Injecting twenty loosely related memories recreates context rot and can crowd out the actual task evidence. Cap memory injection, rank by task relevance, and prefer a small number of high-confidence items. When a memory and a fresh user statement conflict, the fresh statement wins and should trigger a memory update, not an argument. When two stored memories conflict, prefer explicit over inferred, newer over older, and surface the conflict if the stakes are high rather than silently choosing.

The quantitative core can be written compactly:

$$
\text{Memory score} = \alpha \cdot \text{relevance} + \beta \cdot \text{recency} + \gamma \cdot \text{importance}
$$

Ranking memories for context is a weighted judgment, not pure similarity. Tune weights per product: a coding agent weights relevance, a personal assistant weights recency and importance. Evaluate memory by downstream task success and correction rate, not retrieval similarity alone.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a travel assistant adds memory. Explicit preferences (aisle seat, vegetarian meals, home airport) are stored with one-tap confirmation; inferred ones (prefers boutique hotels) require three consistent bookings before writing. In a hypothetical trial, repeat-booking time falls 38% and correction clicks are 2.1% of memory uses. The failure that matters: the agent inferred "travels with partner" from one shared itinerary and began suggesting couple packages after a breakup — a sensitive inference from weak signal. Fix: relationship and health-adjacent inferences are banned from automatic writing; inferred memories expire in 180 days unless reinforced; every memory shows its source ("from your March booking") with delete beside it.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: an assistant remembers 4,000 items per user. Naive top-20 similarity retrieval injects about 3,000 tokens with measured precision 55% (teaching numbers). Adding recency/importance weighting, deduplication and a confidence floor raises precision to 78% at top-10 and halves tokens. User corrections fall from 9 to 4 per 100 memory-influenced answers. Memory quality work is ranking plus write policy, not storage scale.

## 5. Code and artefacts

```python
def remember(item, store, policy):
    if item.confidence < policy.write_threshold and not item.explicit:
        return None                       # do not store guesses
    conflict = store.find_conflict(item)
    if conflict:
        return store.flag_for_review(conflict, item)  # never silent overwrite
    return store.add(item, provenance=item.source, expiry=policy.ttl(item.kind))

def recall(query, store, user):
    cands = store.search(query, scope=user.permissions)
    return rank(cands, relevance=0.5, recency=0.3, importance=0.2)[:10]
```

Write policy, conflict handling, provenance, expiry and permission-scoped recall are the product. Note explicit user statements bypass confidence thresholds but not conflict checks. Every memory-influenced answer should be traceable to the items used.

## 6. Options, comparisons and trade-offs

| Memory type | Stored content | Write trigger | Decay | Main risk |
|---|---|---|---|---|
| Working state | Current task slots | Every turn | End of task | Stale slots carried over |
| Episodic | Past events, outcomes | Task completion | Slow, summarised | Recalling sensitive episodes unprompted |
| Semantic | Facts, preferences | Explicit or repeated signal | TTL by volatility | False or outdated facts |
| Procedural | Routines, templates | Repeated workflow | Versioned | Automating a bad habit |
| Shared/workspace | Team knowledge | Curated contribution | Governed | Cross-user leakage, poisoning |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Memory poisoning:** malicious documents or other users plant false facts the agent later treats as trusted.
- **Confident false recall:** hallucinated memories presented as history; provenance links expose this.
- **Scope leakage:** personal memory surfacing in a work workspace or another user's session.
- **Zombie preferences:** revoked or outdated facts keep steering answers because deletion missed summaries/embeddings.
- **Creepy inference:** sensitive traits inferred from behaviour without consent.
- **Write-everything bloat:** storing transcripts wholesale makes retrieval noisy and privacy review impossible.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Define memory categories with consent, retention and deletion rules per category; ship memory inspection UX before expanding capture. Measure correction rate and memory-attributed errors as launch gates, and coordinate with privacy counsel on inference and deletion propagation.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Correction rate per 100 memory uses | Memory accuracy | Gate expansion on falling corrections |
| Retrieval precision into context | Ranking quality | Tune weights per task class |
| Deletion propagation time | Compliance and trust | Verify across indexes and backups |
| Memory-influenced task success | Value | Compare against no-memory baseline |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify correction rate per 100 memory uses — memory accuracy; enforce: gate expansion on falling corrections.
- Verify retrieval precision into context — ranking quality; enforce: tune weights per task class.
- Verify deletion propagation time — compliance and trust; enforce: verify across indexes and backups.
- Verify memory-influenced task success — value; enforce: compare against no-memory baseline.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Agent remembers something wrong and keeps using it. Fix systemically?**

Model answer: Provenance and confidence on writes, conflict surfacing, user correction UX that propagates, expiry for inferred items and eval cases for stale-memory traps.

Follow-up to expect: Immediate? Correct the item, find affected answers, check write policy that admitted it.

**Q2. Memory versus RAG over user documents?**

Model answer: Memory is curated, consolidated, personal state with write policy; document RAG is evidence retrieval. Products need both, with different consent and retention rules.

Follow-up to expect: Risk of conflating? Inferred profile facts treated as sourced evidence.

### Rapid-fire follow-ups

**Q1. Design memory for a banking assistant.** A: Explicit preferences and product holdings from authoritative systems, not inference; no inferred health/relationship data; visible memory page, per-item delete, short TTLs for volatile facts, audit log.

**Q2. When should the agent write a memory?** A: Explicit request always with confirmation; inference only after repeated strong signals, never for sensitive categories; show what was saved.

**Q3. User says "forget that." What must happen?** A: Delete source, summaries and embeddings, confirm completion, and stop using it immediately — including in the current session's context.

**Q4. How do you measure memory quality?** A: Task lift vs no-memory, false-memory and correction rates, memory-use precision, deletion compliance tests.

**Q5. Memory poisoning defence?** A: Source tagging, trust tiers (user-stated > system > tool > web), quarantine for untrusted writes, conflict surfacing.

## 10. Practice problems with solutions

**Problem 1.** Inferred preference confidence 0.6, threshold 0.8. Store?

Solution: No, or store as tentative with expiry and no consequential use until confirmed.

**Problem 2.** Two memories conflict on user address. Behaviour?

Solution: Surface conflict, prefer explicit and recent with provenance shown, ask when consequential.

**Problem 3.** Deletion request arrives. Scope?

Solution: Primary store, vector indexes, caches, backups per policy, and derived profiles; confirm completion.

## 11. Cheat sheet

- Types: working, episodic, semantic, procedural — different write/decay rules each.
- Every memory: source, timestamp, confidence, scope, expiry.
- Explicit > repeated inference; never infer sensitive traits.
- Visible, editable, deletable memory is the trust feature.
- Fresh user statement beats stored memory; update, don't argue.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Memory types, Write policy, Consolidation, Retrieval into context, Forgetting and deletion, Memory UX); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Packer et al., MemGPT: [https://arxiv.org/abs/2310.08560](https://arxiv.org/abs/2310.08560)
- Park et al., Generative Agents: [https://arxiv.org/abs/2304.03442](https://arxiv.org/abs/2304.03442)
- Anthropic, Effective Context Engineering for AI Agents: [https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
