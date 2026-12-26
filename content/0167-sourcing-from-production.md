---
title: sourcing from production
group: TRACK B — AI Product Management (core to frontier)
order: 167
---

# Sourcing from production

## Definition
Sourcing from production means building and refreshing eval datasets, failure taxonomies and training signals from real usage: sampled conversations, tool traces, user feedback, support tickets and incident reviews — with privacy controls. It is the discipline that keeps evaluation honest about the distribution users actually present, as opposed to the distribution the team imagines.

## Intuition
A restaurant that only tastes its own test kitchen food drifts from what customers eat. Production sourcing is tasting what actually leaves the pass, every day, including the dishes sent back. Your imagined user writes clean, complete, polite queries; your real user pastes screenshots, mixes languages, omits the crucial detail and asks three things at once.

## Diagram

```text
Production traffic -> sample (random + low-confidence + complaints)
  -> redact PII -> label -> add to eval set -> retire stale cases
```

## How it works / Formal theory
The pipeline: capture (logs of inputs, outputs, traces, outcomes, feedback), sample (stratified by intent, language, segment, outcome — including successes, not only failures), de-identify (strip personal data, secrets, identifiers before human review), label (against the failure taxonomy and rubrics), and route into golden sets, regression suites or fix backlogs.

Sampling design decides what you learn. Pure random sampling mirrors volume and drowns rare-but-critical slices; pure failure sampling teaches only pathology. A practical mix: majority stratified-random for representative measurement, deliberate oversampling of high-stakes intents, new features, low-confidence outputs and explicit negative feedback.

```
weekly sourcing mix (illustrative):
60% stratified random by intent/language
20% low-confidence or escalated cases
10% explicit negative feedback
10% new-feature / new-segment traffic
```

Privacy and consent are design constraints, not afterthoughts: minimise what is captured, redact before labelling, restrict access, set retention, honour deletion requests, and check that terms and regulation permit the use. In finance and health this gates the whole pipeline; synthetic or consented data may be required for some slices.

Production sourcing also closes the loop on fixes: a failure found in production becomes a regression case, the fix is verified against it, and the case stays in the suite so the failure cannot quietly return with the next model change.

## Worked example
Hypothetical: a team believes its assistant mainly answers balance and card questions, based on launch research. Production sampling shows 34% of traffic is actually dispute-related, 18% arrives in mixed Hindi-English, and 9% includes pasted third-party messages containing injection attempts. The golden set, built from imagined usage, covered none of these proportionally. Rebuilding strata from production reality drops measured quality from 91% to 83% — the system did not get worse; the measurement got honest. Roadmap reorders toward disputes and language handling, where users actually are.

One further discipline: preserve the context around sourced cases, not just the final exchange. A failure often only makes sense with the preceding turns, the retrieved documents, the tool results and the account state at that moment. Stripping context for convenience produces eval cases that cannot reproduce the failure, and fixes verified against them prove nothing. Capture the full episode under the same privacy controls, so a sourced case can be replayed faithfully in the eval environment.

## Comparisons & trade-offs
| Source | Realism | Bias risk | Privacy burden | Best for |
|---|---|---|---|---|
| Production logs | Highest | Survivorship: only users who tried | High; redaction required | Representative evals, failure discovery |
| Support tickets | High for pain points | Skews to failures and complainers | Medium | Edge cases |
| Synthetic generation | Controllable coverage | Reflects generator's imagination | Low | Adversarial, rare cases, augmentation |
| Expert-written cases | Domain-accurate | Expert blind spots | Low | Policy, compliance checks |
| User studies | Deep context | Small n, Hawthorne effect | Consent-based | Understanding, not measurement |

## Failure modes & traps
- **Failure-only sampling:** no base rate, so you cannot tell whether failures are 1% or 30% of traffic.
- **Privacy shortcuts:** raw conversations with personal data circulating for labelling; a breach waiting for a date.
- **Feedback literalism:** thumbs-down treated as ground truth without reading the case; feedback is a sampling signal, not a label.
- **Distribution lag:** sourcing from last year's usage while marketing just launched a new segment.
- **Leakage into training:** production eval cases fine-tuned on, then "improvement" measured on memorised cases.
- **No route to action:** samples collected, dashboards built, nothing becomes a regression case or a fix.

## Interview follow-ups
**Q: How do you sample production for evals?**
A: Stratified random by intent, language and segment for base rates, plus oversamples of high-stakes, low-confidence, escalated and negatively-rated cases. Report strata separately.

**Q: Privacy controls before labelling?**
A: Capture minimisation, automated redaction of identifiers and secrets, access control, retention limits, deletion honouring, and legal basis checked per use.

**Q: Production data versus synthetic?**
A: Production for realism and base rates; synthetic for coverage of rare, dangerous or private cases. Validate synthetic cases against real failure patterns.

**Q: Measured quality dropped after re-sourcing. Did the product regress?**
A: Probably measurement got honest. Re-baseline, explain the distribution change, and judge future changes against the new set.

**Q: How does a production failure become permanent protection?**
A: It becomes a labelled regression case in the suite, the fix is verified against it, and it stays as a must-pass gate for future model and prompt changes.

## Cheat sheet
- Real usage distribution beats imagined usage every time.
- Stratified sampling for base rates; oversample high-stakes and failure signals.
- Redact and govern before humans label; privacy gates the pipeline.
- Feedback is a sampling signal, not a ground-truth label.
- Every production failure becomes a regression case.
- Re-sourcing may lower scores; that is honesty, not regression.
