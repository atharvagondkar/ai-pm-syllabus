---
title: 'Vibes are off' diagnosis: PM-owned eval cadence
group: TRACK B — AI Product Management (core to frontier)
order: 454
---
# 'Vibes are off' diagnosis: PM-owned eval cadence

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

'Vibes are off' is the moment users, support teams, or the PM sense that an AI feature's quality is slipping before any dashboard confirms it. Answers feel vaguer, tone feels wrong, edge cases fail more often, yet aggregate metrics such as acceptance rate or thumbs-up ratio barely move. This lesson treats that sensation as a signal to be investigated rather than dismissed or obeyed blindly. The discipline is a PM-owned eval cadence: a recurring ritual in which the product manager samples real outputs, judges them against a rubric, clusters failures, and converts qualitative unease into labelled failure categories with counts and escalation thresholds.

Evals, in this context, simply means structured quality checks on model outputs. Automated evals and offline test sets matter, but they lag reality: prompts change, models are updated, user behaviour shifts, and new failure modes appear in production long before a test set covers them. The weekly human ritual is the sensing layer that tells you what to measure next.

## Intuition

Aggregate metrics hide quality problems for predictable reasons. Averages dilute a failing segment. Users who encounter bad outputs often leave silently rather than rating them, so feedback skews positive. And the failures users notice most, such as confident wrongness or a tone that feels dismissive, may be rare enough to vanish in a mean while being common enough to destroy trust. Human reading catches what the mean conceals, because a person notices the one answer in twenty that is embarrassingly wrong.

But unaided vibes are also unreliable. A PM who reads three bad outputs after a model change may panic over noise, and a PM invested in a launch may rationalise real decay. The cadence resolves this tension: sample systematically rather than anecdotally, judge against a written rubric rather than mood, count by failure cluster rather than collecting horror stories, and decide escalation by thresholds agreed in advance. Vibes start the investigation; labelled evidence finishes it.

## How it works / Formal framework

Design the ritual to be small enough to survive busy weeks. Once a week, sample a fixed number of real production outputs, stratified so that important segments, intents, and risk levels are represented rather than drowned by the commonest case. Judge each output against a short rubric: correctness, groundedness in provided sources, tone, format, and safety or policy compliance, scored simply, for example pass, borderline, or fail, with a failure label when it fails. Record results in a running log so trends, not single weeks, drive decisions.

```text
Weekly ritual:
  sample N real outputs (stratified by segment/intent)
  -> judge against rubric (pass / borderline / fail)
  -> label every failure (cluster taxonomy)
  -> count clusters; compare with thresholds
  -> escalate, fix, or add cases to the eval set

Escalation rule example:
  any safety failure, OR a cluster exceeding its
  threshold two weeks running, triggers action
  before the next scheduled release.
```

Maintain the failure taxonomy as a living list: hallucinated fact, ignored instruction, wrong tone, stale information, format break, refusal when it should answer, answer when it should refuse. When a new cluster appears repeatedly, it graduates into the permanent eval set with representative cases, so the automated checks learn from production. Close the loop by reviewing, monthly, whether clusters are shrinking after fixes and whether the rubric still matches what users value. The PM owns this cadence because quality judgement is product judgement; engineering owns the infrastructure that makes sampling and logging easy.

## Diagram

```text
Production outputs
      |
      v
Weekly stratified sample (fixed N)
      |
      v
Rubric judging: pass / borderline / fail
      |
      v
Failure clusters with counts
      |
      +---- below threshold ----> log, watch trend
      |
      +---- above threshold ----> escalate: prompt,
      |                           model, data, or
      |                           guardrail fix
      v
Recurring clusters graduate into
the permanent eval set
```

## Worked example

Consider a hypothetical AI support assistant whose acceptance metric is flat, while support agents quietly complain that answers feel off. All figures are illustrative. The PM institutes a weekly ritual sampling 50 production answers, stratified across billing, technical, and account intents. The rubric scores correctness, groundedness, and tone. In the first hypothetical week, 38 pass, 7 are borderline, and 5 fail. Labelling the failures reveals the story: three are stale policy information after a recent policy change, and two are tone failures in billing disputes, where the assistant sounds curt to already frustrated users.

