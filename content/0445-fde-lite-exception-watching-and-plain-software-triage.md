---
title: FDE-lite: exception-watching and plain-software triage
group: Latest — Dec 2026 update
order: 445
---
# FDE-lite: exception-watching and plain-software triage

> L14. Forward Deployed Product Manager (FDPM) syllabus (2026)

## Definition

FDE-lite is a way of getting forward-deployed value — improvement grounded in a customer's real workflow — without a dedicated forward deployed engineer. Its core moves are exception-watching and plain-software triage. Exception-watching means observing real work with attention to where it breaks: the cases that fall out of the standard path, require workarounds, or consume disproportionate human effort. Plain-software triage means ruthlessly separating problems that need AI from problems better solved by rules, ordinary software or process change. A human approval seat is kept where judgement or accountability demands it, and every intervention is measured by revenue, risk or cost impact rather than by novelty. The premise is that most workflow pain is visible to anyone who watches carefully, and much of it does not need a model.

## Intuition

Organisations often buy AI for the average case, but cost hides in the exceptions. The standard path is already automated or tolerable; the expensive work is the malformed form, the missing document, the customer whose situation matches no category, the approval stuck because data sits in two systems. Watching exceptions is like watching where a river floods: it shows you the true shape of the terrain. And once you watch honestly, a humbling pattern emerges — many exceptions are caused by fixable plain-software defects: a validation rule that rejects valid input, a missing integration, a form that invites error. Fixing those is cheaper, safer and more predictable than wrapping them in a model. AI earns its place on the residue: genuinely ambiguous, language-heavy or judgement-like cases where rules cannot enumerate the possibilities.

## How it works / Formal framework

**Watch.** Shadow the workflow or mine its artefacts — tickets, queues, rework logs, spreadsheet workarounds. Log every exception with type, frequency, handling time and consequence. **Classify.** For each exception type, decide the fix class. Rules: the correct behaviour can be stated exactly. Plain software: missing integration, validation, search, or interface defect. Process change: the step should not exist, or ownership is wrong. AI: input is ambiguous natural language or unstructured documents, and judgement-like classification or drafting is needed. Human: stakes or accountability require a person, possibly AI-assisted. **Sequence.** Fix plain software and process first — they shrink the problem and clean the data — then apply AI to the residue, with a human approval seat for consequential actions. **Measure.** Track revenue, risk and cost impact per intervention, not activity.

A triage rule keeps classification honest:

```text
For each exception type:
  Can correct behaviour be written as exact rules?
    Yes -> rules / plain software. Do not use AI.
  Is the step itself unnecessary or mis-owned?
    Yes -> process change.
  Is input ambiguous and judgement-like,
  with measurable output quality?
    Yes -> AI candidate, with evals + approval seat.
  Otherwise -> keep human, revisit later.
Rank by frequency x handling cost x risk.
```

Revisit the exception log after each fix: removing one class often reveals the next, and the AI residue should shrink as the workflow gets healthier, not grow by default.

## Diagram

```text
 Real workflow
      |
      v
 Watch exceptions (log type, frequency, cost)
      |
      +--> Rules / plain software --> fix first
      +--> Process change ---------> remove step
      +--> AI candidate -----------> evals + approval seat
      +--> Human judgement --------> keep, assist lightly
      |
      v
 Measure revenue / risk / cost impact, re-watch
```

## Worked example

Hypothetical example: an operations team processing supplier invoices asks for an AI agent. Exception-watching over two weeks logs, hypothetically, 500 invoices weekly, of which 140 need manual handling. Classification shows 60 fail because a validation rule rejects a legitimate tax code format (plain software), 35 wait on approvals because invoice data is retyped between systems (integration), 25 are duplicates a rule can detect, and only 20 involve genuinely ambiguous handwritten notes needing reading. Fixing validation, integration and duplicate detection removes 120 of 140 exceptions with deterministic software. AI is applied only to the 20 ambiguous cases, drafting a reading for human approval. Hypothetically, manual handling falls from 140 to about 20 cases weekly; at 15 minutes each, that saves roughly 30 hours weekly, with the AI portion contributing a small, well-guarded share. The headline saving came from watching and triage, not from the model.

## Comparisons & trade-offs

| Approach | Cost | Predictability | Best for | Weakness |
|---|---|---|---|---|
| AI for everything | High | Low | Ambiguous residue | Wraps fixable defects in risk |
| Rules / plain software | Low–medium | High | Exact, enumerable cases | Cannot handle ambiguity |
| Process change | Low | High | Unnecessary steps | Needs organisational will |
| FDE-lite triage | Low | High overall | Mixed real workflows | Requires honest observation |
| Full forward-deployed team | High | Medium | Deep, strategic accounts | Overkill for most workflows |

## Failure modes & traps

The first trap is watching the average instead of the exceptions, and concluding the workflow is fine while cost concentrates off-path. Second is AI-washing: labelling every fix as AI to satisfy a mandate, which imports model risk where a rule would be exact. Third is the reverse snobbery of refusing AI where ambiguity is real, leaving humans to do judgement-like drudgery a model could draft. Fourth is removing the human approval seat too early on consequential actions; FDE-lite keeps it deliberately and earns its removal with evidence. Fifth is measuring deployments instead of impact, so activity looks impressive while revenue, risk and cost stand still. Sixth is one-off watching: workflows drift, new exception types appear, and the log must be refreshed. Finally, beware exception logs collected only from systems; the most expensive workarounds often live in inboxes and spreadsheets.

## Interview follow-ups

1. **How do you get forward-deployed value without an FDE?** Watch real work and its exceptions, triage fixes into rules, plain software, process and AI, keep a human approval seat, and measure impact.
2. **How do you decide AI versus rules?** If correct behaviour can be stated exactly, use rules; reserve AI for ambiguous, judgement-like input with measurable output quality.
3. **Why focus on exceptions rather than the average case?** Because cost, delay and risk concentrate where the standard path breaks; the average case is usually already handled.
4. **When do you remove the human approval seat?** When eval evidence shows error costs are low and reversible, monitoring is in place, and accountability is explicitly assigned.
5. **How do you prove FDE-lite worked?** Revenue, risk and cost movement per intervention, with exception volumes before and after, not counts of features shipped.

## Mastery check

- Map one workflow's exceptions with frequency and handling cost, and classify each fix as AI, rules, plain software or process change, defending each classification.
- Explain in 60 seconds why plain-software triage precedes AI, with one example of each fix class.
- State how you would measure impact and what evidence would justify removing the human approval seat.

## Sources

- Piotr Bombol: https://www.linkedin.com/posts/piotrbombol_you-do-not-actually-need-a-forward-deployed-activity-7485974072380616704-mOPU
