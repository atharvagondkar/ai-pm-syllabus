---
title: Pass@k vs Pass^k reliability thinking
group: Latest — Dec 2026 update
order: 308
---
# Pass@k vs Pass^k reliability thinking

> L3. Evals, quality & AI operations for PMs (2026)

## Definition

Pass@k measures whether at least one of k attempts succeeds — a capability metric. Pass^k (pass-hat-k) measures whether all k attempts succeed — a reliability metric. For agents that must work every time, for every user, without a human picking the best of several tries, Pass^k is the honest number. The gap between the two exposes variance: a system can look brilliant under Pass@k while being unusable in production, where each customer gets exactly one run.

## Intuition

Pass@k is a talent-show metric: given five auditions, can it nail the song once? Production is a job: nail it every shift. A support agent that resolves a refund correctly 80% of runs sounds decent until you realise one in five customers gets a wrong outcome, and running the same task five times in a row — as a busy operation effectively does — succeeds all five times only about a third of the time. Reliability thinking forces the PM to price variance, not just average quality.

## Diagram

```text
k attempts of same task:   [ok][x][ok][ok]
  pass@k = at least one ok   (capability, rises with k)
  pass^k = all k ok          (reliability, falls with k)
```

Primary source: Yao et al., tau-bench (pass^k), https://arxiv.org/html/2406.12045

## How it works / Formal theory

If a single run succeeds with probability p (independent runs, same task distribution):

```
Pass@k  = 1 - (1-p)^k        # at least one success in k tries
Pass^k  = p^k                # all k tries succeed
p=0.8:  Pass@5 = 0.9997      Pass^5 = 0.33
p=0.9:  Pass@5 ≈ 1.00        Pass^5 = 0.59
p=0.99: Pass^5 = 0.95        Pass^20 = 0.82
```

Independence is optimistic: failures correlate by task difficulty, so measure empirically by running each eval task k times (commonly 3–10) and reporting both metrics plus per-task consistency. Use Pass@k when a human or verifier selects among candidates (code generation with tests, draft options, search). Use Pass^k when the agent acts autonomously, actions are irreversible, or consistency itself is the product (compliance responses, financial operations). Raising Pass^k levers: lower temperature for action steps, deterministic tools and validation, self-check/verification passes, constrained action spaces, retries with state checks, human approval on low-confidence steps, and narrowing scope to tasks with proven consistency.

Reporting discipline: always state k, runs per task, temperature/settings, and task set version alongside either metric; a bare "92% pass rate" is meaningless. Segment Pass^k by task risk tier — a blended number hides the payment slice failing one run in four. Track consistency over releases: a model upgrade that raises mean success from 88% to 90% but widens variance on hard tasks may lower Pass^5 where it matters. For customer-facing SLAs, translate Pass^k into operational terms: expected failures per 1,000 tasks, human-review load, and compensation/refund exposure. That translation is what turns an eval metric into a launch decision executives can price.

## Worked example

Hypothetical: a vendor demos an invoice-processing agent with "99% Pass@5." The PM runs their own eval: 200 tasks × 5 runs. Single-run success p = 0.86, Pass@5 = 99.5%, but Pass^5 = 47% — on a given task, all five runs agree in success less than half the time, meaning roughly one in seven production invoices needs correction. At 50,000 invoices/month, that is about 7,000 manual fixes, erasing the automation saving. Negotiation shifts: contract on single-run success and Pass^3 on the customer's task set, add a verification step that lifts p to 0.94 (Pass^5 ≈ 73%), and route low-confidence cases to humans. The demo number was not false; it was answering the wrong question.

## Comparisons & trade-offs

| Metric | Question answered | Rewards | Hides | Use when |
|---|---|---|---|---|
| Pass@1 / accuracy | Typical single run | Average quality | Variance across runs | Baseline reporting |
| Pass@k | Can it ever succeed? | Capability ceiling, diversity | Unreliability | Human/verifier selects best |
| Pass^k | Does it always succeed? | Consistency, determinism | Capability headroom | Autonomous, irreversible actions |
| Worst-slice Pass^k | Reliability where it hurts | Risk-tier honesty | Overall progress | Regulated/high-value tasks |

## Failure modes & traps

- **Demo-metric substitution:** quoting Pass@k for a product that runs once per customer.
- **Small-k theatre:** k=2 or 3 runs hiding variance; state k and sample size.
- **Correlated failures ignored:** p^k maths assumed while hard tasks fail every run.
- **Temperature games:** eval at temperature 0, production at 0.7 (or vice versa).
- **Mean over slices:** global consistency masking a failing high-risk category.
- **Retry without verification:** re-running until "success" with no state check, duplicating side effects.

## Interview follow-ups

**Q1. Pass@k vs Pass^k in one line each?** A: At least one of k succeeds versus all k succeed — capability versus reliability.

**Q2. Vendor claims 99% Pass@5. Your response?** A: Ask single-run p and Pass^k on my tasks; compute expected production failures and correction cost.

**Q3. When is Pass@k the right metric?** A: When a verifier or human reliably selects the best candidate — code with tests, ranked drafts.

**Q4. How do you raise Pass^k?** A: Determinism in action steps, validation, self-checks, constrained tools, confidence-based human routing, narrower scope.

**Q5. Launch gate for an autonomous payments agent?** A: Pass^k per risk slice above threshold, forbidden-action rate near zero, cost per success and failure-handling proven.

## Cheat sheet

- Pass@k = 1-(1-p)^k (capability); Pass^k = p^k (reliability).
- p=0.9 still gives Pass^5 ≈ 0.59 — variance is brutal.
- Autonomous/irreversible → judge by Pass^k, per risk slice.
- Always report k, runs, settings, task-set version.
- Translate to failures per 1,000 tasks and human-fix cost.
