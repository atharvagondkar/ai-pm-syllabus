---
title: A2A agent as an MCP tool: wrapping a remote agent for a host application
group: Latest — Dec 2026 update
order: 333
---
# A2A agent as an MCP tool: wrapping a remote agent for a host application

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

This reverse composition wraps a remote A2A agent as a single MCP tool, so existing MCP hosts can invoke a specialist agent through the tool interface they already support. A wrapper server exposes, for example, `research_supplier(name, depth)` as a tool; internally it creates an A2A task with the specialist, waits or polls, and returns artifacts as the tool result. The trade-off is adoption simplicity versus losing A2A's richer task lifecycle — streaming, input-required, cancellation, artifact versioning — inside a tool-call-shaped box.

## Intuition

Hosts already know how to call tools; far fewer know how to delegate tasks. Wrapping a specialist agent as a tool is a distribution hack: instant compatibility with every MCP host, at the cost of flattening a contractor relationship into a function call. For short, well-bounded specialist work that flattening is fine. For long, interactive, approval-heavy work, the seams split — timeouts, unanswerable questions, invisible progress — and native A2A earns its complexity.

## Diagram

```text
MCP host --> wrapper server: tool research_supplier(...)
                    |  internally creates A2A task, polls/waits
                    v
               remote A2A agent --> artifacts as tool result
  (simple adoption; lifecycle flattened into one call)
```

Primary source: MCP project, "The 2026-07-28 Specification", https://blog.modelcontextprotocol.io/posts/2026-07-28/ ; A2A Protocol Specification (latest released 1.0.0), https://a2a-protocol.org/dev/specification/

## How it works / Formal theory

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

## Worked example

Hypothetical: a legal-research specialist agent is wrapped as an MCP tool `research_clause(clause_text, jurisdiction)` for law-firm assistant hosts. Median task time is 90 seconds, inputs are complete upfront, output is one cited memo artifact — wrapper fits, adoption is immediate across hosts. A second skill, full contract negotiation support, runs for hours with multiple input-required approvals; wrapped as a tool it times out, loses questions, and frustrates users. The vendor keeps the wrapper for research, exposes negotiation natively via A2A with streaming and supervision UX, and prices research per invocation, negotiation per completed task (hypothetical). Task shape, not protocol loyalty, drew the line.

## Comparisons & trade-offs

| Aspect | A2A agent as MCP tool | Native A2A |
|---|---|---|
| Host compatibility | Any MCP host immediately | A2A-capable clients only |
| Lifecycle | Flattened; async via handle tools | Streaming, push, input-required, cancel |
| Duration fit | Seconds to a few minutes | Minutes to days |
| Supervision UX | Tool-call status only | Fleet/task supervision |
| Pricing | Per invocation, tool metering | Per task/artifact, SLA terms |
| Complexity | Wrapper to build/maintain | Client integration effort |

## Failure modes & traps

- **Timeout flattening:** long tasks killed by host tool deadlines.
- **Input-required dead end:** specialist questions with no channel back.
- **Progress invisibility:** users staring at a spinner for minutes, then abandoning.
- **Cancellation leak:** host cancels, remote task keeps running and billing.
- **Credential concentration:** wrapper holding broad specialist access for all host users.
- **Rebuilding A2A badly:** handle/check/result tool trios signalling wrong abstraction.

## Interview follow-ups

**Q1. When wrap an A2A agent as an MCP tool?** A: Short, fully-specified, single-artifact tasks where MCP host reach is the bottleneck.

**Q2. When does the wrapper break?** A: Long-running, interactive, approval-heavy work needing streaming, input-required, cancellation and supervision.

**Q3. Handle input-required through a tool?** A: Structured needs-input result plus follow-up call with task reference; if frequent, go native A2A.

**Q4. Pricing/distribution strategy?** A: Per-invocation via tool metering for reach; native A2A per-task with SLA for enterprise depth.

**Q5. Security of the wrapper?** A: Scoped specialist credentials, per-user skill authorisation, argument validation, untrusted-artifact handling, correlated audit IDs.

## Cheat sheet

- Wrapper = specialist agent behind one MCP tool; reach now, lifecycle flattened.
- Fits short, specified, single-artifact tasks; breaks on long/interactive work.
- Async handle tools are a signal to go native A2A.
- Propagate cancellation; design timeouts explicitly.
- Correlate tool-call and task IDs; scope wrapper credentials tightly.
