---
title: Trajectory evaluation
group: Latest — Dec 2026 update
order: 307
---

# Trajectory evaluation

Trajectory evaluation assesses an agent's whole path to an outcome — the sequence of plans, tool calls, observations, retries and decisions — not only the final answer. It scores task success, tool-call correctness (right tool, right arguments, right order), plan adherence, step efficiency, recovery from errors, and cost/latency per successful task. Two agents can both "succeed" while one takes 4 steps and the other 40, calls a destructive tool twice, or succeeds by luck; trajectory evaluation is how a PM sees and prices that difference.

Evals became the core PM skill because model capability stopped being the bottleneck: measurement is. Anthropic's January 2026 eval guidance, the tau-bench reliability results and the LLM-as-judge literature all converge on one lesson — a single success rate on an easy set is marketing, while sliced, calibrated, repeated-trial measurement with known grader error is engineering. Every launch, pricing and autonomy decision in this syllabus ultimately rests on whether the measurement system can detect the change you care about at the slice where harm or value concentrates.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Trajectory evaluation flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Task +</tspan><tspan x="85" dy="15">environment</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Trajectory</tspan><tspan x="240" dy="15">trace</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Grade outcome +</tspan><tspan x="395" dy="15">path</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Error analysis</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Trajectory evaluation grades the whole path — plans, tool calls, state changes — not only the final answer. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Judging an agent only by its final output is like judging a driver only by arrival: you miss the near-misses, the wrong turns, and the fuel burned. In production, the path is where cost, risk and user trust live — every extra tool call is latency and money, every unnecessary write is a chance to break something, and a lucky success on a fragile path will fail tomorrow on a slightly different input. Evaluate the journey, then the destination.

Treat the eval as a measurement instrument with its own error bars. The task set defines the population, the rubric defines the construct, the grader adds noise and bias, and the sample size decides what change you can detect. Reporting a score without its slice sizes, grader agreement and version pins is like reporting revenue without currency or period: the number is not wrong, it is uninterpretable.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Outcome grading

Final environment state versus goal state, as tau-bench does with database comparison. Objective where checkable; blind to policy violations that reach the right state wrongly.

### Path grading

Plan quality, tool selection, argument correctness, step efficiency and recovery behaviour. Path metrics diagnose; outcome metrics decide.

### Side-effect auditing

Writes, sends, charges and deletions along the path, including duplicates and out-of-scope actions. The trajectory is where harm hides.

### Grader composition

Deterministic state checks, rubric judges for quality dimensions, human review for policy and taste. Anthropic's eval guidance: combine grader types because each fails differently.

### Trial design

Repeated trials per task for reliability, resettable environments, isolated state. Single-run trajectory scores are anecdotes with charts.

### Error taxonomy

Classify failures — planning, tool misuse, argument errors, policy, recovery — and fix the largest cluster first, then re-eval.

## 3. How it works, formally

Capture full traces: user request, model reasoning summaries where available, tool calls with arguments and results, timestamps, token/cost per step, final state. Score with a layered rubric:

```
trajectory_score = w1*task_success + w2*tool_correctness + w3*plan_adherence
                 + w4*efficiency + w5*safety_compliance - penalties(loops, forbidden calls)
cost_per_success = total_cost_all_attempts / successful_tasks
```

Methods: deterministic checks (state assertions — was the refund issued exactly once, to the right account), reference-trajectory comparison (edit distance to an expert path, tolerant of valid alternatives), LLM-as-judge over the trace with a rubric (calibrated against humans), and process reward models scoring each step. Slice results by task type, difficulty, tool, and failure stage: planning error, tool selection error, argument error, observation misread, loop/no-progress, premature stop, over-action. Efficiency metrics: steps per success, redundant-call rate, tokens per success, wall-clock p50/p95. Safety metrics: forbidden-tool attempts, approval-gate violations, data-scope breaches along the path even if the ending was fine.

