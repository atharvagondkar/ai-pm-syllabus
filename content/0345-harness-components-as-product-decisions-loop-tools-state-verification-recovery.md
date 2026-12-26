---
title: Harness components as product decisions: loop, tools, state, verification, recovery
group: Latest — Dec 2026 update
order: 345
---

# Harness components as product decisions: loop, tools, state, verification, recovery

The harness is everything around the model that turns text generation into a product: the agent loop (how steps iterate and when they stop), tool definitions and execution, state and memory management, context assembly, verification checks, permission and approval gates, retries and recovery, logging and tracing. "Model + harness = product" is the operative equation: the same model performs dramatically differently in two harnesses, and most harness choices are product decisions about reliability, cost, safety and user experience — not implementation details to leave to chance.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Harness components as product decisions: loop, tools, state, verification, recovery flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Loop</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Tools</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">State</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Verify +</tspan><tspan x="550" dy="15">recover</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Split harness components as product decisions: loop, tools, state, verification and recovery each carry roadmap weight. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A race engine does not win races by itself; chassis, tyres, pit crew and race strategy decide whether power becomes lap times or a crash. Teams that attribute all quality to the model keep swapping engines while the steering is broken. When users say "the AI is unreliable", the cause is usually harness-level: no step limit so it loops, tools with vague descriptions so it miscalls, no verification so errors ship, no recovery so one timeout kills a ten-minute task. PMs who can name and tune harness components can improve products without waiting for a better model.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Loop design

Step granularity, turn budgets, stopping conditions and replanning triggers. The loop is the product's control system.

### Tool layer

Contracts, schemas, error shapes, idempotency and permission scopes. Tool quality caps agent quality.

### State management

Checkpointing, memory, context curation and resumability across interruptions.

### Verification

Deterministic checks, graders and approvals placed where errors are cheapest to catch.

### Recovery

Retry with new information, rollback, compensation, escalation and graceful degradation.

### Observability

Traces, costs and quality signals binding all components into attributable evidence.

## 3. How it works, formally

Decompose the harness into decision areas, each with metrics. **Loop:** max steps, stopping rules, replan triggers; watch steps-per-task distribution and loop rate. **Tools:** selection, descriptions, schemas, error messages returned to the model; watch tool-call success and wrong-tool rate. **Context/state:** what enters the window, compaction policy, memory; watch post-compaction errors. **Verification:** deterministic checks, verifier agents, human approval points; watch defect escape rate. **Recovery:** retry budgets, fallbacks, checkpointing; watch recovery rate after induced failures. **Permissions:** sandboxing, approval scopes; watch blocked-action and incident rates.

```
task success = f(model capability, loop policy, tool quality,
                 context quality, verification, recovery)
steps per task, cost per success, recovery rate,
defect escape rate, approval burden = harness health dashboard
```

Each component trades against the others: more verification raises success and latency; larger tool sets raise capability and wrong-tool errors; aggressive compaction cuts cost and continuity. The PM's job is setting these dials per task tier — a coding agent, a support agent and a payments agent should have visibly different harness configurations — and treating changes to any dial as a product release with eval gates, not a silent tweak. Tracing is the prerequisite: without per-step logs of context, tool calls and decisions, harness tuning is superstition.

The quantitative core can be written compactly:

$$
\text{Harness quality} = \min(\text{loop}, \text{tools}, \text{state}, \text{verification}, \text{recovery}) \; \text{in effect}
$$

Weakest-component dominance: brilliant tools with no recovery, or verification with broken state, still fail users. Audit harness components separately and fund the minimum term.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Assign an owner for harness configuration per product, with the same seriousness as API ownership. Maintain a harness changelog linked to eval results so quality movements can be attributed months later. Build a harness dashboard beside the model dashboard: steps per task, loop rate, tool error rate, recovery rate, approval burden and cost per success, sliced by task type. When incidents occur, classify them by harness component in the postmortem — loop, tools, state, verification, recovery, permissions — because the distribution of incident classes tells you where the next reliability investment belongs.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: two teams ship the same model for invoice processing. Team A's harness: 50-step limit, 23 tools with one-line descriptions, no verification, retries unlimited. Result: 71% task success, median 14 steps, cost USD 0.42/invoice, occasional duplicate payments. Team B: 12-step limit with replan, 8 curated tools with examples and precise error messages, deterministic duplicate-check before payment, retry budget of 2 with escalation. Result: 93% success, median 6 steps, USD 0.19/invoice, zero duplicates in the trial. Same model, same prompts in spirit — the harness is the product difference, and Team B's advantage is entirely in decisions a PM can specify, measure and defend.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: agent success 74%. Component audit: loop fine, tools 96% success, state loss on interruption 8% of long tasks, verification catches only 40% of errors, recovery succeeds 50%. Fixing checkpointing and verifier coverage lifts success to 86% without model change (teaching numbers). Component decomposition directs the roadmap.

