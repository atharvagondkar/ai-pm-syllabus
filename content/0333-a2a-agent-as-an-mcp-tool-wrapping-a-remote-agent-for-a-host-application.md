---
title: A2A agent as an MCP tool: wrapping a remote agent for a host application
group: Latest — Dec 2026 update
order: 333
---

# A2A agent as an MCP tool: wrapping a remote agent for a host application

This reverse composition wraps a remote A2A agent as a single MCP tool, so existing MCP hosts can invoke a specialist agent through the tool interface they already support. A wrapper server exposes, for example, `research_supplier(name, depth)` as a tool; internally it creates an A2A task with the specialist, waits or polls, and returns artifacts as the tool result. The trade-off is adoption simplicity versus losing A2A's richer task lifecycle — streaming, input-required, cancellation, artifact versioning — inside a tool-call-shaped box.

**Version check (December 2026).** Composes MCP 2026-07-28 on the host side with A2A 1.0 to the remote agent; long tasks need MRTR or async handling because tool calls expect bounded responses.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="A2A agent as an MCP tool: wrapping a remote agent for a host application flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Host model</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">MCP tool</tspan><tspan x="240" dy="15">wrapper</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Remote A2A</tspan><tspan x="395" dy="15">agent</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Result to host</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Wrapping a remote A2A agent as an MCP tool lets a host delegate outcomes through a familiar tool interface. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Hosts already know how to call tools; far fewer know how to delegate tasks. Wrapping a specialist agent as a tool is a distribution hack: instant compatibility with every MCP host, at the cost of flattening a contractor relationship into a function call. For short, well-bounded specialist work that flattening is fine. For long, interactive, approval-heavy work, the seams split — timeouts, unanswerable questions, invisible progress — and native A2A earns its complexity.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Wrapper design

Tool schema mirrors the remote skill: inputs, expected artifact, timeout and cost hints. Description must signal delegation, latency and autonomy to the host model.

### Sync versus async

Short tasks return inline; long tasks need polling, callbacks or MRTR-style round trips so the host does not block or time out silently.

### Identity and consent

Host consent for delegation, scoped credentials to the remote agent and data-sharing disclosure: wrapping must not hide that data leaves the host.

### Error and artifact mapping

Remote task states map to tool results with structured errors; artifacts validated before entering host context.

### Cost and budget pass-through

Remote agent pricing and token or task budgets visible to host policy; runaway delegation capped.

### When wrapping misleads

Pretending an autonomous peer is a deterministic function invites misuse: unclear accountability, hidden latency, surprising side effects. Label delegation honestly.

## 3. How it works, formally

Wrapper mechanics: an MCP server declares one or more tools whose schemas map to the specialist's skills; on invocation it authenticates to the A2A agent, creates a task, then bridges lifecycle to tool semantics — blocking with progress notifications where the host supports them, polling task state, and returning final artifacts as tool content. Input-required states are the hard case: the wrapper can return a structured "needs input" result and accept a follow-up tool call carrying the answer plus task reference, approximating a conversation the tool interface was not designed for. Cancellation maps imperfectly: host cancelling a tool call should propagate to A2A task cancellation, best-effort. Timeouts must be designed: tool-call deadlines in hosts are often far shorter than agent task durations, so wrappers need async patterns — return a task handle immediately, provide `check_task` and `get_result` tools — effectively rebuilding A2A lifecycle inside MCP, which signals the wrapper has outgrown itself.

PM considerations:

```
wrapper wins when: task duration < host timeout, inputs fully specified upfront,
                   single artifact out, host ecosystem reach is the bottleneck
native A2A wins when: long-running, interactive, approval/input loops,
                      streaming supervision, complex artifacts, SLA/billing per task
```

Pricing per invocation fits tool metering naturally. Security: the wrapper holds credentials to the specialist; scopes must limit which host users can invoke which skills, arguments must be validated before delegation, and returned artifacts treated as untrusted content by the host. Observability: correlate MCP tool-call IDs with A2A task IDs so support can trace across the seam.

Strategy view: wrapping is a land-and-expand motion. Ship the MCP tool for immediate distribution into host ecosystems, instrument where it strains — timeout rates, input-required frequency, task duration distribution — and use that evidence to justify native A2A integration for enterprise clients whose workflows need lifecycle richness. Conversely, a specialist whose tasks are inherently short and self-contained may never need native A2A exposure; the wrapper is the product. The mistake is choosing by protocol fashion rather than task shape: duration, interactivity, artifact complexity and supervision needs decide.

The quantitative core can be written compactly:

$$
\text{Wrapper honesty} = \text{disclosed autonomy} + \text{latency and cost signals} + \text{accountable owner}
$$

The wrapper is a UX and trust decision: host models and users must understand they are delegating to an opaque agent, with its latency, cost and failure modes, not calling a local function.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a legal-research specialist agent is wrapped as an MCP tool `research_clause(clause_text, jurisdiction)` for law-firm assistant hosts. Median task time is 90 seconds, inputs are complete upfront, output is one cited memo artifact — wrapper fits, adoption is immediate across hosts. A second skill, full contract negotiation support, runs for hours with multiple input-required approvals; wrapped as a tool it times out, loses questions, and frustrates users. The vendor keeps the wrapper for research, exposes negotiation natively via A2A with streaming and supervision UX, and prices research per invocation, negotiation per completed task (hypothetical). Task shape, not protocol loyalty, drew the line.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a research agent wrapped as a tool with no latency signal causes host timeouts on 22% of calls and duplicate delegations. Adding async task handles, progress via MRTR round trips and cost hints cuts timeouts below 2% and duplicate spend to near zero (teaching numbers). Wrapper semantics, not remote quality, were the product bug.

