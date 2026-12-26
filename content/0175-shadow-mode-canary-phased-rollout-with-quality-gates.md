---
title: shadow mode, canary, phased rollout with quality gates
group: TRACK B — AI Product Management (core to frontier)
order: 175
---

# Shadow mode, canary, phased rollout with quality gates

## Definition
Shadow mode runs a new model or system on live traffic without showing its outputs to users, comparing them against the incumbent. Canary release exposes a small percentage of real users, then expands in phases. Quality gates are the pre-agreed metrics and thresholds that decide whether each phase expands, holds or rolls back. Together they are how probabilistic systems earn production exposure gradually, with evidence at each step.

## Intuition
A new pilot does not start with a full passenger load in a storm. They fly the simulator, then supervised routes, then solo. Shadow mode is the simulator with real weather data; canary is the supervised route with a few passengers; phased rollout is earning the full schedule. Skipping stages does not save time; it converts discoverable problems into incidents.

## Diagram

```text
Shadow (mirror traffic, no user impact) -> canary (small % live)
  -> phased % ramp with quality gates -> full rollout
Any gate breach -> automatic rollback to previous version
```

## How it works / Formal theory
Shadow mode: duplicate live inputs to the candidate, log outputs, compare quality (judge-scored sample), latency, cost and disagreement patterns against production. It catches distribution surprises safely, but cannot measure user behaviour — acceptance, edits, follow-ups — because users never saw the output. It also costs double inference on shadowed traffic, so sample rather than mirror everything when volume is high.

Canary: route a small, representative slice of users (1-5% typical) to the candidate with online metrics live: task success, acceptance/edit/override rates, escalation, latency, cost, harm signals. Phases expand — 5%, 25%, 50%, 100% — each gated. Gate criteria are written before the canary starts, including rollback triggers and who can pull them, because mid-incident is the wrong time to negotiate thresholds.

```
phase gate example (hypothetical):
expand if: task success within 1 pt of control, harm signals zero
           severity-5, p95 latency +<20%, cost/task +<15%
rollback if: any severity-5 harm, success drop >3 pts sustained 1 hr
```

Sample size discipline applies: a 1% canary of a low-traffic feature may take days to resolve a 2-point quality difference; plan phase durations from traffic and the effect size you must detect, not from impatience. Segment canaries carefully — early adopters and one geography may not represent the whole; a canary that excludes the risky segment proves little about it.

## Worked example
Hypothetical: replacing the model behind a claims assistant. Shadow on 20% sampled traffic for a week: judge-scored quality equal, but disagreements cluster on multi-vehicle claims where the candidate omits a required question. Fix, re-shadow clean. Canary 5% for three days: task success 87% versus 86% control, escalation flat, cost per task down 18%. Expand 25%, then 100% over two weeks, gates green throughout. Total elapsed: three weeks. The shadow phase caught, for free, a defect that a direct launch would have turned into mishandled claims and rework — the economic case for staging in one episode.

Communication during rollout is part of the mechanism, not decoration. Support teams need to know a canary is live, which users are in it, and how to report suspected issues with the identifiers engineers need. Users in regulated or high-stakes contexts may need disclosure that an AI system is assisting. A technically perfect rollout that surprises support or users converts small defects into trust incidents; brief the humans around the system with the same care as the gates themselves.

## Comparisons & trade-offs
| Stage | Real users affected | Measures | Cost | Misses |
|---|---|---|---|---|
| Offline evals | None | Golden-set quality | Low | Real distribution, behaviour |
| Shadow mode | None | Quality on live inputs, disagreement | Double inference on sample | User acceptance, edits |
| Canary | Small slice | Online metrics, harm, cost | Blast radius contained | Rare segments, slow effects |
| Phased rollout | Growing | Same, at scale | Monitoring effort | Long-term drift |
| Big-bang launch | Everyone | Everything, too late | Incident risk | Nothing — that is the problem |

## Failure modes & traps
- **Gates invented mid-rollout:** thresholds negotiated under pressure always bend toward shipping.
- **Canary slice unrepresentative:** only happy-path users or one region; risky segments untested until 100%.
- **Underpowered phases:** expanding before the sample can detect the harm you care about.
- **Shadow forever:** endless comparison without a decision rule or date.
- **Rollback untested:** the trigger fires and nobody knows if rollback actually works; rehearse it.
- **Watching averages only:** segment-level harm diluted in overall metrics during expansion.

## Interview follow-ups
**Q: Shadow versus canary — what does each prove?**
A: Shadow proves quality on live inputs without user risk, but not user behaviour. Canary proves online metrics on a small real slice. You need both for consequential changes.

**Q: How do you set phase gates?**
A: Pre-agreed thresholds on task success, harm, latency and cost versus control, with rollback triggers and named authority, written before exposure starts.

**Q: Canary looks fine after a day. Expand?**
A: Only if the sample can detect the effect sizes that matter, including in risky segments. Duration follows statistics, not enthusiasm.

**Q: When is big-bang acceptable?**
A: Trivially reversible, low-stakes changes with strong offline evidence — and even then, a brief canary is cheap insurance.

**Q: Rollback criteria?**
A: Any severity-5 harm, sustained quality drop beyond threshold, cost or latency breach — defined in advance, rehearsed, executable in minutes.

## Cheat sheet
- Shadow: live inputs, no user exposure, no behaviour signal.
- Canary: small representative slice, online metrics, contained blast radius.
- Gates and rollback triggers written before rollout starts.
- Phase duration from sample-size maths, not impatience.
- Segment metrics during expansion; averages hide harm.
- Rehearse rollback before you need it.
