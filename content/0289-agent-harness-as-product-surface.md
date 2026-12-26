---
title: Agent harness as product surface
group: Latest — Dec 2026 update
order: 289
---

# Agent harness as product surface

The agent harness is the runtime scaffolding around a language model that turns it into an agent: the loop that calls the model, executes tools, manages state and context, enforces permissions, handles errors, and records traces. As a product surface, the harness is where reliability, safety, cost, and user experience are actually determined — the model proposes, but the harness disposes.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Agent harness as product surface flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Model proposes</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Harness checks</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Tools act</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Verify +</tspan><tspan x="550" dy="15">recover</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: The harness is the product surface around the model: loop, tools, state, policy, verification and recovery. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Two products using the identical model can differ enormously in quality because their harnesses differ. One retries intelligently, validates tool arguments, compacts context before it rots, and asks approval before irreversible actions; the other loops forever, burns budget, and fails silently. For PMs, this means the harness is not engineering plumbing beneath product concern — its behaviours are product decisions: what the agent may do unattended, what it must confirm, how it recovers, and what evidence it leaves.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### The loop

Turn limits, stopping conditions and step granularity decide whether the agent makes progress or burns budget. Small verifiable steps cost more calls but localise errors; giant steps are cheap until they fail opaquely.

### Tools as designed interfaces

Tool names, schemas, error messages and result shapes are UX for a model reader. Anthropic's tool-design guidance stresses designing for the agent's intent, returning high-signal results and testing tools with evals like any other interface.

### State and memory

What persists across steps, sessions and users — and what is deliberately forgotten — is a product decision with privacy and correctness consequences, not a database default.

### Verification

Deterministic checks, rubric graders and human approval placed at the right steps convert model confidence into evidence. Verification placement is the single strongest reliability lever after model choice.

### Permissions and sandboxing

Filesystem, network, credential and spend scopes bound the blast radius. Least privilege by default, explicit elevation for irreversible actions, and approval UX that shows consequences, not raw JSON.

### Observability and recovery

Traces of prompts, tool calls, costs and outcomes, plus retry, rollback and escalation paths. If you cannot replay a failure, you cannot fix it or defend it to an enterprise buyer.

## 3. How it works, formally

A harness typically comprises these components, each with product-level choices:

```
Loop:        perceive-plan-act-observe cycle, step limits, stop conditions
Tools:       registry, schemas, argument validation, timeouts, retries
State:       conversation/task state, checkpointing, resumability
Context:     assembly, compaction, retrieval injection, token budgets
Permissions: allowed actions, approval gates, sandbox boundaries
Recovery:    error handling, fallback paths, escalation to humans
Observability: traces of model calls, tool calls, costs, decisions
```

Product decisions live in every row. Step limits trade completeness against runaway cost. Approval gates trade autonomy against risk — payments, deletions, and external messages usually gate; reads and drafts usually do not. Context compaction strategy determines whether long tasks degrade gracefully. Retry policy decides whether a flaky tool becomes a brief delay or a failed task. Trace design determines whether failures are debuggable and auditable, which in regulated settings is a launch requirement, not a nicety.

Evaluate the harness, not just the model: task completion rate, steps per task, cost per successful task, recovery rate after tool errors, and approval-gate precision (how often gated actions were actually risky). A model upgrade tested inside a weak harness shows muted gains; harness improvements often beat model swaps on cost per successful task.

The quantitative core can be written compactly:

$$
P(\text{task success}) = \prod_{i=1}^{m} p_i \;\approx\; p^{m} \quad\text{for equal step reliability } p
$$

With $m$ sequential steps each succeeding with probability $p_i$, end-to-end success multiplies. At $p=0.95$ and $m=20$, success is about $0.36$; verification and recovery change the equation by catching and repairing failed steps instead of letting them compound. This is why harness work — checkpoints, verifiers, retries with new information — often beats a model upgrade.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: an operations agent resolves payment exceptions by reading case data, querying transaction systems, drafting resolutions, and executing refunds up to a limit. Harness decisions: refunds above 50 require human approval; every tool call is schema-validated and logged with case ID; step limit 25 with graceful handoff summary on exhaustion; context compacted by summarising resolved sub-cases; tool timeouts retry twice with backoff, then escalate. Measured over a hypothetical pilot of 1,000 cases: completion without human touch 62%, cost per resolved case down 45% versus manual handling, zero refunds above limit executed without approval, recovery from tool errors in 89% of affected tasks. The model was a commodity choice; the harness design produced the safety case and the economics.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a 12-step workflow at 96% per step succeeds $0.96^{12} \approx 61\%$ of the time. Add a verifier after every 4 steps that detects 90% of errors and a repair path that fixes 80% of detected errors: effective per-block failure falls from $1-0.96^4=15.1\%$ to about $15.1\% \times (1-0.9\times0.8)=4.3\%$, so three blocks succeed about $0.957^3 \approx 88\%$. The verifier costs extra calls; the PM question is whether 27 points of task success is worth that latency and spend — usually yes for anything user-visible.

## 5. Code and artefacts

```python
def run_agent(task, model, tools, policy, budget):
    state = init_state(task)
    while not state.done and budget.remaining() > 0:
        step = model.propose(state)              # stochastic
        verdict = policy.check(step, state)      # deterministic gate
        if verdict.needs_approval:
            step = request_human_approval(step)  # show consequences
        result = tools.execute(step, sandbox=True, idempotency_key=step.id)
        state = state.apply(result)
        trace.log(step, result, cost=budget.spent())
        if verifier.failed(state):
            state = recover(state)               # retry, rollback, escalate
    return state.outcome
```