## 5. Code and artefacts

```json
{
  "name": "delegate_dispute_investigation",
  "description": "Delegate a full dispute investigation to the remote\n    Payments Agent (A2A). Long-running: returns a task handle;\n    poll get_delegation_result. Costs apply per completed task.",
  "inputSchema": {"type": "object",
    "properties": {"dispute_id": {"type": "string"}},
    "required": ["dispute_id"]}
}
```

Description carries delegation, latency and cost signals for the host model; schema stays minimal. Pair with a result-polling tool and structured error mapping. Consent UX in the host must disclose the external agent and data shared.

## 6. Options, comparisons and trade-offs

| Aspect | A2A agent as MCP tool | Native A2A |
|---|---|---|
| Host compatibility | Any MCP host immediately | A2A-capable clients only |
| Lifecycle | Flattened; async via handle tools | Streaming, push, input-required, cancel |
| Duration fit | Seconds to a few minutes | Minutes to days |
| Supervision UX | Tool-call status only | Fleet/task supervision |
| Pricing | Per invocation, tool metering | Per task/artifact, SLA terms |
| Complexity | Wrapper to build/maintain | Client integration effort |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Timeout flattening:** long tasks killed by host tool deadlines.
- **Input-required dead end:** specialist questions with no channel back.
- **Progress invisibility:** users staring at a spinner for minutes, then abandoning.
- **Cancellation leak:** host cancels, remote task keeps running and billing.
- **Credential concentration:** wrapper holding broad specialist access for all host users.
- **Rebuilding A2A badly:** handle/check/result tool trios signalling wrong abstraction.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Approve wrappers only with honest labelling, async semantics, budget caps and partner scorecards. Decide which remote agents may be wrapped for which user tiers, and monitor delegation cost per successful task.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Delegation completion via wrapper | Wrapper reliability | Timeout and duplicate rates beside it |
| Cost per completed delegation | Economics | Caps enforced host-side |
| Artifact acceptance by host | Output validity | Validation before context entry |
| Consent denial rate | Trust UX | Denials signal disclosure or value gaps |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify delegation completion via wrapper — wrapper reliability; enforce: timeout and duplicate rates beside it.
- Verify cost per completed delegation — economics; enforce: caps enforced host-side.
- Verify artifact acceptance by host — output validity; enforce: validation before context entry.
- Verify consent denial rate — trust ux; enforce: denials signal disclosure or value gaps.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. When is wrapping an agent as a tool wrong?**

Model answer: When accountability, latency or side effects need task-level visibility the tool shape hides, or when users must interact mid-task. Then expose A2A delegation natively in product UX.

Follow-up to expect: Acceptable when? Bounded tasks, honest labelling, async handling, capped cost.

**Q2. How do you prevent duplicate delegations on retry?**

Model answer: Idempotency keys propagated to the remote task creation, task-handle persistence host-side and status checks before re-delegating.

Follow-up to expect: Evidence? Duplicate rate metric and kill-and-retry tests.

### Rapid-fire follow-ups

**Q1. When wrap an A2A agent as an MCP tool?** A: Short, fully-specified, single-artifact tasks where MCP host reach is the bottleneck.

**Q2. When does the wrapper break?** A: Long-running, interactive, approval-heavy work needing streaming, input-required, cancellation and supervision.

**Q3. Handle input-required through a tool?** A: Structured needs-input result plus follow-up call with task reference; if frequent, go native A2A.

**Q4. Pricing/distribution strategy?** A: Per-invocation via tool metering for reach; native A2A per-task with SLA for enterprise depth.

**Q5. Security of the wrapper?** A: Scoped specialist credentials, per-user skill authorisation, argument validation, untrusted-artifact handling, correlated audit IDs.

## 10. Practice problems with solutions

**Problem 1.** Tool call blocks 10 minutes. Redesign?

Solution: Async handle plus polling or MRTR progress; timeouts with partial status.

**Problem 2.** Host model calls delegation tool for trivial lookups. Fix?

Solution: Description guidance, routing policy, cost signals, cheaper local tools for trivial work.

**Problem 3.** Remote artifact contains injected instructions. Handling?

Solution: Validate and treat as untrusted data before host context; policy layer unchanged.

## 11. Cheat sheet

- Wrapper = specialist agent behind one MCP tool; reach now, lifecycle flattened.
- Fits short, specified, single-artifact tasks; breaks on long/interactive work.
- Async handle tools are a signal to go native A2A.
- Propagate cancellation; design timeouts explicitly.
- Correlate tool-call and task IDs; scope wrapper credentials tightly.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Wrapper design, Sync versus async, Identity and consent, Error and artifact mapping, Cost and budget pass-through, When wrapping misleads); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Model Context Protocol specification 2026-07-28: [https://modelcontextprotocol.io/specification/2026-07-28/](https://modelcontextprotocol.io/specification/2026-07-28/)
- A2A Protocol specification: [https://a2a-protocol.org/latest/specification/](https://a2a-protocol.org/latest/specification/)
- A2A, A2A and MCP: [https://a2a-protocol.org/latest/topics/a2a-and-mcp/](https://a2a-protocol.org/latest/topics/a2a-and-mcp/)
