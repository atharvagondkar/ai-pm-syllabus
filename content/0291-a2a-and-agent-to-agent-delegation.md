---
title: A2A and agent-to-agent delegation
group: Latest — Dec 2026 update
order: 291
---

# A2A and agent-to-agent delegation

A2A, agent-to-agent communication, refers to protocols and patterns by which autonomous agents delegate tasks to other agents — often built by different teams or vendors — exchanging requests, status, and results. Where MCP connects an agent to tools and data, A2A connects an agent to another agent as a peer worker with its own capabilities, reasoning, and accountability boundary.

**Version check (December 2026).** A2A specification 1.0 is the stable baseline (released March 2026; protocol version sent as A2A-Version: 1.0, patch releases do not change compatibility). Agent Cards live at /.well-known/agent-card.json with supportedInterfaces replacing the single legacy url field. A2A joined the Linux Foundation's Agentic AI Foundation in 2026.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="A2A and agent-to-agent delegation flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Client agent</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Agent Card</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Remote agent</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Task +</tspan><tspan x="550" dy="15">artifacts</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: A2A lets opaque peer agents discover each other via Agent Cards and delegate work as tracked tasks. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Some work is better delegated as a task than invoked as a function. A tool call is deterministic and narrow: fetch this record, execute this refund. Delegation is open-ended: investigate this dispute, negotiate this schedule, research this market — the receiving agent plans its own steps. A2A standardises that handoff so products can compose specialist agents across organisational boundaries without sharing internals, the way APIs let services compose without sharing code.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Opaque agents

Counterparties expose skills and task interfaces, not prompts, tools or memory. Opacity protects IP and implementation freedom, but forces trust to come from identity, contracts and observed task outcomes.

### Agent Cards and discovery

A JSON card at a well-known URL advertises identity, skills, interfaces, capabilities and auth schemes; cards may be signed. Discovery via well-known URL, curated registries or direct configuration are distinct trust models.

### Tasks as the unit of work

Delegation creates a task with lifecycle states, messages, artifacts and possible input-required pauses — unlike a tool call, which is a function invocation inside one host's control.

### Streaming and push notifications

Long tasks report progress via streaming updates or webhooks. Product design must handle partial progress, cancellation and exactly what artifact constitutes completion.

### Bindings

JSON-RPC, gRPC and HTTP+JSON bindings carry the same operations. Binding choice is an interoperability and operations decision; semantics must not drift between them.

### Trust and accountability

Authentication schemes in the card, signed cards, audit of delegated tasks and clear liability when a remote agent errs. Cross-vendor delegation without an accountability chain is a support incident waiting to happen.

## 3. How it works, formally

A delegation interaction typically includes:

```
Discovery:   agent card / capability description - what it can do,
             inputs it accepts, auth requirements, pricing/SLA hints
Task:        goal, context, constraints, deadline, budget
Execution:   asynchronous; status updates, clarifying questions,
             intermediate artefacts streamed back
Result:      deliverable plus evidence, confidence, cost incurred
Accountability: identity, authorisation scope, audit trail across agents
```

PM decisions: when delegation beats tool use or a single agent with more tools; how much context to share (enough to succeed, not so much that privacy or competitive information leaks); how to verify results from an agent you do not control — acceptance tests, sampling, evidence requirements; and how failure propagates — timeouts, partial results, fallback to human or alternative agent. Cost control matters doubly: a delegated agent spends its own tokens and tool calls, so budgets, caps, and per-task pricing must be explicit in the contract.

Trust is the central design problem. The delegating product remains accountable to its user for outcomes produced by another party's agent, so identity, authorisation scoping, and audit records across the boundary are product requirements, especially in financial workflows.

The quantitative core can be written compactly:

$$
P(\text{delegated success}) = P(\text{discover}) \cdot P(\text{accept}) \cdot P(\text{complete} \mid \text{accept}) \cdot P(\text{artifact valid})
$$

