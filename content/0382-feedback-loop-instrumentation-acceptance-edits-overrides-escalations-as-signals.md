---
title: Feedback-loop instrumentation: acceptance, edits, overrides, escalations as signals
group: Latest — Dec 2026 update
order: 382
---
# Feedback-loop instrumentation: acceptance, edits, overrides, escalations as signals

> L10. Telemetry & observability for PMs (2026)

## Definition
Feedback-loop instrumentation captures user reactions to AI outputs as structured signals linked to the trace that produced them: explicit signals (thumbs, ratings, free-text corrections) and implicit signals (accept, edit, copy, retry, regenerate, override, escalate to a human, abandon). Wired correctly, these signals feed eval sets, training data, and quality dashboards; wired carelessly, they encode interface artefacts and selection bias that mislead every downstream decision.

## Intuition
Every user interaction is a tiny review of the AI's work — but only if you record it against the exact output reviewed. A thumbs-down floating free of its trace is a complaint with no address; attached to the trace, it becomes a labelled failure case the team can reproduce and fix.

## Diagram

```text
explicit: thumbs, ratings, corrections
implicit: accept, edit, copy, retry, override, escalate, abandon
        |  linked to trace ID
        v
eval sets + training data + quality dashboards
```

## How it works / Formal theory
Design capture for low friction and honest interpretation. Explicit feedback: one-tap thumbs with optional reason chips (wrong, incomplete, tone, format) beats star ratings users interpret inconsistently; place it at the moment of judgement, not in a later survey. Implicit signals need careful semantics per surface:

```
acceptance rate = outputs used as-is / outputs shown
edit distance   = normalised change between AI draft and user-final version
override rate   = AI suggestions replaced by manual action / suggestions shown
escalation rate = tasks handed to humans / tasks attempted
retry rate      = regenerations / outputs shown
```

Acceptance is not satisfaction — users accept mediocre output when editing is costly or time is short — so triangulate: high acceptance plus high edit distance means "useful draft, never final". Feedback rate itself is a biased sample: unhappy and delighted users over-report, so never treat thumbs ratio as population quality; use it for failure discovery and trend within a stable interface. Every signal joins to the trace ID, version tuple, and task type, enabling slices (override rate spiking for one customer tier after a prompt change). Governance: consent and purpose limitation for using feedback as training data, PII handling in free-text corrections, and deduplication so one power user cannot dominate. The flywheel: negative-feedback traces are sampled into the golden set, corrections become preference pairs or fine-tuning examples after quality filtering, and the loop's health is measured by feedback rate, label yield (usable cases per thousand signals), and time from signal to shipped fix. Beware feedback-shaped gaming: optimising for thumbs can reward agreeable, confident, wrong answers — sycophancy is a feedback-loop failure mode, countered by keeping groundedness evals independent of user approval.

## Worked example
Hypothetical: an email-drafting assistant shows 78% acceptance, which leadership reads as success. Instrumentation depth tells another story: median edit distance is 42% of the draft changed, retry rate is 19%, and thumbs-down reasons cluster on "wrong tone" for external recipients while internal drafts score well. Slicing by recipient type shows external-email acceptance is only 51%. Fixes: tone profiles by recipient, shorter default drafts. External acceptance rises to 68%, edit distance falls to 27%. The headline acceptance metric barely moved; the diagnostic signals found and verified the real improvement.

## Comparisons & trade-offs
| Signal | Volume | Meaning clarity | Main bias |
|---|---|---|---|
| Thumbs + reason chips | Low (1–5% of tasks) | High for failure discovery | Self-selection extremes |
| Accept/copy | High | Medium | Cost-of-editing confound |
| Edit distance | High where editable | High for draft quality | User style differences |
| Retry/regenerate | High | Medium | Exploration vs dissatisfaction |
| Escalation/override | Medium | High (costly action) | Policy and habit effects |

## Failure modes & traps
- **Thumbs ratio as quality KPI:** a self-selected sample treated as population truth; use for discovery, calibrate with sampled review.
- **Acceptance worship:** users accepting output because fixing it is expensive; pair with edit distance and outcome metrics.
- **Sycophancy flywheel:** training on approval teaches agreeableness over correctness; keep independent groundedness evals.
- **Unlinked signals:** feedback stored without trace/version joins cannot be sliced or reproduced.
- **Consent and privacy debt:** corrections containing customer PII flow into training sets without governance.

Feedback instrumentation should also capture absence: tasks abandoned mid-flow, outputs never viewed, suggestions ignored repeatedly — silent signals that often precede churn and never appear in thumbs data. Funnel analysis from output shown to outcome achieved locates where value leaks. When interface changes alter feedback affordances, mark the discontinuity on trend charts; a thumbs-rate jump after moving the button is measurement change, not quality change, and confusing the two corrupts the flywheel's training labels.

## Interview follow-ups
**Q: Design feedback for an AI drafting feature.** A: One-tap thumbs with reason chips, accept/edit-distance/retry instrumentation joined to traces, slices by task and recipient type, weekly sampling of negative cases into the golden set.
**Q: Acceptance is 85% but churn is rising. Reconcile.** A: Acceptance may reflect editing cost, not value; check edit distance, repeat usage, outcome quality, and whether accepted output creates downstream rework.
**Q: How do you use feedback for training safely?** A: Consent, PII filtering, quality thresholds, deduplication, and holding out independent evals so approval-optimisation cannot silently degrade correctness.
**Q: Feedback rate is 0.8%. Useful?** A: For failure discovery yes, if reason chips and trace links exist; for population quality no — supplement with sampled judge/human review.
**Q: Which single signal would you alert on?** A: Escalation or override rate by slice — costly user actions are the least ambiguous quality signal.

## Cheat sheet
- Join every signal to trace ID + version tuple + task type.
- Thumbs discover failures; implicit signals measure behaviour; neither alone is quality.
- Acceptance + edit distance together distinguish "final" from "useful draft".
- Guard the flywheel: consent, PII filtering, anti-sycophancy evals.
- Track label yield and signal-to-fix time, not just feedback volume.
