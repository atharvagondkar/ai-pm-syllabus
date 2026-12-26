---
title: feedback loops (explicit/implicit
group: TRACK B — AI Product Management (core to frontier)
order: 179
---

# Feedback loops (explicit/implicit)

## Definition
Feedback loops capture signals about AI output quality and route them into improvement. Explicit feedback is deliberately given: thumbs up/down, ratings, corrections, reported errors. Implicit feedback is inferred from behaviour: acceptance, edits, overrides, retries, abandonment, escalation, downstream outcomes. A loop exists only when signals change the system — prompts, retrieval, data, models, routing — and the change is verified.

## Intuition
Explicit feedback is customers filling in comment cards: rare, biased toward extremes, but articulate. Implicit feedback is watching what customers actually do: they reorder the dish or leave it uneaten. A good restaurant reads both and, crucially, changes the menu. Collecting comment cards that nobody reads is not a feedback loop; it is a suggestion box over a bin.

## Diagram

```text
User feedback (explicit ratings + implicit edits/retries/abandon)
  -> label + cluster -> eval cases + training data -> improved model
  -> measure whether feedback rate actually falls
```

## How it works / Formal theory
Explicit signals: low volume (often 1-5% of interactions), self-selected, but rich — especially free-text corrections and error reports, which are pre-labelled failure cases. Design for low friction and specificity: one tap plus optional reason categories mapped to your failure taxonomy, so feedback arrives pre-clustered.

Implicit signals: high volume, continuous, but ambiguous. An edit may mean the draft was wrong or merely not to taste; abandonment may mean failure or a phone call. Interpretation requires joining signals: acceptance plus outcome success is strong; acceptance plus reopen is automation bias. Edit distance, override, retry-with-rephrase and escalation are the workhorses for copilots and agents.

```
loop closure test:
signal captured -> clustered -> fix shipped -> metric verified moved
if any arrow is missing, you have telemetry, not a loop
```

Routing matters: feedback should land in the same failure taxonomy as evals, so production signals, golden-set gaps and fix priorities share one vocabulary. Close the loop with users where possible — "you reported this; it is fixed" — which measurably increases future feedback quality and trust. Guard against feedback poisoning and gaming: coordinated ratings, competitors, or users training the system toward their private benefit; weight signals by account standing and corroborate before acting.

Feedback also has a time dimension: immediate signals suit interface and tone; outcome signals (reopen, refund, churn) arrive days later and must be joined back to the original interaction to be useful.

## Worked example
Hypothetical: a drafting copilot collects thumbs ratings: 4% of drafts rated, 82% positive — reassuring and nearly useless. Implicit signals tell another story: 38% of drafts edited heavily, and heavy-edit drafts correlate with one intent, billing disputes, where retrieval pulls outdated policy. Explicit free-text on that intent, though sparse, names the exact stale document. Fix: corpus refresh, regression cases from reported examples, and a reason-category button added to the rating UI. Heavy-edit rate on disputes falls from 52% to 24%. Neither signal alone sufficed: implicit found where, explicit explained why.

Feedback design should also respect the moment of asking. Prompting for ratings mid-task, after errors, or on every interaction trains users to dismiss reflexively and poisons the signal with annoyance. Ask at natural completion points, sample rather than census, and make the negative path as easy as the positive — a feedback system that makes praise one tap and complaint five screens will report a satisfaction that does not exist.

## Comparisons & trade-offs
| Signal | Volume | Clarity | Bias | Best use |
|---|---|---|---|---|
| Thumbs/ratings | Low | Medium | Self-selection, extremes | Sampling trigger, trend |
| Free-text corrections | Very low | High | Vocal users | Failure cases, taxonomy growth |
| Acceptance/edit/override | High | Medium | Ambiguous motives | Quality proxy, fix targeting |
| Retry/rephrase | High | Medium | User skill varies | Comprehension failures |
| Downstream outcomes | Medium, delayed | High | Confounding | Ground truth, loop verification |

## Failure modes & traps
- **Suggestion-box syndrome:** feedback collected, never clustered, never shipped against.
- **Literalism:** thumbs-down treated as ground-truth labels without reading cases.
- **Implicit over-reading:** every edit counted as failure; taste edits swamp real errors.
- **No taxonomy join:** feedback vocabulary separate from eval vocabulary; signals cannot prioritise fixes.
- **Poisoning and gaming:** unweighted signals manipulated by coordinated or self-interested users.
- **Loop never verified:** fix shipped, metric never checked; the loop is open at the last arrow.

## Interview follow-ups
**Q: Explicit versus implicit feedback?**
A: Explicit is sparse, biased, articulate; implicit is voluminous, continuous, ambiguous. Use implicit to find where, explicit to learn why, outcomes to verify.

**Q: Thumbs-up rate is 85%. Meaningful?**
A: Weakly. Check rating volume, self-selection, and behavioural signals alongside; treat ratings as a sampling trigger for reading cases.

**Q: How do you close the loop?**
A: Cluster into the failure taxonomy, prioritise fixes, ship, verify the metric moved, and tell reporting users. Missing any step means telemetry, not a loop.

**Q: Feedback poisoning defences?**
A: Weight by account standing, corroborate across signals, rate-limit, and require human review before feedback changes policy-sensitive behaviour.

**Q: Which implicit signals for an agent?**
A: Override and undo, escalation, task completion and reversal, retry patterns, and downstream outcomes joined back to the episode.

## Cheat sheet
- Explicit: sparse and articulate. Implicit: voluminous and ambiguous.
- Implicit finds where; explicit explains why; outcomes verify.
- Map feedback reasons to the failure taxonomy at capture time.
- A loop requires signal, cluster, fix and verified movement.
- Weight signals; guard against poisoning and gaming.
- Tell users when their report caused a fix.
