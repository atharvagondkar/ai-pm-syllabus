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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="Agile/Scrum/Kanban as actually practised diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Scrum</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">sprints/events</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Kanban</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">flow/WIP limits</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">XP</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">engineering practices</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Hybrid</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">as practised</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Outcomes</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">over ceremony</text>
</svg>

*Figure: Agile/Scrum/Kanban as actually practised — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Agile as practised is usually a hybrid: Scrum's cadence (sprints, planning, review, retrospective, daily stand-up) with Kanban's flow visualisation and WIP limits, plus engineering practices from XP (pairing, TDD, CI/CD) that actually determine quality and speed. Scrum suits product development with a stable team and evolving scope: fixed-length sprints create planning and feedback rhythm. Kanban suits flow work with variable arrival — support, operations, platform requests — where WIP limits and pull systems beat timeboxes. Choosing is less important than understanding what each mechanism controls: sprints control feedback cadence, WIP limits control multitasking and lead time, retrospectives control improvement.

Cargo-cult agile — ceremonies without empowered teams, velocity as a performance target, story points gamed, no customer contact — produces the costs of agile with none of the learning. The Agile Manifesto's values (individuals and interactions, working software, customer collaboration, responding to change) are the test: if a practice does not increase working software in users' hands or learning speed, it is theatre.

Fintech constraints are real: release trains, change freezes, audit evidence, segregation of duties. Mature teams automate compliance evidence in CI/CD so agility and control coexist; immature ones use regulation as an excuse for waterfall with stand-ups.

## Second worked example (numerical)

WIP-limit arithmetic via Little's Law: lead time $$= \frac{\text{WIP}}{\text{throughput}}$$. A team completing 6 items/week with 30 items in progress has average lead time 5 weeks. Cutting WIP to 12 (limit per person/stage) gives lead time 2 weeks at the same throughput — faster feedback, less context switching, same headcount. This is why Kanban's central lever is limiting work started, not pushing people to work faster.

## PM metrics and decisions

**Metrics and decisions:** lead time and throughput (flow metrics), sprint goal hit rate, escaped defects, deployment frequency and change-failure rate (DORA). Decision: pick cadence vs flow by work type; measure outcomes and flow, never velocity as performance.

## Practice questions with solutions

**P1. Velocity is used to rank teams. Why is that broken?**

Solution: Story points are team-local estimates; ranking incentivises inflation and destroys estimation honesty. Use flow and outcome metrics.

**P2. Scrum or Kanban for a fraud-ops tooling team?**

Solution: Hybrid: Kanban flow for interrupt-driven ops work, sprint cadence for planned product work — with WIP limits either way.

**P3. Regulation requires release approval. Still agile?**

Solution: Yes — automate evidence, use flags and phased rollout, keep discovery/delivery cadence; approval gates releases, not learning.

## Advanced nuance and decision checklist

Advanced nuance: flow metrics (lead time, throughput, WIP, ageing) predict delivery better than velocity and expose bottlenecks — review ageing items weekly. DORA metrics (deployment frequency, lead time for changes, change-failure rate, recovery time) connect engineering practice to business outcomes. Agile transformation fails when it changes ceremonies without changing decision rights, funding or team stability. Checklist: method matched to work type, WIP limited, feedback cadence real, engineering practices (CI/CD, automated tests) funded, flow/outcome metrics reviewed. Agility is measured by learning speed in production, not ceremony attendance.

## Worked decision scenario

Scenario: team adopts WIP limits and flow metrics; lead time halves without adding people, because multitasking collapses. Stand-ups walk the board, ageing items get help. The method change that mattered was limiting work started, not renaming ceremonies. Measure flow, then improve the constraint.

Deeper cut — agile in regulated delivery: change management, audit trails and segregation of duties can be automated into pipelines — signed commits, peer review, automated tests, evidence generation, phased rollout with approval gates. Teams that automate compliance ship small and often within regulation; teams that treat compliance as manual paperwork ship rarely and riskily. Incident and problem management integrate with the backlog so reliability work competes transparently with features. The PM role includes negotiating these operating constraints with risk partners early, designing controls into the product rather than bolting them on before launch.

## Cheat sheet
- Little's Law: lead time = WIP / throughput. Cut WIP first.
- Scrum: Sprint 1–4 weeks, Sprint Goal, Definition of Done, Review with real stakeholders.
- Kanban: visualise, limit WIP, explicit policies, p50/p85 lead time, SLE.
- Velocity forecasts one team; never rank teams by it.
- Done includes telemetry, docs, support readiness, rollback.

## Sources

- [Agile Manifesto — values and principles](https://agilemanifesto.org/)
- [Scrum Guide — framework definition](https://scrumguides.org/scrum-guide.html)
- [Kanban University — Kanban method](https://kanban.university/)