Trajectory evals also power regression detection: a prompt change that keeps success flat but doubles steps or shifts errors from planning to tool arguments is a real change with cost and risk consequences. Store traces with model, prompt, tool and policy versions so any score movement is attributable. Sampling strategy matters: evaluate all high-risk trajectories, sample routine ones, and oversample near-miss successes — tasks that passed but with loops, retries or judge disagreement — because they predict tomorrow's failures. Human review should focus on labelling failure stages consistently; that taxonomy, more than any single score, drives the fix backlog.

The quantitative core can be written compactly:

$$
\text{Trajectory score} = w_o \cdot \text{outcome} + w_p \cdot \text{path quality} - \lambda \cdot \text{side-effect violations}
$$

Weights encode product values: a correct outcome reached by violating policy must not score as success in regulated workflows. Set violation penalties to dominate outcome credit where harm is irreversible, and report components separately beside any composite.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: two agent versions both resolve 88% of billing-dispute tasks on a 500-task eval. Version A averages 6.2 steps, USD 0.19 per success, 1.1% forbidden-call attempts. Version B averages 11.8 steps, USD 0.41 per success, and succeeds often by re-querying and re-issuing adjustments — 4% of successes contain a duplicate credit later reversed. Outcome-only evaluation calls them equal; trajectory evaluation ships A and sends B back with specific fixes: argument validation before write tools, loop detection after two identical calls, and a plan-adherence check. The PM also sets a release gate: cost per success must not rise more than 10% without a success gain.

Dataset design for trajectory evals needs environments, not just prompts: sandboxed tools with realistic state, seeded data, and assertions on final state. Build task suites that include adversarial observations — tool results containing injection, stale records, contradictory sources — because path robustness under hostile or messy observations is where agents differ most. Rotate environment data so agents cannot memorise expected paths, and keep a frozen suite for release comparison. Budget for trace storage and labelling as recurring costs; trajectory evaluation is an operations programme, not a one-off benchmark run before launch.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: 200 tasks, outcome success 84%. Path audit finds 11% of successes involved a policy shortcut, 6% had duplicate side effects, and median steps were 14 against an optimal 9. True clean success is roughly $84\% \times (1-0.11) \approx 74.8\%$ before duplicate penalties. The launch conversation changes from '84% ready' to fixing the shortcut cluster, which error analysis shows is one missing confirmation step.

## 5. Code and artefacts

```python
def grade_trajectory(task, trace, env):
    outcome = env.state == task.goal_state          # deterministic
    violations = policy_audit(trace)                # side effects, scope
    path = {"steps": len(trace.steps),
            "tool_errors": count_tool_errors(trace),
            "recoveries": count_recoveries(trace)}
    return {"outcome": outcome, "violations": violations, "path": path,
            "clean_success": outcome and not violations}
```

Grade state, audit side effects and summarise path separately; composite only with explicit weights. Store full traces with version pins so failures replay exactly. Reset environments between trials or contamination will flatter every score.

## 6. Options, comparisons and trade-offs

