---
title: PRDs and product specs (problem, users, scope/non-scope, requirements, acceptance criteria, metrics, risks, rollout)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 36
---
# PRDs and product specs (problem, users, scope/non-scope, requirements, acceptance criteria, metrics, risks, rollout)

> A4. Execution and delivery [P0/L2]

## Definition

A product requirements document (PRD) or product spec is the written agreement on what is being built and why: problem, target users, goals and metrics, scope and explicit non-scope, functional and non-functional requirements, acceptance criteria, design links, dependencies, risks, rollout and measurement plan. Length follows risk and complexity — a one-pager for a small, reversible change; a fuller spec for regulated, multi-team or irreversible work. Amazon's PR/FAQ (press release plus FAQ, written before building) and the one-page decision memo are cousins optimised for alignment.

A PRD is not a substitute for conversation or discovery evidence; it records decisions so a team of ten, across time zones and months, builds the same product.

## Intuition

A PRD is a building contract plus the architect's notes on why the house is shaped this way. Without it, every trade interprets the sketch differently and the staircase lands in the bathroom. With a bloated, unread contract, nobody checks it and the same thing happens. The craft is the minimum document that makes misalignment visible before concrete is poured.

## How it works / Formal theory

A strong spec structure:

1. **Problem and evidence:** segment, job, pain, data/interview evidence, cost of inaction.
2. **Goals and metrics:** primary outcome metric with target, guardrails, instrumentation events.
3. **Users and use cases:** personas/roles, key journeys, edge-case users (admin, auditor, support).
4. **Scope and non-scope:** explicit exclusions prevent the commonest disputes; "not in v1" list with reasons.
5. **Requirements:** functional (behaviour, business rules, calculations with examples), non-functional (latency, availability, security, accessibility, localisation, data retention), each testable.
6. **Acceptance criteria:** Given/When/Then per requirement, including error and empty states.
7. **Design and flows:** linked Figma frames per requirement, state coverage.
8. **Dependencies and risks:** teams, vendors, compliance, assumptions, open questions with owners and dates.
9. **Rollout:** flags, phased exposure, migration, support readiness, rollback criteria.
10. **Measurement and review:** dashboard, experiment design if any, review date, kill/iterate thresholds.

```text
Requirement quality test: testable? unambiguous? traced to problem?
Acceptance: Given [context] When [action] Then [observable result]
Money example in spec: fee = 1.5% capped at Rs 500;
  Rs 10,000 -> Rs 150; Rs 50,000 -> Rs 500 (cap applies)
```

Write with examples and numbers, especially calculations, rounding, limits and error behaviour. Version the document; changes after engineering starts are logged with impact, not silently edited.

## Diagram

```text
        [Problem + users + evidence]
            |
            v
        [Scope / non-scope]
            |
            v
        [Requirements + acceptance]
            |
            v
        [Metrics, risks, rollout]
            |
            v
        [Build -> verify vs spec]
```

## Worked example

Hypothetical: PRD for payee name verification. Problem: wrong-payee transfers cause 0.8% of transactions to need reversal support; evidence from tickets and interviews. Metric: wrong-payee rate down 50%, guardrails — checkout completion not down more than 1 point, p95 verification latency under 800ms. Scope: domestic bank transfers, name-match display, mismatch warning; non-scope: international, wallet-to-wallet, fuzzy matching beyond defined rules. Requirements: lookup on account+IFSC entry, display registered name masked appropriately, match score thresholds (exact/partial/no match) with copy per state, timeout behaviour (proceed with warning after 2s), audit log. Acceptance criteria cover each match state, timeout, and vendor-down fallback. Rollout: 5% flag, monitor completion and mismatch-override rate, then 25/50/100% with rollback trigger. Review at 4 weeks against targets (numbers hypothetical).

## Comparisons & trade-offs

| Artefact | Length | Best for | Weakness |
|---|---|---|---|
| One-pager / decision memo | 1 page | Alignment, small-medium changes | Thin on edge cases |
| PR/FAQ | 2–6 pages | New products, customer-backwards clarity | Less implementation detail |
| Full PRD | 5–15 pages | Regulated, multi-team, complex rules | Writing/reading cost, staleness |
| User stories + acceptance criteria | Per story | Sprint-level delivery | Fragmented whole-picture |
| Prototype + spec hybrid | Visual + notes | UX-heavy flows | Rules hidden in screens |

Trade-off: spec depth vs speed. Match to reversibility and blast radius: irreversible money movement and compliance earn pages; a copy change earns a paragraph.

## Failure modes & traps

- Solution-only PRD: screens and features with no problem, evidence or metric — unchallengeable and unmeasurable.
- Missing non-scope, so every stakeholder assumes their case is included.
- Untestable requirements ("fast", "user-friendly", "secure") with no numbers.
- Calculations without worked examples; rounding and caps discovered in QA.
- No error/empty/timeout behaviour specified; engineers invent it under deadline.
- Spec written once, never updated; team builds v1 of the document while decisions moved on.
- No rollout, instrumentation or review plan; launch is the end of thinking.

## Interview follow-ups

**Q1: What goes in your PRD?** A: Problem with evidence, users, goals/metrics, scope and non-scope, testable requirements with examples, acceptance criteria, design links, dependencies/risks, rollout and measurement with a review date.

**Q2: How long should a PRD be?** A: Proportional to risk, complexity and irreversibility — one page for reversible changes, fuller for regulated or multi-team work. Unread length is waste.

**Q3: Engineering disputes a requirement mid-build. Process?** A: Return to problem and metric, price the change in time and risk, decide with the triad, log the change and its impact in the spec version history.

**Q4: How do you handle open questions?** A: Listed explicitly with owner and due date; blocking questions gate the relevant build slice, non-blocking ones get assumptions with expiry.

**Q5: PRD vs user stories?** A: PRD holds the whole — why, scope, rules, rollout; stories slice delivery with acceptance criteria. They complement, not compete.

## Cheat sheet

- Problem/evidence → users → metrics → scope/non-scope → requirements → acceptance criteria → risks → rollout → review.
- Testable requirements, worked numeric examples, error states specified.
- Depth ∝ risk and irreversibility; version changes, log decisions.
- Non-scope and instrumentation are not optional sections.
