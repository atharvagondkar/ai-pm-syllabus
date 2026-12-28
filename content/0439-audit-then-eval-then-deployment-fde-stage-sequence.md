---
title: Audit, then eval, then deployment: FDE stage sequence
group: Latest — Dec 2026 update
order: 439
---
# Audit, then eval, then deployment: FDE stage sequence

> L14. Forward Deployed Product Manager (FDPM) syllabus (2026)

## Definition

Audit, then eval, then deployment is a three-stage sequence for forward-deployed work — work done embedded with a customer, inside their real workflow, rather than from a distant product roadmap. First, audit the workflow as it actually runs: who does what, with which data, where time, money and errors concentrate, and which constraints are non-negotiable. Second, agree and run an evaluation: a representative set of cases with explicit pass criteria, scored before anything is built or bought, so "good" is defined in advance. Third, deploy the smallest intervention that passes the eval, into the real workflow, with monitoring and a rollback path. The sequence is a discipline against the commonest failure in applied AI: building first, then searching for a problem and a success criterion that flatter the build.

## Intuition

Think of it as medicine rather than construction. A good clinician takes a history and examines before prescribing, agrees what improvement would look like, and only then treats — with follow-up. Skipping the audit is prescribing from the patient's self-diagnosis, which is often wrong in an interesting way: customers ask for a chatbot when the real pain is that their data is scattered, or ask for automation when the bottleneck is an approval step no model can remove. Skipping the eval is treating without a baseline, so nobody can tell whether the intervention helped. The sequence also decides where AI does not belong: a healthy audit frequently concludes that a rule, a form redesign or a process change beats a model, and that conclusion is a success, not a failed sale.

## How it works / Formal framework

**Stage 1 — Audit (business reality).** Shadow the work; do not rely on process documents. Map the workflow end to end, sample real cases including exceptions, and quantify volume, handling time, error rate, rework and delay at each step. Identify data availability and quality, system access, compliance constraints and the human decision points. Output: a one-page workflow map with the costliest steps ranked, and candidate intervention points labelled AI, rules, or process change.

**Stage 2 — Eval (judgement).** Build a golden set from real, representative cases, including hard and edge cases, with expected outcomes agreed by the customer. Define pass criteria before seeing model output: accuracy or task success, latency, cost per case, and hard guardrails such as never inventing a policy. Score the current human or rule-based baseline on the same set, so the bar is "beat the status quo on what matters", not an abstract percentage.

**Stage 3 — Deployment (building).** Ship the smallest slice that passes the gate, to a limited cohort, with logging, human override, monitoring against the same eval criteria, and a rehearsed rollback. Expand only on evidence.

The gate rule can be written plainly:

```text
Proceed to deployment only if:
  eval score >= agreed threshold on representative cases
  AND guardrail violations = 0 on the golden set
  AND expected value = volume x (baseline cost - new cost)
                       - build, run and review costs  >  0
Otherwise: fix data/process, narrow scope, or stop.
```

Each stage has a kill option. An audit may show the pain is too small; an eval may show no approach beats the baseline safely; a pilot may show users route around the tool. Naming kill criteria in advance protects both sides from sunk-cost escalation.

## Diagram

```text
 AUDIT                 EVAL                    DEPLOYMENT
 real workflow   -->   golden set +      -->   smallest slice
 volumes, errors,      pass criteria,          limited cohort,
 exceptions, data      baseline scored         monitor + rollback
      |                     |                       |
      +-- kill: pain        +-- kill: cannot        +-- kill: no
          too small             beat baseline           adoption/value
```

## Worked example

Hypothetical example: a logistics firm asks for an AI agent to answer customer delivery queries. The audit finds, hypothetically, 2,000 queries weekly, but 55% ask one question — where is my parcel — and agents spend most time copying tracking data between two systems. The real problems are a missing self-service tracking page (plain software) and a minority of genuinely ambiguous cases. The eval set is built from 200 sampled queries with agreed correct answers; the baseline team scores 92% accuracy at six minutes per query. A prototype that drafts answers from tracking data scores 94% on the golden set with zero invented delivery dates, at one minute of review per query. Deployment starts with drafting only, for one depot, while the tracking page is built separately. Hypothetical saving: roughly 2,000 × 5 minutes ≈ 167 hours weekly at full rollout, minus review and running costs — but the honest headline is that the audit redirected half the budget from AI to a web page, which is exactly what the sequence is for.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Risk |
|---|---|---|---|
| Build first, demo fast | Visible momentum | Solves the stated, not real, problem | Shelfware, rework |
| Audit, then build | Right problem, quantified pain | Slower first artefact | Analysis paralysis if unbounded |
| Audit, eval, deploy | Success defined before spend | Needs customer time and real cases | Eval set unrepresentative |
| Vendor-led pilot | Fast access to capability | Criteria set by seller | Lock-in before evidence |
| Big-bang rollout | One change to manage | No contained failure | Workflow-wide disruption |

## Failure modes & traps

Auditing by interview alone produces the official process, not the real one; always sample actual cases and exceptions. An eval built from easy or synthetic cases flatters every approach and collapses in production, so weight the golden set towards the cases that cost money. Moving the pass threshold after seeing results converts eval into marketing. Deploying without a baseline makes improvement unprovable and renewal indefensible. Another trap is scope capture: the customer who requested a build may resist an audit conclusion that they need a process fix, so agree at the start that "do not build" is a legitimate outcome. Finally, treat deployment as the start of evaluation, not the end: drift in data, policy or user behaviour will move scores, and the golden set must be refreshed.

## Interview follow-ups

1. **A customer demands a chatbot by next month. What do you do?** Run a time-boxed audit first, quantify where queries and costs actually concentrate, and agree eval criteria; offer the chatbot as one candidate intervention, not the premise.
2. **How do you build a golden set quickly?** Sample recent real cases stratified by type and difficulty, have the customer label expected outcomes, and include known failure and edge cases deliberately.
3. **What if the model beats the baseline on accuracy but costs more per case?** Compare total expected value including review, error and running costs; accuracy alone does not justify deployment.
4. **When is stopping after the audit the right answer?** When quantified pain is smaller than build and run costs, or the fix is a rule or process change with a better return.
5. **How do you keep eval honest after launch?** Monitor live cases against the same criteria, refresh the golden set, and pre-agree thresholds that trigger narrowing, rollback or retirement.

## Mastery check

- Write an audit plan and an eval gate for one deployment before proposing any build, including kill criteria for each stage.
- Explain the sequence in 60 seconds, then give one example where the correct output of an audit is "do not use AI here".
- Sketch the measurement plan: baseline, threshold, guardrails, cohort, rollback trigger and review cadence.

## Sources

- Greg Isenberg: https://www.linkedin.com/feed/update/urn:li:ugcPost:7485052429634461696
