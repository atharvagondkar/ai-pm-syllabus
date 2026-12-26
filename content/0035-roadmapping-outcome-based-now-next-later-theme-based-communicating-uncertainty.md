---
title: roadmapping (outcome-based, Now/Next/Later, theme-based, communicating uncertainty)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 35
---
# roadmapping (outcome-based, Now/Next/Later, theme-based, communicating uncertainty)

> A4. Execution and delivery [P0/L2]

## Definition

A roadmap is a communication artefact showing where a product is heading and why, over time, at a level of commitment appropriate to the certainty available. **Outcome-based roadmaps** organise around problems and metrics to move rather than features to ship. **Now/Next/Later** (popularised by ProdPad's Janna Bastow) replaces dates with horizons of decreasing certainty. **Theme-based roadmaps** group work under strategic themes ("merchant trust", "activation") that persist across quarters. Communicating uncertainty — confidence levels, ranges, explicit assumptions — is what separates a roadmap from a promise the team will be punished for breaking.

A roadmap is not a release plan (dates and scope for committed work), not a backlog (ordered work items), and not a strategy (choices about where to play and how to win) — it translates strategy into sequenced intent.

## Intuition

A roadmap is a weather forecast, not a train timetable. Near-term: high confidence, specific. Far-term: direction and likelihood, honestly hedged. Stakeholders who demand timetable precision for next year get fiction with dates attached, and the team then either ships the wrong thing on time or misses and loses credibility. Forecasts that state confidence keep trust when weather changes.

## How it works / Formal theory

Structure: strategy and outcomes at the top; themes beneath; initiatives/problems under themes; horizons across. Now = in delivery or validated, committed, dated in weeks. Next = in discovery, problem validated, solution forming, quarter-level intent. Later = opportunities and bets, direction only. Each item carries owner, outcome metric, confidence, and key assumptions or dependencies.

```text
Confidence convention (example):
Now:   ~90% - committed, in build, dates as ranges
Next:  ~60% - problem validated, solution in discovery
Later: ~30% - opportunity/bet, may change or die
Rule: commitment strength must match evidence strength.
```

Different audiences need different views of the same truth: executives (themes, outcomes, investment mix), sales (what can be promised, with guardrails — never sell Later), customers (direction and problems, not dates, unless contractual), engineering (dependencies, platform work, capacity). One source, multiple renderings; never multiple truths.

Review cadence: monthly check on Now delivery and Next discovery evidence; quarterly re-plan of themes against strategy and metrics. Changes are communicated with reasons — evidence changed, market moved, dependency slipped — which is how roadmaps build rather than spend credibility.

## Diagram

```text
+-------------------------+
| Now: committed outcomes |
  +----------------------------+
  | Next: shaped, less certain |
    +-------------------------+
    | Later: themes / options |
      +---------------------------+
      | Uncertainty stated openly |
      +---------------------------+
```

## Worked example

Hypothetical: a merchant-payments roadmap. Theme "Activation": Now — guided KYC with document pre-checks (committed, ships in 5 weeks, target completion 52%→62%); Next — settlement-status transparency (problem validated, prototype testing, target support contacts −30%); Later — instant onboarding via account-aggregator data (bet, depends on partner and regulation). Theme "Trust and risk": Now — payee name verification; Next — dispute self-serve; Later — real-time fraud scoring upgrade. Sales view marks Later items "do not commit"; executive view shows investment split 50/30/20 across activation, trust, platform. When the aggregator partner slips a quarter, the Later item moves with a stated reason and no credibility is lost, because confidence was honest from the start (hypothetical).

## Comparisons & trade-offs

| Roadmap type | Organised by | Strength | Weakness |
|---|---|---|---|
| Feature/date (Gantt) | Features, deadlines | Clear commitments | Fiction beyond near term, feature factory |
| Outcome-based | Problems, metrics | Flexibility, team ownership | Harder for sales to sell |
| Now/Next/Later | Certainty horizons | Honest uncertainty | Stakeholders still ask for dates |
| Theme-based | Strategic themes | Durable, strategy-linked | Themes can become vague buckets |
| Release plan | Scope, dates, dependencies | Delivery coordination | Not a strategy communication |

Trade-off: outcome roadmaps empower teams but complicate external promises; mitigate with a sales-facing view, confidence labels and a small set of genuinely committed items.

## Failure modes & traps

- Dates on Later items, sold by sales, defended by engineering long after evidence dies.
- Roadmap as feature list with no outcomes, themes or metrics — a backlog with quarters drawn on it.
- Themes so broad ("growth", "delight") that anything fits and nothing is prioritised.
- Roadmap never updated; stakeholders learn to ignore it and ask engineers directly.
- One roadmap for every audience, either too detailed for executives or too vague for delivery.
- No capacity reality: twelve Now items for a team that can do three.
- Changes made silently; trust erodes faster from surprise than from slips.

## Interview follow-ups

**Q1: How do you build a roadmap?** A: From strategy to themes to outcome-based initiatives, sequenced by evidence and capacity, horizons by certainty (Now/Next/Later), each item with metric, owner and confidence.

**Q2: Sales wants a date for a Later item to close a deal. Response?** A: Explain confidence honestly, offer what is committed, explore a paid pilot or contractual language with ranges and exit clauses — never sell fiction that engineering must repay.

**Q3: How do you communicate a roadmap change?** A: Early, with evidence and trade-off: what changed, what it displaces, impact on outcomes. Predictability of communication beats predictability of guesses.

**Q4: Outcome vs feature roadmap — which and when?** A: Outcome-based as the master; feature/date views only for committed near-term work and fixed regulatory deadlines.

**Q5: How much of the roadmap should be platform/tech work?** A: Explicit investment bucket, sized by lead-time, reliability and risk data, visible on the roadmap so trade-offs are conscious.

## Cheat sheet

- Roadmap = sequenced intent translating strategy; not a backlog or release plan.
- Now/Next/Later with confidence ~90/60/30; commitment matches evidence.
- Themes + outcomes on top, initiatives beneath, metrics and owners attached.
- One truth, audience-specific views; never sell Later as a date.