Read the skeleton as a spec checklist: every line is a product decision someone must own. Note the idempotency key on execution, the approval gate before irreversible action, and verification inside the loop rather than after it. If a vendor demo cannot show you these lines in their system, you are buying a prompt, not a harness.

## 6. Options, comparisons and trade-offs

| Harness choice | Benefit | Cost/risk |
| --- | --- | --- |
| Tight step limits | Bounded cost, predictable | Complex tasks truncated |
| Generous autonomy | Speed, less human load | Error blast radius grows |
| Approval gates on risky actions | Safety, auditability | Friction, queue delays |
| Aggressive context compaction | Long tasks survive | Detail loss, subtle errors |
| Rich tracing | Debuggability, compliance | Storage cost, privacy handling |
| Minimal harness (raw loop) | Fast to build | Fragile, unmeasurable, unsafe |

Trade-off: harness sophistication versus time to first value. Start with the safety-critical subset — permissions, logging, step and budget limits, escalation — and add recovery and compaction sophistication as task length and volume grow. Skipping the safety subset to ship faster is borrowing against incident risk.

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Model-only evaluation:** benchmarking the model while the harness fails tasks.
- **Unbounded loops:** no step, time, or budget limits; runaway cost incidents.
- **Silent failure:** errors swallowed, user told the task completed.
- **Permission sprawl:** agent granted broad tool access for convenience.
- **Context rot ignored:** long tasks degrade with no compaction strategy.
- **No traces:** failures undebuggable, audits impossible, improvement guesswork.
- **Approval fatigue:** gating everything, so humans rubber-stamp without reading.
- **Retry storms:** naive retries multiplying load on a struggling dependency.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Spec the harness in the PRD with the same rigour as the feature: step budget, tool contracts, permission scopes, verification points, approval thresholds, trace retention and recovery behaviour. Price it too — verification and retries are COGS. Your roadmap should sequence harness capabilities (tracing first, then gates, then autonomy) because each unlocks the next safely.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Task success rate by slice | Outcome reliability | Gate autonomy increases on the weakest high-risk slice |
| Steps and cost per successful task | Harness efficiency | Alert when retries inflate cost without success gains |
| Verifier catch rate | Error localisation | Audit verifier false negatives weekly |
| Approval override rate | Trust calibration | Very low or very high both signal bad gate design |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify task success rate by slice — outcome reliability; enforce: gate autonomy increases on the weakest high-risk slice.
- Verify steps and cost per successful task — harness efficiency; enforce: alert when retries inflate cost without success gains.
- Verify verifier catch rate — error localisation; enforce: audit verifier false negatives weekly.
- Verify approval override rate — trust calibration; enforce: very low or very high both signal bad gate design.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Two teams use the same model; one agent is far more reliable. Why?**

Model answer: The harness: smaller verifiable steps, better tool contracts, state discipline, verification placement, permission scopes and recovery. Model capability sets the ceiling; the harness decides how close to it you operate and what failures cost. I would compare traces step by step before discussing a model swap.

Follow-up to expect: What would you instrument first? Per-step success, verifier catches, retry reasons and cost per successful task, sliced by task type.

**Q2. When is a workflow better than an agent loop?**

Model answer: When the path is knowable in advance, stakes are high or auditability matters: deterministic steps with model calls at defined points beat open-ended loops on cost, latency and predictability. Anthropic's guidance is to add agentic complexity only when evals show it pays.

Follow-up to expect: Give an example. Invoice processing: fixed extraction, validation and approval steps; reserve agent loops for exception handling.

### Rapid-fire follow-ups

**Q: "What is an agent harness and why should a PM care?"**
Model answer: the runtime around the model — loop, tools, state, permissions, recovery, traces — where reliability, safety, and cost are determined; its behaviours are product decisions.

**Q: "How would you evaluate an agent product?"**
Model answer: task completion, cost per successful task, steps per task, recovery rate, gate precision — measured on representative tasks, not model benchmarks alone.

**Q: "Where do you put approval gates?"**
Model answer: irreversible, high-value, or externally visible actions; reads and drafts flow freely; tune by measured gate precision.

**Q: "Model upgrade or harness improvement first?"**
Model answer: diagnose failure clusters from traces; if failures are loop, tool, or context issues, harness work wins on cost per successful task.

**Q: "How do you bound agent cost?"**
Model answer: step limits, token budgets, per-task cost ceilings, model routing by difficulty, and kill switches on anomaly.

## 10. Practice problems with solutions

**Problem 1.** Per-step reliability is 0.98 over 30 steps. End-to-end success?

Solution: $0.98^{30}\approx54.5\%$. Long chains need verification or step reduction, not optimism.

**Problem 2.** A verifier catches 95% of errors but adds 40% latency. When is it worth it?

Solution: When failure cost — refunds, rework, trust, compliance — exceeds latency cost on the affected slice; measure both per successful task.

**Problem 3.** Name three harness artefacts an enterprise buyer will ask for.

Solution: Trace/audit logs, permission and approval model, and eval evidence with version pins for model, prompt, tools and harness.

## 11. Cheat sheet

- Harness = loop, tools, state, context, permissions, recovery, traces.
- Model proposes, harness disposes; harness behaviour is product behaviour.
- Evaluate cost per successful task, completion, recovery, gate precision.
- Safety subset first: permissions, logging, limits, escalation.
- Approval gates on irreversible/high-value actions; avoid gate fatigue.
- Diagnose failures from traces before buying a bigger model.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (The loop, Tools as designed interfaces, State and memory, Verification, Permissions and sandboxing, Observability and recovery); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- Anthropic, Writing Effective Tools for Agents: [https://www.anthropic.com/engineering/writing-tools-for-agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- Yao et al., ReAct: [https://arxiv.org/abs/2210.03629](https://arxiv.org/abs/2210.03629)
