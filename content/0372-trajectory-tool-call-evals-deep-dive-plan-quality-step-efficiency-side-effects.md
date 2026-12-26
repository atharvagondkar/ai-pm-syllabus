---
title: Trajectory & tool-call evals deep dive: plan quality, step efficiency, side effects
group: Latest — Dec 2026 update
order: 372
---

# Trajectory & tool-call evals deep dive: plan quality, step efficiency, side effects

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Trajectory evals grade an agent's whole path to an outcome — the plan it formed, the tools it called, the arguments it passed, the order and number of steps, and the side effects it caused — rather than only the final answer. Tool-call evals are the step-level component: was the right tool chosen, with valid and correct arguments, at the right time, and was its result used correctly? A trajectory can end in a correct answer via a dangerous route (deleting then recreating a record) or fail despite sound reasoning because one API returned an error. Final-answer scoring alone cannot distinguish luck, recklessness, and competence.

## 2. Intuition
Grading only the final answer is marking a maths exam by the last line. Trajectory evals read the working: elegant short solutions, brute-force thrashing, and copied answers all look different even when the number matches. For agents that spend money, send messages, or mutate databases, the working is where the risk lives.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Plan quality | Were the steps right, ordered sensibly, and complete — judged independently of outcome luck. | See failure table in section 9 |
| Step efficiency | Redundant calls, loops, over-retrieval: cost and latency spent per unit of progress. | See failure table in section 9 |
| Side effects | State-changing actions: correctness, reversibility, authorisation, and auditability of each. | See failure table in section 9 |

### 3.1 Plan quality
Were the steps right, ordered sensibly, and complete — judged independently of outcome luck. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Step efficiency
Redundant calls, loops, over-retrieval: cost and latency spent per unit of progress. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Side effects
State-changing actions: correctness, reversibility, authorisation, and auditability of each. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Trajectory &amp; tool-call evals deep dive: plan quality, step efficiency, side effects diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Plan quality</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Step efficiency</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Side effects</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Instrument every run as a trace of steps, then score at three levels. Outcome: task success against a verifiable end state (database row correct, ticket resolved), not against the agent's self-report. Process: plan quality (did the plan cover required subgoals?), tool-call precision and recall against a reference set of acceptable calls, argument accuracy, redundant-step rate, and recovery behaviour after tool errors. Cost: steps, tokens, wall-clock, and dollars per successful task. Because agents are stochastic, single runs mislead; the pass^k family captures consistency:

```
pass@k  = P(at least one success in k tries)     # capability ceiling
pass^k  = P(all k tries succeed) = p^k if independent  # reliability floor
tool precision = correct calls / all calls made
tool recall    = required calls made / required calls
```

At per-run success p = 0.9, pass^5 ≈ 0.59: a demo that works once fails two times in five across a work week. Production agents should be gated on pass^k for k = 3–5 on critical tasks. Reference trajectories must allow multiple valid paths — score against state assertions and constraints (no call to the refund tool above the authorised amount; confirmation step before any irreversible action) rather than exact sequence matching, which punishes legitimate variation. Side-effect checks deserve their own assertions: no emails sent to unintended recipients, no writes outside the sandbox scope, idempotency keys present on retried mutations. Slice results by task type, tool, and failure stage (planning, argument formation, execution, synthesis) so fixes target the stage that actually breaks.

## 6. Deep mechanism: what experts actually manage
Trajectory evals grade the path, not just the destination, because agents can reach right answers through dangerous or wasteful routes that will fail on the next task. Decompose scoring: goal completion, plan validity, tool-selection accuracy, argument correctness, step efficiency versus a reference trajectory, and side-effect safety (every write authorised, idempotent where required, and reversible or approved). Instrument trajectories as trees (subagents branch), and score with a mix of deterministic checks (schema validity, permission scope, duplicate writes) and judged rubrics (plan coherence). The PM artefact is a failure budget per class: how many redundant calls are acceptable is a cost decision; how many unauthorised writes are acceptable is zero.