Delegation multiplies failure points across organisational boundaries, so each factor needs its own metric and owner. A brilliant remote agent behind flaky discovery or ambiguous artifact validation still fails the user. Contract on the whole product of terms, including timeouts and cancellation semantics, not on demo quality.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Contract design deserves the same rigour as API design. Specify input schema, output schema, error taxonomy, and versioning for delegated tasks, so either side can evolve without breaking the other. Include a capability handshake: the receiving agent confirms it can perform the task class within the stated budget before work begins, rather than failing expensively halfway. These unglamorous details determine whether delegation survives contact with production traffic and organisational change.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a merchant-support agent receives a complex chargeback dispute. Instead of handling evidence assembly itself, it delegates to a specialist dispute agent operated by the payments platform: task includes transaction identifiers, dispute reason, deadline, and a budget cap; context is scoped to the case, excluding unrelated merchant data. The specialist agent gathers evidence from transaction systems, drafts the representment, and returns it with citations and a confidence assessment. The support agent verifies the draft against acceptance checks — amounts match records, evidence items present, no unsupported claims — then presents it for human approval before submission. Hypothetical pilot metrics: evidence assembly time down from 45 to 12 minutes per case, representment acceptance rate unchanged, cost per case predictable under the cap. Delegation worked because the subtask was bounded, verifiable, and owned by a specialist with better data access.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: discovery succeeds 99%, task acceptance 97%, completion 92%, artifact validity 96%. End-to-end: $0.99\times0.97\times0.92\times0.96 \approx 84.8\%$. Raising completion to 96% lifts the product to about 88.5%, while perfecting discovery gains under a point. The PM lesson: instrument each factor per partner agent and invest where the product of terms is actually leaking.

## 5. Code and artefacts

```json
{
  "name": "Payments Dispute Agent",
  "description": "Investigates card disputes and drafts evidence packs",
  "version": "2.3.0",
  "supportedInterfaces": [{
    "url": "https://agents.example.com/a2a",
    "protocolBinding": "JSONRPC",
    "protocolVersion": "1.0"
  }],
  "capabilities": {"streaming": true, "pushNotifications": true},
  "skills": [{"id": "dispute-evidence", "name": "Dispute evidence",
              "description": "Builds a chargeback evidence pack",
              "tags": ["payments", "disputes"]}]
}
```

The card is a product listing and a security artefact at once: skills marketing copy decides whether client agents route work to you, while interfaces and auth schemes decide whether they safely can. Version the card, sign it where supported, serve cache headers, and treat skill-description changes as releases that need evals.

## 6. Options, comparisons and trade-offs

| Pattern | Best for | Weakness |
| --- | --- | --- |
| Tool call (MCP/API) | Deterministic, narrow actions | No autonomous planning |
| Subagent (same system) | Parallel work, context isolation | Same trust boundary, shared fate |
| A2A delegation (cross-boundary) | Specialist capability, vendor composition | Trust, verification, cost opacity |
| Single agent, more tools | Simplicity, coherence | Context overload, capability ceiling |
| Human handoff | Judgement, accountability | Cost, latency, scale limits |

Trade-off: capability access versus control. Delegation buys specialisation and organisational leverage at the price of verification burden and accountability complexity. Delegate bounded, verifiable subtasks first; keep open-ended, irreversible, or trust-critical work inside your own boundary until verification proves reliable.

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Delegating unverifiable work:** results you cannot check become results you cannot stand behind.
- **Context over-sharing:** sensitive data sent to another party's agent beyond task need.
- **Budget blindness:** delegated agent spending without caps or cost reporting.
- **Accountability gaps:** user harmed, each side blames the other's agent.
- **Timeout and partial-result chaos** with no fallback path defined.
- **Identity spoofing:** accepting tasks or results from unauthenticated agents.
- **Delegation for its own sake** where a tool call or single agent is simpler and safer.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Decide which capabilities you expose as peer skills versus keep inside your host, what task-level SLA and pricing you offer, and how disputes over bad artifacts are resolved. For consuming A2A agents, build partner scorecards from the four success factors above and require sandbox tasks before production delegation.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Task completion rate by partner | Delegation reliability | Route share follows measured completion, not demos |
| Input-required rate and resolution time | Friction in delegation | High rates mean skill descriptions or inputs are underspecified |
| Artifact acceptance rate | Output validity | Rejects feed partner scorecards and contract terms |
| Cancellation and timeout rate | Lifecycle hygiene | Alert on orphaned tasks and missing terminal states |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify task completion rate by partner — delegation reliability; enforce: route share follows measured completion, not demos.
- Verify input-required rate and resolution time — friction in delegation; enforce: high rates mean skill descriptions or inputs are underspecified.
- Verify artifact acceptance rate — output validity; enforce: rejects feed partner scorecards and contract terms.
- Verify cancellation and timeout rate — lifecycle hygiene; enforce: alert on orphaned tasks and missing terminal states.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. MCP or A2A for integrating a partner's capability?**

