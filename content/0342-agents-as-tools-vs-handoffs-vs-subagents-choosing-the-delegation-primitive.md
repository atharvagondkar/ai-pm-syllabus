---
title: Agents-as-tools vs handoffs vs subagents: choosing the delegation primitive
group: Latest — Dec 2026 update
order: 342
---

# Agents-as-tools vs handoffs vs subagents: choosing the delegation primitive

Three delegation primitives cover most multi-agent designs. **Agents-as-tools:** a parent agent calls a specialist agent like a function — bounded input, returned output, parent retains control and conversation ownership. **Handoffs:** control transfers to a peer agent, which owns the interaction until it hands off again. **Subagents:** a parent spawns isolated workers (often in parallel) with fresh context, which return distilled results; the parent merges and remains accountable. They differ in control flow, context sharing, autonomy granted, and how failure surfaces.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Agents-as-tools vs handoffs vs subagents: choosing the delegation primitive flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Need delegation</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Tool / handoff</tspan><tspan x="240" dy="15">/ subagent</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Control +</tspan><tspan x="395" dy="15">context</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Accountability</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Choosing the delegation primitive: agents-as-tools keep control, handoffs transfer it, subagents isolate context. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Agents-as-tools is asking a colleague a question in the corridor: you keep the meeting, they answer and leave. A handoff is transferring the client to that colleague entirely — their meeting now. Subagents are sending three analysts to three archives simultaneously and reading their one-page summaries. Choosing wrongly creates familiar pain: a handoff where you needed a quick answer loses your place in the conversation; an agent-as-tool where the specialist needed a ten-turn dialogue with the user strangles it into single exchanges; subagents where context was deeply shared return summaries missing the one detail that mattered.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Agents-as-tools

Specialist invoked like a function; caller retains control, context and accountability. Best first step and for bounded expertise.

### Handoffs

Control transfers to a peer who owns the interaction. Suits expertise shifts in conversation; risks loops and context loss.

### Subagents

Isolated context workers returning condensed results to a lead. Suits parallel exploration and context protection.

### Context economics

Tools share caller context, handoffs transfer summarised state, subagents start clean. Token and contamination implications differ sharply.

### Accountability

Tool: caller. Handoff: receiver after transfer. Subagent: lead synthesises and owns. Name the owner in design reviews.

### Composition

Real systems mix primitives by task phase; the error is using one primitive for every delegation shape.

## 3. How it works, formally

Decide on four axes. **Task coupling:** tightly coupled, context-heavy work favours keeping one owner (tool calls or single agent); loosely coupled subtasks favour subagents. **Context size:** if the subtask needs a huge context the parent should not carry (searching 500 files), subagent isolation protects the parent's window. **Autonomy and duration:** long, open-ended, user-facing phases suit handoffs; bounded queries suit tools. **Audit and accountability:** tool calls and subagents keep a clear parent owner; handoffs move ownership and need explicit transfer records.

```
choose tool-call  if: bounded I/O, parent must retain control,
                      specialist needs no user dialogue
choose handoff    if: sequential phase change, specialist should
                      own user interaction, persona/tools differ
choose subagent   if: parallelisable, context-heavy exploration,
                      parent needs summary not transcript
overhead(tool) < overhead(subagent) < overhead(handoff) typically,
in context transferred and coordination risk
```

Primitives compose: a supervisor spawns subagents, one of which calls a pricing agent-as-tool, then hands the user to a billing agent for payment. Define result contracts for tools/subagents (schema, evidence, confidence, failure format) and handoff contracts for transfers (facts, commitments, open items). Budgets attach at each delegation: tokens, time, tool permissions — narrower than the parent's, always.

The quantitative core can be written compactly:

$$
\text{Primitive fit} = f(\text{control}, \text{context isolation}, \text{parallelism}, \text{accountability})
$$

Score delegation needs on the four factors before choosing. Bounded expertise with caller control points to tools; clean parallel exploration to subagents; conversational expertise transfer to handoffs.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Document the delegation decision rule where engineers will actually find it, with worked examples from your own system, and review architecture proposals against it. In traces, tag every delegation with its primitive type so cost, latency and failure can be sliced by primitive rather than guessed. Audit a sample of agent-as-tool calls for context starvation and a sample of handoffs for commitment loss; these two failure classes are invisible in aggregate success metrics. When a specialist's usage pattern changes — a lookup tool that now needs dialogue, a handoff target that mostly answers one question — migrate its primitive deliberately instead of letting the mismatch calcify.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: redesigning a monolithic support-and-sales agent that resolves 52% of sessions. Analysis shows three distinct needs. Product-compatibility questions are bounded lookups → pricing/compatibility agent-as-tool, parent keeps conversation. Deep troubleshooting needs 15-turn dialogue with device tools → handoff to a technical agent with a structured contract. "Compare plans for my 40-person company" needs parallel research across catalogues → three subagents return comparison tables for the parent to present. Hypothetical result after redesign: resolution 66%, average handoffs 0.4/session, subagent tasks on 12% of sessions costing USD 0.35 each but lifting enterprise conversion enough to pay for themselves. The monolith's problem was never intelligence; it was one control shape forced onto three kinds of work.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a research product first uses handoffs between search, analysis and writing agents; loops and context loss cap success at 68%. Redesign: lead agent with search subagents in parallel, analysis as a tool, writing retained by lead. Success rises to 84% at lower cost (teaching numbers). Primitive choice was the architecture bug.

