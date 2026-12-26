---
title: concierge/Wizard-of-Oz tests
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 15
---
# concierge/Wizard-of-Oz tests

> A1. Product fundamentals and discovery [P0/L2]

## Definition

A **concierge test** delivers the product's value manually and transparently: the customer knows a human is helping, and the team performs the service by hand to learn what the product must do. A **Wizard-of-Oz test** hides the human: the customer believes they are using an automated system, while people behind the curtain simulate its behaviour — named for the man behind the curtain in *The Wizard of Oz*. Both are assumption tests that trade scalability for learning speed, validating desirability and operational reality before automation is built.

Classic examples: Food on the Table's founders manually creating meal plans for early customers (concierge, from *The Lean Startup*); early voice-interface and chatbot tests where humans typed the "AI" responses (Wizard of Oz). In AI products today, Wizard-of-Oz is how teams test whether users value an assistant's answers before training or integrating a model.

## Intuition

Before building a vending machine, stand next to the spot where it would go and hand people drinks in exchange for money. You learn whether anyone is thirsty, what they choose, what they pay, and what goes wrong — this week, with a cooler box. The concierge version says "I'm testing a drinks service"; the Wizard version puts a cardboard machine front around you. Either way, thirst is measured with real behaviour, not a survey about thirst.

## How it works / Formal theory

Design the test around the riskiest assumption, usually desirability or willingness to pay, sometimes operational feasibility. Steps: define segment and value promise; recruit a small cohort (often 10–50 for concierge, enough for patterns, small enough to serve manually); deliver with humans, spreadsheets and existing tools; charge real money if payment is the assumption; instrument everything — requests, edge cases, time per task, failure modes, repeat rate; run a fixed period (2–6 weeks typical); decide against pre-set thresholds.

```text
Manual cost per user  ->  reveals automation priorities and unit economics
Repeat rate / payment ->  desirability evidence with skin in the game
Edge-case log         ->  the real requirements document
Break-even check: price users paid vs projected automated cost to serve
```

Wizard-of-Oz adds an ethics and validity layer: participants should be debriefed, no real harm or financial commitment should rest on the deception, and in regulated finance you must never simulate a licensed capability (advice, credit approval, insurance cover) as if it were real. Concierge tests, being transparent, suit trust-heavy contexts; Wizard tests suit interface and AI-behaviour questions where knowing a human is present would change behaviour.

Watch the Hawthorne effect: concierge users may stay for the lovely human service, not the product concept. Test whether they remain when service becomes self-serve, and track which manual touches users actually valued.

## Diagram

```text
        [User sees real offer]
            |
            v
        [Human runs backstage]
            |
            v
        [Measure demand + willingness]
            |
            v
        [Log manual cost per case]
            |
            v
        [Automate what repeats]
```

## Worked example

Hypothetical: a team wants to offer AI-assisted expense categorisation for small firms. Wizard-of-Oz test: 30 firms upload receipts through a simple web form believing an AI categorises them; two analysts categorise manually within 2 hours, mimicking plausible AI errors by flagging low-confidence items for review. Over 4 weeks, firms upload 1,140 receipts; 87% of categorisations accepted without edit; 24 of 30 firms upload again in week 4; 19 agree to pay ₹999/month when offered continuation (all hypothetical). The edge-case log shows handwritten bills and fuel receipts cause most corrections — exactly where model investment should go. Manual cost was ₹210 per firm per month at pilot scale, comfortably under price, suggesting viable automation economics. Decision: build, starting with the two problem categories.

## Comparisons & trade-offs

| Dimension | Concierge | Wizard of Oz |
|---|---|---|
| User knows human involved? | Yes | No (debrief after) |
| Best for | Service value, willingness to pay, operations | Interface/AI behaviour, automation demand |
| Trust contexts | Suitable, transparency helps | Risky; avoid regulated promises |
| Bias risk | Politeness, human-service attachment | Deception ethics, unrealistic perfection |
| Cost driver | Staff time per user | Staff time + simulation tooling |
| Typical cohort | 10–50 | 20–200 depending on channel |

Both trade scale for truth: results generalise to the segment tested, not the whole market, and manual quality may exceed what automation first achieves.

## Failure modes & traps

- Concierge forever: manual service that never automates becomes an unscalable agency with product-team salaries.
- Testing with friends or free users: no skin in the game, inflated repeat rates.
- Wizard too perfect: humans outperform any feasible model, validating demand for a product you cannot build. Simulate realistic latency and error rates.
- No edge-case log: the richest output — what actually breaks — evaporates.
- Deception without debrief, or simulating regulated financial outcomes; reputational and legal risk.
- Scaling the pilot cohort beyond manual capacity, so service quality collapses and you measure your staffing, not demand.

## Interview follow-ups

**Q1: Concierge vs Wizard of Oz — how choose?** A: If knowing a human helps would change behaviour or the question is about automation/AI quality, Wizard; if trust, service design or willingness to pay is the question, concierge. In regulated finance, default to transparent concierge.

**Q2: How do you know the test validated demand?** A: Pre-set thresholds on repeat behaviour and payment, not satisfaction scores. People returning weekly and paying real money is the signal.

**Q3: What do you do with manual-cost data?** A: It sets the automation business case: cost per task today, projected automated cost, and which steps to automate first by volume × cost × error rate.

**Q4: Users love the concierge but churn on self-serve. Lesson?** A: The human touch was the value. Either productise the touch (proactive messages, reviews) or reposition as a service with service economics.

**Q5: Ethical limits of Wizard tests?** A: Minimal deception, no financial or safety harm, debrief participants, never fake regulated capabilities or take money under false pretences.

## Cheat sheet

- Concierge = transparent manual delivery; Wizard = hidden human simulating automation.
- Charge real money when payment is the assumption; set thresholds first.
- Log edge cases and manual cost per user — that is the requirements doc.
- Simulate realistic errors/latency; debrief; never fake regulated promises.
