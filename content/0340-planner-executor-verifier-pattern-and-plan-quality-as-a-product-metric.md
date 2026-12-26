---
title: Planner–executor–verifier pattern and plan quality as a product metric
group: Latest — Dec 2026 update
order: 340
---

# Planner–executor–verifier pattern and plan quality as a product metric

The planner–executor–verifier pattern separates three roles that a single agent usually blurs: a **planner** that produces an explicit, inspectable plan before acting; an **executor** that carries out plan steps with tools; and a **verifier** that independently checks whether the outcome satisfies the goal and constraints. The separation makes plans approvable, priceable and auditable before irreversible actions occur, and makes plan quality itself a measurable product metric rather than an invisible internal monologue.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Planner–executor–verifier pattern and plan quality as a product metric flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Planner</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Plan quality</tspan><tspan x="240" dy="15">check</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Executor</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Verifier</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Planner-executor-verifier separates deciding, doing and checking; plan quality becomes a measurable product metric. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Construction separates architect, builder and inspector for a reason: each catches errors the others are motivated to miss. An agent that plans, acts and grades itself in one stream tends to rationalise its own first idea and declare success at the first plausible stopping point. Splitting roles creates checkpoints where a human, a cheaper model, or deterministic checks can intervene — before money moves, messages send, or records change. The cost is latency and coordination, so the pattern earns its place where actions are consequential, multi-step, or regulated, not for drafting a haiku.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Plan representation

Steps with dependencies, inputs, expected outputs and verification points. Plans as data, not prose, enable checking and replanning.

### Plan quality metrics

Coverage, feasibility, ordering, risk placement and cost estimate accuracy, graded before execution on golden tasks.

### Executor discipline

Follow plan, report deviations, replan on evidence rather than improvising silently.

### Verifier independence

Separate context or model for checking; shared-context verifiers inherit planner blind spots.

### Replanning triggers

Tool failure, new information, budget pressure and verifier rejection, with replan budgets to prevent thrash.

### Human plan approval

For consequential tasks, users approve the plan before execution — cheaper and clearer than approving each step.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
P(\text{success}) = P(\text{adequate plan}) \times P(\text{faithful execution}) \times P(\text{verification catches residual error})
$$

Decomposition tells you where to invest: better planning, execution reliability or verification coverage. Plan approval UX converts the first term into shared human-agent commitment.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Instrument the three roles separately in dashboards. Planner health shows in acceptance and edit-distance trends; executor health in step failure and retry rates; verifier health in catch rate and false-rejection rate measured against sampled human judgement. Review verifier rejections weekly — they are a labelled dataset of near-misses that should feed planner improvements and eval cases. Watch approval behaviour too: if median plan-review time falls to two seconds, users have stopped reading, and the approval gate is decorative. Shorten plans, highlight irreversible steps more aggressively, or reduce approval frequency to restore real scrutiny.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: an accounts-payable agent. Planner proposes: extract invoice, match purchase order, check duplicate payment, verify bank details unchanged, schedule payment — flagging bank-detail change as an approval point. Executor runs steps; verifier independently reconciles amount, PO and ledger entry. Over a hypothetical 5,000 invoices/month: plan acceptance without edit 86%, replan rate 9% (mostly missing POs), verified completion 97.5%, and duplicate payments caught 23 versus 4 under a single-agent baseline. Added latency is 20 seconds per invoice, irrelevant in batch processing; added cost is USD 0.06/invoice against a hypothetical average duplicate loss of USD 1,900. The verifier's independence shows in the data: when it shared the executor's reasoning trace in an experiment, catch rate fell by a third.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: adequate plans 88%, execution fidelity 93%, verifier catches 80% of residual errors. Raw success $0.88\times0.93\approx81.8\%$; with verification and repair of caught errors at 70% fix rate, effective success rises to roughly 90% (teaching arithmetic). Measuring plan adequacy separately revealed most failures were missing verification steps in plans, fixable in planner prompts and templates.

## 5. Code and artefacts

```python
plan = planner.create(task)                 # steps, deps, checks
score = plan_grader.grade(plan, task)       # coverage, feasibility
if score < threshold or task.consequential:
    plan = await approve_or_revise(plan)    # human sees plan first
result = executor.run(plan, report_deviations=True)
verdict = verifier.check(task, plan, result)  # independent context
```

Plan grading before execution and independent verification after. Log plan scores against outcomes to calibrate the grader; a plan metric that does not predict success is decoration.

