---
title: labels and label delay/quality
group: TRACK B — AI Product Management (core to frontier)
order: 86
---
# labels and label delay/quality

> B1. AI/ML foundations [P0/L2]

## Definition

A label is the ground-truth outcome a supervised model learns to predict: fraud confirmed, loan defaulted within 12 months, ticket category assigned by an agent. Label delay is the time between the prediction event and knowing the outcome — chargebacks arrive 30–90 days after a transaction; credit defaults need months of seasoning. Label quality covers correctness, consistency, completeness and representativeness: noisy labels, inconsistent annotators, missing outcomes for rejected applicants, and labels that encode past policy rather than true risk. In production ML, label definition is a product decision with financial consequences, not a data detail.

## Intuition

The model learns to predict exactly the label you defined, including its flaws. Define "fraud" as "charged back" and the model learns to predict chargeback behaviour, missing fraud absorbed by issuers or never disputed. Define "default" at 30 days past due vs 90 and you get different models, different approval rates, different loss curves. And because labels arrive late, the freshest training data is always the least mature: the model is perpetually trained on the past, evaluated on a partially-observed present.

## How it works

Label design questions: what event, within what observation window, with what exclusions? A credit label might be "90+ days past due within 12 months of origination"; the performance window must fully elapse before a loan's label is final, so training data is at least 12 months old at the margin. Fraud labels combine chargebacks, confirmed reports and analyst verdicts, each with different delay and bias. Human labelling (content moderation, intent tagging) needs annotation guidelines, double-labelling samples, and inter-rater agreement measurement (Cohen's kappa; below ~0.6 usually means the guideline or task definition is unclear).

Label delay handling: maturity filtering (train only on cohorts whose window has elapsed), censoring-aware methods (survival analysis for time-to-default), proxy labels for early signal (first-payment default as a leading indicator), and delayed-feedback corrections in online learning. Evaluation must use mature cohorts too, or recent performance looks artificially good because bad outcomes have not arrived yet — the "label delay mirage".

Selection bias / reject inference: you only observe repayment for approved loans, so the model never sees outcomes for declined applicants; naive training reinforces past policy. Mitigations include reject inference techniques, exploration buckets (approving a small random sample near the cutoff), and using bureau outcomes where available. Feedback loops compound this: the model's decisions shape tomorrow's labels.

Label quality operations: audit samples with expert review, track label rates by cohort and segment for sudden shifts (a labelling pipeline bug looks like a fraud spike), version label definitions, and keep a gold set of carefully adjudicated examples for evaluation even if training labels are noisy.

## Diagram

```text
        [Event occurs]
            |
            v
        [Label matures after delay]
            |
            v
        [Label quality audited]
            |
            v
        [Train on matured labels]
            |
            v
        [Recent data weighted carefully]
```

## Worked example (hypothetical)

Hypothetical: a fraud model's dashboard shows recall improving for the last three weeks. Investigation: chargeback labels lag ~45 days, so the "last three weeks" cohort has almost no confirmed fraud yet; measured recall is computed on the tiny, fast-arriving subset (mostly analyst-confirmed). On mature cohorts, recall is flat. The PM fixes reporting to cohort-matured metrics (evaluate week W only after W+8 weeks), adds a proxy early metric (issuer alerts within 7 days, capturing a hypothetical 55% of eventual fraud) for directional monitoring, and stops the team celebrating a mirage. Separately, a label audit finds 8% of "fraud" labels are actually first-party misuse disputes — a different phenomenon — and splitting the label improves both models.

## Comparisons & trade-offs

| Label source | Delay | Quality / bias |
|---|---|---|
| Chargebacks | 30–90 days | Incomplete; dispute behaviour bias |
| Analyst verdicts | Hours–days | Only reviewed subset; policy bias |
| Bureau outcomes | Months | Broader coverage; coarse |
| Human annotation | Days | Guideline-dependent; measure kappa |
| User feedback (thumbs) | Immediate | Sparse, self-selected, gameable |
| Proxy/early labels | Days | Faster but imperfectly correlated |

## Failure modes & traps

- Evaluating on immature cohorts and reporting phantom improvements.
- Label definition drift: ops changes what counts as "confirmed fraud"; the model appears to degrade overnight.
- Training on approved-only outcomes and calling the model objective.
- Noisy annotation with no agreement measurement; model ceiling is set by label noise.
- Optimising the proxy label (clicks, disputes) long after it stops tracking the real outcome (satisfaction, fraud loss).
- Forgetting that label creation costs money and time; budget annotation and adjudication in the roadmap.

## Interview follow-ups

**Q: How do you handle label delay in a fraud product?** A: Mature-cohort evaluation for truth, proxy labels for early directional signal, training windows that exclude immature data, and dashboards that show label maturity alongside metrics so nobody misreads recent cohorts.

**Q: What is reject inference and why does it matter?** A: Outcomes exist only for approved applicants, so training data is selected by past policy. Without correction — exploration samples, bureau data, statistical inference — the model learns to replicate past decisions, including their blind spots and bias.

**Q: How do you measure label quality for human annotation?** A: Double-label a sample, compute inter-rater agreement (Cohen's/Fleiss' kappa), adjudicate disagreements into guideline updates, and maintain a gold set. Low agreement usually means the task definition needs work, not that annotators need scolding.

**Q: Who should define the label?** A: The PM with risk/data partners, because the definition encodes business trade-offs — observation window, severity threshold, exclusions — that determine approval rates and losses. It should be versioned like an API.

## Cheat sheet

- Label = event + observation window + exclusions; version it.
- Delay: mature cohorts for truth, proxies for early signal, beware the mirage.
- Approved-only outcomes → selection bias; plan reject inference/exploration.
- Annotation quality: kappa, gold set, guideline iteration.
- Sudden label-rate shift = pipeline bug until proven otherwise.
