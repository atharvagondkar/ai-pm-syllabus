---
title: problem vs solution space
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 5
---
# problem vs solution space

> A1. Product fundamentals and discovery [P0/L2]

## Definition

The problem space is everything about the customer's world before your product enters it: who they are, what job they are trying to get done, where it hurts, how often, what it costs them, and what they do today instead. The solution space is everything you might build in response: features, workflows, pricing, channels, partnerships. Dan Olsen's product-market fit pyramid puts target customer and underserved needs (problem space) below value proposition, feature set and UX (solution space). The discipline is to explore and validate the problem space first, and to keep solution ideas explicitly labelled as hypotheses until evidence connects them.

A problem statement names a segment, a situation, a pain and a consequence, with no product nouns in it. "Mid-size merchants lose sales when settlement reports arrive two days late, so they cannot reconcile daily" is a problem. "Merchants need a real-time dashboard" is a solution wearing a problem's clothes.

## Intuition

A doctor who prescribes before diagnosing occasionally gets lucky and often harms. Teams that jump to solutions fall in love with the first prescription: every interview becomes a demo, every objection becomes a feature request, and six months later they have built an elegant answer to a question nobody asked. Staying in the problem space longer feels slower and is faster, because you avoid building the wrong thing well.

## How it works / Formal theory

Jobs To Be Done (Christensen, Ulwick) frames problems as jobs with functional, emotional and social dimensions: "when I close the month, help me prove every rupee to my auditor, so I feel safe." Opportunity scoring (Ulwick's ODI) quantifies problem severity:

```text
Opportunity = Importance + max(Importance - Satisfaction, 0)
# both scored 1-10 by customers; scores >10 signal underserved outcomes
Problem worth = frequency x severity x segment size x willingness to pay
```

Work the spaces in order: (1) define segment and job; (2) map current workarounds and their costs in time, money and anxiety; (3) rank pains by frequency × severity, evidenced by behaviour, not opinions; (4) only then diverge on solutions, ideally three or more genuinely different options; (5) test the riskiest assumption of the leading option. Teresa Torres's opportunity solution tree enforces this ordering visually: outcome at top, opportunities (problems) below, solutions under opportunities, tests under solutions.

The "five whys" and asking "what did you do last time this happened?" pull conversations from solution requests back to problem facts. A customer asking for "export to Excel" may reveal the real problem: "my auditor only trusts files she can re-sort" — which might be solved better by an auditor view with immutable logs.

## Diagram

```text
        [Problem space: job + pains]
            |
            v
        [Evidence: frequency x severity]
            |
            v
        [Opportunity ranking]
            |
            v
        [Solution space: 3+ options]
            |
            v
        [Test cheapest assumption]
```

## Worked example

Hypothetical: a B2B payments team hears "we need WhatsApp payment links" from 9 of 12 interviewed clinics. Problem-space digging shows the job is collecting advance deposits before appointments; no-shows cost each clinic roughly ₹38,000 a month (hypothetical), staff currently chase by phone, and patients ignore links from unknown numbers. Frequency: 60–90 deposits a week. Severity is high, but trust in the sender is the blocker, not the link mechanism. Solutions considered: WhatsApp links from the clinic's verified number, UPI collect requests inside the appointment reminder, and card pre-authorisation. A two-week test of reminder-embedded collect requests lifts deposit completion from 34% to 57% (hypothetical) with no new channel build. The requested solution would have shipped; the problem framing shipped something better and cheaper.

## Comparisons & trade-offs

| Aspect | Problem space | Solution space |
|---|---|---|
| Question | Who hurts, when, how badly? | What might we build or change? |
| Evidence | Behaviour, workarounds, costs, frequency | Prototype tests, feasibility, pricing tests |
| Artefacts | Job stories, opportunity map, segment definition | Concepts, wireframes, experiments |
| Failure if skipped | Building unwanted product efficiently | Endless research, no product |
| Who leads | PM + designer research | Whole triad, engineering included |

Trade-off: problem exploration has diminishing returns. Once severity, frequency and segment are evidenced and a testable solution exists, more interviews mostly repeat themselves; switch to solution tests and let behaviour arbitrate.

## Failure modes & traps

- Solution in disguise: "users need a mobile app" as the problem statement, pre-deciding channel and form.
- Feature-request laundering: copying sales or support tickets into the roadmap without asking what job sits behind each request.
- One customer's problem, everyone's roadmap: the loudest enterprise client defines the problem space for a segment of thousands.
- Pain without willingness to pay: severe but rare, or severe but already solved free by a spreadsheet; check frequency and current spend.
- Premature convergence: one solution idea, defended in every review, alternatives never generated.
- Problem tourism: months of research, beautiful maps, no decision or test scheduled.

## Interview follow-ups

**Q1: A stakeholder brings you a solution. How do you respond?** A: Thank them, ask what customer problem and evidence sit behind it, restate it as a problem, and agree to test the underlying assumption before committing build capacity. Keep their solution as one candidate, not the brief.

**Q2: How do you know a problem is worth solving?** A: Frequency × severity × segment size, current workaround cost, willingness to pay, and fit with strategy and our right to win. I want behavioural evidence: money or time already being spent.

**Q3: When do you stop exploring the problem space?** A: When new interviews stop changing the ranking of pains, the segment and job are crisp, and I have a riskiest assumption I can test this week.

**Q4: Give an example of reframing a request.** A: "Add PDF export" became "auditors distrust our numbers" and shipped as a read-only auditor role with change history, which also cut support tickets. (Present your own real example in an interview.)

**Q5: How does JTBD differ from personas here?** A: Personas describe who; jobs describe the progress they seek in a situation. The same person hires different products for different jobs, so problem space is organised by job and circumstance.

## Cheat sheet

- Problem statement: segment + situation + pain + consequence, zero product nouns.
- Opportunity = Importance + max(Importance − Satisfaction, 0).
- Evidence order: behaviour and workaround cost before opinions and requests.
- Diverge on at least three solutions; test the riskiest assumption first.
