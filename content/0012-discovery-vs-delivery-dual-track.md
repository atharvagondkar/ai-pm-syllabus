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

## Cheat sheet

- One team, two tracks: discover what to build, deliver it reliably, in parallel.
- Discovery output = de-risked problem + evidence, not a thick spec.
- Healthy discovery kills ideas; zero kills means theatre.
- Ratio follows uncertainty: more discovery when segment/problem is new.
