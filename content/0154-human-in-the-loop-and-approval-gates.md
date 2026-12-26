---
title: human-in-the-loop and approval gates
group: TRACK B — AI Product Management (core to frontier)
order: 154
---

# Human-in-the-loop and approval gates

## Definition
Human-in-the-loop (HITL) design inserts human judgement into an agent workflow at defined points. An approval gate is the sharpest form: the agent proposes a specific action — send this email, issue this refund, merge this change — and execution waits for a human to approve, edit or reject. Softer forms include review queues (act now, human checks after), escalation (human takes over on low confidence) and co-piloting (human steers throughout).

## Intuition
Think of a junior employee with a good manager. The junior drafts everything, but anything irreversible or expensive crosses the manager's desk first, with the draft, the reasoning and the supporting evidence attached. Over time, as the junior proves reliable on a category, the manager stops checking that category. Approval gates are that management system, designed rather than improvised — and like management, they fail when the manager is given 400 approvals a day and starts rubber-stamping.

## Diagram

```text
Agent drafts action -> risk check --low--> auto-execute + log
                              --high--> human review queue
Reviewer: approve / edit / reject -> execute only approved version
```

## How it works / Formal theory
Place gates by risk, not by habit. A useful scoring: irreversibility x blast radius x uncertainty. Reversible, low-impact, high-confidence actions should flow; irreversible, high-impact or low-confidence ones gate. The approval request itself is a product surface: it must show the proposed action in full, the evidence behind it, what happens if approved, and an edit path — approving a summary of an action you cannot inspect is theatre.

The economics are queueing economics. If gates arrive faster than humans process them, latency explodes and quality of review collapses.

```
reviewer load = tasks/day x gate rate x minutes per review
e.g. 2,000 x 15% x 2 min = 600 min = 10 reviewer-hours/day
```

Measure approval rate, edit rate and rejection rate per action type. A 99.5% approval rate with near-zero review time means the gate is decoration; a 60% approval rate means the agent is not ready for that action or the gate is misplaced. Both are signals to redesign, not to exhort reviewers. Graduated autonomy follows: categories with sustained high approval and low edit rates earn auto-execution with post-hoc sampling; categories with incidents get demoted back behind a gate.

Timeouts need policy: what happens when nobody approves within an hour — expire, escalate, or proceed? The answer differs for a refund (expire) and a fraud block (proceed). Decide per action, in advance, and show the deadline in the request.

## Worked example
Hypothetical: a support agent can issue refunds. Policy: auto-approve up to Rs 500 with a matched order; gate Rs 500-5,000; above Rs 5,000 require a supervisor. Volume 2,000 refund requests a day, 70% under Rs 500, 25% gated at 2 minutes each, 5% supervisor at 5 minutes. Reviewer load: 500 x 2 + 100 x 5 = 1,500 minutes = 25 hours a day — roughly four full-time reviewers. After a month, gated approvals run at 96% with edits mostly to the customer message, not the amount. The team raises auto-approve to Rs 1,000 for accounts older than a year, cutting gate volume by a third, and keeps sampling 5% of auto-approved refunds for audit. Autonomy expanded on evidence, in one bounded category.

## Comparisons & trade-offs
| Pattern | Latency | Safety | Human cost | Fits |
|---|---|---|---|---|
| Pre-approval gate | High | Highest | High | Irreversible, high value |
| Post-hoc review queue | Low | Medium; damage may be done | Medium | Reversible actions |
| Confidence-based escalation | Variable | Depends on calibration | Focused | Mixed-difficulty streams |
| Full autonomy + sampling | Lowest | Lowest per action | Low | Proven, low-risk categories |

## Failure modes & traps
- **Rubber-stamping:** volume or poor presentation makes review nominal. Track review time and edit rate; a gate nobody reads is worse than none, because it manufactures false assurance.
- **Summary-only approvals:** approving a description instead of the actual artefact — the email text, the diff, the amount.
- **Gate everything:** latency kills the product's value and reviewers drown; risk-tier instead.
- **No edit path:** approve/reject only forces rejection of nearly-right work; editing is where humans add most value.
- **Undefined timeout behaviour:** requests hang forever or silently proceed.
- **No graduation path:** gates never relax despite evidence, so costs never fall and the team never learns where the agent is trustworthy.

## Interview follow-ups
**Q: How do you decide what needs approval?**
A: Score irreversibility, blast radius and model uncertainty per action type; gate the high end, sample the low end, and revisit with approval and incident data.

**Q: Approval rate is 99.8%. Good news?**
A: Suspicious. Check review time and edit rate; likely rubber-stamping or gates on trivial actions. Either tighten presentation, sample instead, or move the gate to where judgement matters.

**Q: How do you design the approval screen?**
A: Full proposed artefact, evidence and reasoning, consequence of approval, deadline, and approve/edit/reject with edit being first-class. Optimise for a correct decision in under a minute.

**Q: When do you remove a gate?**
A: Sustained high approval, low edit rate, no incidents, bounded blast radius — then auto-execute with post-hoc sampling and a demotion trigger if quality slips.

**Q: Who is accountable when a human approves a bad action?**
A: The system design shares it: if the presentation hid the risk, that is a product failure, not reviewer negligence. Audit trails should capture what the reviewer was shown.

## Cheat sheet
- Gate by irreversibility x blast radius x uncertainty, not by habit.
- Show the full artefact and evidence; summary approvals are theatre.
- Reviewer load = volume x gate rate x minutes; staff the queue honestly.
- Track approval, edit and rejection rates plus review time per category.
- Graduate categories to autonomy on evidence; demote on incidents.
- Define timeout behaviour per action before launch.
