---
title: online metrics (task success, acceptance/edit/override rates, escalation, CSAT, business outcome)
group: TRACK B — AI Product Management (core to frontier)
order: 176
---

# Online metrics (task success, acceptance/edit/override rates, escalation, CSAT, business outcome)

## Definition
Online metrics measure an AI system in real use: task success (the user's goal achieved), acceptance rate (output used as-is), edit rate and edit distance (how much users change outputs), override rate (users rejecting or reversing AI actions), escalation rate (handover to humans), CSAT, and ultimately business outcomes such as conversion, resolution cost or retention. They are the ground truth offline evals only approximate.

## Intuition
Offline evals are rehearsals; online metrics are opening night, every night, with an audience that did not read your script. Users reveal what quality actually means by what they accept, fix, undo and abandon. A system can ace its golden set and still fail online if the golden set imagined the wrong users — which is why online metrics arbitrate every argument offline evals start.

## Diagram

```text
Live usage -> task success | accept/edit/override | escalation
           -> CSAT + business outcome -> slice by segment/intent
High acceptance + flat outcomes = suspect automation bias
```

## How it works / Formal theory
Design a metric stack from behaviour to business. Task success needs a definition per product: ticket resolved without reopening, refund completed, draft sent. Acceptance/edit/override are the copilot trio: high acceptance with low edits suggests genuine usefulness — or automation bias, which is why acceptance must be paired with outcome quality sampling. Edit distance distinguishes cosmetic tweaks from wholesale rewrites; a draft edited 80% is a rejection wearing acceptance's clothes.

Escalation rate is double-edged: too high means the AI is not coping; suspiciously low may mean users cannot reach humans. CSAT is lagging, sparse and self-selected — useful as a trend, treacherous as a target. Business outcomes close the loop but arrive slowly and confounded; attribute carefully with holdouts or phased rollouts where possible.

```
healthy copilot signature (illustrative):
acceptance 65%, median edit distance 12%, override 4%
escalation 9%, task success 88%, CSAT stable, cost/resolution -30%
warning signature: acceptance 92%, edits ~0, outcomes flat
-> suspect automation bias, sample output quality directly
```

Segment everything: intent, language, user tenure, account value. Guardrail metrics — harm reports, complaint rate, latency, cost per task — sit beside success metrics with their own thresholds, because optimising success alone will eventually spend safety or money to buy it.

## Worked example
Hypothetical: an AI drafting assistant for support agents. Acceptance 71%, but median edit distance 45% and task success (resolution without reopen) unchanged from pre-AI baseline. Reading edits shows agents keep the greeting and rewrite the substantive middle — the draft saves typing, not thinking. The team retrains retrieval on resolved-ticket language and adds structured answer sections. Edit distance falls to 18%, resolution time drops 22%, reopen rate flat. Acceptance alone would have declared victory at launch; edit distance told the truth and directed the fix.

Metric definitions need the same version control as code. When task success is redefined — a longer reopen window, a new completion criterion — trend lines break, and teams argue about whether quality moved or the ruler did. Version definitions, dual-report through transitions, and annotate dashboards. Online metrics are the ground truth only when their definitions are stable enough to trust; casual redefinition turns ground truth into opinion with decimals.

## Comparisons & trade-offs
| Metric | Signal speed | Truth value | Gaming risk | Watch with |
|---|---|---|---|---|
| Task success | Medium | High if well defined | Narrow definitions | Harm, reopen/reversal rate |
| Acceptance rate | Fast | Medium | Automation bias | Outcome sampling |
| Edit distance | Fast | High for copilots | Cosmetic-edit noise | Acceptance, success |
| Override rate | Fast | High for agents | Users not noticing errors | Harm reports |
| Escalation rate | Fast | Ambiguous direction | Blocking human access | CSAT, success |
| CSAT | Slow, sparse | Satisfaction trend | Self-selection | Behavioural metrics |
| Business outcome | Slowest | Ultimate | Confounding | Holdouts, phased rollout |

## Failure modes & traps
- **Acceptance worship:** high acceptance from automation bias while outcomes stagnate.
- **Undefined task success:** measuring activity (messages sent) instead of goals achieved.
- **CSAT as target:** sparse, self-selected, lagging; teams optimise survey timing instead of quality.
- **No segmentation:** harm or failure concentrated in a language or segment, invisible in totals.
- **Guardrails unmonitored:** success bought with cost, latency or safety until the bill arrives.
- **Attribution theatre:** business lift claimed without holdout or phased comparison.

## Interview follow-ups
**Q: Which online metrics for a copilot?**
A: Acceptance, edit distance, task success, time saved measured honestly, escalation, CSAT trend, and sampled output quality to check automation bias.

**Q: Acceptance is 92%. Celebrate?**
A: Investigate. Pair with edit distance, outcomes and quality sampling; near-total acceptance often means users stopped checking.

**Q: How do you define task success?**
A: Per product, as the user's goal verifiably achieved — resolved without reopen, payment completed, draft sent — with reversal windows where relevant.

**Q: Escalation rate fell after launch. Good?**
A: Only if success and CSAT held and human access remained easy. Otherwise you may have trapped users with the AI.

**Q: Connecting AI metrics to business outcomes?**
A: Phased rollouts or holdouts, pre-agreed outcome metrics, and patience for lag; report cost per successful outcome alongside quality.

## Cheat sheet
- Online metrics arbitrate; offline evals only approximate.
- Copilot trio: acceptance, edit distance, override — read together.
- Task success means goals achieved, not activity performed.
- Escalation and CSAT are ambiguous alone; pair with success.
- Segment by intent, language and segment; guardrails beside success.
- Business outcomes need holdouts or phased comparison.
