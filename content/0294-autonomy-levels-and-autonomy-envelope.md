---
title: Autonomy levels and autonomy envelope
group: Latest — Dec 2026 update
order: 294
---

# Autonomy levels and autonomy envelope

Autonomy levels describe how much an agent may do without human involvement, from suggesting actions to executing them end to end. The autonomy envelope is the bounded region — action types, value limits, counterparties, time windows, confidence thresholds — inside which that autonomy is permitted. Product design consists of setting the level per task, drawing the envelope tightly, and expanding it only on evidence.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Autonomy levels and autonomy envelope flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Suggest</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Approve</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Act + audit</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Full autonomy</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Autonomy is an envelope of permitted action, budget and escalation — expanded only on measured reliability. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Autonomy is not a property of a model; it is a grant from the product, revocable and scoped. The same agent may draft freely, send internally with review, and never move money without approval. Users and regulators both ask the same question: what can this thing do on its own, and what happens when it is wrong? A clearly drawn envelope answers that question in advance, which is what makes higher autonomy acceptable at all.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Levels of autonomy

Suggest-only, draft-and-approve, act-within-limits, act-and-report, full autonomy. Levels should be assigned per action type and risk tier, never as one global setting for the product.

### The autonomy envelope

The explicit boundary: permitted tools, spend caps, data scopes, time windows, counterparties and irreversibility limits. Anything outside the envelope escalates by design, not by model discretion.

### Approval thresholds

Value, risk and novelty thresholds that trigger human approval. Thresholds are tuned from override and incident data, and approval UX must show consequences and evidence.

### Budgets

Token, tool-call, time and money budgets per task and per period. Budgets convert runaway behaviour from an incident into a stopped task with a report.

### Escalation and handoff

What the agent hands over, with what context and state, and what the human can change. A handoff that loses state teaches users to distrust autonomy.

### Earning autonomy

Promotion criteria from evals and production evidence: pass^k reliability, incident rate, override rate. Demotion criteria matter equally and must be automatic after serious failures.

## 3. How it works, formally

A practical level scale for product discussions:

```
L0 Suggest:    agent proposes; human does everything
L1 Draft:      agent prepares artefacts; human reviews and sends/executes
L2 Act+approve: agent executes after per-action human approval
L3 Act+review: agent executes within envelope; human reviews samples/exceptions
L4 Autonomous: agent executes and self-monitors; humans handle escalations
```

The envelope dimensions: action type (read, draft, send, pay, delete), value ceiling, counterparty allowlist, data scope, time window, confidence threshold, and rate limits. Movement up levels is earned per task type with measured performance: error rate, error cost, detection speed, and recovery quality. A task graduates from L2 to L3 when approval data shows humans approve nearly everything and the exceptions are predictable enough to gate by rule. Demotion triggers matter equally: error spikes, drift, or incident automatically tighten the envelope.

Design the exception path as carefully as the happy path: what the agent does when confidence is low, inputs are anomalous, or limits would be breached — pause and ask, queue for review, or refuse with explanation. Log every autonomous action with inputs, reasoning summary, and outcome for audit and sampling review.

The quantitative core can be written compactly:

$$
\text{Expected loss} = P(\text{error}) \times \text{severity} \times \text{exposure}
$$

Autonomy decisions price expected loss against the value of speed and scale. A 2% error rate is trivial for draft suggestions and unacceptable for irreversible payments at volume. Segment the envelope by severity and exposure so low-risk actions flow while high-risk actions keep human judgment.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Communicate the envelope to users in plain language. A settings surface that states what the agent may do unattended, what always needs approval, and what it will never do converts abstract trust into informed consent, and lets users tighten limits to their own comfort. Usage data from those settings — where users consistently loosen or tighten — is valuable product evidence about where your default envelope misjudges real risk tolerance.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a support agent handling refund requests. Launch at L1: drafts resolution and refund amount; human sends. After 2,000 cases with draft acceptance at 92% and amount accuracy within tolerance, graduate low-value cases to L3: refunds up to 25 auto-executed for accounts older than a year with no prior abuse flags; everything else stays L2 with approval. Envelope also caps daily auto-refund total per account and overall, with anomaly alerts. Sampling review of 5% of auto-actions weekly; error rate holds at 0.4%, mostly goodwill over-refunds averaging 3. Hypothetical economics: handle time down 55%, refund error cost roughly 0.1% of refund volume — an explicit, monitored trade. When a fraud pattern spikes, the envelope auto-tightens to L2 until review. Autonomy expanded on evidence, contracted on signal.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: an agent auto-refunds up to a cap. At 10,000 refunds a month averaging 40 dollars, a 1.5% wrong-refund rate with 60% recovery loses $10{,}000\times0.015\times40\times0.4 = 2{,}400$ dollars monthly, while saving roughly 800 agent-hours. Raising the cap fivefold multiplies severity and likely error mix; the PM should raise caps in steps, watching error rate by amount band, and keep approval above the band where expected loss exceeds handling cost. Numbers are teaching values; the banding method is the point.

## 5. Code and artefacts

```yaml
autonomy_envelope:
  action: issue_refund
  max_amount: 50            # currency units, per action
  daily_cap_per_account: 200
  allowed_reason_codes: [duplicate_charge, service_outage]
  requires_approval_if:
    - amount > 50
    - account_age_days < 30
    - prior_disputes >= 2
  budgets: {tool_calls: 12, minutes: 10}
  on_breach: escalate_with_state
  demote_if: {wrong_refund_rate: "> 2% over 7 days"}
```