Model answer: If the partner offers functions your host should orchestrate, MCP; if the partner runs an autonomous agent that owns a task end-to-end with its own state and judgment, A2A. The deciding question is who controls the loop and who is accountable for the outcome.

Follow-up to expect: Can you combine them? Yes: an A2A agent using MCP tools internally is the standard composition, lesson 332.

**Q2. How do you trust an opaque agent?**

Model answer: Identity and signed cards for who it is, scoped auth for what it may do, sandbox evals for how well it performs, task-level audit for what it did, and contractual remedies for when it fails. Opacity raises, not lowers, the evidence bar.

Follow-up to expect: What if it will not share traces? Then grade artifacts and outcomes, price the risk, and limit blast radius.

### Rapid-fire follow-ups

**Q: "MCP versus A2A — what is the difference?"**
Model answer: MCP connects agents to tools and data; A2A delegates tasks to peer agents with their own planning and accountability boundary.

**Q: "When would you delegate rather than build?"**
Model answer: bounded, verifiable subtasks where a specialist has better data or capability, with budget caps and acceptance checks defined.

**Q: "How do you trust another vendor's agent?"**
Model answer: identity and authorisation scoping, scoped context, evidence-bearing results, sampling verification, audit trails, and contractual accountability.

**Q: "What happens when the delegated agent fails mid-task?"**
Model answer: status and timeout contract, partial artefacts, fallback to alternative agent or human, and user communication that does not expose internal blame.

**Q: "How do you control cost across agents?"**
Model answer: per-task budgets in the delegation contract, cost reporting with results, and routing by task value.

## 10. Practice problems with solutions

**Problem 1.** A partner card lists streaming false but tasks take 20 minutes. Product implication?

Solution: You need polling or push design, progress UX and timeout policy; or require streaming in your partner bar.

**Problem 2.** Compute end-to-end success for factors 0.98, 0.95, 0.90, 0.99.

Solution: $0.98\times0.95\times0.90\times0.99\approx83.0\%$. Completion dominates the loss.

**Problem 3.** Why does the protocol version travel as Major.Minor only?

Solution: Patch releases must not break compatibility; clients send A2A-Version: 1.0 and servers reject unsupported major/minor explicitly.

## 11. Cheat sheet

- MCP: agent to tools/data. A2A: agent to peer agent as delegated worker.
- Delegation contract: goal, scoped context, constraints, deadline, budget.
- Verify results with acceptance checks; require evidence, not just answers.
- Identity, authorisation, audit across the boundary are product requirements.
- Delegate bounded, verifiable subtasks first; keep irreversible work in-house.
- Define timeout, partial-result, and fallback behaviour before launch.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Opaque agents, Agent Cards and discovery, Tasks as the unit of work, Streaming and push notifications, Bindings, Trust and accountability); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- A2A Protocol specification: [https://a2a-protocol.org/latest/specification/](https://a2a-protocol.org/latest/specification/)
- A2A, What's new in v1.0: [https://a2a-protocol.org/latest/whats-new-v1/](https://a2a-protocol.org/latest/whats-new-v1/)
- Google, Announcing the Agent2Agent Protocol: [https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)
