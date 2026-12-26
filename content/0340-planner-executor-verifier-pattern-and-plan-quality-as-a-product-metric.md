---
title: Planner–executor–verifier pattern and plan quality as a product metric
group: Latest — Dec 2026 update
order: 340
---
# Planner–executor–verifier pattern and plan quality as a product metric

## Definition

The planner–executor–verifier pattern separates three roles that a single agent usually blurs: a **planner** that produces an explicit, inspectable plan before acting; an **executor** that carries out plan steps with tools; and a **verifier** that independently checks whether the outcome satisfies the goal and constraints. The separation makes plans approvable, priceable and auditable before irreversible actions occur, and makes plan quality itself a measurable product metric rather than an invisible internal monologue.

## Intuition

Construction separates architect, builder and inspector for a reason: each catches errors the others are motivated to miss. An agent that plans, acts and grades itself in one stream tends to rationalise its own first idea and declare success at the first plausible stopping point. Splitting roles creates checkpoints where a human, a cheaper model, or deterministic checks can intervene — before money moves, messages send, or records change. The cost is latency and coordination, so the pattern earns its place where actions are consequential, multi-step, or regulated, not for drafting a haiku.

## Diagram

```text
planner --> plan --> executor --> result --> verifier
   ^                                            | pass/fail
   +-------------- replan on failure -----------+
```

## How it works / Formal theory

The planner emits a structured plan: steps, dependencies, tools, expected inputs/outputs, cost estimate, risks, and approval points. Execution proceeds step by step, logging actual versus planned. The verifier — ideally independent in prompt, model or method, and including deterministic checks where possible (schema validation, balance reconciliation, test suites) — judges completion against acceptance criteria written before execution. Replanning triggers are explicit: step failure, new information, budget breach, or verifier rejection with reasons fed back to the planner.

```
plan acceptance rate   = plans approved without edit / plans proposed
replan rate            = tasks replanned >=1 time / total tasks
verified completion    = tasks passing verifier / tasks claimed complete
plan quality score     = f(step necessity, ordering, coverage of constraints,
                           cost estimate accuracy)
cost(task) = planner + executor steps + verifier + replans x (planner+executor)
```

Plan quality can be scored offline against reference plans and online via edit distance between proposed and approved plans: if users routinely delete step 3, the planner has a systematic flaw. Verifier independence is the crux — a verifier sharing the executor's context and incentives becomes a rubber stamp. Give it the goal, criteria and evidence, not the executor's self-justifying narrative. Approval UX matters equally: show the plan at the right altitude (outcomes and irreversible steps, not 40 tool calls), with edit-in-place rather than approve/reject only.

## Worked example

Hypothetical: an accounts-payable agent. Planner proposes: extract invoice, match purchase order, check duplicate payment, verify bank details unchanged, schedule payment — flagging bank-detail change as an approval point. Executor runs steps; verifier independently reconciles amount, PO and ledger entry. Over a hypothetical 5,000 invoices/month: plan acceptance without edit 86%, replan rate 9% (mostly missing POs), verified completion 97.5%, and duplicate payments caught 23 versus 4 under a single-agent baseline. Added latency is 20 seconds per invoice, irrelevant in batch processing; added cost is $0.06/invoice against a hypothetical average duplicate loss of $1,900. The verifier's independence shows in the data: when it shared the executor's reasoning trace in an experiment, catch rate fell by a third.

## Comparisons & trade-offs

| Architecture | Pre-action approval | Error catching | Latency/cost | Fits |
|---|---|---|---|---|
| Single reactive agent | None | Self-check only | Lowest | Low-stakes, reversible |
| Planner + executor | Yes | Plan review | Medium | Consequential multi-step |
| Planner–executor–verifier | Yes | Plan + outcome, independent | Highest | Regulated, irreversible, audited |
| Fixed workflow + LLM steps | By design | Deterministic checks | Predictable | Stable processes |

## Failure modes & traps

- **Rubber-stamp verifier:** same model, same context, asked "did you do well?" — agreement is not verification.
- **Plan theatre:** beautiful plan, executor improvises anyway; no step-level adherence checking.
- **Approval fatigue:** users approve 30-step plans unread; surface only irreversible/costly steps for real review.
- **Replan loops:** planner and verifier bounce a task indefinitely; cap replans and escalate with the disagreement summarised.
- **Criteria written after execution:** acceptance defined to match whatever happened, guaranteeing a pass.

## Interview follow-ups

**Q: When is this pattern overkill?** A: Reversible, low-cost, single-step tasks. Separation pays when errors are expensive, actions irreversible, or audit is required.

**Q: How do you make the verifier genuinely independent?** A: Different prompt/model/method, deterministic checks where possible, evidence without the executor's narrative, and criteria fixed before execution.

**Q: How do you measure plan quality?** A: Acceptance-without-edit rate, edit distance to approved plan, cost-estimate accuracy, and downstream replan/failure attributed to plan defects.

**Q: What triggers a replan versus a retry?** A: Retry for transient step failure; replan when assumptions break — missing inputs, changed constraints, verifier rejection of approach.

**Q: How do you present plans to users?** A: Outcome-level steps, highlighted irreversible actions and costs, editable in place, with detail expandable on demand.

## Operating notes

Instrument the three roles separately in dashboards. Planner health shows in acceptance and edit-distance trends; executor health in step failure and retry rates; verifier health in catch rate and false-rejection rate measured against sampled human judgement. Review verifier rejections weekly — they are a labelled dataset of near-misses that should feed planner improvements and eval cases. Watch approval behaviour too: if median plan-review time falls to two seconds, users have stopped reading, and the approval gate is decorative. Shorten plans, highlight irreversible steps more aggressively, or reduce approval frequency to restore real scrutiny.

## Cheat sheet

- Planner proposes, executor acts, verifier independently judges against pre-set criteria.
- Plan acceptance, replan rate and verified completion are product metrics.
- Verifier independence: separate context/method, deterministic checks first.
- Cap replans; escalate disagreements, do not loop.
- Worth it when irreversibility × cost × audit need is high.
