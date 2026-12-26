---
title: Failure recovery UX: retries, rollback, escalation, graceful degradation
group: Latest — Dec 2026 update
order: 351
---

# Failure recovery UX: retries, rollback, escalation, graceful degradation

Failure recovery UX is the designed behaviour of an agent when things go wrong: tool errors, timeouts, wrong results, policy blocks, exhausted budgets, and its own mistakes. It covers retry policy (how often, with what backoff, visible how), rollback and compensating actions (undoing or offsetting completed steps), escalation to humans with context handover, and graceful degradation (delivering partial value honestly instead of failing whole or fabricating completion). Users judge agents disproportionately by failure behaviour, because failure is when trust is tested.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Failure recovery UX: retries, rollback, escalation, graceful degradation flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Detect failure</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Contain + retry</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Rollback /</tspan><tspan x="395" dy="15">degrade</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Escalate with</tspan><tspan x="550" dy="15">state</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Failure recovery UX: retries with new information, rollback, escalation and graceful degradation users can understand. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Airlines are not loved for sunny-day flights; they are remembered for how a cancellation was handled — rebooked proactively with a meal voucher, or abandoned at a gate with a shrug. Agents fail constantly at small scale: APIs time out, documents are missing, instructions are ambiguous. A product that retries sensibly, says what happened in plain language, offers the partial result, and hands a human the full story feels competent. One that spins silently, repeats the same error, or cheerfully invents success feels dangerous — and gets its permissions revoked.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Detection

Timeouts, verifier failures, anomaly signals and user reports classified by severity and reversibility.

### Retry discipline

Retry only with changed inputs, backoff and budgets; identical retries burn cost and repeat harm.

### Rollback and compensation

Undo completed steps where possible; compensate where not, with transparent user communication.

### Graceful degradation

Reduced capability modes: read-only, draft-only, human-assisted — preferable to hard failure or silent wrongness.

### Escalation UX

Handoff with state, evidence and attempted actions; users never restart explanations.

### Communication

Honest status, impact, next steps and timelines. Silence and false confidence destroy trust faster than failure.

## 3. How it works, formally

Classify failures before designing responses. **Transient** (timeout, rate limit): retry with exponential backoff and jitter, bounded attempts, idempotency protection. **Permanent** (invalid input, missing permission): stop, explain, ask or escalate — retrying is waste. **Partial** (3 of 5 sources retrieved): deliver degraded result with gaps labelled. **Self-inflicted** (wrong booking made): compensating action — cancel, refund, correct — with user notification. Escalation packages context: goal, steps taken, evidence, error, and what decision is needed, so humans start where the agent stopped, not from zero.

```
recovery rate = tasks eventually succeeding after a failure / tasks with failures
retry budget: max attempts k, backoff b*2^i + jitter, total time cap
escalation quality = human resolution without re-asking user for known facts
repeat-contact rate = users returning about same issue within 7 days
honest-progress: every state shown to user maps to a real system state
```

Progress communication is part of recovery: honest states ("waiting on vendor", "retrying, attempt 2 of 3", "blocked on your approval") beat a spinner that implies progress. Error messages should name consequence and next step, not stack traces: "Payment didn't go through; no charge was made; retry or use another card?" PMs own the taxonomy, budgets, copy and escalation thresholds; engineering owns mechanisms. Recovery behaviour needs evals too — fault injection in testing, measuring recovery rate per failure class.

The quantitative core can be written compactly:

$$
\text{Recovery quality} = P(\text{detect}) \times P(\text{contain}) \times P(\text{restore or degrade gracefully})
$$

Each factor is designable and measurable. Most products over-invest in retry and under-invest in detection and degradation, producing confident loops instead of recovered users.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Build a failure taxonomy dashboard: volume, recovery rate, escalation rate and repeat-contact rate per failure class, reviewed weekly with support. Every new failure class discovered in production gets a designed response — retry rule, degradation behaviour, copy, escalation path — rather than an improvised error string. Sample escalations and score whether humans could act without re-asking the user; that score is the escalation-package quality metric. Include fault-injection cases in release evals so recovery behaviour regresses visibly, and treat fabricated-success incidents as severity-one trust bugs regardless of their frequency.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a travel-booking agent. V1 failure behaviour: silent retries, generic "something went wrong", full restart on error. Metrics: recovery rate 31%, repeat-contact rate 18%, users abandoning after first failure 44%. V2: classified retries (3 attempts, backoff, idempotent booking calls), partial itineraries delivered with missing leg flagged, compensating cancellation when a hotel booking fails after flight success, escalation to human agents with full context package, plain-language status at each state. Hypothetical results: recovery rate 67%, repeat contacts 7%, post-failure abandonment 19%, and — counterintuitively — higher trust scores than a competitor with fewer failures but opaque handling. Failure volume barely changed; failure experience transformed the product.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: agent failures initially present as frozen UI; 34% of affected users abandon. Adding detection with status messaging, partial-result preservation, one informed retry and human escalation with state cuts abandonment to 11% and raises resolution (teaching numbers). Recovery UX is retention infrastructure.

