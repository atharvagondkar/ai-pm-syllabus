---
title: Model catalogue, data gravity & lock-in negotiation across clouds
group: Latest — Dec 2026 update
order: 410
---
# Model catalogue, data gravity & lock-in negotiation across clouds

> L13. Cloud deployment for AI PMs: AWS vs Google Cloud vs Azure (2026)

## Why this matters

Model catalogue, data gravity & lock-in negotiation across clouds is a load-bearing topic: interviewers probe it because it separates memorised vocabulary from judgement about a real product decision. A strong answer connects the concept to user value, metric movement, cost and risk — in that order — and states the trade-off explicitly instead of listing features.

## Core intuition

[P1] Where data already lives often decides the cloud; proprietary agent/memory/eval services deepen lock-in. PM levers: portable layers (MCP/A2A, open formats), exit clauses, price protection, model-substitution rights. Metrics/risk: switching cost estimate, % proprietary services in stack, data egress exposure. Interview: negotiate a platform deal that keeps a credible exit. Learn focus: lock-in audit method and contract terms that preserve leverage.

Think of it as a contract: inputs you control, outputs you promise, and the conditions under which the promise fails. If you cannot state all three, you do not yet own the topic.

## Deep dive

- **[P1] Where data already lives often decides the cloud** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Proprietary agent/memory/eval services deepen lock-in. PM levers** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Portable layers (MCP/A2A, open formats)** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Price protection, model-substitution rights. Metrics/risk** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Switching cost estimate, % proprietary services in stack, data egress exposure. Interview** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Negotiate a platform deal that keeps a credible exit. Learn focus** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Lock-in audit method and contract terms that preserve leverage** — define it precisely, state when it applies, and name the failure mode when it is ignored.

## How to reason about it in an interview

1. **Clarify** — scope, users, scale, and the metric that defines success.
2. **Structure** — break Model catalogue, data gravity & lock-in negotiation across clouds into components or decision points before solving any of them.
3. **Quantify** — put rough numbers on user value, metric movement, cost and risk; labelled hypothetical numbers beat hand-waving.
4. **Decide** — pick an option, name what you are giving up, and state the evidence that would flip you.
5. **Guardrail** — failure modes, monitoring, rollback, and the human in the loop where one is needed.

## Worked example (hypothetical)

Suppose a team must apply Model catalogue, data gravity & lock-in negotiation across clouds under a fixed deadline with imperfect data. The winning move is rarely the most sophisticated option: it is the simplest version that (a) is measurable within one release cycle, (b) fails safely, and (c) leaves an upgrade path. State the baseline, the expected delta on the primary metric, the cost per unit of improvement, and the kill criterion before building. Numbers in an interview answer should be labelled as assumptions and sensitivity-checked: "if adoption is half my estimate, the decision still holds because...".

## Follow-up questions to expect

- How would you measure whether Model catalogue, data gravity & lock-in negotiation across clouds is working, and what is your guardrail metric?
- What breaks first at 10x scale, and what do you change then?
- What is the cheapest experiment that could prove your approach wrong?
- Where does a human need to stay in the loop, and what does that cost?
- How does this differ across AWS, Google Cloud and Azure if you had to deploy it tomorrow?

## Common traps

- Naming tools or frameworks instead of explaining the mechanism.
- Optimising one axis (user value) while silently wrecking another.
- No baseline: claiming improvement without stating "compared to what".
- Treating a demo result as production evidence; no eval, no monitoring, no rollback.

## Cheat sheet

| Question | One-line answer shape |
| --- | --- |
| What is it? | Problem, mechanism, boundary — in that order |
| Why now? | The metric or risk that changed |
| How measured? | Primary metric + guardrail + eval method |
| What breaks? | First failure at scale + mitigation |
| Trade-off? | What you gave up, and the flip condition |

## Mastery check

- Explain Model catalogue, data gravity & lock-in negotiation across clouds in 60 seconds without jargon, then again in 3 minutes with depth.
- Give one example where it is the wrong choice, and say what you would do instead.
- Sketch the measurement plan: metric, baseline, target, guardrail, review cadence.
