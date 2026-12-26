---
title: Multi-agent cost, latency & reliability maths: when a single agent wins
group: Latest — Dec 2026 update
order: 344
---
# Multi-agent cost, latency & reliability maths: when a single agent wins

## Definition

Multi-agent cost, latency and reliability maths is the quantitative discipline of deciding whether splitting work across agents beats one strong agent. Each added agent multiplies token spend (its context, reasoning and output, plus coordination overhead), adds latency (serially if sequential, partially hidden if parallel), and compounds failure probability unless it brings genuinely independent capability or verification. The PM skill is modelling expected success and cost per successful task for each architecture, then killing designs that cannot beat the single-agent baseline in evals.

## Intuition

Every extra agent is an extra employee in a meeting: sometimes the specialist saves the project, often the meeting just gets longer and the message gets garbled in relay. Intuition misleads because demos showcase the specialist-save case. Arithmetic is less sentimental: if three agents each succeed 90% of the time and all must succeed, the chain succeeds about 73% — worse than one agent at 85%. Multi-agent designs win through parallelism, specialisation, context isolation or verification, and each mechanism must be priced, not asserted.

## Diagram

```text
single agent:  cost C, latency L, reliability R
multi-agent:   sum of agents + coordination + failure modes
  wins only if specialisation gain > coordination overhead
```

## How it works / Formal theory

Model three quantities per architecture. Reliability: serial dependence multiplies success probabilities; redundancy (majority vote, verifier) can raise it if errors are independent — the key caveat, since same-model agents correlate. Latency: sequential chains sum, parallel branches take the maximum plus coordination. Cost: sum all agents' tokens plus retries, divided by success probability to get cost per success, the only cost figure that matters commercially.

```
serial success   P = p1 x p2 x ... x pn
parallel latency L = L_coord + max(L1..Ln) + L_merge
cost per success   = (sum of all agent + retry costs) / P(success)
break-even: multi-agent wins iff
  value x (P_multi - P_single) > cost_multi - cost_single
  and latency and risk constraints still hold
```

Worked sensitivities matter more than point estimates: if worker accuracy drops 5 points, or routing accuracy is 90% rather than 98%, does the architecture still win? Set agent-count budgets per task tier — a support reply may afford two agents, a research report ten. Require every multi-agent proposal to report the single-agent baseline on the same eval set; "better than nothing" is not a comparison. Also count hidden costs: eval maintenance per agent, trace debugging time, and the coordination prompts that grow with every added role.

## Worked example

Hypothetical: a contract-review feature. Single strong agent: 84% of reviews pass lawyer spot-check, $0.90/review, 70s latency. Cost per accepted review: $1.07. Five-agent design (extract, clause-check, risk, summarise, verify): each stage 93–97% accurate, chain success 88%, $2.60/review, 150s sequential. Cost per accepted: $2.95. Quality lift is 4 points for 2.8× cost — justified only if a missed clause is very expensive. Redesign: keep single agent, add only a verifier on high-risk clauses (30% of contracts): success 90%, average cost $1.25, cost per accepted $1.39. The maths kills the impressive architecture and funds the boring one, which is frequently the correct PM outcome.

## Comparisons & trade-offs

| Architecture | Success driver | Cost profile | Latency | Wins when |
|---|---|---|---|---|
| Single agent | Model strength, context | 1× | Lowest | Coherent tasks, tight budgets |
| Supervisor + workers | Specialisation, parallelism | 2–4× | Parallel hides much | Heterogeneous subtasks |
| Serial chain | Stage specialisation | Sum of stages | Sum of stages | Each stage near-deterministic |
| Generator + verifier | Independent checking | ~1.5–2× | +verifier time | Verifiable, high-stakes |
| Debate/panel | Diverse judgement | 3×+ | Rounds multiply | Contestable decisions |

## Failure modes & traps

- **Multiplying failure, calling it robustness:** serial agents each "mostly right" produce a mostly-wrong chain.
- **Correlated redundancy:** three same-model agents vote; shared blind spot wins 3–0.
- **Cost per call instead of per success:** cheap agents that fail often are expensive.
- **Ignoring coordination tokens:** supervisor re-reading all worker outputs can exceed worker cost.
- **No single-agent baseline:** multi-agent compared against last year's weak model, not today's strong one.

## Interview follow-ups

**Q: Defend a multi-agent design with numbers.** A: State baseline success/cost/latency, the mechanism of improvement (parallelism, specialisation, verification), modelled chain success, cost per success, and the eval that will confirm it.

**Q: When does a single agent win?** A: Coherent sequential tasks, tight latency/cost budgets, small context, or when added agents share the same model and information — correlation without independence.

**Q: How does parallelism change the maths?** A: Latency becomes max-plus-coordination instead of sum, but cost still sums and merge errors enter; success still multiplies across required branches.

**Q: What budgets do you set?** A: Max agents, tokens, wall-clock and retries per task tier, enforced by the harness with graceful degradation on breach.

**Q: How do retries affect the model?** A: They raise success toward 1-(1-p)^k for independent transient failures but multiply cost and latency; cap them and count them in cost per success.

## Operating notes

Institutionalise the maths in architecture reviews. Every multi-agent proposal should arrive with the single-agent baseline, the modelled chain success, cost per success at expected volume, and the sensitivity that would flip the decision. Track forecast versus actual after launch; teams that predicted 90% success and shipped 74% learn calibration only if the forecast was written down. Re-run the comparison whenever a materially stronger base model lands, since single-agent baselines improve on their own and yesterday's justified orchestration can become today's overhead without any code changing.

## Cheat sheet

- Serial success multiplies; redundancy helps only with independent errors.
- Cost per successful task is the headline, never cost per call.
- Parallel: latency = max + coordination; cost still sums.
- Every multi-agent proposal needs a same-evals single-agent baseline.
- Agent-count, token and time budgets per task tier, enforced in the harness.
