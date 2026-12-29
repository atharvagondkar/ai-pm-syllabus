---
title: 'MCP Tasks for PMs: long-lived background work, progress and cancellation UX, and pricing async agents'
group: Latest — Dec 2026 update
order: 495
---
# MCP Tasks for PMs: long-lived background work, progress and cancellation UX, and pricing async agents

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

MCP Tasks is the extension for long-lived background work: instead of a tool call blocking the agent turn for minutes, the server returns a task handle and the client polls tasks/get, supplies input via tasks/update, and can request tasks/cancel. Status precision matters for product promises: Tasks is a beta extension at project level (SEP-2663, heading toward core) and generally available inside Claude since 24 November 2026 — GA in one host is not GA everywhere. For PMs, Tasks is where agent work leaves the chat turn and becomes a managed job: progress that means something, input-required states, cancellation that actually stops spend, completion notification without nagging, and pricing for background compute. The product risk is selling async as a timeout fix while shipping fake progress, un-cancellable spend and duplicate jobs on retry.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29 and primary MCP/Claude sources; author claims are labelled unverified, roadmap items are not firm commitments, and beta/stable/GA status is stated per primitive. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

A synchronous tool call is a phone call: both parties wait. A task is a ticket: work proceeds, status is checkable, either side can add information, and cancelling the ticket should stop the work and the meter. Users judge tickets by three things — can I tell whether it is progressing, can I stop it and trust the meter stopped, and does the result land where I work without me babysitting. Every async surface that fails one of these teaches users to keep work synchronous and supervised, which caps the value of agents at chat-turn length. Pricing follows the same logic: background work consumes real compute while nobody watches, so estimates, caps and spend-to-date are trust features, not billing details.

## How it works / Formal framework

- **Decide async by duration, cost and attention.** Seconds and interactive stays synchronous; minutes, expensive, or leave-and-return work becomes a task. A fast synchronous estimate step before async execution gives users a decision point with price attached.
- **Progress semantics users can act on.** Stage, honest fraction where measurable, elapsed time and spend-to-date. Never a decorative percentage: progress exists so users can cancel, wait or intervene with information.
- **Input-required as a first-class state.** Mid-task questions surface via elicitation as an input-required state with a deadline; timeout pauses or fails cleanly with labelled partial results instead of hanging.
- **Cancellation that stops spend.** Cancel honoured at checkpoints, downstream reservations released, response distinguishes accepted from stopped, billing stops at the checkpoint. Test it; users will.
- **Pricing and caps for unwatched compute.** Per completed task or outcome, pre-flight estimate, per-user and per-tenant concurrency and spend caps, runaway kill switches, duplicate-launch protection via idempotency.

The quantitative spine is:

$$\text{cost per completed task}=\frac{\text{background compute}+\text{polling/push}+\text{retries}}{\text{tasks completed and accepted}}\qquad \text{cancel saving}=\text{spend avoided after checkpoint}$$

Async economics are decided by completion and cancellation behaviour, not by raw compute price. A surface where users cancel early with good progress information can be cheaper per accepted outcome than a synchronous one full of timeouts and retries.

## Diagram

```text
Synchronous estimate: scope, price, cap
        |
        v
Task handle returned, work runs in background
        |
        v
Progress: stage, elapsed, spend-to-date
        |
        v
Input-required or cancel at checkpoints
        |
        v
Result lands with notification, priced per outcome
```

## Worked example

Hypothetical worked example (illustrative numbers only). An analysis tool averaging 20 minutes moves from synchronous calls to Tasks. Before: 18% of calls hit host timeouts and half of those users retry, paying twice. After: a synchronous estimate ('about 20 minutes, about $1.10, cap $1.50') precedes launch; progress shows stage and spend; 9% of users cancel after stage-one results and cancellation stops spend within one checkpoint, saving roughly $0.70 per cancelled task; idempotency keys eliminate duplicate launches. Cost per completed task falls from $1.34 to $1.12 in the model, timeout failures disappear, and completion notifications go to a digest unless the user opted into instant. The PM decision recorded is not 'async is better' but the boundary: under two minutes stays synchronous because ticket overhead would exceed the wait.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Synchronous tool call | Simple, interactive, immediate answer | Timeouts, blocked turns, restart-from-zero retries | Seconds-scale, cheap, in-turn work |
| MCP Tasks (beta extension, GA in Claude) | Standard handle/progress/cancel/input semantics | Host support varies; beta wire format can change | Long, expensive, leave-and-return work in supporting hosts |
| Queue plus status tool (pre-Tasks pattern) | Maximum host compatibility today | Reinvents progress/cancel per server, inconsistent UX | When host support gaps block Tasks |
| Split estimate-plus-execute | Decision point with price before commitment | Two-step flow to design and explain | Expensive work where consent needs a number |

The honest roadmap sentence names status per host: beta extension at project level, GA in Claude, capability-checked elsewhere with a degraded path. Anything shorter misleads sales and support.

## Failure modes & traps

- Announcing Tasks as generally available because one host shipped it GA.
- Fake progress bars that stall near completion and teach users to distrust every status surface.
- Cancel buttons that hide the job while compute and billing continue.
- Retry paths that launch duplicate expensive tasks for want of an idempotency key.
- Completion notifications at instant cadence for every task, recreating the noise problem async was meant to solve.

## Interview follow-ups

**1. When do you keep work synchronous despite timeouts?**
When interaction is the product and duration is seconds-scale; fix the tool's latency or split it rather than ticketising a conversation.

**2. How do you price a task whose cost varies tenfold?**
Estimate range plus hard cap with consent, spend-to-date during the run, and per-outcome pricing where outcomes are verifiable; never open-ended metered surprise.

**3. What if the host does not support Tasks?**
Capability-check and degrade: queued job with status tool, or a clear refusal with alternatives. Never a silent twenty-minute block.

**4. How do partial results work on cancel or failure?**
Checkpointed stage outputs returned labelled partial with provenance; partial analysis presented as complete is a trust-ending bug.

**5. Which metrics prove async is working?**
Completion rate, cancel rate and time-to-stop, cost per completed task, input-required rate, duplicate launches at zero, notification opt-out rate.

## Mastery check

- Draw the task state table including input-required, cancel-accepted and stopped.
- Write estimate, cap and spend-to-date copy for one expensive tool.
- Specify the degraded path for hosts without Tasks support.
- Set pricing and caps that make runaway background work impossible.

## Sources

- Sydney Runkle, 2026-12-28, seed post: all-in on MCP for 2027, persistent agents, Tasks/Events/Skills/Elicitation/Apps, roadmap — https://lnkd.in/p/dFbmWssC (author claims labelled; 6B downloads unverified)
- MCP project, roadmap (updated 2026-11-16; current thinking, not firm commitments; next spec targeted 2027-03-30) — https://modelcontextprotocol.io/development/roadmap (primary source)
- Claude changelog: Skills GA 2026-12-18 (seed's 'beta' stale for Claude; Tasks/Elicitation GA in Claude 2026-11-24) — https://claude.com/changelog?product=claude-code (primary source)
- The Dave Stack, 2026-12-08, stateless core SEPs, Skills SEP-2640, Tasks SEP-2663, MRTR SEP-2322, server-served skills supply-chain warning — https://www.linkedin.com/posts/the-dave-stack_mcp-aiagents-softwareengineering-activity-7535976936787996673-Qb5h (author claims spec-checked in sweep; 'MCP 2.0' is author label, versions are date-named)
- Re-verify fast-changing spec, extension-status and host-support claims against primary documentation before building or teaching; treat reported numbers as author claims until replicated.
