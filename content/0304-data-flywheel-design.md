---
title: Data flywheel design
group: Latest — Dec 2026 update
order: 304
---
# Data flywheel design

> L2. Context, memory & data products (2026)

## Definition

A data flywheel is a product loop in which usage generates signals — corrections, selections, outcomes, labels — that improve the model, evals or retrieval, which improves the product, which attracts more usage. Designing one means deciding what feedback to capture, at what friction cost, how it is labelled and quality-checked, how it refreshes eval sets and training data, and what rights and consent cover its use. A flywheel is an asset only if the data is proprietary, relevant, consented and actually fed back into improvements on a cadence.

## Intuition

Most "flywheels" in pitch decks are circles drawn around a database. The real question is whether each turn makes the next answer measurably better in a way competitors cannot copy by buying the same foundation model. Implicit signals (clicks, edits, acceptance) are abundant but noisy and biased toward what the current model already surfaces; explicit labels are clean but expensive. The PM's craft is harvesting high-information signals at moments users naturally provide them — an edit, a rejection with reason, a resolved ticket — without taxing the experience.

## Diagram

```text
more users --> more usage data --> better evals / training
    ^                                        |
    |                                        v
    +----------- better product <------------+
        (only if data is consented, labelled, representative)
```

## How it works / Formal theory

Loop stages: capture (events with full context: input, model/version, output, user action, outcome), label (human review, outcome ground truth, LLM-assisted pre-labelling with human audit), curate (dedupe, balance, decontaminate from eval sets, PII scrubbing), improve (fine-tune, retrieval index, prompt/rubric updates, routing rules), evaluate (held-out golden set refreshed from recent production), ship, repeat.

Signal quality hierarchy: verified outcomes (payment succeeded, ticket stayed resolved, code merged and survived) > expert labels > user edits/corrections > thumbs up/down > clicks/dwell. Edit distance between model draft and user-sent version is a rich, free label. Beware feedback bias:

```
observed_feedback = f(model_output, user_effort, UI_position)  # not pure quality
```

Users only rate what they were shown; acceptance can mean "good enough" or "too tired to fix." Counter with random exploration, sampled human review of unrated traffic, and outcome metrics independent of the UI. Rights and consent: terms must cover training use, enterprise customers often forbid it, regional law (GDPR, DPDP) constrains purpose and retention; segment data by consent status from day one because retrofitting is near-impossible. Cadence matters: weekly eval refresh and monthly model/prompt updates beat an annual retrain. Track flywheel health: labelled examples per week, label cost, golden-set freshness, quality delta per loop iteration, percentage of traffic with outcome labels.

Economics decide whether the loop is a moat or a cost centre. Labelling budgets should be allocated by expected quality gain per rupee: hard, high-volume, high-value slices first; easy cases the model already nails add little. Active learning — labelling examples where the model is uncertain or where versions disagree — concentrates spend. Also count the hidden costs: storage, PII review, consent management, and the engineering to keep pipelines reproducible. A flywheel that cannot show a measured quality delta per iteration is just data collection with good branding.

## Worked example

Hypothetical: a support-copilot drafts replies; agents edit before sending. The team captures draft, edit, send, and 7-day reopen outcome. Edit distance plus reopen gives a quality label on 100% of traffic at zero extra agent effort. Weekly, 300 heavily-edited cases go to human labellers; recurring failure classes become new golden-set cases and retrieval fixes. Over a hypothetical quarter, draft acceptance without major edit rises from 44% to 61%, and reopen rate falls 12%. The moat is not the base model — competitors rent the same one — but 1.2M outcome-labelled, domain-specific reply pairs no one else has, collected under consent terms negotiated with customers.

## Comparisons & trade-offs

| Signal source | Volume | Label quality | Bias risk | Cost |
|---|---|---|---|---|
| Verified outcomes | Medium | Highest | Low | Instrumentation effort |
| User edits/corrections | High | High | Effort bias | Near zero |
| Thumbs/ratings | Low (1–3% rate) | Medium | Extreme-opinion bias | UI friction |
| Clicks/dwell | Very high | Low | Position/model bias | Near zero |
| Paid expert labelling | Low | High | Guideline drift | High per example |
| Synthetic generation | Unlimited | Variable | Model's own blind spots | Compute + validation |

## Failure modes & traps

- **Consent gap:** training on enterprise or personal data without rights; legal exposure and customer churn.
- **Eval contamination:** production data leaking into the golden set, inflating scores.
- **Feedback-loop bias:** model amplifies its own suggestions; diversity and quality collapse.
- **Vanity collection:** logging everything, labelling nothing, improving nothing.
- **Stale loop:** data from an old product version teaching obsolete behaviour.
- **PII in the pipeline:** raw transcripts in training sets without scrubbing or retention limits.

## Interview follow-ups

**Q1. Design a flywheel for an AI support product.** A: Capture draft/edit/outcome, label by reopen and edit distance, human-review hard cases, refresh golden set weekly, ship retrieval/prompt/model fixes, measure acceptance and reopen deltas.

**Q2. Is your flywheel a moat?** A: Only if data is proprietary, consented, outcome-labelled and compounding faster than rivals; otherwise it is table stakes.

**Q3. Thumbs-down rate is 2%. Useful?** A: As a smoke alarm, not a label set; pair with edits, outcomes and sampled human review to avoid bias.

**Q4. Enterprise customer forbids training use.** A: Segment by consent, exclude from training, still allow their own private adaptation/evals; price accordingly.

**Q5. How do you prove the loop works?** A: Quality delta per iteration on a clean held-out set, label volume/cost, time from failure discovery to fix shipped.

## Cheat sheet

- Capture context + output + user action + verified outcome, or the signal is weak.
- Edits and outcomes beat ratings; ratings beat clicks.
- Consent-segment data from day one; scrub PII; decontaminate evals.
- Refresh golden sets from recent production on a cadence.
- Moat test: proprietary, consented, outcome-labelled, measurably compounding.
