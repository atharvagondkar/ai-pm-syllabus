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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="heuristic evaluation diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Heuristics</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">10 principles</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Inspect</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">independently</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Severity</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">rate issues</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Consolidate</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">findings</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Fix</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">by severity×frequency</text>
</svg>

*Figure: heuristic evaluation — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Heuristic evaluation is expert inspection against Nielsen's ten usability heuristics: visibility of system status; match between system and real world; user control and freedom; consistency and standards; error prevention; recognition rather than recall; flexibility and efficiency; aesthetic and minimalist design; help users recognise, diagnose and recover from errors; help and documentation. Three to five evaluators inspect independently, then consolidate, rating severity by frequency, impact and persistence. It finds many issues cheaply before user testing, and gives PMs a vocabulary for critique that is not personal taste.

Its limits matter: evaluators are not users, so it misses domain misunderstandings, content problems and emotional/trust issues; severity ratings are judgment, not data; and it cannot tell you whether anyone wants the feature. Pair it with usability testing for behaviour and analytics for volume. In finance, add domain heuristics: money movement must show amount, fees, recipient and reversibility before commitment; status must never be ambiguous about whether funds moved.

For AI features, extend the list: the system should show confidence and sources, make override/undo obvious, disclose automation, and fail gracefully to human help. Evaluating an AI copilot with only classic heuristics misses its characteristic risks.

## Second worked example (numerical)

Evaluator arithmetic: Nielsen's research found a single evaluator catches roughly 35% of usability problems; the cumulative detection follows $$1-(1-0.35)^n$$ approximately — 3 evaluators ~73%, 5 evaluators ~88%. Beyond five, returns diminish; spend instead on user testing. Severity triage example: an error message users hit daily that blocks payment (severity 4) outranks a cosmetic inconsistency (severity 1) even if the latter is easier to fix — rank by severity × frequency, then by fix cost.

## PM metrics and decisions

**Metrics and decisions:** issues found by severity, fix rate for severity 3–4, repeat-issue rate across releases, evaluator count. Decision: run heuristic evaluation before user testing to remove obvious issues cheaply; never present it as a substitute for observing users.

## Practice questions with solutions

**P1. Run a heuristic evaluation on a payment confirmation screen — top checks?**

Solution: Status visibility, amount/fee/recipient clarity, error prevention (confirm before commit), undo/cancel path, plain-language errors with recovery steps.

**P2. Stakeholder: experts approved it, skip user testing. Response?**

Solution: Heuristics find interface violations, not whether users understand the domain or trust the flow. Test with users for behaviour and comprehension.

**P3. How many evaluators and why?**

Solution: Three to five independently, then consolidate — detection rises steeply to ~5, then flattens.

## Advanced nuance and decision checklist

Advanced nuance: severity rating should combine frequency, impact and persistence, then be validated against analytics/support volume where possible. Heuristic evaluation of a competitor's product is legitimate competitive research and often reveals category conventions users expect. Re-run evaluations after redesigns to check fixes and catch regressions. Checklist: evaluators independent first, heuristics applied systematically per screen/flow, severity rated, findings consolidated with examples, fixes prioritised by severity × frequency, re-evaluation scheduled. Expert inspection is the cheap first pass; user behaviour remains the verdict.

## Worked decision scenario

Scenario: heuristic pass on KYC flow finds error messages that blame users, no progress visibility, and document requirements revealed only at upload. Severity-rated fixes ship before user testing, so testing sessions spend time on comprehension and trust rather than obvious violations. Expert inspection first, user behaviour second — the sequence saves research budget for questions only users can answer.

Deeper cut — heuristic evaluation in practice: brief evaluators with user goals and scenarios, not just screens, so they judge against tasks. Two passes work well — first for flow and comprehension, second for detail and consistency. Record issues with heuristic violated, location, severity and suggested fix direction, then consolidate duplicates before prioritising. Severity inflation is common; calibrate with frequency data from analytics and support. For AI interfaces add heuristics: system discloses automation, shows sources/confidence, allows correction and override, degrades gracefully, and never presents generated content as verified fact. Evaluators need example failure outputs to judge these, so prepare a failure gallery alongside the happy path.

## Cheat sheet

- Nielsen's 10: status visibility, real-world match, control/freedom, consistency, error prevention, recognition over recall, flexibility, minimalism, error recovery, help.
- 3–5 evaluators, independent, severity 0–4, evidence per issue.
- Inspection complements, never replaces, user testing.
- Add fintech trust heuristics: fees, confirmation, reversibility, receipts.

## Sources

- [Nielsen Norman Group — 10 usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [Nielsen Norman Group — heuristic evaluation method](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/)
- [GOV.UK — usability and accessibility guidance](https://www.gov.uk/service-manual)
