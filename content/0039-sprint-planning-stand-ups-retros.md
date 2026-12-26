---
title: sprint planning, stand-ups, retros
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 39
---
# sprint planning, stand-ups, retros

## Definition
Sprint planning, daily stand-ups, and retrospectives are Scrum's recurring inspection points. Planning (timebox roughly 8 hours for a one-month Sprint, pro-rata less) answers why this Sprint is valuable, what can be done, and how the work will be done. The Daily Scrum is a 15-minute developer-owned synchronisation toward the Sprint Goal. The retrospective (about 3 hours monthly pro-rata) inspects people, interactions, process, and tools, and produces at least one improvement action for the next Sprint. The Sprint Review, often confused with these, inspects the Increment with stakeholders.

## Intuition
Each ceremony protects a different decision: planning protects commitment quality, the stand-up protects the next 24 hours, and the retro protects the system that produces the work. When all three become status meetings, the team pays the time cost and gets none of the decisions. The PM's presence should change what information is available — customer evidence, priority rationale, dependency news — not add reporting pressure.

## How it works / Formal theory
Planning works from capacity, not hope:

```
Available capacity = team-days - leave - on-call - support rotation - meetings
Forecast = recent throughput/velocity (use a range, e.g. last 3 Sprints: 28-36 points)
Commit to a Sprint Goal; forecast items are the current best plan, not a contract
```

A healthy plan leaves slack — many teams plan to 70–85% of demonstrated capacity — because unplanned work (incidents, reviews, dependency unblocking) reliably arrives. The stand-up's useful unit is the board walked right-to-left: closest-to-done items first, asking what blocks finishing, rather than each person reciting yesterday. Retrospectives need psychological safety and a memory: last retro's action is reviewed first, new actions get an owner and a date, and one or two actions beat a list of twelve. Formats (Start/Stop/Continue, 4Ls, sailboat) matter less than data: carry-over rate, blocked days, escaped defects, review wait time.

PM role per event: in planning, present the goal and ordering rationale and negotiate scope; in stand-up, listen, unblock external dependencies, and take detailed discussion offline; in retro, participate as a team member, own PM-caused friction (late decisions, shifting priorities) explicitly.

## Diagram

```text
        [Sprint planning: goal+capacity]
            |
            v
        [Stand-ups: blockers + flow]
            |
            v
        [Build / review / demo]
            |
            v
        [Retro: one process change]
            |
            v
        [Next sprint, adjusted]
            ^
            +---- repeat (with updated evidence/state)
```

## Worked example
Hypothetical: six engineers, 10-day Sprint, gives 60 team-days. Leave and on-call remove 9, support rotation 5, leaving 46. Recent throughput is 14–17 items. The team forecasts 13 items around one goal — "merchants can refund without support help" — holding roughly 15% slack. On day 4 a payment-gateway sandbox outage blocks two items; the stand-up surfaces it, the PM escalates with the vendor and swaps in a reporting item of similar size. The retro notes sandbox outages caused 6 blocked days in three Sprints; action: contract-test stubs, owner named, due next Sprint.

## Comparisons & trade-offs
| Event | Decision protected | PM contributes | Anti-pattern |
|---|---|---|---|
| Planning | What goal, what forecast | Priority, evidence, trade-offs | Assigning tasks to individuals |
| Stand-up | Next 24h toward goal | Unblocking, dependency news | Status report to managers |
| Review | Is the Increment valuable? | Stakeholders, usage data | Demo of unfinished work |
| Retro | How we work | Candour about own role | Venting with no owned actions |

## Failure modes & traps
- Planning to 100% capacity, guaranteeing carry-over and teaching stakeholders that forecasts are fiction.
- Stand-up attendance by managers who interrogate, which converts honesty about blockers into concealment.
- Retro actions with no owner or review, so the same complaint recurs quarterly and cynicism sets in.
- PM skipping planning preparation: no goal, unordered backlog, acceptance criteria invented live.
- Treating the forecast as a promise, then punishing the team for learning something mid-Sprint.

## Interview follow-ups
**Q1. The team keeps carrying over 40% of Sprint items. Diagnosis?** Check item size, capacity accounting, blocked time, and whether the goal is one outcome or a shopping list; then cut forecast and split items before adding process.
**Q2. Should the PM attend stand-ups?** Yes if they unblock and listen; harmful if they direct work or collect status. Some mature teams invite the PM only when blocked.
**Q3. A retro surfaces conflict with you. Response?** Thank, clarify with a concrete example, commit to a visible change, and report back next retro.
**Q4. How long should planning take for two weeks?** Around 2–4 hours; longer usually signals unrefined backlog, which is fixed in refinement, not planning.
**Q5. What makes a Sprint Goal good?** One outcome, measurable or observable, achievable with scope flexibility — "cut refund support tickets" beats "finish tickets 41–58".

## PM practice notes
Ceremony health shows in artefacts, not vibes. Planning quality: percentage of forecast completed, goal attainment, and how often scope changes mid-Sprint with a recorded trade. Stand-up quality: average blocker age and whether the same dependency appears three days running. Retro quality: actions completed by next retro, ideally above 70%, and whether themes repeat. The PM can improve all three cheaply: circulate the goal and candidate items a day before planning, keep a visible dependency list with owners outside the team, and protect retro time even in crunch weeks — cancelling it under pressure removes the only forum that can fix the pressure's causes. Remote teams should write blockers asynchronously before the call so synchronous minutes go to decisions, not recitation.

## Cheat sheet
- Planning: why (goal), what (forecast), how (plan). Plan to 70–85% of capacity.
- Stand-up: 15 min, walk board right-to-left, blockers over biography.
- Retro: review last action first; 1–2 owned, dated improvements.
- Forecast is a range from recent throughput, never a contract.
- PM brings evidence and unblocks; does not assign tasks.
