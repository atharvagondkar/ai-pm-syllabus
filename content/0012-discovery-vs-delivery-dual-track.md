---
title: discovery vs delivery (dual track)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 12
---
# discovery vs delivery (dual track)

> A1. Product fundamentals and discovery [P0/L2]

## Definition

Discovery is the work of figuring out what to build: understanding customers, framing problems, generating solutions and testing assumptions about value, usability, feasibility and viability. Delivery is the work of building it reliably: engineering, QA, release, operations and support. Dual-track development (popularised by Jeff Patton and Marty Cagan) runs both tracks in parallel within the same team: while engineers deliver validated solutions, the triad discovers the next problems, so the delivery pipeline is fed by evidence rather than guesses. It is one team with two kinds of work, not two separate teams handing documents over a wall.

The tracks have different clocks: discovery moves in days and experiments; delivery moves in sprints and releases. Confusing their standards — demanding discovery certainty like a release date, or treating delivery as exploratory — breaks both.

## Intuition

A film studio shoots this season's episodes (delivery) while writers develop next season's scripts (discovery). If writing stops, cameras idle or shoot filler; if shooting stops for endless script polishing, nothing airs. The tracks feed each other: audience response to aired episodes rewrites future scripts, just as shipped product data reshapes discovery.

## How it works / Formal theory

Operating rhythm: the triad (PM, designer, tech lead) spends a protected share of time on discovery — continuous interviews, prototype tests, data analysis — while the full team delivers the current validated slice. Discovery output is not a spec but a de-risked problem with evidence: target segment, opportunity, tested solution concept, success metric and known constraints. Items enter delivery when the four risks are reduced to an acceptable level, not eliminated.

```text
Discovery backlog: opportunities + assumption tests (days, kill rate high)
        |  validated enough (value/usability/feasibility/viability)
Delivery backlog:  sliced stories, acceptance criteria (sprints, predictability)
Feedback: shipped metrics + support signals -> back into discovery
```

Healthy ratios vary by product stage: early-stage products may run 50%+ discovery; mature products with clear demand may run 15–25%. Kill rate is a health signal: if nothing dies in discovery, you are not testing, you are decorating decisions already made. Lead time from idea to validated learning is the discovery metric; deployment frequency, change-failure rate and lead time for changes (DORA) measure delivery.

Dual track is not "design phase then build phase" (waterfall in agile clothing), nor a separate research team throwing insights over the wall. Engineers participate in discovery for feasibility; PMs stay present in delivery for trade-offs.

## Diagram

```text
        [Discovery track: problems]
            |
            v
        [Validated opportunities]
            |
            v
        [Delivery track: build/ship]
            |
            v
        [Usage + outcome data]
            |
            v
        [New discovery questions]
            ^
            +---- repeat (with updated evidence/state)
```

## Worked example

Hypothetical: a merchant-onboarding team delivers KYC document upload improvements in the current sprint (validated last month: prototype tests lifted completion in testing from 61% to 84%). Simultaneously the triad discovers the next problem: why activated merchants do not transact in week one. Interviews with 9 merchants reveal settlement-timing anxiety; a concierge test with proactive settlement messages lifts first-week transactions in the pilot cohort. That validated solution enters delivery two sprints later, while discovery moves to pricing comprehension. At no point did engineers wait for specs, nor did the team build the unvalidated "merchant education academy" an executive had proposed — discovery evidence showed timing anxiety, not knowledge, was the blocker. (Numbers hypothetical.)

## Comparisons & trade-offs

| Dimension | Discovery | Delivery |
|---|---|---|
| Question | Should we build this, for whom? | Can we build it well, safely, on time? |
| Unit of work | Opportunity, assumption test | Story, release |
| Success metric | Validated learning, kill rate, evidence strength | Shipped outcome, reliability, lead time |
| Timebox | Days per test | Sprints, release trains |
| Failure cost | Cheap by design | Expensive: code, migration, support |
| Key roles | Triad + customers | Whole team + ops/support |

Trade-off: discovery capacity taken from delivery slows short-term output; skipping discovery makes delivery efficiently produce waste. The balance is a leadership decision reviewed quarterly against outcome movement.

## Failure modes & traps

- Discovery theatre: research decks that never change the roadmap; every "test" confirms the planned feature.
- Delivery-only team: backlog of stakeholder requests, no customer contact, feature factory with stand-ups.
- Two-team split: a separate discovery/research team whose insights delivery ignores; keep one team, two tracks.
- Big upfront discovery: three months of research before any build, by which time the market and team energy moved.
- Engineers excluded from discovery, so feasibility surprises arrive at estimation; PM absent from delivery, so scope trade-offs get made without customer context.
- Measuring discovery by artefacts (personas, maps) instead of decisions changed and ideas killed.

## Interview follow-ups

**Q1: How much time should go to discovery?** A: Depends on uncertainty: new product or segment, up to half the triad's time; mature optimisation, 15–25%. I judge by whether delivery is ever blocked waiting for validated work or building unvalidated work.

**Q2: How do you know an item is ready for delivery?** A: Segment and problem evidenced, solution tested for value and usability, feasibility spiked, viability and compliance checked, success metric and instrumentation defined. Residual risk is named, not hidden.

