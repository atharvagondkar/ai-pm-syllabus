---
title: MAG (Memory Augmented Generation) & personal-memory retrieval products
group: Latest — Dec 2026 update
order: 358
---
# MAG (Memory Augmented Generation) & personal-memory retrieval products

## Definition

Memory-augmented generation (MAG) retrieves from a user's or agent's long-term memory — facts, preferences, past decisions, interaction history — rather than from a document corpus, and uses those memories to personalise generation. The product system around it decides what is remembered (explicit user statements, inferred preferences, episodic events), how memories are stored and retrieved (structured profile, vector store over episodes, graph of entities), and how users inspect, correct and delete them. It is retrieval where the corpus is a person, with all the consent and sensitivity that implies.

## Intuition

A good assistant remembers you take your coffee black, your daughter's name, and that last quarter's launch slipped because of legal review — and uses that context without being re-briefed. A creepy assistant remembers things you never told it, surfaces them at odd moments, and cannot be corrected. The line between the two is not memory capacity; it is consent, transparency, accuracy and control. Personal-memory products live or die on that line, because one unsettling recall can cost more trust than a hundred helpful ones earn.

## Diagram

```text
user history --> personal memory store (consented, editable)
query --> retrieve memories + documents --> personalised answer
```

## How it works / Formal theory

Memory pipeline: capture (extract candidate facts from interactions), consolidation (deduplicate, resolve contradictions, expire volatile facts), storage (structured fields for stable facts, embeddings for episodic recall, provenance and timestamps on everything), retrieval (relevance to current task, recency, confidence), and use (inject into context with clear separation from instructions). Write policy is the critical design: explicit user instructions to remember are safe; inferred sensitive attributes are not. Read policy matters too — memory relevant to one context (work) may be inappropriate in another (shared device, different app surface).

```
memory-hit usefulness = retrievals users rate helpful / total retrievals
correction rate       = memories edited/deleted by users / active memories
stale-memory errors   = actions on superseded facts / memory-using actions
precision of capture  = stored facts confirmed true / facts sampled
value = personalisation lift - (privacy risk + staleness errors + creepiness)
```

Contradiction handling deserves explicit design: "I live in Pune" then later "moved to Singapore" must supersede, not coexist, and the system should know which is current. Forgetting is a feature: decay for episodic detail, expiry for time-bound facts, and hard deletion that actually propagates to indexes and backups per policy. Evaluation combines task lift (does memory improve outcomes?) with trust metrics (corrections, deletions, privacy complaints, opt-out rate).

## Worked example

Hypothetical: a personal productivity assistant with memory. V1 remembers everything extractable, retrieves aggressively. Task completion improves 6 points, but correction rate is 11%, privacy complaints spike after the assistant mentions a health detail from months earlier in a work summary, and opt-outs reach 9%. V2: capture limited to explicit preferences, projects, people and decisions; sensitive categories excluded by policy; every memory visible in a "what I remember" page with edit/delete; retrieval scoped by context (work vs personal); volatile facts expire. Hypothetical result: task lift 5 points retained, correction rate 2.5%, opt-outs 1.8%, and memory-page visits correlate with higher retention — transparency converting suspicion into engagement.

## Comparisons & trade-offs

| Memory design | Personalisation | Privacy risk | Accuracy control | Fits |
|---|---|---|---|---|
| No memory, session only | None | Minimal | N/A | Sensitive, shared contexts |
| Structured profile fields | Medium, predictable | Low | User-editable | Preferences, facts |
| Vector episodic memory | High, fuzzy | Medium–high | Hard to audit | Conversational recall |
| Graph memory | High, relational | Medium | Provenance possible | People/projects |
| User-curated memory | Medium | Lowest | Full user control | Trust-first products |

## Failure modes & traps

- **Creepy recall:** surfacing sensitive or context-inappropriate memories unprompted.
- **Stale facts acted on:** old address, old job, old preference treated as current truth.
- **Inference creep:** storing inferred health, political or financial attributes users never stated.
- **Uncorrectable memory:** no inspection/edit/delete surface; errors become permanent personality.
- **Cross-context leakage:** personal memories appearing in work/shared surfaces or other users' sessions.

## Interview follow-ups

**Q: What should an assistant remember by default?** A: Explicit preferences, ongoing projects, people and decisions relevant to its job — with sensitive categories excluded and everything inspectable and deletable.

**Q: How do you handle contradictions?** A: Timestamped provenance, supersession rules, confidence decay, and asking the user when a high-impact fact conflicts.

**Q: How do you measure memory quality?** A: Hit usefulness, correction/deletion rates, stale-memory errors, capture precision from audits, plus opt-out and complaint rates as trust guardrails.

**Q: Structured profile versus vector memory?** A: Structured for stable facts users should control; vector episodic for fuzzy recall; most products need both with different policies.

**Q: How does deletion work technically?** A: Remove from store, indexes and caches, propagate to derived summaries, honour backup-expiry policy, and confirm to the user.

## Operating notes

Review memory behaviour with the same rigour as a privacy feature launch. Sample stored memories for sensitive-category leakage, audit retrieval for context-inappropriate surfacing, and track correction and deletion rates as first-class quality metrics. Test deletion end-to-end — store, index, summaries, backups — on a schedule, with evidence retained for compliance. Give users periodic, low-friction memory reviews rather than burying controls in settings; people who can see and prune memory trust the system more and correct it earlier. When expanding capture categories, stage the rollout and watch opt-outs as the guardrail metric.

## Cheat sheet

- MAG retrieves from personal long-term memory, not documents; consent is the product.
- Capture policy: explicit and job-relevant by default; sensitive inferences excluded.
- Provenance, timestamps, supersession and expiry on every memory.
- Inspect/edit/delete surface is mandatory, and builds trust.
- Metrics: hit usefulness, corrections, stale errors, opt-outs, complaints.
