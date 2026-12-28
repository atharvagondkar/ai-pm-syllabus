---
title: 'Open and axial coding of AI failures: saturation before dashboards'
group: TRACK B — AI Product Management (core to frontier)
order: 459
---
# Open and axial coding of AI failures: saturation before dashboards

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Open and axial coding of AI failures is a qualitative error-analysis method, borrowed from grounded-theory research, for discovering what is actually going wrong with an AI feature before building metrics for it. You read real traces — full records of inputs, retrieved context, tool calls and outputs — and annotate each failure in free text (open coding). You then group those notes into a small set of distinct, non-overlapping failure modes with binary definitions (axial coding). You repeat with fresh traces, re-coding earlier ones as categories sharpen, until new traces stop revealing new failure modes: theoretical saturation.

The claim of the method is sequencing: error analysis first, dashboards second. Metrics built before you know the failure taxonomy measure what is easy to count, not what matters, and teams end up optimising a groundedness score while the real problem is that the agent calls the wrong tool.

## Intuition

AI failures are open-ended. Unlike a crashed endpoint, a bad answer can be wrong in ways nobody enumerated in advance: stale facts, ignored constraints, sycophantic agreement, a correct answer to the wrong question, a tool called with plausible but wrong arguments. Any fixed metric list written from imagination will miss the failures your users actually hit. Reading traces is how the unknown becomes enumerable.

Coding turns reading into evidence. Free-text notes preserve the specific surprise of each failure; axial categories convert surprises into countable modes with definitions two people can apply consistently. Saturation is the stopping rule that makes the work finite: once additional traces only repeat known modes, you have a taxonomy worth quantifying. Counting then tells you where the mass is, so fixes and evaluators target the largest, most severe modes first.

## How it works / Formal framework

Collect roughly 100 diverse traces: real production samples stratified by intent, segment and outcome, supplemented by synthetic traces generated from failure hypotheses (for example, ambiguous requests, missing data, adversarial phrasing) to probe suspected weak spots. Read each trace end to end — for agents, including intermediate steps — and write an open code: a short note naming what went wrong, or that nothing did. Code the first failure you find, since later errors often cascade from it.

Then axial-code: cluster open codes into failure modes that are mutually exclusive, binary (present or absent in a trace), and defined by observable criteria with examples. Re-code all traces against the draft taxonomy; where traces fit two modes or none, sharpen definitions. Add fresh traces in batches and track the discovery curve. A practical saturation rule:

$$\text{saturated when } \frac{\text{new modes in last batch}}{\text{traces in batch}} \approx 0 \text{ across two consecutive batches}$$

Finally, count mode frequencies and severity, and route each mode to its remedy. Specification failures — the system was never told the right behaviour — are fixed in prompts, specs or data. Generalisation failures — it was told, but does not reliably comply — get evaluators: deterministic checks where possible, otherwise a calibrated judge per failure mode. The taxonomy becomes the eval suite's table of contents.

## Diagram

```text
~100 diverse traces (real + synthetic probes)
        |
        v
Open coding: free-text note per trace
(first failure; read full trajectory)
        |
        v
Axial coding: cluster into binary,
non-overlapping failure modes
        |
        v
Re-code all traces; sharpen definitions
        |
        +-- new modes still appearing? --+
        |      add trace batch            |
        +---------------------------------+
        | saturated
        v
Count frequency x severity
        |
        +-- specification failure -> fix prompt/spec/data
        +-- generalisation failure -> build evaluator
```

## Worked example

Consider a hypothetical AI assistant that answers HR policy questions for employees. All figures are illustrative. The team had a dashboard showing 92% judge-scored groundedness, yet employees distrusted answers. They sample 100 traces across policy areas and open-code them. Notes include "cited parental-leave policy from wrong country", "answered confidently though policy silent", "correct policy, wrong effective date", and "refused a question the policy covers".

Axial coding produces six modes: wrong-jurisdiction retrieval (14 traces), answering beyond the policy (11), stale version cited (8), over-refusal (6), format that buries the key condition (5), and arithmetic error in leave balances (3); the rest pass. Two further batches of 25 traces add no new modes, so the taxonomy is saturated. The fixes follow the counts: jurisdiction metadata filtering in retrieval, an explicit "policy is silent" behaviour in the spec, version-aware indexing, and one judge evaluator per top mode. The groundedness dashboard was not wrong — answers were grounded in retrieved text — it was measuring beside the point. Coding found the point.

## Comparisons & trade-offs

| Approach | Discovers | Misses | Cost |
|---|---|---|---|
| Open + axial coding | Unknown failure modes, real user context | Precise rates; needs follow-up counting | Hours of expert reading per cycle |
| Pre-built metric dashboard | Trends in known dimensions | Modes nobody imagined | Cheap once built; misleading if premature |
| Judge scoring on rubric | Scalable quality signal | Whatever the rubric omits | Medium; calibration required |
| User feedback mining | Failures users notice and report | Silent failures, unreported segments | Low; biased sample |
| Synthetic trace probes | Hypothesised weak spots on demand | Failures nobody hypothesised | Low–medium; generation effort |

The trade-off is depth versus scale. Coding is slow and sample-limited, so it cannot estimate small rates; dashboards and judges scale but only within known categories. Sequence them: code to discover and define, then automate counting of what coding found, then re-code periodically because new modes emerge as usage and models change.

## Failure modes & traps

Trap one is coding from outputs alone without the trace: you cannot tell whether retrieval, reasoning or tool use failed, so categories blur. Trap two is vague axial modes — "bad quality", "hallucination" — that overlap, cannot be applied consistently, and lead nowhere. Modes must be binary, observable and tied to a remedy.

Further traps: sampling only failures users reported, which skews the taxonomy; stopping after 20 traces and declaring saturation; letting one coder's blind spots define the taxonomy without a second reader on a subsample; counting frequency without severity, so a rare catastrophic mode ranks below a common cosmetic one; and treating the taxonomy as permanent. Models, data and users drift, so saturation expires — schedule re-coding after major changes and at a regular cadence.

## Interview follow-ups

**1. Your eval dashboard is green but users complain. First move?**
Read real traces and open-code failures; the dashboard likely measures known dimensions while the actual failure modes are unenumerated.

**2. How many traces do you need?**
Start around 100 diverse traces, add batches until saturation — new batches stop revealing new modes — rather than fixing a magic number.

**3. What makes a good failure mode?**
Binary, non-overlapping, defined by observable criteria with examples, and routed to a remedy: spec fix or evaluator.

**4. Specification versus generalisation failure — why distinguish?**
Specification failures need clearer prompts, specs or data; generalisation failures need evaluators and regression checks. The fix differs, so the label must too.

**5. How does coding connect to automated evals?**
The saturated taxonomy defines what to count; top modes become deterministic checks or calibrated per-mode judges in the eval suite.

## Mastery check

- Sample 100 traces with a stratification plan and synthetic probes.
- Open-code traces, noting first failure per trace.
- Axial-code into binary, non-overlapping modes with definitions and examples.
- Apply a saturation stopping rule across batches.
- Route each mode to spec fix or evaluator, ranked by frequency times severity.

## Sources

- Paweł Huryn, LinkedIn article on error analysis for AI PMs and engineers: https://www.linkedin.com/pulse/highest-roi-activity-ai-pms-engineers-2026-paweł-huryn-uitef
- Hamel Husain, "Your AI Product Needs Evals": https://hamel.dev/blog/posts/evals/
- Shankar et al., research on validating LLM judges and error analysis (UC Berkeley) — named without URL.