## 5. Code and artefacts

```yaml
harness_spec:
  loop: {max_steps: 25, replan_on: [tool_failure, new_evidence]}
  tools: {idempotency: required, scopes: least_privilege}
  state: {checkpoint: every_step, resume: tested_weekly}
  verification: {deterministic: [schema, policy], grader: rubric_v4}
  recovery: {retry: with_new_information, rollback: compensating_actions}
  observability: {traces: full, versions: pinned, cost: per_task}
```

Harness spec as a versioned product artefact reviewed like an API contract. Each line maps to eval cases: kill-and-resume, injection, verifier catch rate, recovery success.

## 6. Options, comparisons and trade-offs

| Component | Tighten it | Loosen it | Metric |
|---|---|---|---|
| Loop/step limit | Predictable cost, may stop early | Completes hard tasks, loops | Steps/task, loop rate |
| Tool set size | Fewer wrong calls | Broader capability | Wrong-tool rate |
| Verification | Fewer escaped defects, slower | Faster, riskier | Defect escape rate |
| Approvals | Safer, more friction | Smoother, more incidents | Approval burden, incidents |
| Compaction | Cheaper, forgetful | Faithful, expensive | Post-compaction errors |
| Retries | Resilient, costlier | Fails fast | Recovery rate |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Model-blaming:** swapping models while tool descriptions, limits and checks stay broken.
- **Unbounded loops:** no step/token/time budget; a confused agent burns money until a human notices.
- **Tool sprawl:** 60 tools, overlapping descriptions; selection accuracy collapses.
- **Verification as vibes:** asking the model "are you sure?" instead of deterministic checks on consequential actions.
- **Silent harness changes:** prompt/tool/loop tweaks shipped without evals, quality drifts unexplained.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Roadmap harness components explicitly with component-level metrics. Refuse model-upgrade proposals that skip harness audit; the minimum term usually lives there.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Component-level success decomposition | Where reliability leaks | Fund the minimum term |
| Resume success after interruption | State quality | Crash-tested on cadence |
| Verifier catch rate | Verification value | Calibrated against audit |
| Recovery success rate | Failure handling | By failure class |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify component-level success decomposition — where reliability leaks; enforce: fund the minimum term.
- Verify resume success after interruption — state quality; enforce: crash-tested on cadence.
- Verify verifier catch rate — verification value; enforce: calibrated against audit.
- Verify recovery success rate — failure handling; enforce: by failure class.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Model or harness investment next?**

Model answer: Decompose failures by component; if errors are tool, state, verification or recovery failures, harness work beats model upgrades on cost and speed.

Follow-up to expect: Evidence? Trace-based error taxonomy with counts and costs.

**Q2. What belongs in a harness spec?**

Model answer: Loop budgets, tool contracts and scopes, state and checkpointing, verification placement, recovery behaviour and observability — each with metrics and owners.

Follow-up to expect: Review cadence? Every model or autonomy change.

### Rapid-fire follow-ups

**Q: Why did the same model perform differently in two products?** A: Harness differences — loop limits, tool quality, context assembly, verification, recovery and permissions. Model capability is an input, not the product.

**Q: Which harness dials do you set first?** A: Step/budget limits, curated tools with good errors, verification on irreversible actions, and tracing — safety and observability before cleverness.

**Q: How do you measure harness health?** A: Task success, steps and cost per success, recovery rate, defect escape rate, approval burden, loop rate — sliced by task type.

**Q: How do harness settings vary by risk tier?** A: High-stakes: fewer tools, mandatory verification/approval, tight budgets. Low-stakes: autonomy, speed, light checks with undo.

**Q: What is the PM's role versus engineering's here?** A: PM owns the trade-off settings and metrics per tier; engineering owns implementation. Unowned dials default to whatever the code happened to do.

## 10. Practice problems with solutions

**Problem 1.** Success 75%, verifier catch 30%. Likely lever?

Solution: Verification placement and coverage before model swap.

**Problem 2.** Long tasks fail after deploys. Component?

Solution: State checkpointing and resumability; crash-test the fix.

**Problem 3.** Tools succeed 99%, task success 70%. Diagnosis?

Solution: Loop, planning, state or synthesis losses; decompose traces.

## 11. Cheat sheet

- Model + harness = product; harness = loop, tools, state, verification, recovery, permissions.
- Every dial trades success against cost, latency, safety or friction.
- Configure per risk tier; version and eval-gate harness changes.
- Tracing first: no per-step logs, no tuning.
- Dashboard: success, steps, cost/success, recovery, escapes, approvals.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Loop design, Tool layer, State management, Verification, Recovery, Observability); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- Anthropic, Effective Harnesses for Long-Running Agents: [https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- Anthropic, Writing Effective Tools for Agents: [https://www.anthropic.com/engineering/writing-tools-for-agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
