---
title: working with designers (critique, trade-offs, feasibility)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 32
---
# working with designers (critique, trade-offs, feasibility)

> A2. Product sense, design and UX [P0/L2]

## Definition

Working with designers is the PM–designer partnership inside the product triad: the PM brings customer evidence, business constraints and priorities; the designer brings interaction, visual and systems craft; together they discover solutions neither would reach alone. Critique is the structured practice of evaluating design work against goals and evidence — not taste. Trade-offs (usability vs conversion, consistency vs novelty, polish vs speed) and feasibility (what engineering can build, at what cost, with what performance) are negotiated in the open, early, with prototypes and data rather than opinions and deadlines.

The relationship fails in two directions: PM as art director issuing pixel instructions, or PM as absentee who throws requirements over the wall and approves whatever returns.

## Intuition

A film director and cinematographer: the director owns story and audience, the cinematographer owns how light and framing serve it. A director who dictates lens choices shot by shot gets worse film and a resentful crew; one who never discusses the story gets beautiful footage of the wrong scene. Product work is identical — align on the scene's purpose, then respect the craft that achieves it.

## How it works / Formal theory

Operating habits that work:

- **Start from the problem brief, not the screen:** segment, job, evidence, constraints, success metric, non-goals. Designers given problems produce options; designers given wireframes from the PM produce resentment and one option.
- **Diverge then converge:** multiple concepts at low fidelity, critique against criteria, then refine one. Premature convergence on the first polished mockup is the commonest waste.
- **Critique protocol:** presenter states goal and feedback wanted; critics ask questions first, tie comments to goals/evidence/principles ("the fee hierarchy buries total cost, which our trust research says drives abandonment"), separate must-fix from taste, and end with decisions and owners.
- **Feasibility early:** tech lead in design reviews before polish; spike risky interactions; know platform constraints (iOS/Android patterns, web performance budgets, design-system components) so designs are buildable without a redesign in sprint.
- **Test, don't debate:** when PM and designer disagree on a consequential choice, prototype both and watch users; five users settle most arguments in a day.

```text
Critique quality = comments tied to (goal + evidence + principle)
                   / total comments  -> aim high; taste comments -> low
Trade-off frame: option, user impact, business impact, build cost,
                 reversibility, evidence strength -> decide, record why
```

PM craft contributions: customer access (bring designers to interviews), data fluency, stakeholder shielding (protect design time from drive-by requests), and decision speed — designers blocked awaiting PM feedback is a silent velocity killer.

## Diagram

```text
        [PM: problem + evidence]
            |
            v
        [Designer: options + trade-offs]
            |
            v
        [Critique vs goal/principles]
            |
            v
        [Feasibility check with eng]
            |
            v
        [Decide, test, iterate]
            ^
            +---- repeat (with updated evidence/state)
```

## Worked example

Hypothetical: redesigning merchant onboarding, the PM's brief specifies the outcome (completion 52% → 65%), evidence (drop-off at document upload, anxiety about rejection), constraints (KYC regulation, design system, 6-week window) — and no screens. The designer returns three concepts: wizard, single-page with sections, and assisted/chat-style. Critique against criteria plus a 6-user prototype test shows the wizard wins on completion but the single-page wins on perceived speed for repeat users; the team ships the wizard with a progress indicator borrowed from concept two. Feasibility check with the tech lead kills an animated document-scanning effect that would cost 3 weeks, replaced by a system component. Completion reaches 63% in the first month (hypothetical), and the decision log prevents relitigating the chat concept next quarter.

## Comparisons & trade-offs

| PM behaviour | Effect on design quality | Effect on team |
|---|---|---|
| Problem brief + evidence + criteria | Options, craft applied to real problem | Ownership, motivation |
| Pixel instructions / own wireframes | One mediocre option, craft bypassed | Resentment, attrition |
| Absent, approve anything | Unchecked assumptions ship | Drift, late surprises |
| Critique by taste ("make it pop") | Random walk | Defensiveness |
| Critique by goal/evidence/principle | Converges on user value | Trust, faster decisions |
| Feasibility at the end | Redesign in sprint | Conflict, delay |

Trade-off: designer autonomy vs consistency and speed — the design system is the negotiated boundary that lets both win.

## Failure modes & traps

- PM-designed wireframes handed over as requirements, reducing the designer to a colouring service.
- Critique as taste contest, loudest voice wins, no criteria or evidence.
- Single concept, polished early, defended by sunk cost.
- Feasibility discovered in estimation; engineering and design blame each other while the PM mediates late.
- Designers excluded from customer contact, designing from PM summaries of summaries.
- Endless revision loops from stakeholder drive-bys; PM fails to shield or decide.
- Feedback latency: designs wait days for PM comments, sprint planning slips.

## Interview follow-ups

**Q1: How do you give design feedback?** A: Against the agreed goal, evidence and principles, as questions and problems first — "users missed the fee; how might we raise its hierarchy?" — not pixel prescriptions. Must-fix separated from taste.

**Q2: Designer disagrees with your direction. Resolution?** A: Restate the outcome and constraints, examine evidence together, prototype and test if consequential, decide once, record rationale, commit jointly.

**Q3: How do you handle feasibility trade-offs?** A: Tech lead involved before polish, spikes for risky interactions, options priced in build time, and scope cut by user impact — never by quietly degrading trust or accessibility.

**Q4: What do you bring to the partnership?** A: Customer evidence and access, business constraints, prioritisation, stakeholder management and fast decisions — so design craft is spent on the right problem.

**Q5: Sign of a healthy PM–designer relationship?** A: Early rough work shared without fear, critique that changes designs, joint presence in user sessions, and disagreements settled by evidence rather than hierarchy.

## Cheat sheet

- Brief the problem, evidence and constraints — not the screen.
- Diverge with options, critique by goal/evidence/principle, converge once.
- Feasibility early with tech lead; test disagreements with users.
- Shield design time, decide fast, record why.
