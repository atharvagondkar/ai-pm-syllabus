---
title: heuristic evaluation
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 24
---
# heuristic evaluation

> A2. Product sense, design and UX [P0/L2]

## Definition

Heuristic evaluation is an expert inspection method in which evaluators examine an interface against a set of recognised usability principles — most famously Jakob Nielsen's 10 heuristics (1994, refined since) — and log violations with severity ratings. It is fast, cheap and catches glaring problems before user testing, but it is not a substitute for observing real users: experts find principle violations, users reveal actual behaviour, comprehension and motivation.

Nielsen's 10: (1) visibility of system status; (2) match between system and real world; (3) user control and freedom; (4) consistency and standards; (5) error prevention; (6) recognition rather than recall; (7) flexibility and efficiency of use; (8) aesthetic and minimalist design; (9) help users recognise, diagnose and recover from errors; (10) help and documentation.

## Intuition

A building inspector with a code checklist finds the missing fire exit and the staircase with uneven risers without watching a thousand people climb. But only watching people tells you they prop the fire door open for cigarette breaks. Heuristic evaluation is the inspection; usability testing is watching the occupants. Mature teams do both, inspection first so user sessions are not wasted on problems an expert could have flagged in an hour.

## How it works / Formal theory

Procedure: 3–5 evaluators independently walk key tasks and screens, logging each violation with heuristic, location, evidence (screenshot) and severity; then consolidate, deduplicate and prioritise. Nielsen's severity scale: 0 = not a problem, 1 = cosmetic, 2 = minor, 3 = major, 4 = usability catastrophe — judged by frequency, impact and persistence.

```text
Severity ≈ frequency x impact x persistence (each low/med/high)
3-5 evaluators typically surface ~75% of heuristic-detectable issues
  (Nielsen's research); one evaluator finds roughly a third.
Output: prioritised issue list with heuristic, evidence, severity, fix sketch
```

Apply heuristics with domain additions: in fintech, add trust and transparency checks — fees visible before commitment, confirmation of amount and payee, reversibility or clear irreversibility, receipt and reference number, session timeout warnings. Accessibility heuristics (contrast, target size, focus visibility) overlap with WCAG and should be inspected alongside.

PM use: run a heuristic pass on your own product quarterly and on competitors before teardowns; bring the severity-ranked list to design critique; verify fixes in the next pass. Keep it evidence-based: "violates visibility of status — no progress indicator during 8-second verification" beats "feels clunky."

## Diagram

```text
        [Pick flows + heuristics]
            |
            v
        [Evaluators inspect solo]
            |
            v
        [Log violations + severity]
            |
            v
        [Merge + prioritise fixes]
            |
            v
        [Re-test worst issues]
```

## Worked example

Hypothetical: three evaluators inspect a loan-application flow in half a day and log 27 issues, 9 rated major or worse. Highlights: no progress indicator across a 14-step form (visibility of status, severity 3); error message "Invalid input" without saying which field or why (error recovery, 4); session timeout discarding entered data without warning (user control, 4); inconsistent terms — "EMI", "monthly instalment", "repayment amount" for one concept (consistency, 3); no way back from the final review to edit income (control and freedom, 3). Fixes are sequenced into two sprints. A follow-up usability test with 6 users then focuses on comprehension of fees and eligibility — questions heuristics cannot answer — instead of rediscovering the timeout bug. Application completion rises from 34% to 47% over the following month (hypothetical).

## Comparisons & trade-offs

| Method | Who | Finds | Cost/time | Blind spot |
|---|---|---|---|---|
| Heuristic evaluation | 3–5 experts | Principle violations, consistency, error handling | Hours–days | Real user goals, comprehension, motivation |
| Usability testing | 5+ users per round | Task failure, confusion, language | Days | Coverage of rare paths |
| Cognitive walkthrough | Experts simulating novice steps | Learnability of specific tasks | Hours | Broader design quality |
| Analytics review | Data | Where users actually drop | Hours | Why they drop |
| Accessibility audit | Experts + tools | WCAG violations | Days | General usability |

Trade-off: heuristic findings are opinions until validated; severity inflation is common when evaluators compete to find issues. Calibrate with user data before large redesigns.

## Failure modes & traps

- One evaluator, personal taste dressed as heuristics, no severity discipline.
- Treating the checklist as complete: domain risks (fees, consent, reversibility) need added heuristics.
- Logging hundreds of cosmetic issues that bury the three catastrophes; rank and cut.
- Substituting inspection for user testing entirely, then being surprised by comprehension failures.
- Evaluating screens without tasks: heuristics bite when walking real goals end to end.
- No re-inspection after fixes, so regressions and half-fixes persist.

## Interview follow-ups

**Q1: Name Nielsen's heuristics and apply two to our product.** A: Recite the ten crisply, then apply: e.g. visibility of status — payment processing shows no state for 6 seconds; error prevention — payee account number lacks a confirmation check. Specific beats exhaustive.

**Q2: Heuristic evaluation vs usability testing?** A: Inspection by experts against principles, fast and broad; testing observes real users on tasks, slower and deeper on behaviour. Inspection first, testing for what inspection cannot see.

**Q3: How do you prioritise findings?** A: Severity from frequency × impact × persistence, cross-checked with analytics (drop-off at that step) and support tickets; catastrophes and major issues on high-traffic tasks first.

**Q4: How many evaluators and why?** A: Three to five; one finds about a third of issues, returns diminish after five. Independent first, consolidate after.

**Q5: What would you add for fintech?** A: Trust heuristics: total cost before commitment, payee/amount confirmation, reversibility clarity, receipt with reference, timeout warnings, and findable grievance paths.

## Cheat sheet

- Nielsen's 10: status visibility, real-world match, control/freedom, consistency, error prevention, recognition over recall, flexibility, minimalism, error recovery, help.
- 3–5 evaluators, independent, severity 0–4, evidence per issue.
- Inspection complements, never replaces, user testing.
- Add fintech trust heuristics: fees, confirmation, reversibility, receipts.
