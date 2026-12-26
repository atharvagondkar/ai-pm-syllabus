---
title: Scoping pilots: success metrics, launch criteria & eval gates
group: Latest — Dec 2026 update
order: 423
---
# Scoping pilots: success metrics, launch criteria & eval gates

## Definition

Scoping a pilot means defining, before building, the users, data, workflow slice, ground-truth evaluation set, success metrics, eval gates and the launch, expand or kill criteria that will be judged at the end. For AI deployments the pilot is an experiment with commercial consequences: it must be small enough to run in weeks, realistic enough that results predict production, and instrumented enough that the decision afterwards is evidence-based. Ground truth — labelled examples judged by customer experts — is the pilot's foundation, because without it quality claims are opinions.

## Intuition

A pilot is a contract disguised as a project. Both sides agree what will be tested, on whose data, against which thresholds, and what happens on success or failure. Without that agreement, pilots drift: scope expands, success gets redefined to whatever was achieved, and a pleasant demo substitutes for proof. The eval gate is the clause that protects everyone — the customer from buying a system that does not work on their cases, the vendor from endless free iteration, and users from a launch justified by enthusiasm.

## Diagram

```text
pilot scope (bounded) --> success metrics + eval gates agreed
        |  launch criteria written before the pilot starts
        v
go / no-go on evidence, not demo applause
```

## How it works / Formal theory

Scope narrowly and realistically. Choose one workflow slice, a named user cohort, production-like data including exceptions, and a duration — often four to eight weeks — with milestones for data access, ground-truth creation, prototype, shadow evaluation and limited live use. Build ground truth with client experts: sample cases stratified by type and difficulty, label expected outputs or decisions, adjudicate disagreements, and freeze a held-out portion the team cannot tune against. Define metrics in layers: model quality (accuracy, faithfulness, escalation precision), workflow outcome (cycle time, cost per case), adoption (active users, completion rate) and guardrails (error severity, complaints, override rate).

```
eval_gate: quality >= threshold AND guardrail_breaches == 0 AND adoption >= floor
sample_size_for_quality: n cases so that CI width on pass rate <= agreed margin
   e.g. pass rate 90%, n=300 -> approx +/-3.4 points at 95% confidence
hill_climb: fix largest failure cluster -> re-eval on full set -> repeat until gate or kill date
```

Agree launch criteria (gate passed, support ready, training done), expand criteria (outcome delta at pilot scale) and kill criteria (gate missed after agreed iterations, data access blocked, adoption floor missed) in writing with the sponsor.

## Worked example (hypothetical)

Hypothetical: a six-week pilot for contract-review assistance at a law firm. Week 1 secures data access and selects 40 lawyers; weeks 1-2 build ground truth from 350 historical contracts labelled by senior associates, with 100 held out. Weeks 3-4 prototype and hill-climb: initial clause-extraction accuracy is 84%, failure analysis shows scanned annexes dominate errors, OCR fixes lift accuracy to 92%. Week 5 runs shadow mode on live matters; week 6 limited live use with human approval. The gate — 90% extraction accuracy, zero missed high-risk clauses in held-out set, lawyer time per contract down 30% — is met on quality and time, so expansion proceeds with the annex workflow still human-checked.

Pilot staffing matters as much as pilot scope: name a customer-side owner with authority to unblock data and users, a vendor delivery lead, and the expert labellers whose time is the scarcest resource. Put their hours in the plan explicitly. A pilot that assumes unlimited expert time for ground truth and feedback will slip silently, and the slip will be misread as product weakness rather than resourcing failure.

## Comparisons & trade-offs

| Pilot element | Weak version | Strong version |
| --- | --- | --- |
| Scope | Whole department, all document types | One workflow slice, named cohort |
| Data | Clean samples provided by sponsor | Production-like, exceptions included |
| Ground truth | Vendor-judged demo outputs | Expert-labelled, held-out portion frozen |
| Success metric | User satisfaction quotes | Quality + outcome + adoption + guardrails |
| Duration | Open-ended | 4-8 weeks, dated milestones |
| End decision | Roll forward by default | Launch / expand / kill criteria pre-agreed |

## Failure modes & traps

- **Demo pilot:** curated cases, no ground truth, success declared by applause.
- **Scope creep:** new use cases added mid-pilot until nothing is proven well.
- **Tuning on the test set:** iterating against the same examples used for the gate, inflating quality estimates.
- **Data-access delay:** pilot clock running while security approvals for real data stall; make access a week-one milestone with an owner.
- **No kill criteria:** failing pilots zombie on, consuming capacity and credibility.

## Interview follow-ups

**Q: Design a six-week pilot that can actually prove value.** A: One workflow slice, named cohort, expert-labelled ground truth with held-out set, layered metrics, shadow then limited live use, and written launch/expand/kill gates agreed with the sponsor upfront.

**Q: How large must the ground-truth set be?** A: Large enough that confidence intervals around the gate threshold are decision-useful; a few hundred stratified cases usually beats thousands of easy ones.

**Q: Pilot misses the gate narrowly — extend or kill?** A: Check failure clusters: a fixable dominant cluster justifies one bounded extension; diffuse errors or missed adoption floors argue for kill or rescope.

**Q: Who labels ground truth?** A: Customer experts, with adjudication of disagreements; vendor-only labels do not persuade the customer or predict production.

## Cheat sheet

- Pilot = bounded experiment: users, data, ground truth, gates, kill criteria in writing.
- Ground truth expert-labelled, stratified, partly held out from tuning.
- Metrics in layers: quality, outcome, adoption, guardrails.
- Hill-climb largest failure cluster, re-eval on full set each iteration.
- 4-8 weeks; data access is a week-one milestone with an owner.
