---
title: pivots and persevere decisions
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 17
---
# pivots and persevere decisions

> A1. Product fundamentals and discovery [P0/L2]

## Definition

A pivot is a structured course correction that keeps one foot rooted in validated learning while changing a fundamental element of strategy: target segment, problem, solution, channel, revenue model, or technology. Eric Ries catalogues pivot types in *The Lean Startup* — zoom-in (one feature becomes the product), zoom-out (product becomes a feature), customer-segment, customer-need, platform, business-architecture, value-capture, engine-of-growth, channel and technology pivots. To persevere is the deliberate decision that evidence supports continuing the current strategy, with optimisation rather than redirection.

The decision is the output of build–measure–learn cycles: are the driver metrics moving toward a viable business fast enough, given remaining runway and opportunity cost?

## Intuition

A pivot is changing tack while sailing: the destination (a viable business serving a real need) stays, the heading changes because the wind — evidence — demands it. Random tacking every week gets you nowhere; refusing to tack sails you onto rocks with great consistency. The skill is reading instruments honestly: speed through water, not how busy the crew feels.

## How it works / Formal theory

Set the decision up before emotions attach: define the hypothesis, the driver metric, the threshold that counts as working, and the review date or cycle count. Track innovation accounting: baseline metric, improvements per iteration, and the gap to viability. If iterations move the metric but too slowly to reach viability before resources end, that is pivot evidence even though "things are improving."

```text
Viability gap = target driver metric - current driver metric
Required improvement per cycle = gap / cycles remaining (runway)
If observed improvement per cycle << required, persevering is slow failure.
```

Decision inputs: cohort retention shape (flattening or decaying to zero), Ellis-style disappointment score by segment, unit economics trend (payback, LTV/CAC), qualitative pull (customers dragging the product to new uses — often the pivot direction), and market movement. Famous pivots followed pull: Slack from a game company's internal chat tool, Instagram from Burbn's photo feature (zoom-in), YouTube from a video-dating concept. In each case a behaviour users already exhibited pointed the way.

Run pivot reviews as a formal meeting: evidence pack, options (persevere with changes, pivot variants, stop), decision owner, and what would need to be true. Pre-mortem the persevere option: "it is 12 months later and we failed — why?"

## Diagram

```text
        [Driver metric vs target]
            |
            v
        [Gap / cycles of runway]
            |
            v
        [Evidence trend improving?]
            |
            v
        < Persevere + optimise >
            |
            v
        [Pivot segment/problem/model]
```

## Worked example

Hypothetical: a B2B tool helps clinics send payment reminders. After 5 cycles, activation is 38%, month-3 retention 21% and falling, Ellis score 17% among clinics. But segmenting reveals dental chains retain at 47% with Ellis 44%, and interviews show their pain is not reminders but reconciling insurer payments. Driver maths: blended retention must reach ~40% at month 3 for payback inside 9 months; observed improvement is +1 point per cycle with 6 cycles of runway — insufficient (hypothetical). Decision: customer-segment plus customer-need pivot to dental chains and insurer reconciliation, keeping the payments infrastructure and reminder feature as a component. Clinics are served by the existing product with no new investment. The pivot is announced with the evidence pack, not as a failure confession.

## Comparisons & trade-offs

| Option | When it fits | Cost/risk |
|---|---|---|
| Persevere | Metrics moving toward viability at required rate; retained core segment exists | Opportunity cost if read is wrong |
| Zoom-in pivot | One feature gets disproportionate love and retention | Narrower market, rebuild around feature |
| Segment pivot | Another segment shows fit the original lacks | New GTM, references, pricing |
| Need pivot | Same customers, different problem is stronger | Roadmap reset, team morale |
| Channel/engine pivot | Product valued, distribution or growth model broken | CAC reset, partnership dependence |
| Stop | No segment/problem shows pull; runway better spent elsewhere | Sunk-cost pain, team redeployment |

Persevering too long burns runway and morale; pivoting too often burns learning — each reset discards compounding knowledge about a segment.

## Failure modes & traps

- Zombie persevere: metrics flat for quarters, strategy defended by anecdotes and sunk cost.
- Pivot as fashion: changing direction because a competitor raised money or a trend appeared, without evidence about your customers.
- Pivot without keeping learning: new segment, new problem, new product simultaneously — that is a restart, not a pivot, and should be judged as one.
- Blended metrics hiding the segment that loves you; always segment before deciding.
- No pre-set thresholds, so every review rationalises one more cycle.
- Demoralising the team by framing pivots as failure; frame as evidence doing its job, and credit the learning.

## Interview follow-ups

**Q1: How do you decide pivot vs persevere?** A: Pre-set driver metric, viability threshold and review point; compare observed improvement rate against required rate given runway; segment retention and disappointment scores; look for customer pull indicating direction.

**Q2: Tell me about a pivot you would defend.** A: Present evidence before and after, what learning was retained, what was abandoned, and the metric that justified the change. (Use your real example; structure beats drama.)

**Q3: Metrics improving slowly. Persevere?** A: Only if the improvement rate reaches viability within runway with margin. Slow improvement toward an unreachable target is still failure, just later.

**Q4: How do you bring stakeholders along?** A: Evidence pack shared early, options with costs, a clear recommendation, and the decision criteria agreed before results arrived. No surprise pivots.

**Q5: When do you kill a product outright?** A: No segment shows retention or willingness to pay after honest cycles, unit economics cannot close, or the opportunity cost clearly beats the expected value. Kill cleanly and redeploy people fast.

## Cheat sheet

- Pivot = change strategy element, keep validated learning; types include zoom-in, segment, need, channel, engine.
- Decide with driver metric vs viability threshold and required improvement rate.
- Segment retention/Ellis before deciding; follow customer pull.
- Pre-set review points; zombie persevere and fashion pivots both kill.
