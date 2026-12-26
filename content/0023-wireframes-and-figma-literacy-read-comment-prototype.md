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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="wireframes and Figma literacy (read, comment, prototype diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Read</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">flow &amp; states</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Comment</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">on decisions</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Prototype</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">interactions</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Handoff</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">specs/assets</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Verify</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">built vs designed</text>
</svg>

*Figure: wireframes and Figma literacy (read, comment, prototype — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

PMs do not need to be designers, but Figma illiteracy makes them slow and dependent. Literacy means: navigating files and pages, reading flows (not just screens), inspecting spacing/type/colour tokens, commenting on decisions with context, linking prototype interactions to test a flow, checking responsive variants, and verifying built UI against design. The PM's comments should address problem, content and states — what happens on error, empty, loading, partial data, long names, RTL, low-end Android — not pixel preferences that belong to the designer.

Wireframes sit at the structure end: layout, hierarchy, content priority without visual polish. Their purpose is fast agreement on what is on the screen and in what order, before visual design invests. Reviewing wireframes well means reading them as arguments: is the primary action obvious, is the information order the user's order, what is missing for trust (fees, timelines, reversibility in finance)?

Handoff quality determines build quality: named components from the design system, states enumerated, copy final or clearly placeholder, edge cases listed, analytics events specified. PMs who treat handoff as designer's problem alone get engineering interpretations they then reject late — the most expensive review loop there is.

## Second worked example (numerical)

Review-loop arithmetic (hypothetical): a flow with 6 states (default, loading, empty, error, partial, success) specified only for default. Engineering guesses the other five; QA/design review catches mismatches after build, costing 3 rework cycles × 2 days = 6 engineer-days. Enumerating states in Figma comments and the spec costs ~2 hours of trio time. $$\text{ROI} = \frac{\text{rework avoided}}{\text{specification time}} \approx \frac{48\text{ h}}{2\text{ h}} = 24\times$$ — state enumeration is among the highest-return PM habits.

## PM metrics and decisions

**Metrics and decisions:** design-review cycle count, built-vs-designed defects, states specified per flow, time from design-ready to build-ready. Decision: PM reviews for problem/content/states; designer owns visual system; tech lead flags feasibility in the file, early.

## Practice questions with solutions

**P1. How do you comment usefully in Figma as a PM?**

Solution: On decisions: user problem, content accuracy, missing states, trust information, analytics — with questions rather than pixel directives.

**P2. Engineering built it differently from the design. Process fix?**

Solution: Check handoff completeness (states, tokens, copy, edge cases) and add a built-vs-designed verification step before QA sign-off.

**P3. Wireframe vs mockup vs prototype — when each?**

Solution: Wireframe for structure agreement, mockup for visual/trust evaluation, clickable prototype for flow/task testing.

## Advanced nuance and decision checklist

Advanced nuance: design files are also decision records — link research, specs and analytics events from the file so future team members inherit context. Component usage matters: designs built from system components build faster and more accessibly; bespoke elements should be deliberate and flagged. Prototype interactions for the riskiest flow only; prototyping everything wastes design time. Checklist: flows readable end-to-end, states enumerated, tokens/components used, comments on decisions, handoff notes with edge cases and events, built-vs-designed verification scheduled. PM Figma fluency is measured by fewer late surprises, not by moving pixels.

## Worked decision scenario

Scenario: reviewing a Figma flow, the PM comments on missing pending/failed states, fee disclosure placement and analytics events, while leaving visual hierarchy to the designer. Engineering flags a partner-API constraint in the file during design, avoiding a late redesign. The file becomes the alignment record. That division of critique — problem, content, states from PM; craft from designer; feasibility from tech lead — is triad work in practice.

## Cheat sheet

- PM Figma literacy: read, comment with evidence, link frames, simple prototypes.
- Always review empty/loading/error/success, long content, small screens.
- Components and variants signal system health; snowflakes cost later.
- Comment on problems and hierarchy, not pixels and colours.

## Sources

- [Figma — help centre and prototyping guides](https://help.figma.com/)
- [Nielsen Norman Group — wireframing and prototyping](https://www.nngroup.com/)
- [Material Design — design system guidance](https://m3.material.io/)
