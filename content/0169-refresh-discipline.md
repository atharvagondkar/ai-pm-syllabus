---
title: refresh discipline)
group: TRACK B — AI Product Management (core to frontier)
order: 169
---

# Refresh discipline

## Definition
Refresh discipline is the scheduled, owned process of keeping eval assets — golden datasets, rubrics, taxonomies, judge prompts and thresholds — current as the product, users, data, policy and models change. It includes adding cases from new failures, retiring stale ones, re-labelling when policy shifts, and versioning every change so score movements remain interpretable.

## Intuition
An eval set is a map, and the territory keeps moving: new features, new user segments, new slang, new regulations, new model behaviour. A map from last year does not merely become less useful; it becomes actively misleading, because teams navigate confidently by it. Refresh discipline is the unglamorous cartography schedule that keeps the map worth trusting. Nobody celebrates it, which is exactly why it needs an owner and a cadence rather than good intentions.

## Diagram

```text
Eval set v1 -> scores;  refresh -> eval set v2 -> scores
Score change = quality change + dataset change + rubric change
Frozen slice isolates real quality change from measurement change
```

## How it works / Formal theory
Decay has identifiable sources. Product change: new capabilities have no coverage, retired features still consume cases. Distribution shift: marketing launches, seasonality and language mix alter what representative means. Policy change: yesterday's correct refusal is today's wrong one. Model change: new failure modes appear that the taxonomy has no name for. Each source implies a refresh trigger, and triggers beat calendars alone — though a calendar backstop catches what triggers miss.

A workable cadence: continuous intake of production failures into a candidate pool; weekly or fortnightly triage adding regression cases; monthly review of slice coverage against current traffic; quarterly re-baselining with a frozen trend slice preserved for comparison. Every change is versioned with a changelog: cases added, retired, re-labelled and why.

```
score change = real quality change + dataset change + rubric change
versioning and a frozen slice let you decompose the three
```

Without decomposition, a score drop after a refresh triggers panic or dismissal, both wrong. Report dual scores during transitions: old set and new set in parallel for at least one cycle. Ownership matters: a named eval owner, with refresh work in the roadmap as capacity, not squeezed into spare time. Judge prompts and rubrics refresh too — a judge calibrated against last year's rubric silently grades against a ghost.

Retirement deserves equal care. Cases that test retired behaviour punish correct responses and teach teams to ignore red results. Archive retired cases with reasons; never silently delete, because audit and trend reconstruction may need them.

## Worked example
Hypothetical: a support assistant's golden set is built at launch, then untouched for eight months while the product adds dispute handling, a new language and a policy change on goodwill refunds. Scores sit reassuringly at 90%. A refresh adds 180 cases from recent production, retires 60 stale ones and re-labels 40 under new policy. New score: 81%, with dispute handling at 68%. Dual reporting shows the frozen launch slice still at 89%, proving the drop is coverage honesty, not a sudden regression. The team fixes dispute flows, and the refreshed set becomes the launch gate. The eight months of 90% were the dangerous period: confidence without coverage.

Refresh work also needs protection from a subtle political failure: scores usually drop after an honest refresh, and the team that refreshed gets blamed for the drop. Leadership must pre-commit to interpreting post-refresh baselines as improved measurement, or rational teams will quietly stop refreshing and scores will stay flattering. State this in the eval charter: a refresh that lowers the score has succeeded, and the response is fixing exposed gaps, not interrogating the cartographer.

## Comparisons & trade-offs
| Approach | Currency | Trend comparability | Cost | Risk |
|---|---|---|---|---|
| Never refresh | Decays silently | Perfect, meaningless | Zero | Confident navigation by old map |
| Continuous unversioned edits | High | Destroyed | Low | Score changes uninterpretable |
| Versioned refresh + frozen slice | High | Preserved via dual reporting | Moderate process | Process skipped under deadline pressure |
| Full rebuild periodically | High at rebuild | Broken each time | High, spiky | Knowledge loss between rebuilds |

## Failure modes & traps
- **Refresh without versioning:** scores move and nobody can say why; trust in evals collapses.
- **Only adding, never retiring:** stale cases punish correct new behaviour and inflate set size and run cost.
- **Refreshing cases but not rubrics/judges:** new cases graded by old definitions.
- **No owner:** refresh is everyone's intention and nobody's calendar entry.
- **Refreshing only after incidents:** coverage gaps discovered by users, repeatedly.
- **Breaking the trend slice:** editing the frozen comparison set, losing the ability to decompose score changes.

## Interview follow-ups
**Q: How often should eval sets refresh?**
A: Continuous failure intake, regular triage into regression cases, monthly slice-coverage review against traffic, quarterly re-baseline — plus trigger-based refresh on product, policy or model changes.

**Q: Score dropped after a refresh. Regression?**
A: Decompose: dual-report old and new sets, check the frozen slice. Usually coverage got honest; treat the new baseline as truth and fix the exposed gaps.

**Q: Who owns refresh?**
A: A named eval owner with roadmap capacity. Shared ownership without a name means decay.

**Q: What gets refreshed besides cases?**
A: Rubrics, taxonomy, judge prompts and calibration, slice definitions and launch thresholds — the whole measurement stack.

**Q: How do you retire a case?**
A: Archive with reason and version, keep it out of scoring, preserve for audit. Never silently delete.

## Cheat sheet
- Eval assets decay with product, distribution, policy and model change.
- Triggers plus calendar backstop; named owner with real capacity.
- Version everything; changelog cases added, retired, re-labelled.
- Frozen trend slice plus dual reporting decomposes score changes.
- Retire stale cases deliberately; archive, do not delete.
- Refresh rubrics and judges alongside cases.