Evaluation is measurement engineering: define the construct, build an instrument, calibrate it, report uncertainty, and pre-commit decisions. Most eval failures are not statistical but definitional — the team never agreed what quality means, for whom, at what stakes. Expert practice separates representative measurement from challenge testing, keeps human judgement in the loop where consequences are severe, and treats every judge, rubric and dataset as a versioned artefact with known error.

## 7. Formal model (KaTeX)
$$
\text{Efficiency}=\frac{\text{reference steps}}{\text{actual steps}},\qquad \text{side-effect risk}=\sum_i P(\text{error}_i)\times \text{blast radius}_i
$$

Efficiency below 1 quantifies waste; side-effect risk sums error probability times consequence across write actions.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a refunds agent is evaluated on 120 tasks, 5 runs each. Outcome success is 88% per run, so pass^5 ≈ 0.53 — far below the 90% consistency bar for autonomous refunds. Tool precision is 0.94 but recall is 0.81: the agent often skips the policy-lookup call and refunds from memory of the prompt. Median steps on successes is 6 versus a reference 4; 9% of runs call the payment tool twice without an idempotency key, a side-effect failure even when the customer is refunded correctly. Fixes: force policy lookup via a harness precondition, add idempotency keys, and cap steps at 12 with escalation. Per-run success rises to 95%, pass^5 to ~0.77, duplicate-payment calls to zero. Still short of autonomous bar, so launch is human-approved refunds with the trajectory shown to the approver.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical refund agent, 200 trajectories: task success 88%, but mean steps 11.4 versus reference 6 (efficiency 0.53), 18% of trajectories re-query the same order three or more times, and 2 trajectories issued duplicate refund calls saved only by idempotency keys. Fixing loop detection and caching order lookups cuts cost/task 31% with success unchanged. The duplicate-write near-miss becomes a deterministic CI check: any trajectory with two non-idempotent writes to the same entity fails the build regardless of outcome.

## 9. Comparisons, trade-offs and failure modes
| Eval level | Catches | Misses | Cost |
|---|---|---|---|
| Final answer only | Wrong outcomes | Lucky/reckless paths, side effects | Cheapest |
| Tool-call precision/recall | Wrong tool, bad arguments, skipped steps | Plan coherence, synthesis quality | Needs reference calls |
| State-assertion checks | Real-world correctness, forbidden effects | Inefficiency, near-misses | Needs sandboxed environment |
| Full trajectory rubric (judge/human) | Plan quality, recovery, reasoning | Scale; judge bias | Most expensive per run |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Exact-match brittleness | **Exact-match brittleness:** scoring against one golden sequence fails valid alternative paths and teaches the team to overfit the eval. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Success by side effect | **Success by side effect:** task completes but also emails the wrong customer or mutates extra records; without side-effect assertions this ships. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Retry masking | **Retry masking:** pass@k reported to leadership while users experience pass^1; quote the metric matching the deployment. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Unbounded loops | **Unbounded loops:** agents that retry forever inflate cost and latency; step, token, and dollar budgets are eval criteria, not afterthoughts. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Clean-room tools | **Clean-room tools:** eval tools that never error hide missing recovery logic; inject timeouts, malformed responses, and empty results. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Exact-match brittleness:** scoring against one golden sequence fails valid alternative paths and teaches the team to overfit the eval.
- **Success by side effect:** task completes but also emails the wrong customer or mutates extra records; without side-effect assertions this ships.
- **Retry masking:** pass@k reported to leadership while users experience pass^1; quote the metric matching the deployment.
- **Unbounded loops:** agents that retry forever inflate cost and latency; step, token, and dollar budgets are eval criteria, not afterthoughts.
- **Clean-room tools:** eval tools that never error hide missing recovery logic; inject timeouts, malformed responses, and empty results.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Threshold near observed score | Expand n or accept delay; do not move threshold | Launching on noise |
| Judge disagrees with humans on severe class | Humans decide severe class; judge for ranking | Automated blindness where it matters most |
| Aggregate passes, slice fails | Block or limited rollout excluding slice | Harming a segment invisibly |
| Score jumps suddenly | Suspect contamination or instrument change | Celebrating an artefact |

## 11. Code / artefact

