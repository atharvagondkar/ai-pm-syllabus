---
title: 'Sub-agent mode selection as a product decision: plain, isolated, background, adversarial and team modes across coding-agent vendors'
group: Latest — Dec 2026 update
order: 515
---
# Sub-agent mode selection as a product decision: plain, isolated, background, adversarial and team modes across coding-agent vendors

> Sub-agent modes · AI PM

## Definition

Sub-agent mode selection is the product decision of matching an execution topology — plain single agent, isolated background subagent, adversarial challenge rounds, parallel team or swarm, gated long-horizon team, worktree-isolated parallel chats, scheduled background tasks — to the shape of the problem, priced by cost per accepted diff rather than by agent count. The mode is not a power setting. Each mode trades isolation (context, filesystem, credentials), coordination (none, lead-mediated, shared task list, peer board), synchrony (foreground, background, scheduled), token cost, latency, failure surface and the human oversight point against each other, and the same name hides different semantics at different vendors.

> Evidence note: seed post by Sumeet Pannu, 2026-12-28, on sub-agent modes across Google Antigravity, Claude Code and OpenAI Codex. Every vendor claim below was checked against primary documentation crawled 2026-12-29. Honesty labels: /boost, /swarm and /teamwork are real first-party Antigravity commands per primary Google docs, with a plan discrepancy — the current docs table says /swarm on all plans and /boost plus /teamwork on paid plans, while older posts say /swarm preview on Google AI Pro/Ultra; date-stamp either claim, neither is timeless. Compose is not a command: no /compose appears in Antigravity's docs index; it is author framing for composing your own orchestration, and Antigravity also allows composition, so turnkey-versus-compose is a spectrum, not a binary. Claude Code Agent Teams are experimental and disabled by default, with no worktree isolation for teammates. Codex worktrees start in detached HEAD, not on a clean branch, and Codex Automations / review queue are now documented as Scheduled tasks with a Scheduled inbox. Max reasoning plus a separate reviewer is a blind-spot rationale, not a guarantee. Hypothetical numbers below are labelled.

## Intuition

Customers ask "which mode is best?" the way they once asked "which model is best?", and the honest answer has the same shape: best for which problem shape, at what price, proven how? A plain isolated subagent is the standard primitive everywhere — fresh context, scoped tools, summary return — because context pollution is real and delegation with a clean window is cheap. Everything beyond it buys something specific. Adversarial rounds buy depth on one hard, tightly coupled problem. A swarm or team buys breadth when work divides cleanly across files or hypotheses. A gated team buys duration: multi-milestone work with acceptance criteria and review gates. Worktrees buy filesystem isolation for parallel edits. Scheduled tasks buy recurrence. None of them buys correctness by itself, and each adds a coordination tax that can exceed the parallelism gain. The product skill is the crosswalk plus the pricing plus the proof, because mode names will be renamed again — Codex already renamed Automations to Scheduled tasks — while problem shapes stay put.

## How it works / Formal framework

- **Read the crosswalk by dimension, not by brand.** Plain subagent: parent delegates, child reports a summary, parent checks it; seconds to minutes; optional isolated workspace. Antigravity /boost: an orchestrator pipeline — implement, then improvement workers try to break the prior attempt, fix flaws, re-run tests, orchestrator spot-checks every requirement; Google frames it as hard rather than broad (race conditions, deadlocks, algorithms); sequential-iterative, not a parallel split. Antigravity /swarm: coordinator, named workers on non-colliding slices, and a verifier (roughly one per two to four workers) on one shared message board; workers do not message privately, idle members sleep at zero tokens, the verifier can be pinned to a different model. Antigravity /teamwork: scoping interview first ("specify what, not how"), a reviewable prompt artifact you approve, then autonomous execution in a dedicated project directory with exclusive file ownership and Critic, Challenger, Auditor and Success Auditor gates per milestone; hours to days. Claude Code Agent Teams: a lead plus independent teammate sessions that message each other directly and self-claim from a shared task list — experimental, off by default, token-heavy, and with no worktree isolation, so partition files manually. Codex: subagent fan-out collected by the main agent, plus separate worktree chats in detached HEAD, plus Scheduled tasks landing in a Scheduled inbox for human review — isolation and review as the design centre rather than peer messaging.
- **Match topology to problem shape.** Depth (one hard problem): challenge rounds, or max effort plus a fresh-context reviewer; vendors themselves reserve max reasoning for hard problems worked without you. Breadth (divisible work, competing hypotheses): swarm, teams or review fan-out with a dedicated verifier. Duration (multi-milestone): gated team with artifacts and acceptance criteria. Isolation (parallel edits on one repo): worktrees or exclusive ownership first, agents second. Recurrence (daily triage, CI summaries): scheduled tasks into a review inbox. Triggering differs too and belongs in the table: Antigravity delegates automatically or by mention, Claude Code backgrounds subagents by default, local Codex generally waits for an explicit request or standing instruction except at its highest intelligence level.
- **Price cost per accepted diff.** Each independent context window multiplies tokens; coordination messages, verifier passes, conflict rework and reviewer minutes are part of the mode's price. Quote three numbers per mode: expected wall-clock, token and plan cost multiplier versus one strong agent, and reviewer minutes per accepted diff. Plan tiers are pricing: /boost and /teamwork are paid-plan per current docs, /swarm carries the plan discrepancy above, Agent Teams cost significantly more tokens than a single session per Anthropic's own docs. Date-stamp every tier claim in customer material.
- **Know when the expensive mode loses.** Sequential, same-file, dependency-heavy work is better in one session — vendors say so themselves. Parallel writers without filesystem isolation create merge and overwrite risk. Summary-returning subagents lose detail, a telephone game the parent must spot-check against. Teammates from the same model share correlated errors, so a separate reviewer removes anchoring on the author's reasoning but is a blind-spot rationale, not a guarantee; pair it with tests and evidence, as every vendor does. And parallel output saturates human review: approval capacity, not code production, becomes the constraint, so small diffs and automated checks beat more agents.
- **Prove it on the customer's shape.** Same task slice, one strong agent versus the recommended mode mix, scored on accepted-diff rate, tests passing without weakening, merge and conflict rate, orphaned or duplicate task rate, wall-clock, total token cost and reviewer minutes. Pre-register the bar the expensive mode must clear and publish the result either way.