Neither cluster would move the aggregate acceptance rate visibly, yet both are trust-relevant. The stale-policy cluster exceeds the pre-agreed threshold, so the team checks the retrieval source and finds an outdated document still being served. The fix is data hygiene, not prompt engineering. The tone cluster is added to the eval set with representative cases, and a tone guideline is added to the rubric so future judging is consistent.

Over a hypothetical month, the log shows stale-information failures falling to zero and tone failures declining after a prompt adjustment, while a new small cluster, over-long answers, appears and is watched. The PM can now speak precisely: not vibes are off, but two labelled clusters, with counts, causes, fixes, and trend lines. That precision is what turns a sensation into engineering priorities and stakeholder confidence.

## Comparisons & trade-offs

| Approach | Catches | Misses | Cost |
|---|---|---|---|
| Aggregate dashboards | Large, broad regressions | Segment failures, rare trust-breaking errors | Low, automated |
| Automated eval sets | Known failure modes, regressions | Novel production failures | Medium, needs maintenance |
| Weekly PM sampling | New clusters, tone, real user context | Statistical precision; small samples | One focused hour weekly |
| User feedback review | What users bother to report | Silent churn, unreported failures | Low to medium |
| Ad hoc vibe checks | Whatever you happen to read | Everything systematic; biased by mood | Low, but unreliable |

The trade-offs are manageable. Sampling costs PM time every week, so the sample must be small, stratified, and ruthlessly routine; a ritual that needs half a day will die. Human judging introduces subjectivity, mitigated by a written rubric, example anchors, and occasional double-judging with a colleague to check agreement. Small samples cannot prove small changes, which is acceptable: the ritual is a sensing and clustering tool, while larger automated evals provide statistical confirmation once a cluster is identified.

## Failure modes & traps

The first trap is dismissing vibes because dashboards are green, which delays discovery until churn or complaints force the issue. The mirror trap is obeying vibes without evidence, rolling back changes or churning prompts based on three memorable bad outputs. The cadence exists precisely to avoid both errors.

Other traps include sampling only easy or recent cases, judging without a rubric so standards drift with mood, collecting failure anecdotes without counts or thresholds, and running the ritual without authority to escalate, so findings accumulate while nothing changes. Teams also trap themselves by letting the taxonomy fossilise: if every failure is forced into old labels, new failure modes stay invisible. Finally, beware privacy carelessness when sampling real outputs; follow data-handling rules, minimise personal data in logs, and restrict access appropriately.

## Interview follow-ups

**1. Users say quality feels worse but metrics are flat. What do you do?**
Sample real outputs stratified by segment and intent, judge against a rubric, cluster and count failures, and compare with thresholds before concluding either way.

**2. How do you design a weekly eval ritual?**
Fixed sample size, stratification, short rubric with failure labels, a running log, pre-agreed escalation thresholds, and graduation of recurring clusters into the permanent eval set.

**3. How do you stop human judging being subjective?**
Written rubric with anchored examples, simple pass-borderline-fail scoring, occasional double-judging to check agreement, and trend focus rather than single-week reactions.

**4. When does a vibe become an incident?**
When a safety failure appears at all, or a labelled cluster breaches its threshold repeatedly, triggering escalation ahead of the normal release cadence.

**5. How does this relate to automated evals?**
The ritual discovers and labels new failure modes in production; recurring clusters become eval-set cases so automated checks prevent regression at scale.

## Mastery check

- Design a weekly ritual: sample size, stratification, rubric, labels, thresholds.
- Judge a set of sample outputs and produce failure clusters with counts.
- Write an escalation rule that distinguishes watching from acting.
- Graduate one recurring cluster into permanent eval cases with representative examples.
- Explain, in sixty seconds, why aggregate metrics miss quality decay that users feel.

## Sources

- Polly M. Allen, LinkedIn newsletter: https://www.linkedin.com/pulse/newsletter-february-5th-draft-polly-m-allen-xho9e
