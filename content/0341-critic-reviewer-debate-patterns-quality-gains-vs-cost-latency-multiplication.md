---
title: Critic, reviewer & debate patterns: quality gains vs cost/latency multiplication
group: Latest — Dec 2026 update
order: 341
---

# Critic, reviewer & debate patterns: quality gains vs cost/latency multiplication

Critic, reviewer and debate patterns add one or more agents whose job is to challenge another agent's output: a critic scores or annotates a draft, a reviewer checks it against criteria and can block release, and debate pits agents arguing opposing positions before a judge decides. The promise is quality through adversarial scrutiny; the price is multiplied tokens, latency and complexity. The PM question is never "does a critic help?" in the abstract, but "what quality lift per extra dollar and second, on which slice of tasks?"

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Critic, reviewer &amp; debate patterns: quality gains vs cost/latency multiplication flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Generator</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Critic /</tspan><tspan x="240" dy="15">debaters</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Judge</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Revised output</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Critic and debate patterns buy quality with multiplied cost; measure gains against simpler sampling baselines. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A second pair of eyes catches the typo you have read past five times — but only if the eyes are actually looking at the page, not nodding along. LLM critics share failure modes with the generator (same training data, similar blind spots), so naive "review your answer" often produces agreeable noise. Critics earn their keep when they have something the generator lacked: different tools, retrieved evidence, executable tests, a checklist of known failure modes, or a genuinely opposing brief. Debate works similarly: forced opposition surfaces weak assumptions, provided a judge can tell rhetoric from evidence.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Critic-reviewer loops

Generator produces, critic finds faults against rubric, generator revises. Works where faults are checkable: code, citations, policy, arithmetic.

### Debate patterns

Multiple agents argue positions, judge decides. Helps some reasoning tasks, risks confident consensus on shared errors.

### Evaluator-optimizer

Anthropic's pattern: iterative refinement against clear evaluation criteria. Requires criteria a critic can actually apply.

### Cost multiplication

Each round multiplies tokens and latency. Compare against best-of-n sampling with a verifier at equal budget.

### Critic calibration

Critics over- and under-flag; measure catch rate and false alarms against human labels per fault class.

### Stopping rules

Round caps, improvement thresholds and budget limits prevent refinement theatre.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
\text{Net gain} = \Delta\text{quality} \times \text{task value} - \text{rounds} \times \text{critic cost} - \text{latency cost}
$$

Critic loops must beat the equal-budget alternative: sampling more candidates and selecting with a verifier, or a stronger single model. Report quality at fixed budget, not quality regardless of cost.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Calibrate critics continuously, because generator improvements quietly change what critique is worth. Keep a labelled defect set and re-score critic catch and false-rejection rates on every model or prompt change. Track revision outcomes: how often does the post-critique version actually beat the original in blind comparison? If that number approaches half, the critic is churn, not quality. Segment results by defect type — critics are usually strong on format and internal consistency, weaker on subtle factual errors without grounding — and invest grounding tools where the segment data says defects actually escape.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a research-brief product. Single-agent briefs contain a material factual error in 14% of outputs. Adding a grounded critic that checks each claim against retrieved sources: material errors fall to 6%, false rejections 5% (sent for one revision round), latency p95 rises from 45s to 95s, cost per brief from USD 0.80 to USD 1.55. For enterprise customers paying per brief, error reduction justifies it; for a free tier with 10-second expectations, it does not — so the critic runs only on paid and high-risk topics. A debate variant tested on the same set reached 7% errors at USD 2.90/brief: more theatre, worse economics, rejected.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: single pass quality 82% at 0.30 dollars. Two critic rounds reach 88% at 1.05 dollars. Best-of-4 sampling with verifier reaches 87% at 0.85 dollars. For task value 20 dollars, critic loop net gain over single: $0.06\times20-0.75=0.45$ dollars; sampling: $0.05\times20-0.55=0.45$ dollars. Equal — choose by latency and fault-class coverage, and re-measure per task type.

## 5. Code and artefacts

```python
draft = generator.produce(task)
for round in range(max_rounds):
    critique = critic.review(draft, rubric)     # fault classes, evidence
    if critique.clean or budget.exceeded():
        break
    draft = generator.revise(draft, critique)
return verifier.final_check(draft)              # independent gate
```

Critique structured by fault class with evidence, round and budget caps, final independent verification. Log critic catch and false-alarm rates to calibrate whether rounds earn their cost.