$$ \text{cost per accepted diff} = \frac{\text{tokens} + \text{coordination} + \text{verifier} + \text{rework} + \text{reviewer minutes} \times \text{loaded rate}}{\text{accepted diffs}} \qquad \text{compare modes on this, never on tokens per run} $$

## Diagram

```text
Problem shape?
  |-- depth: one hard, coupled problem --> /boost-style challenge rounds
  |                                        or max effort + fresh reviewer
  |-- breadth: divisible files/hypotheses -> /swarm, Agent Teams, fan-out
  |                                        + dedicated verifier
  |-- duration: multi-milestone ----------> /teamwork-style gated team
  |                                        interview -> plan -> gates
  |-- isolation: parallel edits, one repo -> worktrees (detached HEAD)
  |                                        or exclusive file ownership
  |-- recurrence: daily/weekly checks ----> Scheduled tasks -> Scheduled inbox
  |-- focused side task ------------------> plain isolated subagent
  |
  v
Price: cost per accepted diff (tokens + coordination + verifier
       + rework + reviewer minutes) vs one-strong-agent baseline
Prove: same slice, both modes, pre-registered bar, publish either way
```

## Worked example

Hypothetical worked example (illustrative numbers only): a customer refactor touches 120 files. Hypothetical baseline, one strong agent: 9 hours wall-clock, 1.0x token cost, 14 accepted diffs, 95 reviewer minutes. Hypothetical swarm-style split, four workers plus a verifier on partitioned files: 3.5 hours, 3.8x token cost, 15 accepted diffs, 130 reviewer minutes, 2 merge conflicts. Wall-clock falls by roughly three-fifths (hypothetical) while cost per accepted diff rises; the expensive mode earns its cost only if deadline value exceeds the extra tokens plus 35 reviewer minutes. The transferable part is the accounting — accepted diffs and reviewer minutes in the denominator, coordination and rework in the numerator — not the invented figures. The vendor facts framing the example are primary-documented: /boost, /swarm and /teamwork real with the /swarm plan discrepancy, compose is not a command, Agent Teams experimental with no worktree isolation, Codex detached HEAD worktrees and Scheduled tasks with a Scheduled inbox, separate reviewer as blind-spot rationale, not a guarantee.

## Failure modes

- Selling mode names instead of semantics, so a customer discovers mid-refactor that their team mode has no worktree isolation or that a worktree is detached HEAD rather than a clean branch.
- Presenting a preview or paid tier as generally available, or quoting the older /swarm Pro/Ultra preview claim against current docs without a date — the plan discrepancy becomes a trust incident.
- Promising that max reasoning plus a separate reviewer eliminates blind spots; same-model reviewers share correlated errors, and the first escaped bug refutes the brochure.
- Pricing per token or per run while ignoring verifier passes, coordination messages, conflict rework and reviewer minutes, then losing the renewal when finance does the real maths.
- Recommending parallel team mode for tightly coupled same-file work, saturating the review queue until approvals rubber-stamp and quality falls below the single-agent baseline.
- Treating compose as a vendor feature to roadmap against; it is framing, and all three vendors allow composing custom agents, so the competitive axis is defaults and guardrails, not existence.

## Comparisons

Versus delegation-primitive choice (agents-as-tools vs handoffs vs subagents): that topic picks how control passes; this one picks the execution topology, isolation and oversight point once delegation exists. Versus critic/reviewer patterns: that topic prices quality gains from debate; here the reviewer is one row in a mode table, with the blind-spot rationale, not a guarantee, label attached. Versus approval fatigue: that topic places human controls; here the review queue appears as the capacity constraint that caps how much parallelism a mode can profitably produce. Versus harness portability: mode semantics are exactly what does not port — a shared task list, a public board and a Scheduled inbox are different coordination substrates wearing similar marketing.

## Sources

- Sumeet Pannu, 2026-12-28, https://lnkd.in/p/d54V4ee2 (seed; vendor claims labelled, honesty labels above)
- Google Antigravity docs: https://antigravity.google/docs/subagents/ , https://antigravity.google/docs/boost/ , https://antigravity.google/docs/swarm/ , https://antigravity.google/docs/teamwork/ , https://antigravity.google/llms.txt
- Anthropic Claude Code docs: https://code.claude.com/docs/en/agent-teams , https://code.claude.com/docs/en/agents , https://code.claude.com/docs/en/best-practices
- OpenAI Codex docs: https://learn.chatgpt.com/docs/agent-configuration/subagents , https://learn.chatgpt.com/codex/environments/git-worktrees , https://developers.openai.com/codex/app/automations
- Karl Weinmeister, /swarm deep dive and four-mode chooser (older Pro/Ultra tier claim; author claims unverified): https://www.linkedin.com/posts/karlweinmeister_everyone-wants-to-run-5-coding-agents-in-activity-7526345180019363840-X0Mp
