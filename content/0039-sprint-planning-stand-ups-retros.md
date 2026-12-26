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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="sprint planning, stand-ups, retros diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Plan</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">sprint goal</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Stand-up</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">impediments</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Review</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">stakeholder feedback</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Retro</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">improve system</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Repeat</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">with one change</text>
</svg>

*Figure: sprint planning, stand-ups, retros — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Sprint planning sets a sprint goal (an outcome, not a task list), selects ready backlog items the team forecasts it can complete, and surfaces dependencies and risks. Daily stand-ups are a 15-minute impediment-and-coordination sync for the team — walking the board from right (closest to done) to left beats round-robin status reports to a manager. Sprint review inspects the increment with stakeholders and adapts the backlog; it is a working session, not a demo performance. Retrospectives improve the system: one or two concrete experiments per cycle, owned and revisited, not a complaint archive.

Each ceremony fails characteristically. Planning without ready items becomes estimation theatre. Stand-ups become status reporting upward, so impediments hide. Reviews with no stakeholders present, or where feedback cannot change the backlog, teach teams that feedback is decorative. Retrospectives that never change anything teach cynicism. The PM's role across all four: bring customer evidence and outcome clarity, protect the team from mid-sprint scope injection (with a real emergency path), and close the loop on feedback visibly.

Async/remote variants work when written updates replace status meetings and synchronous time is reserved for decisions and unblocking — measure impediment resolution time, not meeting attendance.

## Second worked example (numerical)

Meeting-cost arithmetic: a 9-person team, daily stand-up 15 minutes = 2.25 person-hours/day ≈ 11 person-hours/week. If it surfaces impediments a day earlier twice a week and each blocked engineer-day costs ~8 hours, saving ~16 hours against 11 spent — positive. If it is status theatre surfacing nothing, it burns ~570 person-hours/year. $$\text{Ceremony ROI} = \text{impediment-days avoided} - \text{person-hours spent}$$ — audit ceremonies with this ledger and redesign or drop negative ones.

## PM metrics and decisions

**Metrics and decisions:** sprint goal hit rate, impediment age, review feedback items actioned, retrospective experiment completion. Decision: keep ceremonies that unblock or decide; convert pure status to async writing.

## Practice questions with solutions

**P1. Stand-up runs 45 minutes of status reports. Fix?**

Solution: Walk the board right-to-left, focus on impediments and today's plan, take discussions offline, timebox ruthlessly.

**P2. Stakeholders skip sprint review then complain at launch. Response?**

Solution: Make review the decision forum: show outcome evidence, record feedback and backlog changes, escalate absence as a risk with named decision owners.

**P3. Retros produce the same complaints monthly. Diagnosis?**

Solution: No owned experiments or follow-through; pick one change, owner and revisit date, and review it first next retro.

## Advanced nuance and decision checklist

Advanced nuance: ceremonies should shrink as teams mature and tooling improves — async updates, board discipline and clear ownership replace status meetings, freeing synchronous time for decisions. Psychological safety determines whether impediments and bad news surface in stand-ups and retros; leaders' reactions to the first piece of bad news set the norm. Checklist: sprint goal as outcome, stand-up walks the board, review decides with stakeholders, retro produces owned experiments, ceremony ROI audited. Keep the feedback loops, cut the theatre.

## Worked decision scenario

Scenario: retrospective experiment — no mid-sprint scope injection except production incidents, with a fast-track path agreed. Sprint goal hit rate and morale rise; stakeholders use the fast-track twice, transparently. One owned experiment per retro, revisited, beats a list of complaints. Improvement is a system, not an event.

Deeper cut — ceremony design by team maturity: new teams need more synchronous alignment; mature teams with strong written culture need less. Remote teams should default to async stand-up updates with synchronous time reserved for impediments and decisions, respecting time zones. Sprint reviews improve when stakeholders see outcome metrics alongside the increment, connecting output to results. Retrospectives improve with data — flow metrics, incident themes, support trends — rather than memory of the loudest event. Audit each ceremony quarterly against its purpose and redesign or drop those that no longer earn their person-hours.

## Cheat sheet
- Planning: why (goal), what (forecast), how (plan). Plan to 70–85% of capacity.
- Stand-up: 15 min, walk board right-to-left, blockers over biography.
- Retro: review last action first; 1–2 owned, dated improvements.
- Forecast is a range from recent throughput, never a contract.
- PM brings evidence and unblocks; does not assign tasks.

## Sources

- [Scrum Guide — events and their purpose](https://scrumguides.org/scrum-guide.html)
- [Atlassian — sprint ceremonies guide](https://www.atlassian.com/agile/scrum)
- [SVPG — empowered team practices](https://www.svpg.com/)
