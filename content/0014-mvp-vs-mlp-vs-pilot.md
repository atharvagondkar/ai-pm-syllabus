---
title: MVP vs MLP vs pilot
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 14
---
# MVP vs MLP vs pilot

> A1. Product fundamentals and discovery [P0/L2]

## Definition

A **minimum viable product (MVP)**, in Eric Ries's sense, is the smallest version of a product that lets a team collect the maximum validated learning about customers with the least effort. "Viable" is the operative word: it must actually deliver the core value to real users, not be a broken subset. A **minimum lovable product (MLP)** raises the bar: the smallest version users will love enough to adopt, retain and recommend — recognising that in crowded markets, merely viable loses to incumbents. A **pilot** is a time-boxed, limited deployment to a defined set of customers (often B2B) with agreed success criteria, support arrangements and an exit or scale decision at the end.

These answer different questions: MVP asks "is the core hypothesis true?", MLP asks "is it good enough to win love in this market?", pilot asks "does it work in this customer's real environment, at acceptable risk?"

## Intuition

An MVP restaurant is a food truck with one excellent dish: real customers, real money, fast learning about demand. An MLP adds the things that make people queue and post photos — still a truck, but the dish, packaging and service delight. A pilot is catering one office's lunch for a month under contract, with agreed metrics, before signing a lease. Confusing them means either opening a full restaurant to test a recipe, or running a "pilot" with no criteria that quietly becomes permanent.

## How it works / Formal theory

Scope an MVP by the riskiest assumption and the core job: one segment, one end-to-end journey that delivers the promised outcome, instrumentation from day one, and manual backstage allowed. Cut breadth (fewer segments, fewer edge cases, fewer integrations), never cut the core value or trust essentials — in fintech, security, accuracy and reversibility are part of viable.

```text
MVP scope = core job end-to-end for one segment
          + measurement + trust/compliance essentials
          - breadth, polish beyond comprehension, scale features
Learning per rupee = validated assumptions retired / cost and time spent
```

MLP adds an emotional/quality threshold: where competitors set a high bar (consumer apps), users judge against the best experience they know, so the minimum must include the delight drivers discovery identified — speed, clarity, one signature moment. Pilots add commercial and operational structure: named customer(s), duration (often 4–12 weeks in B2B), success metrics agreed upfront, data and exit terms, support model, and a decision meeting scheduled before the pilot starts. Paid pilots signal stronger intent than free ones.

Sequencing is common: concierge test → MVP with a narrow cohort → pilot with design partners → MLP-quality general launch.

## Diagram

```text
        [Core job end-to-end?]
            |
            v
        [MVP: learn viability]
            |
            v
        [MLP: learn delight]
            |
            v
        < Pilot: learn operations >
            |
            v
        [Scale only on evidence]
```

## Worked example

Hypothetical: a team building GST reconciliation for accountants. MVP: upload two CSVs (books vs portal), get a mismatch report; no integrations, no multi-client management; 40 accountants recruited; success = 60% run a second reconciliation within a month. Result: 68% repeat, but interviews show the report's unexplained mismatches erode trust. MLP iteration: every mismatch carries a reason category and suggested fix, one-click client-ready summary; repeat rate rises to 79% and referrals appear (hypothetical). Pilot: three mid-size CA firms, 8 weeks, success criteria — reconciliation time per client down 40%, zero data incidents, at least two firms convert to paid annual plans. Two convert; the third reveals a multi-branch requirement that shapes the enterprise tier. Each stage answered a different question with escalating commitment.

## Comparisons & trade-offs

| Dimension | MVP | MLP | Pilot |
|---|---|---|---|
| Core question | Is the hypothesis true? | Will users love/choose it? | Does it work here, safely? |
| Audience | Narrow early segment | Target market at launch quality | Named customer(s), contracted |
| Quality bar | Core value works, trust intact | Delight drivers present | Operational + compliance readiness |
| Duration | Until learning goal met | Launch milestone | Fixed term, decision date |
| Success metric | Behaviour proving value (repeat use, pay) | Retention, referral, rating | Agreed criteria, conversion |
| Main risk | Too thin to judge fairly | Over-polishing before validation | Pilot purgatory, customisation creep |

Trade-off: thinner MVPs learn faster but risk false negatives if quality or trust falls below the threshold where users engage at all.

## Failure modes & traps

- MVP as excuse for shoddy: broken core flow, no support, then concluding "no demand" from a product nobody could use.
- Feature-stuffed "MVP" that takes nine months; if everything is minimum, nothing is.
- MLP as gold-plating: delight features before the core job is validated.
- Free, criteria-less pilots that drift for quarters, consume support, and never convert; insist on term, metrics and decision date.
- Pilot customisation: building one client's bespoke workflow and calling it product validation.
- No instrumentation: launching an MVP without the metrics that would prove or kill the hypothesis.

## Interview follow-ups

**Q1: How do you scope an MVP?** A: One segment, one core job end-to-end, riskiest assumption front and centre, trust essentials intact, breadth cut ruthlessly, instrumentation and a kill/persevere threshold agreed upfront.