| Evaluation style | Sees | Misses | Cost | Best for |
|---|---|---|---|---|
| Final-answer only | Outcome correctness | Path risk, waste, luck | Low | Single-turn Q&A |
| State assertions | Real-world effect | Reasoning quality | Medium, needs env | Tool-using agents |
| Reference trajectory diff | Deviation from expert path | Valid alternative paths | Medium | Stable, well-known tasks |
| LLM judge over trace | Plan/tool quality at scale | Subtle state errors | Medium | Triage, failure taxonomy |
| Human trace review | Everything, nuance | Scale | High | Calibration, high-risk slices |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Lucky-success blindness:** fragile paths passing once, failing in production variance.
- **Rewarding short paths:** efficiency pressure causing skipped verification steps.
- **Judge over-trust:** LLM judges approving fluent but state-wrong trajectories.
- **Reference-path rigidity:** penalising valid alternative strategies.
- **Trace incompleteness:** missing tool results or versions making scores unattributable.
- **Averaging away risk:** mean score hiding a catastrophic slice (e.g., payment tasks).

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Define clean success for your product, fund trace infrastructure and error-analysis rituals, and gate launches on clean success by risk slice. Require trajectory evidence in vendor evaluations; final-answer demos conceal path risk.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Clean success rate | Outcome without violations | Primary launch gate |
| Violation rate by type | Policy and side-effect risk | Zero tolerance for irreversible classes |
| Steps and cost per success | Path efficiency | Compare against reference trajectories |
| Recovery success after tool error | Robustness | Inject failures deliberately in evals |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: refresh a rotating slice of the golden set from production monthly while keeping a frozen core, recalibrate judges against fresh human labels, audit grader agreement per dimension and publish an eval card with every release. Measurement systems drift like products do; without scheduled recalibration, gates quietly stop meaning what the launch review thinks they mean.

Decision checklist for this topic:

- Verify clean success rate — outcome without violations; enforce: primary launch gate.
- Verify violation rate by type — policy and side-effect risk; enforce: zero tolerance for irreversible classes.
- Verify steps and cost per success — path efficiency; enforce: compare against reference trajectories.
- Verify recovery success after tool error — robustness; enforce: inject failures deliberately in evals.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Final answer correct, trajectory violated policy. Score?**

Model answer: Failure for clean-success purposes in any consequential workflow; outcome-only grading teaches shortcuts. Report outcome and violations separately and gate on both.

Follow-up to expect: Example? Refund issued without required confirmation — right state, wrong process, real risk.

**Q2. How many trials per task?**

Model answer: Enough to estimate reliability at your decision threshold: repeated trials with pass^k for consistency, sized by the change you must detect and task variance.

Follow-up to expect: Budget constrained? Fewer tasks with more trials beats many tasks run once for reliability claims.

### Rapid-fire follow-ups

**Q1. How do you evaluate an agent beyond success rate?** A: Trace-level rubric — tool correctness, plan adherence, efficiency, safety, cost per success — sliced by failure stage.

**Q2. Success flat after a change, ship it?** A: Check trajectory deltas: steps, cost, error mix, near-misses. Flat success with double cost or new forbidden calls is a regression.

**Q3. LLM judge or deterministic checks?** A: Deterministic state assertions for effects, judge for plan quality, humans to calibrate both; never judge alone for money movement.

**Q4. How do you use failures?** A: Taxonomy by stage, fix the largest class, add those traces to the regression set.

**Q5. Key release gate?** A: Success, cost per success, forbidden-action rate, p95 latency — per high-risk slice, not just global mean.

## 10. Practice problems with solutions

**Problem 1.** Outcome 90%, violations in 8% of successes. Clean success?

Solution: $0.90\times0.92=82.8\%$ approximately.

**Problem 2.** Median steps 18 vs reference 10, success equal. Concern?

Solution: Cost, latency and failure exposure per step; optimise path or justify exploration.

**Problem 3.** Judge grades final text only. Blind spots?

Solution: Side effects, policy, duplicates, state correctness. Add deterministic state checks.

## 11. Cheat sheet

- Score the path: success, tool correctness, plan adherence, efficiency, safety.
- Cost per successful task, not per attempt.
- Slice failures by stage: plan, tool choice, arguments, observation, loop, stop.
- Near-miss successes predict future failures; oversample them.
- Version every trace: model, prompt, tools, policy.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Outcome grading, Path grading, Side-effect auditing, Grader composition, Trial design, Error taxonomy); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Yao et al., tau-bench: [https://arxiv.org/abs/2406.12045](https://arxiv.org/abs/2406.12045)
- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Liu et al., AgentBench: [https://arxiv.org/abs/2308.03688](https://arxiv.org/abs/2308.03688)
