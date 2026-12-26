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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="roadmapping (outcome-based, Now/Next/Later, theme-based, communicating uncertainty) diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Now</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">committed</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Next</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">exploring</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Later</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">directional</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Outcomes</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">not features</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Uncertainty</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">labelled</text>
</svg>

*Figure: roadmapping (outcome-based, Now/Next/Later, theme-based, communicating uncertainty) — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Roadmaps communicate intent under uncertainty; the failure mode is the dated feature Gantt chart that pretends certainty and becomes a commitment trap. **Outcome-based roadmaps** state problems/outcomes per period (reduce onboarding drop-off) rather than solutions. **Now/Next/Later** (Janna Bastow) encodes confidence: Now is committed and detailed, Next is explored with evidence, Later is directional themes. **Theme-based roadmaps** group by strategic themes (trust, automation, expansion) for executive communication. Communicating uncertainty means labelling confidence, showing dependencies and decision dates, and distinguishing commitments (regulatory dates, contractual) from forecasts.

Different audiences need different views of the same truth: executives need strategy, outcomes and risks; sales needs what can be promised and when to stop promising; engineering needs sequencing and dependencies; customers need direction without dates you will miss. Maintaining one roadmap with audience views beats four contradictory decks.

AI roadmaps carry extra uncertainty — model capability jumps can obsolete or unlock plans quarterly. Roadmap in capability-independent outcomes, keep model-dependent items in Next/Later with eval gates, and state what evidence would pull them into Now.

## Second worked example (numerical)

Confidence-labelled planning (hypothetical): Now items carry 85% delivery confidence, Next 55%, Later 30%. A sales forecast that treats all three as committed overstates expected delivery: 10 items in each horizon have expected completion $$10(0.85)+10(0.55)+10(0.30)=17$$ of 30. Publishing the confidence tiers lets sales promise Now, discuss Next with caveats, and sell Later as vision — protecting credibility, which is the roadmap's actual currency.

## PM metrics and decisions

**Metrics and decisions:** roadmap item outcome hit rate, forecast accuracy by horizon, stakeholder promise incidents, dependency ageing. Decision: review Now monthly, Next quarterly; move items between horizons on evidence, and say what left the roadmap and why.

## Practice questions with solutions

**P1. Sales promised a Later item with a date. Response?**

Solution: Correct it with the customer jointly and early, offer Now/Next alternatives, and tighten the promise policy with confidence labels.

**P2. Exec asks for a 12-month feature roadmap. What do you show?**

Solution: Outcomes and themes by quarter with confidence tiers, committed regulatory/contractual dates marked, decision points where evidence will refine the plan.

**P3. How do AI capability jumps change roadmapping?**

Solution: Keep outcomes stable, solutions fluid; gate model-dependent items on eval thresholds rather than calendar dates.

## Advanced nuance and decision checklist

Advanced nuance: roadmaps are also internal coordination devices — dependencies between teams, hiring plans and partner commitments hang off them, so changes need communication discipline: what moved, why, who is affected. Keep a decision log linked to roadmap changes. Customer-facing roadmaps need legal/commercial care: direction without dates, no implied commitments. Checklist: outcomes over features, confidence tiers labelled, commitments distinguished from forecasts, audience views consistent, changes communicated with reasons. Credibility, once lost by missed roadmap promises, is expensive to rebuild.

## Worked decision scenario

Scenario: a partner asks what ships next quarter. Answer with Now commitments, Next explorations with decision dates, Later themes — and explicitly what is not planned. The partner can plan integration without the team making promises evidence cannot support. Roadmap honesty is a partner-trust feature.

Deeper cut — roadmap communication craft: every roadmap item should carry outcome, owner, confidence and next decision date; items without owners are wishes. Show dependencies and capacity honestly — a roadmap that assumes 140% of team capacity teaches stakeholders to ignore it. When items slip or drop, communicate early with reasons and alternatives; surprise is what destroys trust, not change itself. For AI items, gate movement from Next to Now on eval thresholds and cost budgets, stated on the roadmap. Review the roadmap against strategy quarterly: if themes no longer match company direction, re-theme openly rather than letting items drift. The roadmap is a promise about attention, and attention is the scarcest resource. Roadmaps also need a named owner for the roadmap itself, accountable for keeping confidence labels honest as evidence changes.

## Cheat sheet

- Roadmap = sequenced intent translating strategy; not a backlog or release plan.
- Now/Next/Later with confidence ~90/60/30; commitment matches evidence.
- Themes + outcomes on top, initiatives beneath, metrics and owners attached.
- One truth, audience-specific views; never sell Later as a date.

## Sources

- [ProdPad — Now/Next/Later roadmapping (Janna Bastow)](https://www.prodpad.com/)
- [SVPG — roadmaps and product strategy](https://www.svpg.com/)
- [Product Talk — outcome-based planning](https://www.producttalk.org/)
