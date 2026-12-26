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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="PRDs and product specs (problem, users, scope/non-scope, requirements, acceptance criteria, metrics, risks, rollout) diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Problem</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">evidence</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Users</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">segment</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Scope</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">non-scope</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Requirements</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">acceptance</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Metrics</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">risks/rollout</text>
</svg>

*Figure: PRDs and product specs (problem, users, scope/non-scope, requirements, acceptance criteria, metrics, risks, rollout) — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

A PRD/product spec exists to align a team on problem, users, scope and success before build — not to document every pixel. Strong structure: problem with evidence, target segment, outcome metric and guardrails, scope and explicit non-scope, user stories/flows, functional and non-functional requirements (performance, security, accessibility, compliance), acceptance criteria testable by QA, analytics/instrumentation plan, risks and open questions, rollout plan (flags, phased release, rollback), and decision log. Length follows risk: a two-page spec for a small feature, a thorough document for a regulated money movement.

Anti-patterns: solution-first specs that never state the problem; requirements as vague adjectives (fast, intuitive) without thresholds; acceptance criteria that restate the feature; missing error/empty/edge states; no instrumentation, so launch teaches nothing; and specs written once and never updated as discovery learns — the document should be the current truth, versioned, with changes highlighted.

AI PRDs add: model behaviour specification via eval sets and thresholds, failure taxonomy, human-in-the-loop design, cost/latency budgets, data requirements and privacy, monitoring and rollback triggers. The eval set is the acceptance criteria for probabilistic behaviour; without it, 'the AI should be accurate' is untestable.

## Second worked example (numerical)

Acceptance-criteria arithmetic: 'fast' becomes p95 latency ≤ 800 ms at 200 requests/second; 'accurate' becomes precision ≥ 92% and recall ≥ 85% on a 1,000-case golden set. Sample-size check: at 1,000 cases and 90% observed accuracy, margin of error $$\approx 1.96\sqrt{0.9\times0.1/1000} \approx 1.9\text{ points}$$ — so a threshold of 92% cannot be verified with a 200-case set (MoE ~4.2 points). Specifying thresholds forces eval-set sizing, which is real product work.

## PM metrics and decisions

**Metrics and decisions:** spec completeness checklist pass, mid-build clarification rate, acceptance-test pass rate, post-launch metric instrumentation verified. Decision: no build start without problem, non-scope, acceptance criteria and instrumentation; update the spec as decisions change.

## Practice questions with solutions

**P1. Engineering says your PRD is too vague / too detailed. Calibration?**

Solution: Match depth to risk and reversibility; detail acceptance criteria and edge cases, leave implementation and visual craft to owners.

**P2. Write acceptance criteria for instant refunds.**

Solution: Amount limits, eligible rails, timeline shown to user, status states, failure handling, notifications, reconciliation entries, fraud checks — each testable.

**P3. What replaces functional requirements for an AI feature?**

Solution: Eval-set thresholds, failure taxonomy, latency/cost budgets, human-review rules and monitoring — behaviour specified statistically.

## Advanced nuance and decision checklist

Advanced nuance: specs should include what happens after launch — instrumentation, success review date, rollback triggers, support readiness, documentation and training. Non-functional requirements (latency, availability, security, accessibility, data retention) belong in every spec at the right depth, not as boilerplate nobody reads. Open questions with owners and dates prevent silent assumptions. Checklist: problem/evidence, segment, scope/non-scope, requirements with thresholds, acceptance criteria, states and edge cases, analytics, risks, rollout/rollback, decision log. A spec is alignment made durable; update it or delete it.

## Worked decision scenario

Scenario: spec for AI support agent includes eval thresholds, escalation rules, cost per resolution budget, and rollback triggers alongside flows. Launch review checks eval results like acceptance tests. When quality dips post-launch, monitoring catches it and rollback criteria, written in advance, remove debate. AI specs are behaviour contracts, not feature lists.

Deeper cut — spec review process: circulate for async comment with a decision deadline, then meet only on unresolved questions. Reviewers should include design, engineering, data, risk/compliance, support and go-to-market for customer-facing changes; late discovery by any of them is expensive. Acceptance criteria become test cases; analytics events become dashboards verified in staging. Version the spec and highlight changes after build starts, with scope-change consequences stated. For regulated features, retain spec versions as audit evidence of what was intended and approved. A spec that nobody reviews is documentation; a spec that forces decisions before build is product management.

## Cheat sheet

- Problem/evidence → users → metrics → scope/non-scope → requirements → acceptance criteria → risks → rollout → review.
- Testable requirements, worked numeric examples, error states specified.
- Depth ∝ risk and irreversibility; version changes, log decisions.
- Non-scope and instrumentation are not optional sections.

## Sources

- [SVPG — product specs and discovery](https://www.svpg.com/)
- [Atlassian — product requirements documents guide](https://www.atlassian.com/agile/product-management/requirements)
- [GOV.UK — service manual: writing specifications](https://www.gov.uk/service-manual)
