---
title: 'Whole-task metric tree for AI features: decomposing verified completions into volume, adoption, completion, quality, cost and guardrails'
group: Latest — Dec 2026 update
order: 513
---

# Whole-task metric tree for AI features: decomposing verified completions into volume, adoption, completion, quality, cost and guardrails

> AI feature marble run · AI PM

## Definition

A whole-task metric tree is a multiplicative decomposition of an AI feature's business outcome into the leaves a team can measure and move: eligible volume, adoption, whole-task completion, and value per completion, with quality, abstention, escalation, latency and cost per completed task carried as explicit branches and guardrails. The unit is the *verified* completion — the final state checked against the system of record, not the model's claim that it finished. The tree exists so that a launch gate can name exactly which leaf failed and send the feature back with a specific fix, instead of arguing over one blended score.

> Evidence note: seed post by Bhavishya Bharadwaj, 2026-12-28 (five-level marble run: pick problem, build with context, test before launch, protect users, ship in stages); creator claims are author-claimed/unverified. Hypothetical numbers are labelled.

## Intuition

Most AI features report three disconnected numbers: an eval score, a usage count, and a business metric someone hopes will move. Each can look healthy while the feature loses money or trust. Eval quality can rise while completion falls, because the model abstains more. Usage can grow while value shrinks, because retries and human correction eat the margin. Revenue can hold while a high-risk slice quietly fails. A metric tree forces these into one equation where every leak has a named branch and a denominator you cannot hide in.

## The tree

```text
Business value
= Eligible volume
  x Adoption rate            (of eligible users/tasks)
  x Whole-task completion    (verified final state / started tasks)
  x Value per completion
Guardrail branches (floors, not multipliers):
  quality by slice | abstention rate | escalation rate
  p95 latency | cost per completed task | harm/complaint rate
Completion itself decomposes:
  started -> answered (not abstained) -> accepted (not corrected)
          -> verified in system of record
```

Formally, with $V$ eligible tasks, adoption $a$, completion $c$ and value $v$ per verified completion:

$$ \text{Value} = V \cdot a \cdot c \cdot v, \qquad c = (1 - r_{\text{abstain}})\,(1 - r_{\text{correct}})\,r_{\text{verified}} $$

Cost belongs inside the same frame. Cost per *completed* task — not per query, not per attempt — is

$$ \text{CPCT} = \frac{\text{tokens} + \text{retrieval} + \text{tool calls} + \text{retries} + \text{human correction}}{\text{verified completions}} $$

Retries and tool calls are not rounding errors: a tool step is typically two model calls, and a retry re-bills context. A feature that looks cheap per attempt can be uneconomic per completion once a 22% human-correction rate is in the numerator and only verified completions are in the denominator.

## Quality → completion → business

The causal chain runs in one direction and each link needs its own evidence. Offline eval quality (pass rate by slice on real cases, judge calibrated against human labels) predicts completion only if the eval distribution matches production and abstention policy is counted. Completion predicts business value only if value per completion is real — retained revenue, resolved tickets that stay resolved, hours actually saved — rather than activity. When a link breaks, the tree tells you where: eval up, completion flat means distribution shift or abstention creep; completion up, value flat means you are completing tasks users did not value, or cannibalising a cheaper channel.

Slice floors matter more than the aggregate. Set a floor on the highest-risk slices (billing disputes, regulated advice, a vulnerable user segment) and zero tolerance for category-A failures, and read the tree per slice. An aggregate 90% can hide a 61% slice that carries all the harm.

## Input metrics vs output metrics

Separate what the team controls weekly from what it only observes. Inputs: eval pass rate by slice, prompt/model version, retrieval corpus freshness, review-queue SLA, abstention threshold. Outputs: adoption, verified completion, retention, complaint rate, margin per user. Gates should be written on inputs and leading branches during rollout, with output guardrails as rollback triggers; managing only outputs means learning about failure from churn.

## Send-back gates read the tree

