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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="assumption mapping and riskiest-assumption tests diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">List</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">assumptions</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Map</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">importance×evidence</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Riskiest</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">first</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Cheapest</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">test</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Update</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">beliefs</text>
</svg>

*Figure: assumption mapping and riskiest-assumption tests — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Every product idea is a bundle of assumptions: customers have this problem, will change behaviour, can use this interface, we can build it with available data, regulators will allow it, unit economics close. Assumption mapping (popularised by David Bland) plots each assumption by importance (if wrong, does the idea die?) against evidence strength (how do we know?). The dangerous quadrant — important and unproven — defines your testing backlog. The riskiest assumption test (RAT) is the cheapest experiment that could falsify that assumption, run before building the product around it.

The discipline is in decomposition. 'Merchants want instant settlement' decomposes into: cash-flow pain is acute at current settlement times; they will pay a fee for speed; our treasury can fund intraday liquidity; fraud risk at instant payout is manageable; the bank partner's rails support it. Each has a different test: interviews plus data on borrowing behaviour, a pricing landing page or concierge offer, treasury modelling, fraud-team review, partner API spike. Testing the bundle as one MVP wastes months learning what a week of targeted tests reveals.

Evidence standards should match stakes: a landing-page click test may suffice for a feature, not for a lending product. State in advance what result kills, pivots or proceeds — pre-registered thresholds prevent rationalising weak results. For AI features, riskiest assumptions are often data quality and eval pass rates, testable offline on historical samples before any user sees a model.

## Second worked example (numerical)

Hypothetical RAT economics: building instant settlement fully costs 4 engineer-months (~₹40 lakh loaded). Riskiest assumption: merchants will pay 0.8% for T+0. Test: concierge offer to 60 merchants, manually settling same-day for two weeks, ops cost ~₹1.5 lakh. If 25 of 60 (42%) opt in and repeat, willingness is evidenced; if 4 opt in, you saved ~₹38 lakh and a quarter. Expected value of the test $$= P(\text{assumption false}) \times \text{build cost avoided} - \text{test cost}$$; at even 30% false probability, 0.3 × 40 − 1.5 = ₹10.5 lakh positive. Cheap falsification is almost always underpriced.

## PM metrics and decisions

**Metrics and decisions:** assumptions mapped per initiative, tests run in the dangerous quadrant, kill/pivot rate from tests, cost per validated assumption, time from idea to first falsifiable test. Decision: no build commitment while a kill-the-idea assumption remains untested when a cheaper test exists.

## Practice questions with solutions

**P1. Team wants to build the full product to test demand. Response?**

Solution: Decompose assumptions, identify the riskiest, and design the cheapest falsifying test — concierge, landing page, fake door with honest follow-up, or offline data test — with pre-set thresholds.

**P2. How do you set a pass/fail threshold for a RAT?**

Solution: From economics: the adoption or willingness-to-pay level at which the business case closes, stated before running the test.

**P3. What is the riskiest assumption in most AI copilot pitches?**

Solution: That model quality on real, messy customer data clears the trust threshold at acceptable cost — testable offline with a golden set before building UX.

## Advanced nuance and decision checklist

Advanced nuance: assumption tests have false-positive risk — landing pages attract curiosity clicks, concierge users enjoy free human help, pilot customers behave for the relationship. Design tests that require commitment: payment, data sharing, workflow change, time investment. Sequence tests by risk retired per rupee, and update the map visibly so stakeholders see beliefs change. Also map organisational assumptions (sales can sell it, support can staff it, compliance will approve) alongside customer ones; internal assumptions kill as many products as market ones. Checklist: assumptions decomposed, importance/evidence plotted, riskiest identified, cheapest falsifying test designed, thresholds pre-set, result recorded with decision. Repeat until remaining risk is acceptable for the investment size.

## Cheat sheet

- Idea = bundle of assumptions: desirability, usability, feasibility, viability, regulatory.
- Risk ≈ importance × uncertainty; test the top-right quadrant first.
- Pre-register metric, threshold and decision; skin in the game beats opinions.
- A cheap, clean kill is the system working.

## Sources

- [David Bland — assumption mapping and Testing Business Ideas (Strategyzer)](https://www.strategyzer.com/)
- [Product Talk — assumption testing in discovery](https://www.producttalk.org/)
- [SVPG — de-risking value, usability, feasibility, viability](https://www.svpg.com/)