## 6. Options, comparisons and trade-offs

| Pattern | Quality mechanism | Cost/latency | Risk | Best for |
|---|---|---|---|---|
| Self-reflection (same agent) | Re-reading own output | Low | Blind spots persist | Cheap polish |
| Grounded critic | Evidence/tool checking | Medium | False rejections | Factual, verifiable outputs |
| Reviewer gate | Rubric pass/fail | Medium | Bottleneck, gaming rubric | Regulated release |
| Debate + judge | Adversarial argument | High | Rhetoric beats truth | Judgement calls, options analysis |
| Human review | Accountability | Highest, slow | Capacity | Highest stakes |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Agreeable critic:** same model, no evidence, praises the draft; you paid double for confidence theatre.
- **Critic-induced damage:** revision rounds "fix" correct content into errors; measure net, not gross, defect change.
- **Latency blow-up in chat:** multi-round debate on a question needing a two-second answer.
- **Rubric gaming:** generator optimises for the reviewer's checklist while real quality stagnates.
- **Judge capture in debate:** the more fluent advocate wins regardless of evidence quality.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Approve critic loops per task class with equal-budget baselines and stopping rules. Fund rubric quality; critics without checkable criteria produce style feedback at frontier prices.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Quality gain per round | Refinement value | Stop when marginal gain dies |
| Critic catch and false-alarm rates | Calibration | By fault class |
| Cost and latency vs equal-budget sampling | Opportunity cost | Report fixed-budget comparisons |
| Revision regression rate | Critic harm | Revisions that make output worse |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify quality gain per round — refinement value; enforce: stop when marginal gain dies.
- Verify critic catch and false-alarm rates — calibration; enforce: by fault class.
- Verify cost and latency vs equal-budget sampling — opportunity cost; enforce: report fixed-budget comparisons.
- Verify revision regression rate — critic harm; enforce: revisions that make output worse.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Debate or best-of-n sampling?**

Model answer: Compare at equal budget on your tasks: debate helps where argument surfaces errors, sampling plus verifier wins where selection is reliable. Measure, do not theorise.

Follow-up to expect: Failure mode of debate? Shared misconceptions amplified into consensus.

**Q2. Critic keeps finding trivial faults. Fix?**

Model answer: Rubric severity tiers, stopping thresholds, critic calibration against human labels and round caps tied to task value.

Follow-up to expect: Metric? Quality gain per round approaching zero.

### Rapid-fire follow-ups

**Q: When do critics help most?** A: High-stakes, verifiable outputs where the critic has independent evidence or tools — code with tests, claims with sources, calculations with recomputation.

**Q: How do you evaluate the critic itself?** A: Labelled outputs with known defects; measure catch rate, false rejection rate, and net quality after revision.

**Q: Debate versus single critic?** A: Debate suits genuinely contestable judgements; for factual checking a grounded critic is cheaper and more reliable.

**Q: How do you control the cost multiplication?** A: Risk/confidence-based routing, one revision round cap, cheaper critic models for screening, cost-per-accepted-output as the metric.

**Q: What if generator and critic disagree repeatedly?** A: Cap rounds, escalate to human or a stronger judge with both positions and evidence summarised.

## 10. Practice problems with solutions

**Problem 1.** Quality +4 points, cost +0.80, task value 15. Net?

Solution: $0.04\times15-0.80=-0.20$: reject or restrict to higher-value tasks.

**Problem 2.** Critic catch rate 90%, false alarms 40%. Effect?

Solution: Revision churn and regressions; calibrate severity and thresholds.

**Problem 3.** Rounds capped at 2 vs unlimited. Rationale?

Solution: Diminishing gains, latency and budget control; cap by task value tier.

## 11. Cheat sheet

- Critic value = independent evidence/tools/checklists, not a second opinion from the same blind spot.
- Measure catch rate, false rejection rate, cost per accepted output.
- Route review by stakes and verifiability; skip it for latency-sensitive chat.
- Structured defect lists beat prose impressions.
- Debate for judgement calls; grounded critique for facts.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Critic-reviewer loops, Debate patterns, Evaluator-optimizer, Cost multiplication, Critic calibration, Stopping rules); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- Madaan et al., Self-Refine: [https://arxiv.org/abs/2303.17651](https://arxiv.org/abs/2303.17651)
- Du et al., Improving Factuality and Reasoning through Multiagent Debate: [https://arxiv.org/abs/2305.14325](https://arxiv.org/abs/2305.14325)