## 5. Code and artefacts

```python
# Agents-as-tool: caller keeps control
summary = tools.call("legal_review_agent", doc=contract)

# Subagent: isolated context, condensed result
findings = await spawn_subagent("search", query, token_cap=8000)

# Handoff: control transfers with packet
return handoff(task, to="billing_specialist", packet=transfer(task))
```

Three primitives, three control semantics in code. Design reviews should label every delegation arrow with its primitive, context behaviour and accountable owner.

## 6. Options, comparisons and trade-offs

| Primitive | Control | Context | Parallelism | Accountability | Failure mode |
|---|---|---|---|---|---|
| Agent-as-tool | Parent retains | Scoped input/output | Possible | Parent | Specialist starved of context/dialogue |
| Handoff | Transfers to peer | Contract or history moves | No | Current owner | Loops, context loss |
| Subagent | Parent retains | Isolated, summary returns | Yes | Parent | Summary omits key detail |
| Single agent | One owner | One window | No | Clear | Context overflow, no specialisation |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Handoff for a lookup:** user loses conversational thread for a question a tool call would have answered invisibly.
- **Tool-call straitjacket:** specialist needing iterative clarification is forced into one-shot exchanges, guessing instead of asking.
- **Subagent summary loss:** parallel workers return confident summaries; the contradicting evidence stayed in their discarded context.
- **Unbounded delegation:** no budget or permission narrowing at any primitive, so cost and risk compound invisibly.
- **Primitive soup:** all three used everywhere with no decision rule, making traces unreadable and ownership unanswerable.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Require primitive justification in architecture reviews and baselines comparing alternatives. Default to agents-as-tools, add subagents for parallelism, reserve handoffs for genuine control transfer.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Success and cost by primitive | Fit evidence | Compare on same task classes |
| Context tokens per delegation | Economics | Subagent condensation quality |
| Loop rate on handoffs | Control risk | Hop budgets enforced |
| Result acceptance rate | Contract quality | By primitive and specialist |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify success and cost by primitive — fit evidence; enforce: compare on same task classes.
- Verify context tokens per delegation — economics; enforce: subagent condensation quality.
- Verify loop rate on handoffs — control risk; enforce: hop budgets enforced.
- Verify result acceptance rate — contract quality; enforce: by primitive and specialist.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Tool, handoff or subagent for a specialist?**

Model answer: Bounded expertise under caller control: tool. Parallel clean-context exploration: subagent. Conversational ownership transfer: handoff. Decide by control, context and accountability.

Follow-up to expect: Migration path? Start tool, evolve as evidence demands.

**Q2. Subagent results too verbose. Fix?**

Model answer: Result contracts with structure and token caps; condensation is the subagent's job, graded in evals.

Follow-up to expect: Metric? Lead context consumed per accepted finding.

### Rapid-fire follow-ups

**Q: Give your decision rule in one breath.** A: Bounded query, keep control: agent-as-tool. Phase change with user dialogue: handoff. Parallel context-heavy exploration: subagents. Otherwise, one agent.

**Q: How do you redesign a monolithic agent without losing reliability?** A: Mine failure traces to find distinct work shapes, extract one primitive at a time behind evals, keep the parent accountable, and compare against the monolith baseline per slice.

**Q: What goes in a subagent result contract?** A: Answer, evidence pointers, confidence, assumptions, and explicit gaps — so the parent can merge and challenge rather than trust.

**Q: Which primitive is hardest to audit?** A: Handoffs, because ownership moves; mitigate with transfer records and shared task state enforced by the harness.

**Q: Can a subagent hand off?** A: It can request escalation to its parent; letting subagents transfer user ownership breaks the parent's accountability model.

## 10. Practice problems with solutions

**Problem 1.** Parallel document search, lead synthesises. Primitive?

Solution: Subagents with isolated contexts and condensed findings.

**Problem 2.** Billing conversation needs specialist ownership. Primitive?

Solution: Handoff with transfer packet and loop guard.

**Problem 3.** Legal check inside drafting flow. Primitive?

Solution: Agent-as-tool; drafter retains control and accountability.

## 11. Cheat sheet

- Tool = ask and retain control; handoff = transfer ownership; subagent = parallel isolated worker, summary returns.
- Axes: coupling, context size, autonomy/duration, audit needs.
- Narrow budgets and permissions at every delegation.
- Result contracts for tools/subagents; handoff contracts for transfers.
- Compose deliberately; document the decision rule for the team.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Agents-as-tools, Handoffs, Subagents, Context economics, Accountability, Composition); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- Anthropic, Effective Context Engineering for AI Agents: [https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- OpenAI, Agents SDK documentation: [https://openai.github.io/openai-agents-python/](https://openai.github.io/openai-agents-python/)
