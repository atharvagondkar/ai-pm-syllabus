---
title: Swarm & handoff patterns: peer agents, context transfer, loop prevention
group: Latest — Dec 2026 update
order: 339
---

# Swarm & handoff patterns: peer agents, context transfer, loop prevention

Swarm and handoff patterns let peer agents transfer control of a conversation or task to one another. The active agent, upon recognising that another specialist should own the next phase, executes a handoff: control, conversation history (or a summary of it), and relevant state pass to the receiving agent, which continues until it hands off again or finishes. Unlike supervisor–worker, there is no permanent coordinator; ownership moves with the handoff.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Swarm &amp; handoff patterns: peer agents, context transfer, loop prevention flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Agent A</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Handoff</tspan><tspan x="240" dy="15">contract</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Agent B</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Loop guard</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Swarm handoffs transfer control between peers; contracts, context discipline and loop prevention keep them safe. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Think of a relay race: whoever holds the baton is responsible, and the exchange zone is where races are lost. Handoffs are the exchange zone: context dropped there — the user's constraint mentioned three turns ago, the half-completed form — causes the receiving agent to re-ask, contradict, or undo. The pattern shines in conversational routing (triage → billing → technical) where phases are naturally sequential and one voice at a time is a feature. It struggles when work is parallel or needs global synthesis, because no participant holds the whole picture.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Handoff triggers

Explicit conditions for transfer: intent change, expertise boundary, policy requirement. Model whim is not a trigger policy.

### Context transfer

Summarised state, decisions, constraints and open items — not full transcripts. Transfer quality measured by receiving-agent success.

### Loop prevention

Hop budgets, repeated-intent detection, progress checks and escalation to a supervisor or human.

### Accountability

One named owner per task at any time; handoff records show who held responsibility when.

### User experience

Users should not repeat themselves or watch agents bounce. Visible continuity with invisible transfers.

### When swarms win

Conversation-shaped, expertise-shifting work with tolerant latency. Structured tasks usually prefer supervisors or workflows.

## 3. How it works, formally

