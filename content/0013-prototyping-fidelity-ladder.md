---
title: prototyping fidelity ladder
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 13
---
# prototyping fidelity ladder

> A1. Product fundamentals and discovery [P0/L2]

## Definition

Prototyping is building a representation of a solution to learn before committing to the real thing. The fidelity ladder describes increasing realism — and cost — across dimensions: visual polish, interactivity, data realism, breadth of flows covered, and technical depth. Low-fidelity prototypes (sketches, paper, wireframes) test concepts and comprehension; mid-fidelity (clickable Figma flows) test usability and task completion; high-fidelity (coded front-end, functional prototype with real data) tests desirability, performance and feasibility. Marty Cagan distinguishes user prototypes, live-data prototypes and feasibility prototypes by the risk they retire.

Fidelity is not a quality score. The right fidelity is the minimum that makes the test valid for the assumption being examined — no more, because polish invites feedback on polish and makes teams reluctant to throw work away.

## Intuition

Architects build cardboard massing models before structural drawings, and structural drawings before pouring concrete. Nobody critiques the cardboard model's paint colour. Product teams err in both directions: presenting pixel-perfect mockups for a concept test (users comment on colours, executives fall in love, changing direction feels like waste) or testing a trust-critical payments flow with grey boxes (users cannot judge credibility, so the test tells you nothing).

## How it works / Formal theory

Match fidelity to the risk:

- **Value/desirability:** concept test, landing page, storyboard, or a realistic-looking prototype if credibility drives the judgement (finance, health). Measure comprehension, intent, willingness to act.
- **Usability:** clickable mid-fidelity with realistic content and data; 5 users per round find the majority of task-blocking issues (Nielsen). Measure task success, time, errors, confusion points.
- **Feasibility:** technical spike or live-data prototype — real API, real volumes, ugly UI acceptable. Measure latency, accuracy, cost per call.
- **Viability:** pricing page test, concierge delivery, sales pilot with a prototype in the room.

```text
Cost of learning rises steeply with fidelity; validity rises only
where the assumption needs realism.
Rule: prototype the riskiest assumption, at the lowest fidelity
that makes user behaviour in the test resemble real behaviour.
```

Practical ladder: (1) narrative/storyboard — minutes; (2) sketch/paper — an hour; (3) wireframe flow — hours; (4) clickable Figma with real copy/data — a day or two; (5) coded prototype with live data — days to weeks; (6) thin production slice behind a flag — the real thing, limited audience. Each rung should answer a question the previous rung could not.

Test protocol matters as much as fidelity: give tasks, not tours ("you need to pay this supplier before Friday — show me how"), stay silent, probe expectations ("what do you expect to happen?"), and record behaviour before opinions.

## Diagram

```text
+-------------------------+
| Sketch / paper: concept |
  +--------------------------+
  | Wireframe: comprehension |
    +----------------------------+
    | Clickable Figma: usability |
      +--------------------------------+
      | Coded + live data: feasibility |
        +------------------+
        | Production build |
        +------------------+
```

## Worked example

Hypothetical: a team designing invoice financing for small suppliers. Rung 1, storyboard test with 6 suppliers: concept understood, but "who sees my invoices?" emerges as the trust blocker. Rung 2, clickable Figma with realistic invoice data and a data-sharing consent screen: 5 of 6 complete the flow, two hesitate at consent wording. Rung 3, feasibility prototype pulling real (consented) accounting data: 18% of invoices lack buyer GST details needed for underwriting (hypothetical), changing the data model. Rung 4, concierge pilot: manual underwriting for 15 suppliers, real disbursals, measuring acceptance rate and repayment. Each rung killed or reshaped something cheaply; total elapsed time five weeks, versus an estimated four months to build the full product blind.

## Comparisons & trade-offs

| Fidelity | Typical form | Tests well | Blind spot | Cost |
|---|---|---|---|---|
| Low | Sketch, storyboard, paper | Concept, flow logic, comprehension | Trust, emotion, real data mess | Minutes–hours |
| Mid | Clickable Figma, real copy | Usability, task success, IA | Performance, edge cases, scale | Hours–days |
| High (UX) | Polished interactive prototype | Desirability, credibility, stakeholder buy-in | Feasibility, unit economics | Days |
| Live-data / coded | Working slice, real APIs | Feasibility, accuracy, latency, cost | Full UX breadth | Days–weeks |
| Production pilot | Flagged release, small cohort | Real behaviour, retention, ops load | Slow, reputational exposure | Weeks |

Trade-off: higher fidelity buys realism and stakeholder confidence at the price of speed and attachment. Name the assumption before choosing the rung.

## Failure modes & traps

- Polishing before validating: weeks in Figma, then users reject the concept and the team defends the artefact.
- Testing trust with grey boxes: in finance, credibility cues are the product; unreal prototypes produce unreal answers.
- Demo-mode testing: walking users through the happy path and asking if they like it.
- Fake data that is too clean: "John Doe, ₹100" hides truncation, rounding, empty states and the 18% missing-field reality.
- Prototype becoming the spec: engineering builds the mockup literally, including its unexamined assumptions.
- One giant prototype for every question instead of small tests per assumption.

## Interview follow-ups

**Q1: How do you choose fidelity?** A: By the riskiest assumption and the behaviour I need to observe. Comprehension needs low fidelity; trust and willingness to pay need realism; feasibility needs real data and code.

**Q2: How many users for a prototype test?** A: Around five per segment per round for usability — most blocking issues surface — then iterate and test again rather than running one large study.

**Q3: Stakeholders want a polished prototype for a board demo. Risk?** A: It creates commitment to an unvalidated solution. I label it clearly as a concept, pair it with evidence and open assumptions, and keep a lower-fidelity version for actual testing.

**Q4: When do you skip prototyping and just build?** A: When the change is small, reversible, well-understood and cheaper to ship behind a flag than to simulate — then the release itself is the test, with guardrail metrics.

**Q5: What makes a prototype test invalid?** A: Wrong segment, leading facilitation, unrealistic data or stakes, and asking opinions instead of observing task behaviour.

## Cheat sheet

- Fidelity dimensions: visual, interactive, data, breadth, technical.
- Minimum fidelity that makes behaviour in the test realistic.
- ~5 users per round for usability; iterate rungs, kill cheaply.
- Finance/trust flows need realistic credibility cues even in prototypes.
