---
title: trust calibration (avoiding both distrust and automation bias/over-reliance)
group: TRACK B — AI Product Management (core to frontier)
order: 196
---
# trust calibration (avoiding both distrust and automation bias/over-reliance)

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Trust calibration is designing so users rely on AI exactly as much as its measured reliability warrants — neither distrusting correct outputs nor over-relying on wrong ones (automation bias). Calibrated trust is task-specific: the same user should trust the system to summarise, verify it on numbers, and ignore it on advice it is not qualified to give.

## Intuition
Trust is not a dial to maximise; it is an error to minimise. Under-trust wastes the product's value — users redo work the AI did correctly. Over-trust is more dangerous: fluent, confident, wrong output gets accepted, and the failure is discovered downstream where it costs more. Because LLM fluency is constant regardless of correctness, users get no natural signal — the product must supply the calibration signals the model does not.

## Diagram

```text
User acceptance: P(accept | correct) high, P(accept | wrong) low
Maximise the gap (calibrated trust), not raw acceptance rate
```

## How it works / Formal theory
Calibration levers: **evidence display** (citations, source highlights, data used) lets users verify cheaply; **uncertainty communication** (ranges, "check this field", calibrated confidence) directs scrutiny; **friction proportional to risk** (review steps for consequential outputs, none for trivial); **track-record transparency** (accuracy by task, recent performance) grounds expectations; **error visibility** (admitting and explaining mistakes) paradoxically increases appropriate trust. The research base: automation bias grows with workload, time pressure and system reliability — paradoxically, the better the system, the less users check, so the rare error sails through. Countermeasures include forcing functions on high-stakes fields, random audit prompts, and designing review so the human forms an independent judgement before seeing the AI's answer where anchoring is a risk (e.g. credit decisions). Measure calibration directly: acceptance rate of correct outputs versus incorrect outputs in seeded-error studies. Ideal: high acceptance when right, high rejection when wrong — the gap between those rates is your calibration quality.

```
calibration gap = P(accept | correct) − P(accept | incorrect)
maximise the gap, not overall acceptance
```

## Worked example (hypothetical)
Hypothetical: analysts use AI-extracted financials. Seeded-error study: 90% of extractions correct; analysts accept 96% of correct ones and 71% of incorrect ones — strong over-reliance. Interventions: source highlighting per figure, amber flags on low-confidence fields, and a required glance-confirm on three critical fields. Re-test (hypothetical): acceptance of correct stays 94%, acceptance of incorrect falls to 28%. Review time rises 6 seconds per case. The product did not get more accurate; the human–AI system did, which is the metric that matters.

## Comparisons & trade-offs
| Signal | Effect on calibration | Risk |
|---|---|---|
| Citations / source highlights | Enables cheap verification | Citation theatre if sources don't support claim |
| Confidence scores | Directs scrutiny if calibrated | False precision; misread as guarantee |
| Friction on high-stakes fields | Catches consequential errors | Fatigue if over-applied |
| Accuracy track record | Grounds expectations | Averages hide weak segments |
| Human-like persona | Raises trust indiscriminately | Over-reliance, misplaced intimacy |

## Failure modes & traps
- **Fluency = truth illusion**: polished prose and formatting inflate perceived accuracy; design must counteract, not exploit, this.
- **Confidence theatre**: uncalibrated percentages ("87% confident") with no measured basis.
- **Reliability paradox**: as accuracy improves, checking decays; maintain audit sampling and seeded checks permanently.
- **Blame asymmetry**: users blame themselves for missing AI errors if design implied the system was authoritative; accountability design matters.
- **One global trust setting**: same cues for summarisation and for payment amounts; calibrate per task and stakes.

## Interview follow-ups
**Q: How do you measure trust calibration?** A: Seeded-error studies measuring acceptance of correct vs incorrect outputs; in production, override rates, edit rates and downstream error discovery, segmented by task.
**Q: Users ignore uncertainty warnings. Then what?** A: Move from warnings to structure: forced review of critical fields, defaults that require confirmation, or removing autonomy for that step. Warnings are the weakest control.
**Q: Is more trust always good for growth?** A: Calibrated trust drives retention; over-trust drives the incident that ends the product. Optimise the calibration gap.
**Q: How does calibration differ for experts vs novices?** A: Experts can verify with evidence; novices need constrained scope, worked examples and stronger defaults. Same model, different scaffolding.

## Cheat sheet
- Goal: maximise P(accept|correct) − P(accept|incorrect), not acceptance overall.
- Levers: evidence, uncertainty cues, risk-proportional friction, track record.
- Automation bias worsens as reliability and workload rise — audit permanently.
- Independent judgement before AI answer where anchoring is dangerous.
- Calibrate per task and stakes; fluency is not a reliability signal.

## Metrics and rollout
Build a recurring calibration study into the research cadence: seeded errors across key tasks, measuring catch rates by user segment and interface variant. In production, monitor override and edit rates as leading indicators — a falling override rate may mean improving quality or decaying vigilance, and only sampled audits can tell which. Roll out calibration features with the same rigour as model changes, A/B testing catch rates rather than satisfaction. Report human–AI system accuracy, not model accuracy alone, to leadership; that number is what customers actually experience.

## Calibration across the lifecycle
Trust calibration is not a launch setting. New users need stronger scaffolding and clearer uncertainty cues; experienced users need efficiency without losing the checks that catch rare errors. As model quality improves, recalibrate friction downward deliberately, using seeded-error evidence, rather than letting checking decay on its own. After an incident, expect trust to drop below the calibrated level and plan recovery: transparent explanation, visible fixes, temporary extra verification. Segment calibration by stakes as well as experience — the same expert analyst should move fast on summaries and slow on payment instructions, and the interface should enforce that difference rather than relying on vigilance.