Each leaf gets a pre-agreed floor, a named owner, and a send-back rule: which breach returns the feature to build, which narrows scope to the passing slices, and which kills it. Examples: completion below floor on a high-risk slice sends it back; CPCT above ceiling at canary volume narrows scope or triggers model tiering/caching work; abstention above ceiling with quality intact means the threshold, not the model, is the fix. Writing these rules before the data arrives is what separates a gate from a post-hoc rationalisation.

## Worked example (hypothetical)

Hypothetical: a support-resolution assistant demos at 96% on curated cases. The tree on real traffic: 10,000 eligible tickets/month, adoption 60%, abstention 12%, human correction 22% of answered, verified completion 0.88 × 0.78 ≈ 69% of started, value 8 currency units per verified resolution. Value ≈ 10,000 × 0.60 × 0.69 × 8 ≈ 33,100/month. Cost: mean 1.8 attempts, tool calls and correction time give CPCT 0.63 against a 0.40 ceiling, and the billing slice completes at 61% against an 85% floor. Verdict from the tree: do not kill, narrow — launch the passing intents, route billing to humans, fix the billing retrieval bucket, and re-read the same leaves at canary. Every number here is hypothetical; the discipline is the point.

## Metric tree vs dashboard vs north-star

| Artefact | Question it answers | Failure it hides |
|---|---|---|
| North-star metric | Are we winning overall? | Which leaf is leaking, and for whom |
| Dashboard | What are all the numbers? | How they multiply, and what trades against what |
| Eval score | Is output quality good on cases? | Abstention, correction cost, user outcome |
| Whole-task metric tree | Where does value leak between eligible task and verified completion, per slice, at what cost? | Nothing structural — but only if floors and owners are attached |

The tree does not replace the others; it connects them. The north-star is its root, the dashboard is its leaves rendered, and the eval score is one input branch. What the tree adds is the multiplication, the denominators, and the send-back rules. A team that reviews the tree weekly argues about a specific leaf with a specific owner; a team that reviews a dashboard argues about which number matters. That is also why the tree belongs in the PRD next to the pass mark and spend cap, not in a launch review after the numbers arrive: the floors are a commitment made before the data can negotiate.

## Traps

- Counting model-claimed completion instead of verified final state.
- Hiding abstentions and escalations outside the denominator so completion looks higher.
- Pricing per query while retries, tool calls and human correction sit in no budget.
- Aggregate-only reporting that hides the slice carrying the harm.
- Setting floors after seeing results, or gates with no named owner who can say no.

## Follow-ups

1. **Eval passes, canary users abandon.** Which leaf moved? Usually adoption or accepted-rate: output quality was measured, user outcome was not. Add outcome leaves and sample real sessions.
2. **Completion rises, value flat.** Check value per completion and channel cannibalisation before celebrating.
3. **CPCT above ceiling, quality excellent.** Decompose cost (retries, context, tier, correction) and narrow scope before killing.
4. **Abstention very low, complaints rising.** The threshold is buying completion with harm; the guardrail branch should have caught it.
5. **Judge agreement 95% overall.** Demand agreement by slice and category; aggregate agreement hides the disagreements that matter.

## Mastery check

Draw the tree for one feature you own, put numbers (labelled hypothetical if needed) on every leaf, write five send-back rules with floors and owners, and state which leaf you would watch first at canary and why.

## Sources

- Bhavishya Bharadwaj, 2026-12-28 — https://lnkd.in/p/dFNWYjDy (author-claimed/unverified)
- Google for Developers, Measuring success — https://developers.google.com/machine-learning/managing-ml-projects/success
- Anthropic, Define success criteria and build evaluations — https://platform.claude.com/docs/en/test-and-evaluate/develop-tests
- Anand Sagar, AI unit-economics playbook — https://www.linkedin.com/posts/anandsagartech_aipm-aieconomics-llmops-activity-7497246748017594368-5n2K (author-claimed/unverified)