Each agent is defined with instructions, tools and a list of peers it may hand off to, usually implemented as a transfer tool call. The handoff payload is a design decision: full history (faithful, expensive, may confuse the receiver with another agent's persona), filtered history, or a structured handoff contract — goal, facts established, constraints, actions already taken, open questions, user sentiment, and explicit "do not redo" items. Loop prevention requires mechanics, not hope: maximum handoffs per task, no immediate return to the previous agent without new information, visited-agent tracking, and escalation to a supervisor or human when the budget is exhausted.

```
P(success) approx P(correct initial agent)
           x product over handoffs P(clean context transfer)
           x P(final agent resolves)
handoff cost = transferred tokens re-read + user re-explanation risk
loop rate = tasks with >=1 repeated agent cycle / total tasks
```

User experience decisions: does the user see "transferring you to billing" (transparency, sets expectations) or a seamless single persona (smoother, but accountability blurs)? Metrics: handoffs per resolved task, resolution rate after handoff, repeat-question rate (a proxy for context loss), and loop rate. Guardrails and policy must be shared across all peers; a handoff must never become a way to escape a refusal or a spending limit the first agent enforced.

The quantitative core can be written compactly:

$$
\text{Handoff cost} = \text{context tokens} + P(\text{context loss}) \times \text{rework} + P(\text{loop}) \times \text{budget burn}
$$

Every hop taxes context and risks loss or loops. Cap hops, compress transfer state and measure receiving success; if handoffs do not raise resolution, consolidate agents.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Operate handoffs with the same care as call-centre transfers. Sample completed conversations and score the first receiver turn: did it use transferred facts, honour commitments, and avoid re-asking? That single turn predicts user satisfaction better than aggregate resolution. Maintain a handoff matrix showing transfer volumes between every pair of agents; unexpected high-volume pairs reveal unclear agent boundaries worth redesigning. When adding a new peer agent, require its handoff contract, loop behaviour and escalation path to be specified before launch, and simulate adversarial conversations that try to bounce between agents to escape policy or spending limits.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a telecom support swarm — triage, billing, network, retention agents. Baseline single agent resolves 54% of chats. Swarm v1 with full-history handoffs: 61% resolution but 2.8 handoffs/chat, 11% loop rate, and users re-asked for account numbers in 19% of chats. V2 introduces structured handoff contracts (verified identity, issue summary, steps tried, promised credits) and a cap of 3 handoffs before human escalation: resolution 68%, handoffs/chat 1.6, loop rate 2%, repeat-question rate 4%. The model did not change; the exchange zone did. Cost per resolved chat also fell, because receivers stopped re-reading 8,000-token transcripts to find three facts.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: support swarm averages 3.4 handoffs per ticket with 18% loop or repeat-information rate. Tightening triggers, structured transfer summaries and a 4-hop budget cuts handoffs to 1.8 and repeats to 6%, lifting resolution (teaching numbers). The fix was contract discipline, not more specialised agents.

## 5. Code and artefacts

```python
def handoff(task, from_agent, to_agent, reason):
    if task.hops >= task.hop_budget:
        return escalate(task, "hop budget exhausted")
    packet = TransferPacket(summary=summarise(task),
                            decisions=task.decisions,
                            constraints=task.constraints,
                            open_items=task.open_items, reason=reason)
    audit.record(task.id, from_agent, to_agent, reason)
    return to_agent.accept(task, packet)
```

Transfer packets with decisions and constraints, hop budgets and audit records. Receiving agents confirm acceptance; unaccepted handoffs return with reason instead of vanishing.

## 6. Options, comparisons and trade-offs

| Pattern | Control | Context handling | Accountability | Fits |
|---|---|---|---|---|
| Single agent | One agent | One window | Clear | Coherent tasks |
| Handoffs/swarm | Moves to active peer | Transferred per hop | Whoever holds it now | Sequential conversational phases |
| Supervisor–worker | Central coordinator | Workers isolated | Supervisor | Parallel subtasks |
| Agents-as-tools | Caller retains | Subtask-scoped | Caller | Bounded specialist queries |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Ping-pong loops:** billing sends to technical, technical sends back; user watches agents abdicate. Cap and escalate.
- **Context amnesia:** receiver re-asks verified identity or repeats a failed troubleshooting step.
- **Persona whiplash:** tone, promises and policy interpretation change at each hop.
- **Orphaned commitments:** agent A promised a credit; agent B never saw it and denies it.
- **Invisible ownership:** nobody — including your logs — can say who was responsible at the moment of failure.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Approve swarm designs only with handoff contracts, loop guards and resolution metrics versus a single-agent or supervisor baseline. Monitor repeat-information complaints as a handoff quality signal.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Handoffs per resolved task | Coordination tax | Rising hops without resolution gains is failure |
| Loop and repeat-information rate | Contract quality | User-visible; gate expansion |
| Receiving-agent success after handoff | Transfer fidelity | By agent pair |
| Resolution rate vs baseline | Whether swarm pays | Single-agent comparison required |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify handoffs per resolved task — coordination tax; enforce: rising hops without resolution gains is failure.
- Verify loop and repeat-information rate — contract quality; enforce: user-visible; gate expansion.
- Verify receiving-agent success after handoff — transfer fidelity; enforce: by agent pair.
- Verify resolution rate vs baseline — whether swarm pays; enforce: single-agent comparison required.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. How do you prevent swarm loops?**

Model answer: Hop budgets, intent-repeat detection, progress requirements per hop, accountable owner and escalation — enforced by harness, not prompts.

Follow-up to expect: Detection signal? Same intent cycling between agents without state change.

**Q2. What belongs in a transfer packet?**

Model answer: Goal, summary, decisions, constraints, evidence links, open items and handoff reason. Not raw transcript bulk.

Follow-up to expect: Size discipline? Token cap with structured fields; measure receiving success.

### Rapid-fire follow-ups

**Q: Handoffs versus supervisor — how do you choose?** A: Sequential phases with one active voice favour handoffs; parallel subtasks needing synthesis favour a supervisor. Handoffs are simpler; supervisors isolate failure better.

**Q: What belongs in a handoff contract?** A: Goal, verified facts, constraints, actions taken and their outcomes, commitments made, open questions — structured, not a raw transcript dump.

**Q: How do you prevent loops?** A: Handoff budget, cycle detection, requiring new information before returning to a prior agent, and human escalation on exhaustion.

**Q: Should users see handoffs?** A: Usually yes in support contexts — it explains changed expertise and resets expectations; seamless personas suit branded assistants but blur accountability.

**Q: How do guardrails survive handoffs?** A: Policy, budgets and refusal state live in shared task state enforced by the harness, not in any single agent's prompt.

## 10. Practice problems with solutions

**Problem 1.** Agents bounce a ticket 7 times. Immediate controls?

Solution: Hop budget enforcement, supervisor escalation, trigger review for that intent pair.

**Problem 2.** User repeats information after handoff. Root cause?

Solution: Transfer packet missing user-provided facts or receiving agent ignoring it; audit packets.

**Problem 3.** Swarm resolution equals single agent at 3x cost. Decision?

Solution: Consolidate; keep specialisation as tools or supervisor workers.

## 11. Cheat sheet

- Handoff = control + context + state move to a peer; ownership moves too.
- Structured handoff contract beats full-history dumps on cost and clarity.
- Cap handoffs, detect cycles, escalate to human/supervisor.
- Metrics: handoffs/task, loop rate, repeat-question rate, post-handoff resolution.
- Commitments made by any agent must survive every hop.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Handoff triggers, Context transfer, Loop prevention, Accountability, User experience, When swarms win); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- OpenAI, Agents SDK handoffs documentation: [https://openai.github.io/openai-agents-python/handoffs/](https://openai.github.io/openai-agents-python/handoffs/)
- Wu et al., AutoGen: [https://arxiv.org/abs/2308.08155](https://arxiv.org/abs/2308.08155)
