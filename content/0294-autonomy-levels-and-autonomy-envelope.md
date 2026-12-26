---
title: Autonomy levels and autonomy envelope
group: Latest — Dec 2026 update
order: 294
---
# Autonomy levels and autonomy envelope

## Definition

Autonomy levels describe how much an agent may do without human involvement, from suggesting actions to executing them end to end. The autonomy envelope is the bounded region — action types, value limits, counterparties, time windows, confidence thresholds — inside which that autonomy is permitted. Product design consists of setting the level per task, drawing the envelope tightly, and expanding it only on evidence.

## Intuition

Autonomy is not a property of a model; it is a grant from the product, revocable and scoped. The same agent may draft freely, send internally with review, and never move money without approval. Users and regulators both ask the same question: what can this thing do on its own, and what happens when it is wrong? A clearly drawn envelope answers that question in advance, which is what makes higher autonomy acceptable at all.

## Diagram

```text
low risk / reversible --------------------> high risk / irreversible
  auto-act        act+notify      approve-first        human-only
     |                |                |                   |
     +---- autonomy envelope: scope, budget, tools, escalation ----+
```

## How it works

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

## Worked example (hypothetical)

Hypothetical: a support agent handling refund requests. Launch at L1: drafts resolution and refund amount; human sends. After 2,000 cases with draft acceptance at 92% and amount accuracy within tolerance, graduate low-value cases to L3: refunds up to 25 auto-executed for accounts older than a year with no prior abuse flags; everything else stays L2 with approval. Envelope also caps daily auto-refund total per account and overall, with anomaly alerts. Sampling review of 5% of auto-actions weekly; error rate holds at 0.4%, mostly goodwill over-refunds averaging 3. Hypothetical economics: handle time down 55%, refund error cost roughly 0.1% of refund volume — an explicit, monitored trade. When a fraud pattern spikes, the envelope auto-tightens to L2 until review. Autonomy expanded on evidence, contracted on signal.

## Comparisons & trade-offs

| Level | Speed/cost | Risk | Human role |
| --- | --- | --- | --- |
| L0-L1 suggest/draft | Slow, costly | Minimal | Executor |
| L2 act with approval | Medium | Low; gate fatigue risk | Approver |
| L3 act within envelope, sampled review | Fast | Bounded by envelope design | Supervisor, exception handler |
| L4 autonomous | Fastest | Highest; needs strong monitoring | Escalation only |

Trade-off: autonomy versus error blast radius, priced per task. The right level depends on error cost and reversibility: a wrong draft costs seconds; a wrong payment costs money and trust. Mature products run mixed levels simultaneously across tasks and say so plainly to users.

## Failure modes & traps

- **Autonomy by demo:** level set by impressive demonstrations, not measured error rates.
- **Envelope holes:** value limits without rate limits, allowlists without data scope.
- **Approval fatigue** at L2 turning gates into rubber stamps; measure gate precision.
- **No demotion triggers:** envelope stays wide through drift and incidents.
- **Silent autonomous actions:** no log, no sampling, no user visibility.
- **Confidence misuse:** model self-confidence treated as calibrated probability.
- **One level for everything:** drafting and payments granted identical autonomy.

## Interview follow-ups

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

## Applying it

Communicate the envelope to users in plain language. A settings surface that states what the agent may do unattended, what always needs approval, and what it will never do converts abstract trust into informed consent, and lets users tighten limits to their own comfort. Usage data from those settings — where users consistently loosen or tighten — is valuable product evidence about where your default envelope misjudges real risk tolerance.

## Cheat sheet

- Levels L0 suggest to L4 autonomous; assign per task, not per product.
- Envelope: action type, value, counterparty, data, time, confidence, rate.
- Graduate on measured error rate and cost; demote automatically on signals.
- Exception path designed as carefully as the happy path.
- Log every autonomous action; sample-review continuously.
- Error cost and reversibility set the level; demos do not.
