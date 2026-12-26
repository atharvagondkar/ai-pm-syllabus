---
title: Prioritisation (RICE, impact/effort/confidence, Kano, MoSCoW
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 34
---
# Prioritisation (RICE, impact/effort/confidence, Kano, MoSCoW

> A4. Execution and delivery [P0/L2]

## Definition

Prioritisation is deciding the order in which limited team capacity is spent, and — the harder half — what will not be done. Frameworks structure the judgement: **RICE** (Reach, Impact, Confidence, Effort) from Intercom scores initiatives; **impact/effort** (with confidence added in ICE) plots quick wins against big bets; **Kano** classifies features by how they affect satisfaction (must-be, performance, attractive, indifferent, reverse); **MoSCoW** sorts scope into Must have, Should have, Could have, Won't have (this time), common in fixed-date delivery. None replaces judgement; each forces assumptions into the open where they can be argued with evidence.

The detail in the syllabus title is the point: RICE, impact/effort/confidence, Kano, MoSCoW — and judgement over formulas.

## Intuition

A triage nurse does not treat patients in arrival order or by who shouts loudest; she scores severity, survivability and resources, then treats in that order and re-scores as conditions change. Roadmaps need the same discipline. Frameworks are the triage chart — they make the reasoning inspectable — but a nurse who follows the chart while a patient crashes in front of her has misunderstood the job.

## How it works / Formal theory

```text
RICE score = (Reach x Impact x Confidence) / Effort
Reach: users/transactions affected per period (e.g. per quarter)
Impact: 3=massive, 2=high, 1=medium, 0.5=low, 0.25=minimal (Intercom scale)
Confidence: 100% high, 80% medium, 50% low (evidence-based)
Effort: person-months, whole team cost
ICE = Impact x Confidence x Ease (each 1-10) - faster, coarser
```

Impact/effort matrix: quick wins (high/low) do now, big bets (high/high) plan and de-risk, fill-ins (low/low) delegate or batch, time sinks (low/high) refuse. Kano surveys ask functional/dysfunctional question pairs ("how would you feel if present/absent?") to classify features; must-be features (security, basic reliability) cause outrage when absent and no delight when present, so they never win impact scoring yet must be funded — Kano exists to catch exactly that. MoSCoW fits constrained releases: Must = launch fails without it (regulatory, core job), Should = important but survivable, Could = nice if capacity remains, Won't = explicitly out, which protects the team from scope creep.

Good practice: score with the triad, expose inputs, sensitivity-check (does ranking flip if impact halves?), reserve capacity buckets (e.g. roughly 60% core outcome work, 20% platform/tech health, 10% compliance, 10% exploration — proportions vary), and revisit quarterly as evidence changes.

## Diagram

```text
        [Candidates + evidence]
            |
            v
        [RICE / ICE scoring]
            |
            v
        [Kano must-be check]
            |
            v
        [MoSCoW for fixed scope]
            |
            v
        [Ranked roadmap + capacity]
```

## Worked example

Hypothetical: three candidates for one quarter. (A) One-click repeat payment: reach 400,000 users/quarter, impact 1, confidence 80%, effort 2 person-months → RICE = 400,000×1×0.8/2 = 160,000. (B) AI expense insights: reach 60,000, impact 2, confidence 50%, effort 4 → 60,000×2×0.5/4 = 15,000. (C) Settlement-status transparency: reach 250,000, impact 0.5, confidence 100% (support data), effort 1 → 125,000. Ranking A > C > B. Kano check: status transparency is a must-be for merchants (absence drives tickets and churn), reinforcing C despite lower impact score. MoSCoW for the quarter: A and C Must/Should, B Could pending a discovery test to raise confidence. The formula ordered the discussion; Kano and judgement adjusted it (numbers hypothetical).

## Comparisons & trade-offs

| Framework | Best for | Strength | Weakness |
|---|---|---|---|
| RICE | Comparing initiatives at roadmap level | Reach and confidence explicit | False precision; impact guesses |
| Impact/effort (+confidence) | Fast team-level sorting | Visual, quick | Coarse, gaming-prone |
| Kano | Feature/satisfaction strategy | Catches must-bes and delighters | Survey effort; categories drift over time |
| MoSCoW | Fixed-date scope negotiation | Clear in/out, protects launch | No ordering within Must |
| Opportunity scoring / OST | Problem selection | Evidence-led, customer-first | Slower, needs research habit |
| Cost of delay / WSJF | Sequencing with time value | Penalises waiting | Needs credible delay estimates |

Trade-off: scoring everything costs time and manufactures precision; score the consequential few, use judgement and buckets for the rest.

## Failure modes & traps

- Formula worship: defending a ranking because "RICE says so" while inputs are invented.
- Confidence inflation: every initiative 100% confident; demand evidence links per score.
- Effort underestimation ignoring design, QA, compliance, support and migration.
- Must-be starvation: reliability, security and accessibility never win impact scores and rot until an incident prioritises them.
- HiPPO override without record: executive pet project jumps the queue silently; log the trade-off and what slipped.
- Prioritising once a year; evidence and markets move quarterly.
- No capacity buckets, so exploration and platform health get zero every quarter.

## Interview follow-ups

**Q1: How do you prioritise a roadmap?** A: Start from strategy and outcome, generate options from customer evidence, score with RICE exposing reach/impact/confidence/effort, Kano-check must-bes, bucket capacity, then apply judgement and state what is not being done.

**Q2: Two initiatives tie on RICE. Tie-break?** A: Strategic fit, cost of delay, risk retired, dependency unlocking, and confidence quality. Prefer the one that teaches more or unblocks more.

**Q3: Stakeholder insists their feature is top priority. Response?** A: Score it transparently with them, show what it displaces, and agree the evidence that would raise its confidence. Make the trade-off theirs to own jointly.

**Q4: When is MoSCoW better than RICE?** A: Fixed-date, fixed-scope negotiation — regulatory launches, contractual releases — where in/out clarity matters more than fine ordering.

**Q5: How do you protect platform/tech-debt work?** A: Capacity buckets agreed with leadership, justified by lead-time, incident and cost data; reviewed quarterly like any investment.

## Cheat sheet

- RICE = Reach × Impact × Confidence / Effort; expose every input.
- Kano catches must-bes that impact scoring starves; delighters decay into must-bes.
- MoSCoW for fixed-date scope; Won't-have protects the team.
- Buckets for core/platform/compliance/exploration; judgement over formulas.