The envelope belongs in versioned configuration reviewed like policy, not in a prompt paragraph the model may reinterpret. Note the demotion rule: autonomy that cannot be automatically revoked will eventually be revoked manually after an incident, at higher cost to trust.

## 6. Options, comparisons and trade-offs

| Level | Speed/cost | Risk | Human role |
| --- | --- | --- | --- |
| L0-L1 suggest/draft | Slow, costly | Minimal | Executor |
| L2 act with approval | Medium | Low; gate fatigue risk | Approver |
| L3 act within envelope, sampled review | Fast | Bounded by envelope design | Supervisor, exception handler |
| L4 autonomous | Fastest | Highest; needs strong monitoring | Escalation only |

Trade-off: autonomy versus error blast radius, priced per task. The right level depends on error cost and reversibility: a wrong draft costs seconds; a wrong payment costs money and trust. Mature products run mixed levels simultaneously across tasks and say so plainly to users.

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Autonomy by demo:** level set by impressive demonstrations, not measured error rates.
- **Envelope holes:** value limits without rate limits, allowlists without data scope.
- **Approval fatigue** at L2 turning gates into rubber stamps; measure gate precision.
- **No demotion triggers:** envelope stays wide through drift and incidents.
- **Silent autonomous actions:** no log, no sampling, no user visibility.
- **Confidence misuse:** model self-confidence treated as calibrated probability.
- **One level for everything:** drafting and payments granted identical autonomy.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Negotiate the envelope with risk, compliance and operations using expected-loss maths per action tier. Ship narrow, publish the promotion criteria, and report override, incident and demotion events transparently. Marketing must not promise a higher autonomy level than the envelope and evals support.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Error and incident rate by action tier | Envelope safety | Automatic demotion on threshold breach |
| Approval override rate | Gate calibration | Overrides concentrated in one tier mean re-band thresholds |
| Cost and time saved per task | Autonomy value | Report net of review and incident costs |
| Escalation resolution time | Handoff quality | Slow escalation erases autonomy gains |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify error and incident rate by action tier — envelope safety; enforce: automatic demotion on threshold breach.
- Verify approval override rate — gate calibration; enforce: overrides concentrated in one tier mean re-band thresholds.
- Verify cost and time saved per task — autonomy value; enforce: report net of review and incident costs.
- Verify escalation resolution time — handoff quality; enforce: slow escalation erases autonomy gains.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. How do you decide an agent can act without approval?**

Model answer: By action tier: measured reliability including pass^k, reversibility, severity, exposure and detection speed. Start suggest-only, promote on evidence with pre-agreed criteria, keep audit and demotion automatic.

Follow-up to expect: What about novel situations? Novelty itself is an escalation trigger; the envelope covers known territory only.

**Q2. Users demand full autonomy; risk team refuses. Your move?**

Model answer: Band the actions, quantify expected loss per band, propose a staged envelope with promotion gates and shared dashboards. Convert a values argument into an evidence schedule both sides sign.

Follow-up to expect: What if leadership overrides? Record the decision, the residual risk owner and the demotion triggers in writing.

### Rapid-fire follow-ups

**Q: "How autonomous should this agent be?"**
Model answer: per task, by error cost and reversibility, starting low and graduating on measured performance with explicit envelope dimensions.

**Q: "What is an autonomy envelope?"**
Model answer: the bounded region of permitted action — types, value ceilings, counterparties, data scope, confidence and rate limits — inside which the agent may act unattended.

**Q: "When do you expand autonomy?"**
Model answer: when approval and sampling data show errors are rare, cheap, detectable, and recoverable; expand one dimension at a time.

**Q: "What happens when the agent is unsure?"**
Model answer: defined exception path — pause, queue, or refuse with explanation — never guess on consequential actions.

**Q: "How do you reassure a risk partner?"**
Model answer: envelope specification, audit logs, sampling review, demotion triggers, and kill switch, demonstrated with pilot data.

## 10. Practice problems with solutions

**Problem 1.** Error rate 3%, severity 200, exposure 5,000 actions. Expected loss?

Solution: $0.03\times200\times5{,}000=30{,}000$ currency units before recovery. Compare with review cost for the same volume.

**Problem 2.** Approval override rate is 2%. Healthy?

Solution: Suspicious: either gates are too lax, approvers are rubber-stamping, or the agent is far better than the envelope assumes. Audit a sample.

**Problem 3.** Name three envelope dimensions beyond money.

Solution: Data scope, counterparty allow-list, time window, irreversibility, tool set, geography, novelty.

## 11. Cheat sheet

- Levels L0 suggest to L4 autonomous; assign per task, not per product.
- Envelope: action type, value, counterparty, data, time, confidence, rate.
- Graduate on measured error rate and cost; demote automatically on signals.
- Exception path designed as carefully as the happy path.
- Log every autonomous action; sample-review continuously.
- Error cost and reversibility set the level; demos do not.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Levels of autonomy, The autonomy envelope, Approval thresholds, Budgets, Escalation and handoff, Earning autonomy); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- NIST, AI Risk Management Framework: [https://www.nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework)
- Yao et al., tau-bench (reliability and pass^k): [https://arxiv.org/abs/2406.12045](https://arxiv.org/abs/2406.12045)
