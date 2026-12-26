---
title: Trajectory & tool-call evals deep dive: plan quality, step efficiency, side effects
group: Latest — Dec 2026 update
order: 372
---
# Trajectory & tool-call evals deep dive: plan quality, step efficiency, side effects

> L9. Evals as product specification (2026)

## Definition
Trajectory evals grade an agent's whole path to an outcome — the plan it formed, the tools it called, the arguments it passed, the order and number of steps, and the side effects it caused — rather than only the final answer. Tool-call evals are the step-level component: was the right tool chosen, with valid and correct arguments, at the right time, and was its result used correctly? A trajectory can end in a correct answer via a dangerous route (deleting then recreating a record) or fail despite sound reasoning because one API returned an error. Final-answer scoring alone cannot distinguish luck, recklessness, and competence.

## Intuition
Grading only the final answer is marking a maths exam by the last line. Trajectory evals read the working: elegant short solutions, brute-force thrashing, and copied answers all look different even when the number matches. For agents that spend money, send messages, or mutate databases, the working is where the risk lives.

## Diagram

```text
plan -> tool choice -> arguments -> order -> side effects -> result
  |        |             |           |           |            |
  +--------+---- grade every step, not just the ending ------+
```

Primary source: Yao et al., tau-bench, https://arxiv.org/html/2406.12045

## How it works / Formal theory
Instrument every run as a trace of steps, then score at three levels. Outcome: task success against a verifiable end state (database row correct, ticket resolved), not against the agent's self-report. Process: plan quality (did the plan cover required subgoals?), tool-call precision and recall against a reference set of acceptable calls, argument accuracy, redundant-step rate, and recovery behaviour after tool errors. Cost: steps, tokens, wall-clock, and dollars per successful task. Because agents are stochastic, single runs mislead; the pass^k family captures consistency:

```
pass@k  = P(at least one success in k tries)     # capability ceiling
pass^k  = P(all k tries succeed) = p^k if independent  # reliability floor
tool precision = correct calls / all calls made
tool recall    = required calls made / required calls
```

At per-run success p = 0.9, pass^5 ≈ 0.59: a demo that works once fails two times in five across a work week. Production agents should be gated on pass^k for k = 3–5 on critical tasks. Reference trajectories must allow multiple valid paths — score against state assertions and constraints (no call to the refund tool above the authorised amount; confirmation step before any irreversible action) rather than exact sequence matching, which punishes legitimate variation. Side-effect checks deserve their own assertions: no emails sent to unintended recipients, no writes outside the sandbox scope, idempotency keys present on retried mutations. Slice results by task type, tool, and failure stage (planning, argument formation, execution, synthesis) so fixes target the stage that actually breaks.

## Worked example
Hypothetical: a refunds agent is evaluated on 120 tasks, 5 runs each. Outcome success is 88% per run, so pass^5 ≈ 0.53 — far below the 90% consistency bar for autonomous refunds. Tool precision is 0.94 but recall is 0.81: the agent often skips the policy-lookup call and refunds from memory of the prompt. Median steps on successes is 6 versus a reference 4; 9% of runs call the payment tool twice without an idempotency key, a side-effect failure even when the customer is refunded correctly. Fixes: force policy lookup via a harness precondition, add idempotency keys, and cap steps at 12 with escalation. Per-run success rises to 95%, pass^5 to ~0.77, duplicate-payment calls to zero. Still short of autonomous bar, so launch is human-approved refunds with the trajectory shown to the approver.

## Comparisons & trade-offs
| Eval level | Catches | Misses | Cost |
|---|---|---|---|
| Final answer only | Wrong outcomes | Lucky/reckless paths, side effects | Cheapest |
| Tool-call precision/recall | Wrong tool, bad arguments, skipped steps | Plan coherence, synthesis quality | Needs reference calls |
| State-assertion checks | Real-world correctness, forbidden effects | Inefficiency, near-misses | Needs sandboxed environment |
| Full trajectory rubric (judge/human) | Plan quality, recovery, reasoning | Scale; judge bias | Most expensive per run |

## Failure modes & traps
- **Exact-match brittleness:** scoring against one golden sequence fails valid alternative paths and teaches the team to overfit the eval.
- **Success by side effect:** task completes but also emails the wrong customer or mutates extra records; without side-effect assertions this ships.
- **Retry masking:** pass@k reported to leadership while users experience pass^1; quote the metric matching the deployment.
- **Unbounded loops:** agents that retry forever inflate cost and latency; step, token, and dollar budgets are eval criteria, not afterthoughts.
- **Clean-room tools:** eval tools that never error hide missing recovery logic; inject timeouts, malformed responses, and empty results.

## Interview follow-ups
**Q: Design an eval plan for a booking agent.** A: Verifiable end-state checks in a sandbox, tool precision/recall, forbidden-action assertions (no charge before confirmation), pass^5 on 100+ stratified tasks, cost per successful booking, slices by failure stage, go/no-go thresholds set before seeing results.
**Q: Success is 92% but users complain. Why?** A: Check pass^k consistency, tail latency, side effects, and whether success was self-reported rather than state-verified; also slice by task type — averages hide a broken segment.
**Q: How do you handle multiple valid paths?** A: Assert end state plus constraints and forbidden actions; use reference calls for precision/recall diagnostics, not as a rigid sequence gate.
**Q: Agent takes 14 steps where 5 suffice. Ship?** A: Only if cost, latency, and error-compounding stay within budget: each extra step multiplies failure probability and spend, so set an efficiency threshold alongside success.
**Q: What threshold gates launch?** A: Pre-registered, risk-tiered: e.g. pass^5 ≥90% and zero forbidden side effects for autonomous money movement; lower with human approval in the loop.

## Cheat sheet
- Score outcome, process, and cost — never the final answer alone.
- pass^k (all k succeed) measures reliability; p=0.9 → pass^5≈0.59.
- Tool precision = correct/all calls; recall = made/required calls.
- Assert end state + forbidden side effects; allow multiple valid paths.
- Inject tool errors; budget steps, tokens, and dollars per success.
