---
title: Online AI metrics
group: Latest — Dec 2026 update
order: 312
---
# Online AI metrics

> L3. Evals, quality & AI operations for PMs (2026)

## Definition

Online AI metrics measure a live AI product's real-world performance: task success, acceptance, edit, override and escalation rates, containment, repeat contact, CSAT, and business-outcome attribution. They complement offline evals, which cannot capture distribution shift, user behaviour, or downstream consequences. The craft is choosing metrics that resist gaming — a containment number that rises when users give up is worse than no metric — and pairing every efficiency metric with a quality or outcome guardrail.

## Intuition

Offline evals ask "can it do the task in the lab?" Online metrics ask "did it help, for whom, at what cost, and did the problem stay solved?" Users vote with edits, overrides, escalations and silence. Each signal is ambiguous alone: high acceptance may mean excellence or rubber-stamping; low escalation may mean resolution or a hidden escape hatch. Triangulate several imperfect signals and anchor on outcomes that are expensive to fake, like repeat contact and verified task completion.

## Diagram

```text
live traffic --> accept / edit / override / escalate / abandon
        |                     |
        v                     v
online metrics (task success, CSAT) + business outcomes
        (watch for gaming: containment up, users giving up)
```

## How it works / Formal theory

Metric families. (1) Outcome: verified task success, resolution rate, repeat contact within 7/30 days, downstream conversion or loss prevented. (2) Interaction: acceptance rate (output used as-is), edit rate and edit distance, override rate (human reverses agent action), escalation rate and time-to-escalate, abandonment. (3) Experience: CSAT, complaint rate, effort score. (4) Efficiency: cost per successful task, latency, handle time. (5) Safety/quality proxies: policy-violation rate, judge scores on sampled traffic, hallucination reports.

Guardrail pairing is the core discipline:

```
containment ↑ is good ONLY IF repeat_contact →/↓ AND CSAT →/↑ AND escalation_quality ↑
acceptance ↑ is good ONLY IF override ↓ AND outcome_success ↑ (not rubber-stamping)
```

Attribution: A/B tests for causal lift where feasible; otherwise pre/post with seasonality controls, matched cohorts, and honest confidence intervals. Segment everything by task, user segment, channel, language and risk tier — averages conceal harm. Define metrics precisely in a shared dictionary: numerator, denominator, window, exclusions; "resolution" defined differently by two teams destroys trust in all numbers. Watch Goodhart effects: optimising CSAT prompts, deflecting hard cases to inflate containment, or shortening handle time by rushing. Review metric definitions when behaviour adapts to them.

Cadence and ownership matter as much as definitions. A weekly metrics review with product, engineering, operations and quality owners should walk the same small set: outcome, guardrails, cost, top failure classes, and slice movements, with decisions logged. Real-time alerts cover safety and availability; daily views cover quality drift; monthly reviews cover attribution and business value. Instrument metric integrity itself — logging gaps, definition changes, and pipeline delays annotated on charts — because a silent instrumentation break looks exactly like a quality miracle. When a metric moves, the first hypothesis is measurement, the second is distribution, the third is the model.

## Worked example

Hypothetical: a support agent reports containment up from 58% to 67% after a redesign that made "talk to human" harder to find. Repeat contact within 7 days rises from 14% to 23%, CSAT falls 0.4 points, and complaint rate doubles. True resolution — contained and no repeat — actually falls from about 50% to 52%×... precisely: 0.58×0.86 ≈ 49.9% before, 0.67×0.77 ≈ 51.6% after, a marginal gain bought with user frustration. The PM restores visible escalation, containment settles at 61%, repeat contact drops to 12%, true resolution rises to about 53.7%, and CSAT recovers. The lesson is reported to leadership as a metrics-design fix, not an agent failure.

## Comparisons & trade-offs

| Metric | Signals | Gaming risk | Pair with |
|---|---|---|---|
| Containment | Deflection from humans | Hiding escalation | Repeat contact, CSAT |
| Acceptance rate | Output usability | Rubber-stamping, defaults | Override rate, outcomes |
| Edit distance | Draft quality | Users giving up editing | Send rate, reopen rate |
| Escalation rate | Agent limits | Too-easy/too-hard escape | Escalation appropriateness |
| CSAT | Felt experience | Prompt timing, selection | Response rate, complaints |
| Cost per success | Unit economics | Cutting quality corners | Success + safety guardrails |

## Failure modes & traps

- **Containment theatre:** deflection counted as resolution while users re-contact or churn.
- **Rubber-stamp acceptance:** busy humans approving unchecked; audit with outcome sampling.
- **Survivor CSAT:** only happy completers surveyed; include abandoners and escalations.
- **Attribution overclaim:** seasonal or mix shift credited to the AI launch.
- **Average-only reporting:** a harmed segment hidden inside a healthy mean.
- **Definition drift:** teams quietly redefining resolution; numbers incomparable over time.

## Interview follow-ups

**Q1. Your agent's containment rose 9 points. Celebrate?** A: Only after repeat contact, CSAT, complaints and true resolution confirm; otherwise suspect deflection gaming.

**Q2. Core metric set for an AI copilot?** A: Verified task success, acceptance/edit distance, override, escalation, repeat contact, CSAT, cost per success — segmented.

**Q3. How do you attribute business impact?** A: A/B where possible; matched cohorts and seasonality controls otherwise; state uncertainty.

**Q4. Acceptance is 95%. Great?** A: Audit outcomes and overrides; near-perfect acceptance often means no real review.

**Q5. Metric definitions across teams?** A: Shared dictionary with numerator/denominator/window; changes versioned and annotated.

## Cheat sheet

- Pair efficiency with outcome guardrails: containment + repeat contact + CSAT.
- True resolution = contained × (1 − repeat rate).
- Acceptance needs override/outcome audit against rubber-stamping.
- Segment by task, segment, channel, risk; averages hide harm.
- Define metrics precisely; annotate definition and instrumentation changes.
