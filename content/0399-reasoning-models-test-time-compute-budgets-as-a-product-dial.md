---
title: Reasoning models & test-time compute budgets as a product dial
group: Latest — Dec 2026 update
order: 399
---
# Reasoning models & test-time compute budgets as a product dial

> L12. Latest model & product landscape (2026)

## Definition
Reasoning models allocate extra computation at inference time — generating internal chains of thought, exploring alternatives, self-checking — before answering, trading latency and cost for accuracy on hard problems. Test-time compute budgets make that trade explicit and controllable: a token or effort budget per request that product design sets by task value, user tier, or user-visible controls. The PM skill is spending thinking where it buys correctness and withholding it where it buys only delay.

## Intuition
A human expert glances at routine questions and deliberates for an hour over a contract clause. Reasoning budgets give the model the same discretion — and the product manager sets the billing policy for deliberation: which questions deserve an hour, which deserve a glance, and who pays for the hour.

## Diagram

```text
thinking budget dial:  low -------- medium -------- high
  latency/cost rise with test-time compute; quality gains saturate
  set budget per task type, measured by evals
```

## How it works / Formal theory
Quality as a function of thinking tokens is concave: steep early gains, then flattening, sometimes reversing when models overthink — second-guessing correct answers, rambling into errors, or burning budget on irrelevant branches. The operating curve per task class:

```
quality(budget) rises, saturates; cost(budget) and latency(budget) rise ~linearly
optimal budget: marginal quality gain per token = marginal cost/latency pain
route: easy tasks → fast model/low budget; hard tasks → high budget
metrics: quality per reasoning token, latency by budget tier, cost per successful task
```

Product design patterns: automatic difficulty routing (classifier or model self-assessment decides budget), user-visible effort controls ("quick answer" versus "think harder") with honest latency expectations, budget caps per tier/plan, and streaming progress so deliberation feels like work rather than hanging. Failure management: timeouts with best-so-far answers, budget exhaustion behaviour, and caps preventing denial-of-wallet via adversarial prompts that induce endless reasoning. Eval design must measure quality at each budget level per slice — a single score at maximum budget hides that 80% of tasks saturate at low budget — and latency percentiles per tier, since reasoning length variance creates long tails. Pricing follows: reasoning tokens are output tokens for cost purposes, often invisible to users, so flat per-request pricing with unbounded thinking is a margin hazard; per-task budgets and tiered effort are the controls.

## Worked example
Hypothetical: a research assistant evaluates answer quality by budget on 600 questions. Low budget (500 thinking tokens): 71% success, median latency 4s, cost/task $0.03. Medium (3,000): 82%, 11s, $0.09. High (12,000): 85%, 34s, $0.26. Slicing shows factual lookup saturates at low budget (89% at all levels), while multi-hop analysis gains throughout. Design: router sends lookup to low, analysis to medium by default, high only on user request or premium tier. Blended success 81%, blended cost $0.07/task versus $0.26 for always-high — most of the quality for a quarter of the cost, with latency users tolerate.

## Comparisons & trade-offs
| Budget policy | Quality | Latency/cost | Risk |
|---|---|---|---|
| Always maximum thinking | Highest on hard tasks | Worst; margin hazard | Overthinking, timeouts, cost blowouts |
| Always fast/no thinking | Fails hard tasks | Best | Quality ceiling on valuable work |
| Difficulty routing | Near-max where it matters | Controlled | Router errors misallocate budget |
| User-controlled effort | User-matched | User-visible trade | Users cannot judge difficulty reliably |
| Tiered by plan | Monetises deliberation | Predictable per tier | Free-tier quality perception |

## Failure modes & traps
- **Overthinking:** extended reasoning talks the model out of correct answers or into fabricated complexity; measure quality versus budget, do not assume monotonicity.
- **Invisible cost:** reasoning tokens billed but unseen; flat pricing plus unbounded budgets destroys margin.
- **Latency tails:** reasoning length variance makes p99 latency minutes; caps, streaming progress, and best-so-far timeouts required.
- **Router misallocation:** hard tasks starved, easy tasks gilded; audit budget by slice against outcomes.
- **Denial-of-wallet:** adversarial or pathological prompts inducing maximal reasoning per request; per-user budget caps.

Reasoning budgets also interact with agent step budgets: an agent that thinks deeply at every step multiplies cost across the trajectory, so budget allocation should consider the whole task, not each call in isolation — deep thinking for planning and final verification, fast execution for routine tool steps. Caching reasoning where tasks repeat, and summarising intermediate conclusions instead of re-deriving them, are further levers. The roadmap question for PMs is whether reasoning quality per token is improving fast enough to re-plan pricing quarterly; treat budget tables as living configuration, reviewed as models change.

## Interview follow-ups
**Q: When does more thinking hurt?** A: Past saturation: overthinking errors, latency abandonment, and cost per success rising while quality flatlines — visible only if you eval quality by budget level.
**Q: How do you set budgets by task?** A: Measure quality/latency/cost curves per task class, route by difficulty and value, cap per tier, and expose effort controls where users can judge.
**Q: Pricing implications?** A: Reasoning tokens are COGS; price tiers or per-task budgets must bound them, with premium effort as a monetisable feature.
**Q: User experience during long thinking?** A: Stream progress, show effort level, allow interruption, and return best-so-far on timeout rather than hanging.
**Q: What do you monitor in production?** A: Budget distribution by slice, quality per reasoning token, latency percentiles by tier, and cost per successful task.

## Cheat sheet
- Quality vs thinking budget is concave; cost/latency roughly linear.
- Route by difficulty; cap by tier; expose effort controls honestly.
- Eval quality at each budget level per slice — never only at maximum.
- Reasoning tokens are invisible COGS; bound them in pricing design.
- Guard tails: timeouts, best-so-far answers, denial-of-wallet caps.