**Q2: When is MLP the right bar instead?** A: When users compare against polished incumbents and switching costs are low — consumer and prosumer products. Viable-but-unlovable gets tried once and abandoned.

**Q3: A pilot customer demands custom features. Response?** A: Check against pilot success criteria and generalisability. Configuration yes, bespoke code rarely; if paid and strategic, contract it explicitly as services, not product.

**Q4: MVP metrics are mediocre. Kill or iterate?** A: Segment the data first — a retained core segment may hide inside a weak average. Then check whether the core job failed or onboarding/trust blocked users from reaching it.

**Q5: Paid vs free pilot?** A: Paid, even nominally, tests willingness to pay and secures customer effort. Free pilots attract tourists and weak feedback.

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="MVP vs MLP vs pilot diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">MVP</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">learn</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">MLP</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">love</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Pilot</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">prove ops</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Scale</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">decision</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Kill</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">option</text>
</svg>

*Figure: MVP vs MLP vs pilot — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

These three terms answer different questions. A **minimum viable product** (Ries) is the smallest thing that lets you learn whether the core hypothesis holds with real users — viable meaning it completes the core job end-to-end, minimum meaning everything else is cut. A **minimum lovable product** raises the bar: in crowded markets, a merely functional product earns no attention or word of mouth, so the slice must be delightful on the dimension users care about. A **pilot** is a bounded real-world deployment — limited customers, geography or volume, with success criteria, support wrap and exit terms — used when operational, regulatory or partner risk must be proven, common in B2B fintech.

Confusing them causes real damage. Calling a pilot an MVP hides contractual commitments and support obligations. Calling a feature-stripped product lovable sets false expectations. Shipping an MVP into a trust-critical finance flow without the lovable/trust elements can poison the brand permanently — users forgive a clunky photo app, not a clunky money app.

Choose by riskiest uncertainty: demand unknown → MVP; attention/retention in a saturated market → MLP slice; operations/compliance/partner proof → pilot with explicit graduation criteria. In all cases define what is deliberately excluded and what evidence triggers scale, iterate or kill.

## Second worked example (numerical)

Pilot sizing (hypothetical): to detect whether onboarding completion improves from 55% to 65% with 80% power at 5% significance needs roughly $$n \approx \frac{(1.96+0.84)^2\,[p_1(1-p_1)+p_2(1-p_2)]}{(p_2-p_1)^2} \approx 372$$ users per arm. A pilot of 50 friendly merchants cannot statistically prove that lift — it can prove operational readiness and surface qualitative blockers. Matching pilot size to the claim you intend to make prevents both over- and under-powered theatre.

## PM metrics and decisions

**Metrics and decisions:** MVP — hypothesis verdict speed; MLP — retention and referral in the slice; pilot — graduation criteria hit rate, incident/support load, partner sign-off. Decision: name which of the three you are running, its exclusions and its kill/scale thresholds before building.

## Practice questions with solutions

**P1. Stakeholder calls a 6-month build with 40 features an MVP. Response?**

Solution: Ask what hypothesis it tests and what could be cut while keeping the core job completable; propose a learning slice plus a pilot plan for operational proof.

**P2. When is MLP the right bar in fintech?**

Solution: Where trust and word of mouth decide adoption — consumer payments, savings — the first slice must feel safe and delightful, not merely functional.

**P3. Pilot succeeded with hand-holding. Scale?**

Solution: Only if support load per customer at pilot intensity is affordable at scale or automation replaces it; otherwise you proved concierge value, not product readiness.

## Advanced nuance and decision checklist

Advanced nuance: MVP scope discipline means cutting breadth, not quality on the core job — a payment MVP that sometimes loses money is not viable at any scope. Define the core job's quality bar (reliability, trust, support) as non-negotiable, and cut segments, channels and adjacent features instead. Pilots need contracts: duration, success criteria, data handling, exit and graduation terms, so a successful pilot converts rather than renegotiates from zero. Checklist: which of MVP/MLP/pilot and why, hypothesis or graduation criteria, explicit exclusions, quality bar on the core job, instrumentation, kill/scale thresholds and dates. Naming the vehicle correctly aligns stakeholder expectations before money is spent.

## Worked decision scenario

Scenario: entering a new geography with payments. MVP tests whether merchants transact at all with a minimal flow; pilot with 200 merchants proves settlement, support and compliance operations; MLP bar applies to trust moments (confirmation, receipts) from day one because money products do not get second chances. Sequencing the three vehicles explicitly prevents both over-building and trust-destroying minimalism.

## Cheat sheet

- MVP = smallest thing that delivers core value and maximises validated learning.
- MLP = smallest thing users will love against incumbent alternatives.
- Pilot = contracted, time-boxed, criteria-led deployment with a decision date.
- Cut breadth, never core value, trust or measurement.

## Sources

- [Eric Ries — The Lean Startup principles](https://theleanstartup.com/principles)
- [SVPG — MVP and discovery](https://www.svpg.com/)
- [Product Talk — assumption tests vs MVPs](https://www.producttalk.org/)
