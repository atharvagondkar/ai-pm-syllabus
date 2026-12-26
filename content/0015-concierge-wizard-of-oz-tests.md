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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="concierge/Wizard-of-Oz tests diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Offer</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">real promise</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Manual</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">delivery</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Observe</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">behaviour</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Measure</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">willingness</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Automate</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">what repeats</text>
</svg>

*Figure: concierge/Wizard-of-Oz tests — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Concierge and Wizard-of-Oz tests deliver the promised outcome manually before automating it. In a **concierge test**, users know a human is helping (a relationship manager manually reconciles their accounts over WhatsApp and spreadsheets) — you learn the workflow, language and value deeply. In a **Wizard-of-Oz test**, users believe the system is automated while humans operate behind the curtain (an 'AI assistant' whose replies are drafted by analysts) — you learn whether the automated experience, if it worked, would be used and trusted. Both test demand and workflow before engineering; neither tests scalability, model quality or unit economics at volume.

Ethics and regulation bound the technique: deceiving users about automation in financial advice, credit decisions or money movement can breach consumer-protection and disclosure duties. Keep the human role honest where decisions affect money or rights, obtain consent where required, and never fake regulatory approvals or fund safety. The test is of demand, not of your willingness to mislead.

Design the manual operation as research instrumentation: log every request type, time per task, error and escalation. That log becomes the automation spec and the eval set. Exit criteria: repeat usage without prompting, willingness to pay, and a task distribution concentrated enough that automating the top intents covers most volume.

## Second worked example (numerical)

Hypothetical concierge economics: 40 merchants, analyst spends 25 minutes/day each on reconciliation help = 16.7 hours/day ≈ 2.2 FTE, costing ~₹1.8 lakh/month. Merchants pay ₹2,999/month; 28 of 40 convert = ₹84,000/month — manual delivery loses money, as expected. The test's value is the intent log: if 70% of tasks are three repeatable match types, automation targeting those cuts analyst time to ~5 hours/day, and unit economics flip. $$\text{Automation case} = \text{task concentration} \times \text{volume} \times \text{time saved}$$ — concierge tests measure the first term honestly.

## PM metrics and decisions

**Metrics and decisions:** repeat usage unprompted, conversion to paid, task-type concentration, minutes per task, error/escalation rate, user trust feedback. Decision: automate only when demand repeats and tasks concentrate; if every request is bespoke, you have a services business — price it as one or stop.

## Practice questions with solutions

**P1. Wizard-of-Oz for an AI credit advisor — acceptable?**

Solution: Only with strict guardrails: no real credit decisions or personalised advice presented as automated without disclosure; test demand with clearly bounded, consented simulations and compliance review.

**P2. Concierge users love it but won't pay. Verdict?**

Solution: Value without willingness to pay at your price — test pricing, segment and bundling before automating; love is not a business model.

**P3. What artefact should a concierge test produce besides validation?**

Solution: A labelled task log that becomes automation requirements and an AI eval set, plus real user language for UX copy.

## Advanced nuance and decision checklist

Advanced nuance: manual delivery creates data and trust obligations — humans see customer data, so access controls, training and audit apply from day one, exactly as for the eventual system. Watch for concierge drift: users fall in love with the human's judgment and flexibility, which automation will not match; set expectations and test the automated experience separately. Price the eventual service during the test, even if discounted, to measure willingness to pay rather than gratitude. Checklist: consent and disclosure appropriate to risk, task logging designed as future spec/eval data, repeat-usage and payment evidence, task concentration analysis, automation decision gate. The manual phase is research with operational discipline.

## Worked decision scenario

Scenario: concierge reconciliation for 30 SMEs over WhatsApp for a month. Task log shows 65% of requests are matching UPI receipts to invoices, 20% are GST summary questions, 15% bespoke. Automation targets the 65% with rules plus AI extraction; GST summaries become a report; bespoke stays a paid service tier. The concierge month produced the product spec, pricing evidence and eval data — three artefacts no workshop generates.

## Cheat sheet

- Concierge = transparent manual delivery; Wizard = hidden human simulating automation.
- Charge real money when payment is the assumption; set thresholds first.
- Log edge cases and manual cost per user — that is the requirements doc.
- Simulate realistic errors/latency; debrief; never fake regulated promises.

## Sources

- [Eric Ries — concierge MVP (Lean Startup)](https://theleanstartup.com/principles)
- [Nielsen Norman Group — Wizard of Oz prototyping](https://www.nngroup.com/)
- [SVPG — discovery prototypes](https://www.svpg.com/)