## 6. Options, comparisons and trade-offs

| Architecture | Pre-action approval | Error catching | Latency/cost | Fits |
|---|---|---|---|---|
| Single reactive agent | None | Self-check only | Lowest | Low-stakes, reversible |
| Planner + executor | Yes | Plan review | Medium | Consequential multi-step |
| Planner–executor–verifier | Yes | Plan + outcome, independent | Highest | Regulated, irreversible, audited |
| Fixed workflow + LLM steps | By design | Deterministic checks | Predictable | Stable processes |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Rubber-stamp verifier:** same model, same context, asked "did you do well?" — agreement is not verification.
- **Plan theatre:** beautiful plan, executor improvises anyway; no step-level adherence checking.
- **Approval fatigue:** users approve 30-step plans unread; surface only irreversible/costly steps for real review.
- **Replan loops:** planner and verifier bounce a task indefinitely; cap replans and escalate with the disagreement summarised.
- **Criteria written after execution:** acceptance defined to match whatever happened, guaranteeing a pass.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Require plan-quality metrics in agent reviews, design plan-approval UX for consequential work and fund verifier independence. Track replan reasons as product insight into task ambiguity.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Plan adequacy rate | Planning quality | Graded pre-execution on samples |
| Execution deviation rate | Fidelity | Deviations classified by cause |
| Verifier catch and false-alarm rates | Checking value | Calibrate against human audit |
| Replans per task | Stability | Thrash indicates ambiguity or brittle plans |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify plan adequacy rate — planning quality; enforce: graded pre-execution on samples.
- Verify execution deviation rate — fidelity; enforce: deviations classified by cause.
- Verify verifier catch and false-alarm rates — checking value; enforce: calibrate against human audit.
- Verify replans per task — stability; enforce: thrash indicates ambiguity or brittle plans.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Why separate planner and verifier?**

Model answer: Shared context shares blind spots; independent verification catches plan and execution errors the producer rationalises. Separation costs tokens and buys reliability where stakes justify.

Follow-up to expect: When skip? Low-stakes reversible tasks with deterministic checks.

**Q2. Plan approval UX: when and how?**

Model answer: Consequential, long or costly tasks; show steps, costs, risks and decision points with edit capability. Approval of plan beats approval of every step.

Follow-up to expect: Fatigue control? Tier by risk and novelty; learn from edits.

### Rapid-fire follow-ups

**Q: When is this pattern overkill?** A: Reversible, low-cost, single-step tasks. Separation pays when errors are expensive, actions irreversible, or audit is required.

**Q: How do you make the verifier genuinely independent?** A: Different prompt/model/method, deterministic checks where possible, evidence without the executor's narrative, and criteria fixed before execution.

**Q: How do you measure plan quality?** A: Acceptance-without-edit rate, edit distance to approved plan, cost-estimate accuracy, and downstream replan/failure attributed to plan defects.

**Q: What triggers a replan versus a retry?** A: Retry for transient step failure; replan when assumptions break — missing inputs, changed constraints, verifier rejection of approach.

**Q: How do you present plans to users?** A: Outcome-level steps, highlighted irreversible actions and costs, editable in place, with detail expandable on demand.

## 10. Practice problems with solutions

**Problem 1.** Plans adequate 80%, execution 95%. Success ceiling before verification?

Solution: $0.8\times0.95=76\%$. Planning is the lever.

**Problem 2.** Verifier false alarms 30%. Consequence?

Solution: Repair thrash and ignored warnings; calibrate thresholds and grader quality.

**Problem 3.** Executor improvises around failing step silently. Rule?

Solution: Report deviation and replan explicitly; silent improvisation breaks audit.

## 11. Cheat sheet

- Planner proposes, executor acts, verifier independently judges against pre-set criteria.
- Plan acceptance, replan rate and verified completion are product metrics.
- Verifier independence: separate context/method, deterministic checks first.
- Cap replans; escalate disagreements, do not loop.
- Worth it when irreversibility × cost × audit need is high.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Plan representation, Plan quality metrics, Executor discipline, Verifier independence, Replanning triggers, Human plan approval); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Wang et al., Plan-and-Solve Prompting: [https://arxiv.org/abs/2305.04091](https://arxiv.org/abs/2305.04091)
- Yao et al., Tree of Thoughts: [https://arxiv.org/abs/2305.10601](https://arxiv.org/abs/2305.10601)
- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
