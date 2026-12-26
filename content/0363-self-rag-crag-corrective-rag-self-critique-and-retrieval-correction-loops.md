---
title: Self-RAG & CRAG (Corrective RAG): self-critique and retrieval correction loops
group: Latest — Dec 2026 update
order: 363
---
# Self-RAG & CRAG (Corrective RAG): self-critique and retrieval correction loops

> L8. RAG family & knowledge architectures (2026)

## Why this matters

Self-RAG & CRAG (Corrective RAG): self-critique and retrieval correction loops is a load-bearing topic: interviewers probe it because it separates memorised vocabulary from judgement about a real product decision. A strong answer connects the concept to user value, metric movement, cost and risk — in that order — and states the trade-off explicitly instead of listing features.

## Core intuition

[P1] Self-RAG trains/uses reflection on retrieval necessity and answer support; CRAG evaluates retrieved docs and triggers correction/web fallback. PM angle: when self-checking pays, added latency, threshold tuning. Metrics: unsupported-claim rate, correction trigger precision. Interview: choose and defend this knowledge architecture for a stated corpus, freshness and permission profile. Learn focus: how it works, where it wins/breaks, and cost/quality/freshness trade-offs vs alternatives.

Think of it as a contract: inputs you control, outputs you promise, and the conditions under which the promise fails. If you cannot state all three, you do not yet own the topic.

## Deep dive

- **[P1] Self-RAG trains/uses reflection on retrieval necessity and answer support** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **CRAG evaluates retrieved docs and triggers correction/web fallback. PM angle** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **When self-checking pays** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Added latency, threshold tuning. Metrics** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Unsupported-claim rate, correction trigger precision. Interview** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Choose and defend this knowledge architecture for a stated corpus** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Freshness and permission profile. Learn focus** — define it precisely, state when it applies, and name the failure mode when it is ignored.
- **Where it wins/breaks, and cost/quality/freshness trade-offs vs alternatives** — define it precisely, state when it applies, and name the failure mode when it is ignored.

## How to reason about it in an interview

1. **Clarify** — scope, users, scale, and the metric that defines success.
2. **Structure** — break Self-RAG & CRAG (Corrective RAG): self-critique and retrieval correction loops into components or decision points before solving any of them.
3. **Quantify** — put rough numbers on user value, metric movement, cost and risk; labelled hypothetical numbers beat hand-waving.
4. **Decide** — pick an option, name what you are giving up, and state the evidence that would flip you.
5. **Guardrail** — failure modes, monitoring, rollback, and the human in the loop where one is needed.

## Worked example (hypothetical)

Suppose a team must apply Self-RAG & CRAG (Corrective RAG): self-critique and retrieval correction loops under a fixed deadline with imperfect data. The winning move is rarely the most sophisticated option: it is the simplest version that (a) is measurable within one release cycle, (b) fails safely, and (c) leaves an upgrade path. State the baseline, the expected delta on the primary metric, the cost per unit of improvement, and the kill criterion before building. Numbers in an interview answer should be labelled as assumptions and sensitivity-checked: "if adoption is half my estimate, the decision still holds because...".

## Follow-up questions to expect

- How would you measure whether Self-RAG & CRAG (Corrective RAG): self-critique and retrieval correction loops is working, and what is your guardrail metric?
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

- Explain Self-RAG & CRAG (Corrective RAG): self-critique and retrieval correction loops in 60 seconds without jargon, then again in 3 minutes with depth.
- Give one example where it is the wrong choice, and say what you would do instead.
- Sketch the measurement plan: metric, baseline, target, guardrail, review cadence.