## 5. Code and artefacts

```python
def recover(task, failure):
    contain(task, failure)                    # stop further side effects
    if failure.retryable and task.retries < 2:
        return retry_with_new_information(task, failure)
    if task.completed_steps:
        rollback_or_compensate(task)
    if task.degraded_mode_available:
        return degrade(task, explain=failure.user_message)
    return escalate(task, state=task.snapshot(), evidence=task.trace)
```

Contain before retry, retry only with new information, preserve partial results, escalate with full state. User messaging per failure class written in advance, not improvised during incidents.

## 6. Options, comparisons and trade-offs

| Strategy | User experience | Cost | Risk | Fits |
|---|---|---|---|---|
| Silent infinite retry | Spinner, then surprise | Token/time burn | Duplicate side effects | Never |
| Bounded retry + status | Informed waiting | Modest | Low with idempotency | Transient failures |
| Graceful degradation | Partial value, gaps labelled | Low | User over-trusts partial | Multi-source tasks |
| Rollback/compensation | Mistakes undone visibly | Engineering effort | Compensation itself fails | Reversible actions |
| Human escalation | Accountable resolution | Staffing | Slow, context loss if unpackaged | High stakes, ambiguity |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Fabricated success:** agent reports completion it did not achieve — the trust-killing failure.
- **Retry storms:** unbounded retries hammering a struggling API and multiplying side effects.
- **Context-free escalation:** human receives "user is unhappy" and re-asks everything.
- **Blame-the-user errors:** "invalid request" for what was actually a system timeout.
- **Rollback without notice:** silently undoing actions users already relied on.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Specify failure classes, recovery behaviour and user copy in the PRD; rehearse incidents. Measure recovery success and abandonment after failure as launch metrics.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Recovery success rate by failure class | Resilience | Retry, degrade and escalate paths separately |
| Abandonment after failure | UX quality | Status communication effect |
| Repeat-failure rate after retry | Retry discipline | Identical retries counted as defects |
| Escalation resolution time | Handoff quality | State completeness audited |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify recovery success rate by failure class — resilience; enforce: retry, degrade and escalate paths separately.
- Verify abandonment after failure — ux quality; enforce: status communication effect.
- Verify repeat-failure rate after retry — retry discipline; enforce: identical retries counted as defects.
- Verify escalation resolution time — handoff quality; enforce: state completeness audited.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Agent fails mid-task with partial side effects. User experience?**

Model answer: Contain, disclose what completed and what did not, roll back or compensate, offer degraded path or human handoff with state. Never silent restart.

Follow-up to expect: Trust repair? Evidence, timeline and prevention note after resolution.

**Q2. When is graceful degradation better than retry?**

Model answer: When failure cause is systemic, stakes are high or retries repeat harm. Read-only or draft-only modes preserve value safely.

Follow-up to expect: Trigger design? Failure classification with pre-agreed degradation modes.

### Rapid-fire follow-ups

**Q: How do you design retry policy?** A: Classify transient versus permanent; bounded attempts with backoff/jitter and idempotency for transient; stop and explain for permanent; surface status honestly.

**Q: When degrade versus fail?** A: Degrade when partial value is real and gaps can be labelled clearly; fail when partial results would mislead decisions.

**Q: What goes in an escalation package?** A: Goal, steps and evidence, exact failure, user commitments made, and the specific decision needed — no re-asking known facts.

**Q: How do you test recovery?** A: Fault injection per failure class in evals; measure recovery rate, escalation quality and repeat-contact rate in production.

**Q: Rollback versus compensation?** A: Rollback restores prior state where possible; compensation offsets effects that cannot be undone (refund, correction message) — with user notification either way.

## 10. Practice problems with solutions

**Problem 1.** Retry succeeds 10% identically, 55% with new information. Policy?

Solution: Require changed inputs or strategy; cap identical retries at zero for consequential actions.

**Problem 2.** Partial results lost on failure. Fix?

Solution: Checkpoint partial artefacts and present them with status on recovery.

**Problem 3.** Escalated user repeats story. Defect where?

Solution: Handoff state completeness; audit escalation packets.

## 11. Cheat sheet

- Classify failures: transient, permanent, partial, self-inflicted — each gets a designed response.
- Bounded retries with backoff and idempotency; honest progress states.
- Degrade with labelled gaps; never fabricate completion.
- Escalate with a context package, not a shrug.
- Metrics: recovery rate, repeat-contact rate, post-failure abandonment.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Detection, Retry discipline, Rollback and compensation, Graceful degradation, Escalation UX, Communication); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Google, Site Reliability Engineering (handling overload and cascading failures): [https://sre.google/sre-book/addressing-cascading-failures/](https://sre.google/sre-book/addressing-cascading-failures/)
- Anthropic, Effective Harnesses for Long-Running Agents: [https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
