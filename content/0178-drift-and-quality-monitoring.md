---
title: drift and quality monitoring
group: TRACK B — AI Product Management (core to frontier)
order: 178
---

# Drift and quality monitoring

## Definition
Drift is change over time in inputs, behaviour or quality: input drift (users ask different things, in different languages or formats), concept drift (the right answer changes because policy, prices or facts changed), and model/behaviour drift (a provider updates a model, or your own changes shift outputs). Quality monitoring is the continuous measurement — sampled judging, online metrics, guardrail signals — that detects drift before users or auditors do.

## Intuition
An AI system is less like a bridge, built once and inspected annually, and more like a garden in changing weather: conditions shift daily, and yesterday's healthy state guarantees nothing. Monitoring is walking the garden with instruments. The dangerous failures are rarely sudden collapses; they are slow slides — a language mix shifting, a policy ageing, a provider model quietly changing — that nobody notices because no single day looks alarming.

## Diagram

```text
Baseline quality/inputs -> monitor live samples + input mix
  -> drift or quality drop detected -> alert -> root-cause -> fix
Frozen golden set separates system change from traffic change
```

## How it works / Formal theory
Monitor three layers. Inputs: intent distribution, language mix, input length, new entity rates, retrieval hit quality. Outputs: sampled quality judging against rubrics, refusal and escalation rates, format compliance, citation rates. Outcomes: task success, acceptance/edit/override, complaints, business metrics. Drift in inputs explains quality movement; quality movement without input drift points at the system or the world.

Detection methods range from threshold alerts on key metrics to distribution comparisons (population stability index and similar) on input features, to scheduled eval runs on frozen golden sets — the frozen set isolates system change, while fresh production sampling captures world change. Both are needed; each alone misattributes.

```
alert design:
quality sample: judge 300 production cases/day, alert on
  3-day rolling drop > 3 points vs 28-day baseline, per major slice
input drift: weekly intent/language distribution vs baseline
frozen golden set: nightly run; movement = system change
```

Alert quality matters as much as coverage: thresholds inside noise produce alarm fatigue and ignored pages. Use rolling windows, minimum sample sizes, slice-level alerts only where volume supports them, and a named responder with a runbook: verify, localise (input, system or world), mitigate (rollback, prompt fix, data refresh), and add regression cases.

Provider model updates deserve explicit handling: pin versions where possible, re-run evals on version change, and monitor behaviour fingerprints — refusal rate, verbosity, format — that shift when a silent update lands.

## Worked example
Hypothetical: a support assistant's quality sample slides from 88% to 84% over five weeks, no single week alarming. Slice view: one regional language fell from 86% to 71% while others held. Input monitoring shows that language's share doubled after a marketing campaign, bringing dialectal phrasing the retrieval corpus handles poorly. Diagnosis: input drift exposing a coverage gap, not model decay. Response: corpus expansion for that dialect, golden-set additions, and a slice-level alert so the next slide is caught in days. Without slice monitoring, the average would have hidden the slide until complaints organised themselves.

Monitoring also needs a periodic review of what is not monitored. New features, new languages and new user segments routinely launch without quality sampling, because instrumentation was scoped to the original product. A quarterly coverage audit — every significant slice listed beside its quality estimate and sample size — exposes blind spots before they become incidents. The most dangerous drift is in the slice nobody is watching, and only an explicit coverage review finds it.

## Comparisons & trade-offs
| Signal | Detects | Speed | False-alarm risk |
|---|---|---|---|
| Frozen golden set, nightly | System/model change | Fast | Low; blind to world change |
| Production quality sampling | Real quality movement | Medium | Judge noise, sampling variance |
| Input distribution monitoring | User/world shift | Fast | Benign shifts alert too |
| Online outcome metrics | Business impact | Slow, confounded | Many causes, one number |
| Complaint monitoring | Severe visible harm | Slow | Only the vocal minority |

## Failure modes & traps
- **Averages only:** slice slides diluted into a calm-looking mean.
- **Thresholds inside noise:** alarm fatigue; real alerts ignored with the false ones.
- **No frozen reference:** cannot separate system change from world change.
- **Monitoring without runbook:** alerts fire, nobody owns response, drift continues.
- **Silent provider updates:** behaviour shifts with no version change on your side; fingerprint refusal/verbosity/format.
- **Judge drift:** the measuring instrument changes and masquerades as quality movement; recalibrate judges.

## Interview follow-ups
**Q: Types of drift and how you detect each?**
A: Input drift via distribution monitoring, concept drift via policy/fact change tracking and production sampling, system drift via frozen golden-set runs and behaviour fingerprints.

**Q: Quality dropped 3 points this month. First steps?**
A: Slice it, check input distributions, run the frozen set, verify judge calibration — localise to input, system or world before fixing anything.

**Q: How do you avoid alarm fatigue?**
A: Rolling windows, minimum samples, thresholds beyond noise, slice alerts only where volume supports them, and periodic alert review.

**Q: Provider silently updates the model. Defences?**
A: Version pinning where offered, eval re-runs on change, behaviour fingerprint monitoring, and contractual notice where negotiable.

**Q: Monitoring cadence?**
A: Continuous online metrics, daily quality sampling, nightly frozen-set runs, weekly input-drift review — scaled to traffic and stakes.

## Cheat sheet
- Drift: inputs, concepts (right answers), system behaviour.
- Monitor inputs, outputs and outcomes; slice everything.
- Frozen golden set isolates system change; production sampling catches world change.
- Thresholds beyond noise, rolling windows, named responder with runbook.
- Fingerprint provider behaviour; pin versions where possible.
- Slow slides are the norm; design detection for them.