**Q3: Leadership wants dates for undiscovered work. Response?** A: Offer discovery timeboxes with decision dates and confidence ranges, commit firmly only to validated slices, and show the cost of committing early with a past example.

**Q4: What metrics show discovery is working?** A: Ideas killed before build, cycle time from hypothesis to evidence, percentage of shipped work that moves its target metric, and interview cadence actually happening.

**Q5: Dual track vs Scrum?** A: Scrum organises delivery; dual track adds the parallel discovery discipline Scrum itself does not prescribe. They compose: discovery feeds a backlog that is genuinely ordered by evidence.

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="discovery vs delivery (dual track) diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Discovery</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">learn</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Validated</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">backlog</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Delivery</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">build</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Release</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">measure</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Feedback</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">loop</text>
</svg>

*Figure: discovery vs delivery (dual track) — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Dual-track agile separates two kinds of work that need different cadences: discovery (figuring out what to build, through interviews, prototypes and tests) and delivery (building it reliably, through engineering sprints). The tracks run in parallel with the same team — discovery stays a few weeks ahead, feeding validated problems and tested solution directions into delivery, while delivery learnings (feasibility, performance, edge cases) flow back. It is not two teams, not a phase gate, and not permission to do discovery forever: the output of discovery is evidence strong enough to commit engineering time, and many ideas should die there cheaply.

The pathology it fixes is the delivery treadmill: sprints always full, velocity tracked, but items enter the backlog as unexamined stakeholder requests, so the team efficiently builds the wrong things. The opposite pathology — discovery theatre, endless research, nothing shipped — is fixed by timeboxing discovery to the decision it informs and keeping a validated backlog buffer of a few weeks, not quarters.

In regulated fintech, delivery includes compliance review, audit evidence and partner certification; discovery must therefore surface regulatory constraints early, or validated concepts die at the gate. For AI features, discovery includes offline evals and shadow testing; delivery includes monitoring, drift detection and human-review operations — the track boundary is where user exposure begins.

## Second worked example (numerical)

Capacity arithmetic (hypothetical): a team of 5 engineers + PM + designer. If discovery consumes ~20% of trio time and kills 40% of ideas before build, and each killed idea would have cost 3 engineer-weeks, then per quarter (13 weeks) with 6 ideas evaluated: killed 2.4 ideas save ~7.2 engineer-weeks against discovery cost of roughly $$0.2 \times 3 \text{ people} \times 13 \approx 7.8 \text{ person-weeks}$$ — roughly break-even on time alone, strongly positive once opportunity cost of building wrong things (maintenance, support, roadmap delay) is counted. Discovery is insurance with a measurable premium.

## PM metrics and decisions

**Metrics and decisions:** discovery kill rate, validated backlog depth (weeks), lead time from idea to evidence, delivery predictability, post-launch outcome hit rate. Decision: if post-launch hit rate is low, invest in discovery; if validated backlog starves delivery, timebox discovery harder.

## Practice questions with solutions

**P1. Leadership: discovery slows us down. Rebuttal?**

Solution: Show the cost of building unvalidated work: rework, low adoption, maintenance. Propose measuring outcome hit rate with and without discovery on comparable initiatives.

**P2. How far ahead should discovery run?**

Solution: A few weeks — enough buffer that delivery never starves, not so far that evidence stales or becomes a phase gate.

**P3. Who does discovery — PM alone?**

Solution: The trio: PM, designer and tech lead together, so value, usability and feasibility evidence arrive jointly and ownership is shared.

## Advanced nuance and decision checklist

Advanced nuance: dual-track needs explicit handoff criteria — what evidence makes an item delivery-ready (problem validated, solution tested for usability, feasibility spiked, compliance path known, metrics instrumented). Without criteria, discovery either gold-plates or throws half-baked items over the wall. Capacity split flexes by stage: new products skew discovery, mature products skew delivery with continuous discovery at lower intensity. Protect discovery time in planning or delivery urgency will consume it every sprint. Checklist: validated backlog buffer of a few weeks, discovery kill rate tracked, handoff criteria agreed, trio staffing both tracks, post-launch outcome review feeding discovery. The tracks are one team's two modes, never two castes.

## Worked decision scenario

Scenario: delivery sprints are full but post-launch adoption is 20% of forecast. Diagnosis: items enter sprints as stakeholder requests without discovery. Intervention: trio spends 20% capacity on continuous discovery, validated-ready criteria gate sprint entry, and one discovery kill is celebrated publicly. Within two quarters, forecast accuracy and adoption rise while velocity stays flat — the team builds less of the wrong thing. Track outcome hit rate, not output volume, to prove the change.

## Cheat sheet

- One team, two tracks: discover what to build, deliver it reliably, in parallel.
- Discovery output = de-risked problem + evidence, not a thick spec.
- Healthy discovery kills ideas; zero kills means theatre.
- Ratio follows uncertainty: more discovery when segment/problem is new.

## Sources

- [SVPG — dual-track agile and discovery/delivery](https://www.svpg.com/)
- [Product Talk — continuous discovery cadence](https://www.producttalk.org/)
- [Agile Alliance — dual-track resources](https://www.agilealliance.org/)
