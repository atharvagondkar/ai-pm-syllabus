---
title: Swarm & handoff patterns: peer agents, context transfer, loop prevention
group: Latest — Dec 2026 update
order: 339
---
# Swarm & handoff patterns: peer agents, context transfer, loop prevention

## Definition

Swarm and handoff patterns let peer agents transfer control of a conversation or task to one another. The active agent, upon recognising that another specialist should own the next phase, executes a handoff: control, conversation history (or a summary of it), and relevant state pass to the receiving agent, which continues until it hands off again or finishes. Unlike supervisor–worker, there is no permanent coordinator; ownership moves with the handoff.

## Intuition

Think of a relay race: whoever holds the baton is responsible, and the exchange zone is where races are lost. Handoffs are the exchange zone: context dropped there — the user's constraint mentioned three turns ago, the half-completed form — causes the receiving agent to re-ask, contradict, or undo. The pattern shines in conversational routing (triage → billing → technical) where phases are naturally sequential and one voice at a time is a feature. It struggles when work is parallel or needs global synthesis, because no participant holds the whole picture.

## Diagram

```text
agent A --handoff (context + state)--> agent B --> agent C
   ^                                                    |
   +---- loop guard: max hops, visited set, budget -----+
```

## How it works / Formal theory

Each agent is defined with instructions, tools and a list of peers it may hand off to, usually implemented as a transfer tool call. The handoff payload is a design decision: full history (faithful, expensive, may confuse the receiver with another agent's persona), filtered history, or a structured handoff contract — goal, facts established, constraints, actions already taken, open questions, user sentiment, and explicit "do not redo" items. Loop prevention requires mechanics, not hope: maximum handoffs per task, no immediate return to the previous agent without new information, visited-agent tracking, and escalation to a supervisor or human when the budget is exhausted.

```
P(success) approx P(correct initial agent)
           x product over handoffs P(clean context transfer)
           x P(final agent resolves)
handoff cost = transferred tokens re-read + user re-explanation risk
loop rate = tasks with >=1 repeated agent cycle / total tasks
```

User experience decisions: does the user see "transferring you to billing" (transparency, sets expectations) or a seamless single persona (smoother, but accountability blurs)? Metrics: handoffs per resolved task, resolution rate after handoff, repeat-question rate (a proxy for context loss), and loop rate. Guardrails and policy must be shared across all peers; a handoff must never become a way to escape a refusal or a spending limit the first agent enforced.

## Worked example

Hypothetical: a telecom support swarm — triage, billing, network, retention agents. Baseline single agent resolves 54% of chats. Swarm v1 with full-history handoffs: 61% resolution but 2.8 handoffs/chat, 11% loop rate, and users re-asked for account numbers in 19% of chats. V2 introduces structured handoff contracts (verified identity, issue summary, steps tried, promised credits) and a cap of 3 handoffs before human escalation: resolution 68%, handoffs/chat 1.6, loop rate 2%, repeat-question rate 4%. The model did not change; the exchange zone did. Cost per resolved chat also fell, because receivers stopped re-reading 8,000-token transcripts to find three facts.

## Comparisons & trade-offs

| Pattern | Control | Context handling | Accountability | Fits |
|---|---|---|---|---|
| Single agent | One agent | One window | Clear | Coherent tasks |
| Handoffs/swarm | Moves to active peer | Transferred per hop | Whoever holds it now | Sequential conversational phases |
| Supervisor–worker | Central coordinator | Workers isolated | Supervisor | Parallel subtasks |
| Agents-as-tools | Caller retains | Subtask-scoped | Caller | Bounded specialist queries |

## Failure modes & traps

- **Ping-pong loops:** billing sends to technical, technical sends back; user watches agents abdicate. Cap and escalate.
- **Context amnesia:** receiver re-asks verified identity or repeats a failed troubleshooting step.
- **Persona whiplash:** tone, promises and policy interpretation change at each hop.
- **Orphaned commitments:** agent A promised a credit; agent B never saw it and denies it.
- **Invisible ownership:** nobody — including your logs — can say who was responsible at the moment of failure.

## Interview follow-ups

**Q: Handoffs versus supervisor — how do you choose?** A: Sequential phases with one active voice favour handoffs; parallel subtasks needing synthesis favour a supervisor. Handoffs are simpler; supervisors isolate failure better.

**Q: What belongs in a handoff contract?** A: Goal, verified facts, constraints, actions taken and their outcomes, commitments made, open questions — structured, not a raw transcript dump.

**Q: How do you prevent loops?** A: Handoff budget, cycle detection, requiring new information before returning to a prior agent, and human escalation on exhaustion.

**Q: Should users see handoffs?** A: Usually yes in support contexts — it explains changed expertise and resets expectations; seamless personas suit branded assistants but blur accountability.

**Q: How do guardrails survive handoffs?** A: Policy, budgets and refusal state live in shared task state enforced by the harness, not in any single agent's prompt.

## Operating notes

Operate handoffs with the same care as call-centre transfers. Sample completed conversations and score the first receiver turn: did it use transferred facts, honour commitments, and avoid re-asking? That single turn predicts user satisfaction better than aggregate resolution. Maintain a handoff matrix showing transfer volumes between every pair of agents; unexpected high-volume pairs reveal unclear agent boundaries worth redesigning. When adding a new peer agent, require its handoff contract, loop behaviour and escalation path to be specified before launch, and simulate adversarial conversations that try to bounce between agents to escape policy or spending limits.

## Cheat sheet

- Handoff = control + context + state move to a peer; ownership moves too.
- Structured handoff contract beats full-history dumps on cost and clarity.
- Cap handoffs, detect cycles, escalate to human/supervisor.
- Metrics: handoffs/task, loop rate, repeat-question rate, post-handoff resolution.
- Commitments made by any agent must survive every hop.
