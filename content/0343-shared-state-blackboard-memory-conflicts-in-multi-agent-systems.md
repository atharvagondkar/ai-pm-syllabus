---
title: Shared state, blackboard & memory conflicts in multi-agent systems
group: Latest — Dec 2026 update
order: 343
---
# Shared state, blackboard & memory conflicts in multi-agent systems

## Definition

Shared state in multi-agent systems is any memory more than one agent can read or write: a blackboard (a common workspace where agents post intermediate results), shared task state (goal, plan, status, commitments), or long-term memory (facts about users, projects and prior decisions). The design problem is consistency under concurrent, fallible writers: agents read stale values, overwrite each other's work, leak private context across boundaries, and poison shared memory with confident errors that every later agent inherits.

## Intuition

A shared whiteboard in a busy office is powerful and dangerous. Anyone can see the plan; anyone can also erase the deadline, write a wrong phone number that the whole team then uses, or read the salary notes left in the corner. Single-agent memory fails privately; shared memory fails *collectively and persistently*, because the error outlives the agent that made it and acquires authority by being "in the system". Treat shared state like a database product, not a scratchpad: schemas, permissions, versioning and provenance, scaled to the stakes.

## Diagram

```text
agent A --write--> +------------------+ <--write-- agent B
agent C --read---> | shared state /   |
                   | blackboard+memory|  conflicts: version, lock,
                   +------------------+  owner, merge policy
```

## How it works / Formal theory

Partition state by scope and sensitivity: private scratch (per agent, disposable), task state (shared within one job, structured), and long-term memory (cross-session, user-visible, correctable). Writes go through contracts: typed fields, not free-text blobs, wherever decisions depend on them. Concurrency control options range from last-write-wins (simple, lossy) through optimistic locking with version checks (reject stale writes) to single-writer-per-field ownership (the billing agent alone writes payment status). Every entry carries provenance: which agent wrote it, when, from what evidence, with what confidence; readers can then discount or verify low-provenance claims instead of treating all memory as fact.

```
stale-state error rate = actions taken on superseded values / total actions
conflict rate          = writes rejected or overwritten / total writes
leakage incidents      = cross-boundary reads of private data (target: 0)
memory precision       = stored facts confirmed correct / facts sampled
read-your-writes: an agent must see its own committed updates immediately
```

Permission-aware retrieval applies inside the agent system too: a worker handling one customer must not read another's memory, and a low-privilege agent must not write policy-level facts. Conflict resolution is a product decision, not just a technical one — when two agents disagree about the user's budget, the resolution (newest wins, highest-confidence wins, ask the user) should be explicit and logged. User-visible memory with correction and deletion controls converts a liability into trust: people accept systems they can inspect and fix.

## Worked example

Hypothetical: a multi-agent travel planner with flight, hotel and itinerary agents sharing task state. V1 uses a free-text blackboard. Failures: the hotel agent reads a stale budget after the flight agent raises spend, booking a hotel that busts the total; the itinerary agent copies a wrong check-in date the flight agent hallucinated into shared notes, and three downstream messages repeat it. Hypothetical stale-state errors: 7% of trips. V2 introduces typed fields with single-writer ownership (flight agent owns flight cost, a budget service owns the total), version-checked writes, provenance on every fact, and a user-visible trip summary. Stale-state errors fall to 1.2%, conflict rate is 0.8% of writes (mostly harmless retries), and support tickets about "the assistant forgot my budget" drop by half.

## Comparisons & trade-offs

| State model | Consistency | Flexibility | Privacy control | Fits |
|---|---|---|---|---|
| Pass messages only | High, explicit | Low | Strong | Supervisor–worker |
| Free-text blackboard | Low | High | Weak | Prototypes |
| Typed shared task state | Medium–high | Medium | Field-level | Production multi-agent |
| Shared long-term memory | Eventual, curated | Medium | Consent + ACLs needed | Personalisation |
| Single-writer per field | High | Medium | Strong | Money/status fields |

## Failure modes & traps

- **Memory poisoning:** one agent's hallucination becomes shared fact; later agents cite it as evidence, laundering the error.
- **Stale reads:** agent acts on a superseded price, status or constraint because reads are not version-aware.
- **Cross-tenant leakage:** retrieval over shared memory ignores customer boundaries — a privacy incident, not a bug.
- **Overwrite wars:** two agents alternately rewrite a field; final value depends on timing, not truth.
- **Unbounded growth:** everything is remembered forever; retrieval quality, cost and legal exposure all degrade.

## Interview follow-ups

**Q: What should be shared versus private?** A: Share task facts other agents need to act consistently — goal, constraints, commitments, status. Keep reasoning scratch private; it is noisy and leaks strategy and errors.

**Q: How do you resolve write conflicts?** A: Prefer single-writer ownership for critical fields, version checks elsewhere, and explicit resolution rules with logging; escalate genuine factual disagreements.

**Q: How do you stop memory poisoning?** A: Provenance and confidence on every entry, verification before high-stakes use, expiry for volatile facts, and correction propagation when a fact is retracted.

**Q: What metrics watch shared state health?** A: Stale-state error rate, conflict rate, leakage incidents, memory precision from sampled audits, and user correction rate.

**Q: Should users see agent memory?** A: For long-term personal memory, yes — inspect, correct, delete. It is both a trust feature and your best error-detection channel.

## Operating notes

Run shared state like a data platform: schema registry for typed fields, change logs for critical entries, and sampled audits comparing stored facts against source systems. Set retention and expiry per field class — a delivery address, a budget and a sentiment score age at very different rates. Alert on conflict-rate spikes and on writes from agents that rarely write, both of which signal bugs or compromise. Periodically test retraction: correct a poisoned fact and verify every derived summary and downstream agent picks up the correction within a stated window, because correction propagation is where memory systems quietly fail.

## Cheat sheet

- Partition: private scratch, typed task state, curated long-term memory.
- Provenance, confidence, version and expiry on shared entries.
- Single-writer ownership for money/status; version-checked writes elsewhere.
- Permission-aware reads inside the agent system, not just at the edge.
- Poisoning, staleness and leakage are the three named enemies.
