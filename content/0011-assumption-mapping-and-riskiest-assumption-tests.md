---
title: assumption mapping and riskiest-assumption tests
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 11
---
# assumption mapping and riskiest-assumption tests

> A1. Product fundamentals and discovery [P0/L2]

## Definition

Assumption mapping is the practice of listing everything that must be true for a product idea to succeed, then sorting those assumptions by importance and evidence so the team tests the riskiest one first. David Bland and Alexander Osterwalder's *Testing Business Ideas* (2019) and Teresa Torres's assumption-testing approach share the core move: an idea is a bundle of hypotheses across desirability (customers want it), feasibility (we can build/deliver it) and viability (the business model works) — plus usability and ethical/regulatory assumptions in fintech. A riskiest-assumption test (RAT) is the smallest, fastest experiment that could falsify the assumption whose failure would kill the idea.

The point is economic: learn the fatal fact for thousands of rupees and days, not after a quarter of engineering.

## Intuition

A bridge design rests on assumptions about soil, load and wind. Engineers test the soil first because if the ground cannot hold, the elegant deck design is irrelevant. Product teams usually do the reverse: polish the deck (UI, branding) while the soil (will anyone pay? can we legally offer this?) goes unexamined until launch.

## How it works / Formal theory

Procedure: (1) state the idea in one sentence with segment and value proposition; (2) brainstorm assumptions in each category — desirability, usability, feasibility, viability, regulatory; (3) plot them on importance (if false, does the idea die?) versus evidence (how sure are we today?); (4) the high-importance, low-evidence quadrant holds your RATs; (5) design a test with a pre-registered success threshold and a decision attached: proceed, pivot or kill.

```text
Risk of an assumption ≈ Importance (impact if false) x Uncertainty (1 - evidence)
Test order: highest risk first, cheapest falsification available
Experiment card: hypothesis | test | metric | threshold | decision if pass/fail
```

Test types by assumption: desirability — landing-page/fake-door, concierge pilot, pre-orders, letters of intent; usability — prototype task tests with 5 users; feasibility — technical spike, vendor sandbox, data-quality audit; viability — pricing tests, unit-economics model with sensitivity ranges, sales-cycle pilots; regulatory — counsel review, regulator sandbox, compliance mapping. Strength of evidence scales with skin in the game: a signed paid pilot outweighs 200 survey yeses.

Set thresholds before running: "at least 25% of 200 targeted merchants book a demo" is a test; "see how it goes" is an anecdote generator. Also estimate value of information: if a test costs more than the decision it informs, just decide.

## Diagram

```text
        [List assumptions]
            |
            v
        [Map importance x uncertainty]
            |
            v
        [Riskiest assumption]
            |
            v
        < Smallest falsifying test >
            |
            v
        [Kill / pivot / proceed]
```

## Worked example

Hypothetical: idea — "instant salary advance for gig workers, fee ₹99 per advance." Assumptions: workers want advances mid-cycle (desirability); they trust an app with bank details (desirability/trust); we can verify earnings from platform data (feasibility); default rate stays under 3% so fees cover losses and funding cost (viability); the product is not classified as unlicensed lending in target states (regulatory). Mapping shows regulatory classification and default rate are highest-risk: both fatal, both unproven. Tests: (1) external counsel opinion plus a regulator-sandbox enquiry — two weeks, modest cost; (2) concierge pilot with 120 workers (hypothetical), manual verification, real money, measuring repayment: 94.2% repay on time, 5.8% default — above the 3% viability line. Decision: do not build the app; redesign with employer/platform deduction at source, which changes the default assumption, then retest. The team spent weeks, not two quarters, learning the fatal fact.

## Comparisons & trade-offs

| Test | Assumption targeted | Cost/time | Evidence strength |
|---|---|---|---|
| Fake door / landing page | Desirability, message | Days | Medium (clicks, not cash) |
| Concierge pilot | Desirability, viability, operations | Weeks | High (real behaviour, real money) |
| Prototype usability test | Usability, comprehension | Days | High for task success |
| Technical spike | Feasibility, performance | Days–weeks | High for the spiked risk only |
| Pricing / pre-order test | Viability, willingness to pay | Days–weeks | High if payment is real |
| Counsel / sandbox review | Regulatory | Weeks | High, but rules can shift |

Trade-off: fast weak tests can mislead (clicks ≠ purchases); slow strong tests delay learning. Sequence weak-to-strong, escalating commitment only as evidence firms.

## Failure modes & traps

- Testing what is easy, not what is risky: A/B testing button colour while willingness to pay is unknown.
- No pre-set threshold, so any result gets rationalised as encouragement.
- Assumptions listed but never owned: each RAT needs an owner and a date.
- Treating a passed test as proof forever: assumptions decay as segment, pricing or regulation changes; re-test at scale.
- Vanity metrics in tests: signups without activation, demo bookings without attendance.
- Skipping regulatory and viability assumptions in fintech because desirability is more fun; these are the ones that kill companies, not just features.

## Interview follow-ups

**Q1: How do you find the riskiest assumption?** A: List assumptions across desirability, feasibility, viability and regulatory; score importance if false against current evidence; the high-importance, low-evidence corner goes first.

**Q2: Your test fails. Now what?** A: Check whether the test was valid (right segment, real behaviour), then decide: pivot the assumption (different segment, pricing, delivery model), run a stronger test, or kill. A clean kill is a success of the process.

**Q3: How do you set a pass threshold?** A: From unit economics and the decision at stake: work backwards from the conversion or default rate the model needs, then set the bar before seeing data.

**Q4: Fake-door tests — ethical concerns?** A: Be honest quickly: tell users the feature is coming, offer a waitlist, never take payment for vaporware. In finance, never fake a regulated capability.

**Q5: When is testing not worth it?** A: When the build is cheaper than the test, the decision is reversible, or evidence already exists from a comparable launch. Test uncertainty, not certainty.

## Cheat sheet

- Idea = bundle of assumptions: desirability, usability, feasibility, viability, regulatory.
- Risk ≈ importance × uncertainty; test the top-right quadrant first.
- Pre-register metric, threshold and decision; skin in the game beats opinions.
- A cheap, clean kill is the system working.
