---
title: Agile/Scrum/Kanban as actually practised
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 38
---
# Agile/Scrum/Kanban as actually practised

## Definition
Agile is a set of values from the 2001 Agile Manifesto — individuals and interactions, working software, customer collaboration, and responding to change, each valued more than its right-hand counterpart without discarding it. Scrum is one framework implementing it: fixed-length Sprints (usually 1–4 weeks), three accountabilities (Product Owner, Scrum Master, Developers), events (Planning, Daily Scrum, Review, Retrospective), and artefacts (Product Backlog, Sprint Backlog, Increment) each with a commitment (Product Goal, Sprint Goal, Definition of Done). Kanban is a flow method: visualise work, limit work in progress (WIP), manage flow, make policies explicit, and improve continuously. It prescribes no roles or timeboxes.

## Intuition
Scrum batches commitment to reduce coordination cost and force a regular inspect-and-adapt point; Kanban caps concurrency to expose queues. Both attack the same enemy: work started but not finished, which hides risk while consuming capacity. A PM who confuses the two will demand Sprint predictability from a support queue whose arrivals are random, or let a feature team pull endlessly with no moment where stakeholders must react to something usable.

## How it works / Formal theory
Little's Law governs flow in either system:

```
Lead time = WIP / Throughput
e.g. 24 items in progress / 6 finished per week = 4 weeks average lead time
```

Halving WIP at constant throughput halves lead time; adding people rarely raises throughput proportionally because of coordination and review bottlenecks. Scrum adds a Sprint Goal — one outcome the Sprint serves — so scope can flex while purpose stays fixed. Velocity (points or items per Sprint) is a forecasting input for that team only, never a productivity score across teams. Kanban teams track lead-time percentiles (say p50 and p85), throughput, and WIP age; a service-level expectation such as "85% of items finish within 9 days" replaces a date promise per item. Scrumban hybrids keep a cadence for planning and review but pull work continuously within WIP limits, common for platform and payments-operations teams mixing projects with incidents.

The PM's actual jobs: keep the Product Goal and backlog ordering legible, bring customer evidence to Review, protect the Sprint Goal from mid-Sprint insertions (swap only with explicit trade), and insist the Definition of Done includes telemetry, support notes, and rollback — not merely merged code.

## Diagram

```text
        [Backlog ordered by value]
            |
            v
        [Sprint plan / pull work]
            |
            v
        [Daily flow + WIP limits]
            |
            v
        [Review increment with users]
            |
            v
        [Retro -> improve process]
            ^
            +---- repeat (with updated evidence/state)
```

## Worked example
Hypothetical: a checkout team starts 30 stories a month and finishes 18, so WIP grows by 12 monthly and lead time stretches past six weeks. They cap "in progress" at 8 and "in review" at 4. Throughput initially dips to 16 as blocked items surface, then rises to 22 because reviewers stop context-switching across nine pull requests. With WIP near 12 total, Little's Law gives roughly 12/22 of a month, about 1.6 weeks — the improvement came from finishing, not starting.

## Comparisons & trade-offs
| Dimension | Scrum | Kanban | Scrumban |
|---|---|---|---|
| Cadence | Fixed Sprint | Continuous pull | Cadence plus pull |
| Commitment | Sprint Goal/forecast | WIP limits, SLE | Both, weaker each |
| Best for | Product features, discovery+delivery | Support, ops, variable arrivals | Mixed platform work |
| Failure signal | Carry-over every Sprint | Ageing WIP, no replenishment | Ceremonies without flow data |
| Change mid-cycle | Discouraged, negotiated | Pull next when slot frees | Expedite lane, capped |

## Failure modes & traps
- Cargo-cult Scrum: stand-ups as status reporting upward, velocity targets, and a Product Owner who is only a ticket-writer.
- Treating story points as hours, then comparing teams — points are relative within one team's history.
- Kanban board with no WIP limits: a to-do list with columns, lead time still governed by unbounded queues.
- No Definition of Done, so "done" features lack analytics events and cannot be evaluated after release.
- Expedite lane abuse: if everything is urgent, the cap (often 1 item) is meaningless and flow collapses.

## Interview follow-ups
**Q1. Scrum or Kanban for a fraud-operations tooling team?** Kanban-leaning Scrumban: incident-driven arrivals break Sprint forecasts, but a fortnightly review still forces stakeholder feedback; cap expedites at one.
**Q2. Velocity dropped 30%. What do you do?** Ask what changed — team composition, item size, blocked time, quality escapes — before reacting; velocity is diagnostic, and pressuring it inflates estimates.
**Q3. How do you handle a mid-Sprint executive request?** Price it against the Sprint Goal: accept only by removing comparable scope or explicitly accepting goal risk, recorded where the team can see it.
**Q4. What metric proves flow improved?** Lead-time p85 and throughput together, plus escaped defects; faster delivery with rising incidents is borrowing.
**Q5. Who owns backlog order?** The Product Owner, informed by engineering cost and risk; a committee-ordered backlog has no accountable trade-off maker.

## PM practice notes
Choosing a method is a diagnosis, not an identity. Ask three questions: how variable is arrival rate, how reversible is a wrong commitment, and how often must stakeholders see something real to give useful feedback? Stable teams building a product with discoverable scope benefit from Scrum's forcing function; teams whose work arrives as tickets, audits, and incidents benefit from Kanban's honesty about queues. Hybrid labels matter less than explicit policies: what "ready" means, who may expedite, what happens when WIP limits block a favourite project. Review flow metrics monthly — lead-time distribution, throughput, blocked time, escaped defects — and change one policy at a time so cause and effect stay readable. If a reorganisation merges teams, reset velocity baselines rather than inheriting numbers from a different system.

## Cheat sheet
- Little's Law: lead time = WIP / throughput. Cut WIP first.
- Scrum: Sprint 1–4 weeks, Sprint Goal, Definition of Done, Review with real stakeholders.
- Kanban: visualise, limit WIP, explicit policies, p50/p85 lead time, SLE.
- Velocity forecasts one team; never rank teams by it.
- Done includes telemetry, docs, support readiness, rollback.
