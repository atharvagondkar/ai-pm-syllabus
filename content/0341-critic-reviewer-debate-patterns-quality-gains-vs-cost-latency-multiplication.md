---
title: Critic, reviewer & debate patterns: quality gains vs cost/latency multiplication
group: Latest — Dec 2026 update
order: 341
---
# Critic, reviewer & debate patterns: quality gains vs cost/latency multiplication

## Definition

Critic, reviewer and debate patterns add one or more agents whose job is to challenge another agent's output: a critic scores or annotates a draft, a reviewer checks it against criteria and can block release, and debate pits agents arguing opposing positions before a judge decides. The promise is quality through adversarial scrutiny; the price is multiplied tokens, latency and complexity. The PM question is never "does a critic help?" in the abstract, but "what quality lift per extra dollar and second, on which slice of tasks?"

## Intuition

A second pair of eyes catches the typo you have read past five times — but only if the eyes are actually looking at the page, not nodding along. LLM critics share failure modes with the generator (same training data, similar blind spots), so naive "review your answer" often produces agreeable noise. Critics earn their keep when they have something the generator lacked: different tools, retrieved evidence, executable tests, a checklist of known failure modes, or a genuinely opposing brief. Debate works similarly: forced opposition surfaces weak assumptions, provided a judge can tell rhetoric from evidence.

## Diagram

```text
generator --> draft --> critic/reviewer --> verdict
     ^                       |  (or debate: A vs B vs judge)
     +---- revise -----------+   cost/latency multiply per round
```

## How it works / Formal theory

Common shapes: generate-then-critique-then-revise (one loop), reviewer gate (pass/fail against rubric, block or escalate), multi-critic panel (specialists for factuality, policy, style), and debate (two advocates, N rounds, judge verdict). Grounding the critic is decisive: give it sources to check claims against, code to run, or a failure taxonomy to hunt for. Structured verdicts — defect list with severity and location — beat free-text impressions because they are countable.

```
defect catch rate      = true defects flagged / true defects present
false rejection rate   = good outputs blocked / good outputs reviewed
cost per accepted      = (generation + critique + revision costs)
                         / outputs accepted
quality lift per dollar = (success_with - success_without) / added cost
latency multiplier     = p95 latency with critic / without
```

Route critics selectively: high-stakes, verifiable, or low-confidence outputs get review; latency-sensitive chat usually does not. A confidence- or risk-based trigger (claim contains numbers, money moves, generator self-uncertainty high) concentrates spend where defects are costly. Measure the critic itself on labelled outputs before trusting its gate: an uncalibrated reviewer that blocks 30% of good work is a tax, not a safeguard.

## Worked example

Hypothetical: a research-brief product. Single-agent briefs contain a material factual error in 14% of outputs. Adding a grounded critic that checks each claim against retrieved sources: material errors fall to 6%, false rejections 5% (sent for one revision round), latency p95 rises from 45s to 95s, cost per brief from $0.80 to $1.55. For enterprise customers paying per brief, error reduction justifies it; for a free tier with 10-second expectations, it does not — so the critic runs only on paid and high-risk topics. A debate variant tested on the same set reached 7% errors at $2.90/brief: more theatre, worse economics, rejected.

## Comparisons & trade-offs

| Pattern | Quality mechanism | Cost/latency | Risk | Best for |
|---|---|---|---|---|
| Self-reflection (same agent) | Re-reading own output | Low | Blind spots persist | Cheap polish |
| Grounded critic | Evidence/tool checking | Medium | False rejections | Factual, verifiable outputs |
| Reviewer gate | Rubric pass/fail | Medium | Bottleneck, gaming rubric | Regulated release |
| Debate + judge | Adversarial argument | High | Rhetoric beats truth | Judgement calls, options analysis |
| Human review | Accountability | Highest, slow | Capacity | Highest stakes |

## Failure modes & traps

- **Agreeable critic:** same model, no evidence, praises the draft; you paid double for confidence theatre.
- **Critic-induced damage:** revision rounds "fix" correct content into errors; measure net, not gross, defect change.
- **Latency blow-up in chat:** multi-round debate on a question needing a two-second answer.
- **Rubric gaming:** generator optimises for the reviewer's checklist while real quality stagnates.
- **Judge capture in debate:** the more fluent advocate wins regardless of evidence quality.

## Interview follow-ups

**Q: When do critics help most?** A: High-stakes, verifiable outputs where the critic has independent evidence or tools — code with tests, claims with sources, calculations with recomputation.

**Q: How do you evaluate the critic itself?** A: Labelled outputs with known defects; measure catch rate, false rejection rate, and net quality after revision.

**Q: Debate versus single critic?** A: Debate suits genuinely contestable judgements; for factual checking a grounded critic is cheaper and more reliable.

**Q: How do you control the cost multiplication?** A: Risk/confidence-based routing, one revision round cap, cheaper critic models for screening, cost-per-accepted-output as the metric.

**Q: What if generator and critic disagree repeatedly?** A: Cap rounds, escalate to human or a stronger judge with both positions and evidence summarised.

## Operating notes

Calibrate critics continuously, because generator improvements quietly change what critique is worth. Keep a labelled defect set and re-score critic catch and false-rejection rates on every model or prompt change. Track revision outcomes: how often does the post-critique version actually beat the original in blind comparison? If that number approaches half, the critic is churn, not quality. Segment results by defect type — critics are usually strong on format and internal consistency, weaker on subtle factual errors without grounding — and invest grounding tools where the segment data says defects actually escape.

## Cheat sheet

- Critic value = independent evidence/tools/checklists, not a second opinion from the same blind spot.
- Measure catch rate, false rejection rate, cost per accepted output.
- Route review by stakes and verifiability; skip it for latency-sensitive chat.
- Structured defect lists beat prose impressions.
- Debate for judgement calls; grounded critique for facts.
