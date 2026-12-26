---
title: wireframes and Figma literacy (read, comment, prototype
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 23
---
# wireframes and Figma literacy (read, comment, prototype

> A2. Product sense, design and UX [P0/L2]

## Definition

A wireframe is a low-fidelity schematic of a screen or flow: layout, hierarchy, content blocks and interactions, without final visual styling. Figma is the dominant collaborative interface-design tool, where designers build wireframes, high-fidelity UI, design systems and clickable prototypes, and where PMs review, comment and test. Figma literacy for a PM means reading files fluently (pages, frames, components, variants, auto-layout), commenting precisely, linking the right frame in specs, and assembling simple prototypes for tests — not becoming a designer or redrawing screens pixel by pixel.

The boundary matters: PMs who art-direct pixels waste their leverage and the designer's; PMs who cannot read a Figma file cannot do discovery, critique or delivery properly.

## Intuition

A wireframe is an architect's floor plan: walls, doors and room sizes before paint and furniture. Figma is the shared drafting table where the whole team stands. The PM's job at that table is to check the plan against the family's life — does the kitchen fit how they cook, is there a door where the corridor needs one — not to choose the curtain fabric. But you must be able to read the plan, or you will approve a house with no bathroom.

## How it works / Formal theory

Figma concepts a PM must command: **pages** (organise by flow or status), **frames** (screens/artboards), **components and instances** (reusable elements from the design system; changing the main component propagates), **variants** (states of a component: default/hover/disabled/error), **auto-layout** (responsive spacing rules), **prototyping links** (click targets, transitions, overlays), **comments** (pinned, resolvable threads), **version history**, and **Dev Mode** (spacing, tokens, assets for engineers). Inspecting a frame tells you whether a design uses system components or one-off snowflakes — a maintainability signal.

Review discipline: comment on the problem, not the pixel — "users in tests missed this because the fee looks like a caption; can we raise its hierarchy?" beats "make it bigger and blue." Anchor comments to frames, resolve threads when decided, and link specific frames (not whole files) from PRDs and tickets. Check states, not just the happy screen: empty, loading, error, success, long-text, small-screen, localisation expansion.

```text
PM Figma checklist per flow:
[ ] Entry points and exit paths   [ ] Empty/loading/error/success states
[ ] Realistic content and data    [ ] Edge cases: long names, zero, max
[ ] Accessibility: contrast, tap targets >= ~44pt, focus order
[ ] Components from design system [ ] Prototype links for the test task
[ ] Open questions as comments     [ ] Frame links pasted into PRD/tickets
```

Prototyping for tests: link the 4–8 frames of the core task, use realistic data, add overlays for dialogs, and share a prototype link with a task script. Ten minutes of linking beats a week of debating opinions.

## Diagram

```text
        [Wireframe: structure first]
            |
            v
        [Figma flow: interactions]
            |
            v
        [Comment: goal + evidence]
            |
            v
        [Prototype test with users]
            |
            v
        [Spec states + edge cases]
```

## Worked example

Hypothetical: reviewing a merchant settlement-report flow, a PM opens the Figma file and finds only the happy-path desktop frame. Using the checklist she asks for: empty state (no settlements yet), partial-failure state (some payouts failed), mobile frame, and a report with 400 rows and long beneficiary names. Comments are pinned per frame with the user evidence attached. She links six frames into a clickable prototype and runs five moderated tests; three merchants misread "settlement date" as "payout date," prompting a label and tooltip change before engineering starts. The PRD links exact frames per requirement, so engineers never build from a screenshot in a chat thread. Total PM Figma time: about two hours; defects and rework avoided: weeks (hypothetical).

## Comparisons & trade-offs

| Artefact | Fidelity | Use it to decide | Not for |
|---|---|---|---|
| Sketch / whiteboard | Lowest | Flow logic, concept alignment | Usability verdicts |
| Wireframe | Low | Hierarchy, content, IA, states | Brand, trust, final polish |
| Clickable prototype | Mid | Task success, comprehension | Performance, edge-case depth |
| High-fidelity UI | High | Visual design, stakeholder sign-off | Early concept exploration |
| Production build | Real | Behaviour, retention, economics | Cheap iteration |

Trade-off: PM time in Figma has diminishing returns past review-and-prototype competence; deeper craft belongs to designers, and PM hours are usually scarcer in customer evidence and stakeholder alignment.

## Failure modes & traps

- Pixel-pushing: PM edits designs directly, undermining the designer and creating unowned versions.
- Approving the happy path only; states and edge cases discovered in QA or production.
- Commenting in chat with screenshots instead of pinned Figma comments; decisions become unfindable.
- Linking the whole file in tickets; engineers build from the wrong frame version.
- Treating wireframes as final UI (users testers judge polish) or high-fidelity as disposable (team defends sunk polish).
- Ignoring components: approving one-off elements that fragment the design system and slow every future change.

## Interview follow-ups

**Q1: How do you work in Figma as a PM?** A: Read flows, check states and edge cases, comment with evidence on problems not pixels, link frames into specs, and build simple clickable prototypes for tests. I do not art-direct.

**Q2: What do you check in a design review?** A: Job and entry points, hierarchy of the key information, all states, realistic content, accessibility basics, design-system components, and whether the flow matches the tested prototype.

**Q3: Wireframe vs prototype vs high-fidelity — when each?** A: Wireframe for structure, clickable prototype for task testing, high-fidelity for visual sign-off and trust-critical judgement. Fidelity follows the question.

**Q4: Designer and PM disagree on a screen. Resolution?** A: Return to evidence: test both with users if the stakes justify it, check against principles and data, decide, record the rationale in comments so it is not relitigated.

**Q5: How do you keep design and spec in sync?** A: Single source: PRD links frames, changes update both, version history and resolved comments form the audit trail.

## Cheat sheet

- PM Figma literacy: read, comment with evidence, link frames, simple prototypes.
- Always review empty/loading/error/success, long content, small screens.
- Components and variants signal system health; snowflakes cost later.
- Comment on problems and hierarchy, not pixels and colours.