```python
# Gate on lower confidence bound per slice, with paired comparison
import math
def lower_bound(p, n, z=1.96):
    se = math.sqrt(p * (1 - p) / n)
    return p - z * se

def gate(results, thresholds):
    verdicts = {}
    for slice_name, r in results.items():
        lb = lower_bound(r["success_rate"], r["n"])
        verdicts[slice_name] = {
            "point": r["success_rate"], "lower_95": round(lb, 4),
            "n": r["n"], "pass": lb >= thresholds[slice_name],
            "severe_rate": r["severe_rate"],
        }
    return verdicts  # ship only if every slice passes and severe rate is in budget
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| task success rate | Directly tied to plan quality and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| step efficiency | Directly tied to step efficiency and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| redundant-call rate | Directly tied to side effects and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| unauthorised/duplicate write count | Directly tied to plan quality and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost per successful trajectory | Directly tied to step efficiency and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Design an eval plan for a booking agent.** A: Verifiable end-state checks in a sandbox, tool precision/recall, forbidden-action assertions (no charge before confirmation), pass^5 on 100+ stratified tasks, cost per successful booking, slices by failure stage, go/no-go thresholds set before seeing results.
**Q: Success is 92% but users complain. Why?** A: Check pass^k consistency, tail latency, side effects, and whether success was self-reported rather than state-verified; also slice by task type — averages hide a broken segment.
**Q: How do you handle multiple valid paths?** A: Assert end state plus constraints and forbidden actions; use reference calls for precision/recall diagnostics, not as a rigid sequence gate.
**Q: Agent takes 14 steps where 5 suffice. Ship?** A: Only if cost, latency, and error-compounding stay within budget: each extra step multiplies failure probability and spend, so set an efficiency threshold alongside success.
**Q: What threshold gates launch?** A: Pre-registered, risk-tiered: e.g. pass^5 ≥90% and zero forbidden side effects for autonomous money movement; lower with human approval in the loop.

**Q: How large must your eval set be?** A: From the decision margin: to distinguish 85% from 87% needs roughly a thousand-plus items overall and adequate n per gated slice. State margins with every score.

**Q: When is LLM-as-judge sufficient?** A: For ranking, regression detection and high-volume screening after calibration (kappa, per-class recall, bias tests). Human adjudication remains for launch gates and severe failures.

**Q: How do you prevent eval gaming?** A: Frozen regression subsets, contamination canaries, rotating representative samples, and auditing sudden jumps. Optimising to the instrument is a governance failure, not a team failure.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Score 87% on n=400. Approximate 95% margin?

**Solution.** SE = sqrt(0.87x0.13/400) = 1.7 points; margin about plus/minus 3.3 points. An 85% gate is not proven passed.

**Problem 2.** Judge raw agreement 92% but failure recall 50%. Usable as launch gate?

**Solution.** No. With rare failures, raw agreement flatters. Gate on failure-class recall and kappa; use judge for screening with human review of flagged and sampled cases.

**Problem 3.** Two variants differ by 0.8 points on 600 paired items. Decide?

**Solution.** Use paired analysis (discordant pairs), check severe/slice effects and cost. A non-significant quality difference plus large cost saving can justify shipping; document the reasoning.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for trajectory & tool-call evals deep dive and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Score outcome, process, and cost — never the final answer alone.
- pass^k (all k succeed) measures reliability; p=0.9 → pass^5≈0.59.
- Tool precision = correct/all calls; recall = made/required calls.
- Assert end state + forbidden side effects; allow multiple valid paths.
- Inject tool errors; budget steps, tokens, and dollars per success.
- Split the bundle: Plan quality; Step efficiency; Side effects — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, NeurIPS 2023 Datasets and Benchmarks (arXiv:2306.05685) — position, verbosity and self-enhancement biases; agreement methodology.
- Cohen, A coefficient of agreement for nominal scales, Educational and Psychological Measurement, 1960 — kappa statistic.
- Primary practice sources to verify at use time: your model/provider evaluation documentation and internal incident/eval records; thresholds in this page are illustrative, not industry standards.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
