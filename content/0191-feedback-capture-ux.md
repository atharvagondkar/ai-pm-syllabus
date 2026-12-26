---
title: feedback capture UX
group: TRACK B — AI Product Management (core to frontier)
order: 191
---
# feedback capture UX

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Feedback capture UX is how a product collects user judgement on AI outputs — thumbs up/down, edits, regenerations, corrections, ratings, free text — and routes it into evaluation, training and product decisions. Done well, it is the cheapest labelled data you will ever get; done badly, it is a button nobody presses whose data nobody trusts.

## Intuition
Explicit feedback is sparse and biased; implicit feedback is plentiful and ambiguous. The design problem is capturing signal at the moment of judgement with near-zero effort, then interpreting it honestly. A thumbs-down tells you something failed but not what; an edit tells you exactly what the right answer was. The most valuable feedback is often a by-product of the workflow itself.

## Diagram

```text
Output -> lightweight feedback (thumbs, edit, regenerate, report)
  -> reason capture -> labelled dataset -> evals + fixes -> close loop
```

## How it works / Formal theory
Layer the signals by cost and value. **Implicit**: acceptance without edit, edit distance between AI draft and sent version, regeneration count, abandonment, escalation to human, downstream outcome (ticket reopened, payment disputed). **Explicit lightweight**: thumbs, star rating, reason chips ("Wrong amount", "Wrong tone", "Missing info") shown after a thumbs-down. **Explicit rich**: correction field, "show me the right answer", free-text with optional contact. Design rules: ask at the point of use, not in a later survey; one tap maximum for the common case; always close the loop visibly ("Thanks — this helps improve extraction") and occasionally substantively (tell users when a reported issue is fixed). Route data with full context: prompt, output, model version, retrieved sources, user action — feedback without the artefact is unactionable. Correct for bias: dissatisfied users over-report; power users dominate; feedback on visible failures misses silent wrong answers. Triangulate with sampled human review of unflagged outputs. Privacy: feedback may contain PII; consent and retention rules apply, and users must know whether corrections train models.

```
signal value ≈ specificity × representativeness × actionability ÷ user effort
edits > reason chips > thumbs > star ratings > surveys
```

## Worked example (hypothetical)
Hypothetical: an AI drafts support replies; agents send 30,000 monthly. Thumbs capture is 1.2% of drafts. Edit-distance tracking covers 100%: 62% sent unchanged, 28% lightly edited, 10% heavily rewritten. Clustering heavy edits shows 40% involve adding a policy exception the model missed. The team adds that policy to retrieval and a reason chip "Missing exception". Heavy-rewrite rate falls to 6% in a month (hypothetical), worth roughly 1,200 fewer rewrites × 3 minutes = 60 agent-hours monthly. The implicit signal found the problem; the chip confirmed the fix.

## Comparisons & trade-offs
| Signal | Coverage | Specificity | Bias risk |
|---|---|---|---|
| Accept/edit distance | ~100% | High | Low effort ≠ correct |
| Thumbs up/down | 1–5% typical | Low | Negativity and power-user bias |
| Reason chips | Subset of thumbs | Medium | Chip taxonomy shapes answers |
| Corrections | Low | Highest | Only motivated users |
| Outcome metrics | High, delayed | Medium | Confounded by other factors |

## Failure modes & traps
- **Feedback into a void**: collecting ratings nobody reviews; users learn it is pointless and stop. Publish internally what changed because of feedback.
- **Treating thumbs as ground truth**: training or gating releases on biased sparse labels; use them for triage, validate with sampled review.
- **Asking too often**: rating prompts after every response create fatigue and gaming; sample instead.
- **Missing context**: a thumbs-down with no stored prompt/output/version cannot be reproduced or fixed.
- **Punishing honesty**: if corrections are used to judge the employee giving them, feedback stops or turns dishonest.

## Interview follow-ups
**Q: Users barely use thumbs. What do you do?** A: Lean on implicit signals — edits, regeneration, escalation — and add reason chips at failure moments. Sampled expert review covers silent errors.
**Q: How does feedback become model improvement?** A: Triage clusters → add cases to the golden eval set → fix prompt/retrieval/model → verify on evals before release. Feedback that skips the eval set causes whack-a-mole.
**Q: How do you handle biased feedback?** A: Weight by segment, compare against random-sample review, and report feedback metrics with coverage rates so nobody mistakes 1% of users for all users.
**Q: Should users know feedback trains the model?** A: Yes — state it plainly, offer opt-out where required, and separate service-improvement use from training use in consent.

## Cheat sheet
- Edits are the richest signal; thumbs are triage, not truth.
- One tap at point of use; reason chips after negative ratings.
- Store full artefact context with every feedback item.
- Correct for sparsity and negativity bias with sampled review.
- Close the loop: show users feedback changed something.

## Metrics and rollout
Report feedback health with denominators: coverage rate per signal, distribution across user segments, time from feedback cluster to shipped fix, and the share of eval-set cases sourced from real feedback. Set a service level for triage — for instance, top clusters reviewed weekly with an owner and a disposition — so collection never outruns response. Roll out implicit signals first because they need no user behaviour change, then lightweight explicit capture at failure moments, then correction flows for expert users. Guard the dataset: deduplicate, strip PII, version the taxonomy of reason chips, and keep a held-out random sample for unbiased quality measurement that feedback selection cannot contaminate.

## Operating the feedback loop
Assign an owner for the weekly triage: cluster new feedback, label severity, decide fix type (prompt, retrieval, data, model, UX copy), and record disposition so contributors can see outcomes. Publish a short internal changelog linking shipped fixes to the feedback that prompted them; this sustains participation better than any incentive scheme. Watch for feedback manipulation — coordinated ratings, competitors poisoning corrections, employees gaming quality scores — by weighting trusted sources and validating clusters against sampled review before acting. Finally, retire feedback prompts that no longer inform decisions; every ask spends user goodwill, and the budget should go to moments where the signal changes what the team does next.
