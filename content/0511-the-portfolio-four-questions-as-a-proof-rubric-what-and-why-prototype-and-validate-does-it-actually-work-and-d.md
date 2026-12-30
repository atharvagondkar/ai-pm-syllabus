---
title: 'The portfolio four questions as a proof rubric: what and why, prototype-and-validate, does it actually work, and does it make economic sense to scale'
group: TRACK E — Interview and Career Execution
order: 511
---

# The portfolio four questions as a proof rubric: what and why, prototype-and-validate, does it actually work, and does it make economic sense to scale

> AI PM 2027 JD sweep · AI PM

> Evidence note: seed post by Diana Mag-Jean, 2026-12-24 (8-company author sample, no JD count given; claims author-claimed/unverified, hedged 'some roles' wording preserved). Counted-census figures are from the EquationX study as reported in the sweep dossier. Hypothetical numbers are labelled.


## Definition

The portfolio four questions are a proof rubric for a builder project, from the seed post: (1) What should we build and why? (2) Can I prototype and validate it myself? (3) How do I know the AI system actually works? (4) Does it make economic sense to scale it? Each answer is graded 0-3 — absent, asserted, evidenced, evidenced with failure analysis — and a project with any zero is not portfolio-ready. The rubric assembles existing deep lessons (discovery, prototyping, evals, inference economics) into one standard write-up and interview structure; it does not re-teach them, and it is distinct from the risk/evidence/worst-segment/exit discipline used elsewhere in this syllabus.

## Intuition

A demo is one quarter of the proof. Hiring loops probe the other three: was the problem real, did validation change anything, is quality measured or vibes, and what does success cost at volume. Candidates who demo features for twelve minutes and improvise the rest are not failing on building skill; they are failing on evidence structure. The four questions are that structure, in the order an interviewer naturally asks them.

## How it works / Formal framework

- **Q1 What and why.** User, problem evidence, why AI rather than a deterministic feature, why now, what you deliberately did not build. Weak: technology in search of a user, market-size adjectives. Strong: named workflow, observed cost of the problem today, scope cut protecting the riskiest assumption.
- **Q2 Prototype and validate.** Working artefact scoped to the riskiest assumption, put in front of users or realistic data, and what changed because of validation. A prototype that never changed after user contact is a demo, not validation. State who used it, what they did, which feature died.
- **Q3 Does it actually work.** Eval criteria written before results; dataset construction you can defend (golden, edge/adversarial, escalation cases); baseline comparison; failure taxonomy with examples and severities; guardrails or human-in-the-loop where a wrong answer costs something. Weak: "accuracy looked good" on cherry-picked prompts.
- **Q4 Economic sense at scale.** Cost per successful task, not per token — model and tool calls, retries, escalation and human review included — plus latency budget, sensitivity at 10x/100x volume, who pays, what breaks first, and the routing/caching/tiering lever you would pull first. Assumptions labelled, always.
- **Grading and closing decision.** Score each answer 0-3, prepare the weakest first, publish an honest limitations section (it scores as judgment; discovered limitations score as concealment), and close with ship/iterate/kill plus the single measurement that would flip the call.

$$ \text{portfolio-ready} \iff \min(Q_1,Q_2,Q_3,Q_4) \ge 2 \qquad \text{cost per successful task} = \frac{\text{model + tools + retries + review}}{\text{successful tasks}} $$

## Diagram

```text
Q1 What/why --------> problem evidence, why AI, scope cut
Q2 Prototype/validate> artefact, users, what changed
Q3 Works? -----------> criteria-first evals, baseline, failure taxonomy
Q4 Economics? -------> cost/successful task, 10x/100x, what breaks first
        |  grade each 0-3 (absent/asserted/evidenced/+failure analysis)
        v
   no zero = portfolio-ready -> close: ship / iterate / kill + flip measurement
```

## Worked example

Hypothetical numbers, labelled as such: a support-copilot project reports a 200-case eval set, 82% task success against a 61% baseline prompt, top failure slice "policy exception handling" with 9% of cases routed to humans, and cost per successful task of a hypothetical $0.14 including retries and review, rising to $0.19 at 100x volume before routing changes. Every figure invented; the shape — criteria, baseline, failure slice, cost per success with assumptions — is the lesson.

## Artefact: the one-page rubric sheet

Compress the project to one page: four headed sections, each with its grade, its single strongest piece of evidence, and its known weakness. If a section cannot name evidence in one line, it is asserted, not evidenced, whatever the demo looks like. Bring the sheet's structure — not the sheet — into the interview: it is the order you speak in, the order you prepare in, and the order you grade in afterwards.

## Comparisons & trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Four-question rubric, one deep project | Loops grade evals/economics explicitly | Breadth across families is the gap |
| Live demo led | Artefact is genuinely impressive, product-sense loop | Unprepared eval/economics answers read as absence |
| Three smaller projects | Showing range across segments | No before/after, failure or economics depth anywhere |
| Feature-list README | Quick scanning by recruiters | No evidence structure for the loop that follows |

## Traps

- Demoing features and improvising validation, evals and economics.
- Accuracy with no dataset construction, baseline or pass threshold.
- Cost per token instead of cost per successful task including retries and review.
- A validation story where nothing changed after user contact.
- Hiding limitations until the interviewer finds them.

## Follow-ups

**1. Eval set is only 50 cases — defend it?** Construction over size: golden, edge, adversarial, escalation coverage; criteria first; decisions the set can and cannot support at that N.

**2. Users loved it, evals mediocre — ship?** Separate delight from correctness; gate on high-cost failure slices, not the average.

**3. Cost per success doubles at 100x?** Sensitivity table, first lever (routing/caching/tiering/retry caps), volume where architecture must change.

**4. What did you deliberately not build?** The cut, the assumption it protected, evidence that would bring it back.

**5. Ship, iterate or kill?** Decide from the four answers, state the flip threshold, name the next measurement.

## Mastery check

Score one existing or planned project 0-3 on each question, write the weakest answer first, and define the artefact that would raise it one grade.

## Sources

- Seed post, Diana Mag-Jean, 2026-12-24 — https://lnkd.in/p/d5XvhYWV (author sample, no N; author-claimed/unverified)
- Atiq Rehman, proof-of-work documentation standard — https://www.linkedin.com/posts/atiq-rehmaan_product-managers-heres-how-to-get-promoted-activity-7467966120591974401-aCnF (author-claimed/unverified; commercial funnel labelled)
- EquationX Learn, counted census of 33 lab PM postings, 2026-11-10 — https://learn.equationx.ai/guides/ai-lab-pm-skills

