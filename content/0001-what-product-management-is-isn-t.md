---
title: What product management is/isn’t
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 1
---
# What product management is/isn’t

> A1. Product fundamentals and discovery [P0/L2]

## Definition

Product management is the discipline of deciding which customer problem to solve, for whom, in what order, and how success will be recognised — then working with engineering, design, data, sales, legal and operations so that a valuable, usable, feasible and viable product reaches the market and keeps improving. Marty Cagan's four risks summarise the job: value (will customers choose it?), usability (can they figure it out?), feasibility (can we build it in reasonable time?) and business viability (does it work for sales, pricing, legal, support and the P&L?). A product manager is accountable for outcomes — adoption, retention, revenue, cost-to-serve, risk — not for shipping a list of features.

It is not project management (tracking dates and dependencies), not product ownership in the narrow Scrum sense (maintaining a backlog), not UX design, not engineering management, and not being "CEO of the product" in the sense of having line authority. Ben Horowitz's older "good PM / bad PM" memo and Cagan's later correction both make the same point: influence without authority, exercised through evidence and clear trade-offs.

## Intuition

Think of a restaurant. The chef (engineering) decides how to cook, the interior designer (design) decides how the room feels, the owner (executives) sets budget and cuisine. The PM decides the menu: which dishes, for which diners, at what price, and drops dishes nobody orders even if the kitchen loves them. If covers rise but food cost destroys margin, the menu is wrong. If reviews praise the food but nobody can book a table, the product is still wrong. The PM owns the whole loop from diner need to till receipt.

## How it works / Formal theory

A useful decomposition is the product triad plus viability: PM, designer and tech lead jointly discover and deliver, while the PM carries the business lens. Day to day the work cycles through five activities: (1) understanding customers and market (interviews, data, win/loss), (2) defining strategy and outcomes (segment, positioning, North Star metric), (3) discovery (testing value/usability/feasibility/viability assumptions before building), (4) delivery support (specs, acceptance criteria, trade-offs when estimates slip), and (5) launch and iteration (pricing, enablement, measuring, killing or scaling).

```text
Outcome = f(segment chosen, problem severity, solution quality,
            distribution, pricing, retention) - cost to build/serve
PM leverage = quality of decisions x speed of learning x alignment
```

Authority is deliberately weak: typically 0 direct reports, but decision rights over roadmap priorities, scope cuts and launch readiness. Seniority scales with scope and ambiguity: an Associate PM owns a feature area with a defined metric; a Group PM owns a portfolio and other PMs; a VP Product owns strategy and organisation design. Interviewers test whether you talk about customers and numbers before solutions, and whether you can say no with reasoning a sales leader can repeat.

## Diagram

```text
        [Customer problem]
            |
            v
        [Segment + outcome metric]
            |
            v
        [Discovery: 4 risks]
            |
            v
        [Delivery with triad]
            |
            v
        [Adoption / retention / P&L]
```

## Worked example

Hypothetical: a payments app has 2,000,000 monthly users, 38% make a second payment within 30 days, and support costs ₹41 per active user per month (all hypothetical). A stakeholder asks for a rewards-points feature. A feature-order-taker estimates points, badges and expiry rules. A PM asks which segment churns: data show first-time bill-payers aged 25–34 retain at 22%, while repeat P2P users retain at 61%. Interviews reveal bill-payers fear failed payments and unclear refunds. The PM instead prioritises payment-status transparency and instant refund tracking, sets a target of lifting that cohort's 30-day repeat rate from 22% to 27% (about 40,000 extra retained users on 800,000 first-time bill-payers, hypothetical), and parks rewards. Same team, different decision, measurable outcome.

## Comparisons & trade-offs

| Role | Owns | Success looks like | Not responsible for |
|---|---|---|---|
| Product manager | Problem, segment, priorities, outcome metric | Retention/revenue/risk movement | Writing code, pixel design |
| Project manager | Schedule, dependencies, status | On-time delivery | Whether it should exist |
| Product owner (Scrum) | Backlog ordering for one team | Sprint goals met | Market strategy (often) |
| Designer | Usability, interaction, visual system | Task success, comprehension | Pricing, viability |
| Engineering manager | People, architecture, delivery capacity | Reliable, maintainable systems | Roadmap priorities |

## Failure modes & traps

- Feature factory: measuring output (features shipped) instead of outcomes; roadmaps become request queues from the loudest stakeholder.
- Mini-CEO arrogance: dictating design and architecture, which destroys triad trust and hides feasibility risk until late.
- Order-taking: accepting every sales escalation; in B2B this produces a product that is a pile of one-off commitments no second customer wants.
- Analysis without decision: endless research decks, no kill/ship call, so the team optimises for meetings.
- Owning only launch day: no instrumentation, no post-launch review, so nobody learns whether the bet paid off.

## Interview follow-ups

**Q1: How do you decide what to build next?** A: Start from strategy and a target segment, identify the metric that is constrained (acquisition, activation, retention, revenue), gather evidence on the biggest customer problem in that funnel stage, generate options, score by expected impact and confidence against effort and risk, and state what I am deliberately not doing.

**Q2: Engineering says your top item takes 6 months. What now?** A: Ask what drives the estimate, slice the problem to the smallest version that tests value, explore build/buy/partner, and re-rank honestly — a 6-month bet needs proportionally larger expected payoff than a 2-week one.

**Q3: Sales demands a feature for one large client. Response?** A: Quantify: contract value, probability of close, generalisability to the segment, maintenance cost. Sometimes the right answer is yes with a paid pilot and contractual limits; often it is a configurable workaround, not core product.

**Q4: How do you know you are succeeding as a PM?** A: Outcome metrics for my area move, discovery kills weak ideas early and cheaply, stakeholders can explain the strategy without me, and the team ships predictably without heroics.

**Q5: What is the difference between output and outcome?** A: Output is what we shipped; outcome is the change in customer behaviour or business result. Shipping a checkout redesign is output; lifting completion from 54% to 61% is outcome.

## Cheat sheet

- Four risks: value, usability, feasibility, viability (Cagan).
- PM owns problem, segment, priority, outcome; influence without line authority.
- Outcome > output; kill weak ideas in discovery, not after launch.
- Always state: for whom, what problem, what metric, what trade-off, what not now.
