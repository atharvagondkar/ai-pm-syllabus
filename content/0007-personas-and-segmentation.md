---
title: personas and segmentation
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 7
---
# personas and segmentation

> A1. Product fundamentals and discovery [P0/L2]

## Definition

Segmentation divides a market into groups that differ in needs, behaviour or economics enough to deserve different product, pricing or go-to-market treatment. A persona is a research-grounded archetype representing one segment's goals, context, constraints and behaviours — a communication tool that keeps a specific human in the room during decisions. Alan Cooper popularised personas in *The Inmates Are Running the Asylum* (1999); modern practice prefers behavioural, data-backed proto-personas that are revised as evidence arrives, over demographic fiction with stock photos and invented hobbies.

Good segmentation is actionable: you can identify members, reach them, and serve them differently at a profit. "Women 25–34" is a demographic slice; "first-time investors who check prices daily but have never placed a trade" is a behavioural segment you can design onboarding for.

## Intuition

A hospital does not treat "patients" as one group: emergency, maternity and oncology differ in urgency, workflow and willingness to pay. Products fail the same way when averaged: the mean user does not exist. Segmentation is deciding which ward you serve first and staffing for it; personas are the named patient whose chart the team actually reads.

## How it works / Formal theory

Segment on variables that predict behaviour or economics: firmographics (company size, industry, geography) and technographics in B2B; behaviour (frequency, recency, feature use, channel), needs/jobs, and value (revenue, cost-to-serve) in B2C. RFM (recency, frequency, monetary) is the classic behavioural scheme. Evaluate segments with the STP sequence — Segment, Target, Position — and score targets on size, growth, reachability, fit with capabilities, and competitive intensity.

```text
Segment value = users x conversion x ARPU x retention - cost to serve
A segment is useful only if: identifiable + reachable + differently servable
```

Persona construction: interview and observe 5–8 people per candidate segment, cluster by goals and behaviours (not age), then write a one-page artefact: name and role, context, top jobs, pains, current workaround, success metric, deal-breakers, and a verbatim quote. Mark evidence level honestly: assumption-based proto-persona vs validated. Cap active personas at about 3–5 per product; beyond that, prioritisation dissolves. In analytics, validate segments by checking that behaviour actually differs — activation, retention and revenue by segment should diverge, else the segmentation is decoration.

## Diagram

```text
        [Behaviour + needs data]
            |
            v
        [Segment by job/economics]
            |
            v
        [Persona per priority segment]
            |
            v
        [Product/pricing/GTM choices]
            |
            v
        [Validate segment response]
```

## Worked example

Hypothetical: a business-banking app has 120,000 accounts. Behavioural analysis finds three segments: (1) Solo operators (52% of accounts) — 6 transactions/month, mobile-only, price-sensitive, churn 4.1%/month; (2) Growing firms (33%) — 85 transactions/month, need multi-user approvals and accounting sync, churn 1.6%; (3) Finance-led firms (15%) — 600 transactions/month, API access, dedicated support, produce 61% of revenue (all hypothetical). One roadmap cannot serve all three first. The team targets growing firms for the next two quarters (largest expansion headroom), builds approvals plus sync, prices a mid-tier plan, and writes the persona "Priya, operations lead at a 40-person logistics firm, closes books in 3 days, fears unauthorised payments." Solo operators get a simpler, cheaper tier later; finance-led firms get API work only after the mid-market motion proves retention.

## Comparisons & trade-offs

| Approach | Basis | Strength | Weakness |
|---|---|---|---|
| Demographic | Age, gender, income, location | Easy to buy media against | Weak predictor of product behaviour |
| Firmographic | Size, industry, region | Clear B2B targeting, sales routing | Same-size firms behave differently |
| Behavioural | Usage, frequency, feature adoption | Predicts retention and value | Needs instrumentation and data maturity |
| Needs/jobs-based | Job, pain, desired outcome | Directly guides product design | Harder to identify in ad platforms |
| Value-based | Revenue, margin, cost-to-serve | Focuses resources where profit is | Can starve future growth segments |

Personas trade precision for memorability: a vivid archetype aligns a team but can harden into stereotype. Keep the underlying segment data attached to the persona page.

## Failure modes & traps

- Fictional personas: invented names, hobbies and quotes with zero research; they launder opinions into "user insight".
- Too many personas: eight archetypes, every feature justified by someone, nothing prioritised. Pick a primary persona per release.
- Demographic determinism: assuming age or gender explains behaviour that is really about experience, context or job.
- Segments you cannot reach: a perfect segment with no channel to identify or acquire it is a strategy slide, not a market.
- Static segmentation: users migrate between segments as they grow; re-run behavioural clusters quarterly and track migration.
- Averaging in metrics: blended retention hides a dying core segment subsidised by a growing weak one.

## Interview follow-ups

**Q1: How do you segment users for a new product with no data?** A: Start with jobs and context from interviews, form proto-personas labelled as assumptions, recruit by behaviour (what they did last month), then validate with early cohort data and revise.

**Q2: How many personas should a product have?** A: Three to five active, one primary per initiative. More usually means segmentation has not forced a choice.

**Q3: A segment is large but low revenue. Serve it?** A: Only with a strategic reason — network effects, future upsell, regulatory presence — and a cost-to-serve model that does not bleed. State the subsidy explicitly.

**Q4: How do you validate a persona?** A: Check that its segment behaves measurably differently in activation, retention or revenue, and that interviewees recognise themselves in it. If behaviour is identical, merge personas.

**Q5: B2B segmentation specifics?** A: Firmographics for targeting, then role-based personas inside the account (user, buyer, admin), because one company contains several personas with different jobs.

## Cheat sheet

- Segmentation must be identifiable, reachable, differently servable.
- Behaviour and jobs predict product needs better than demographics.
- Persona = one page: context, jobs, pains, workaround, success metric, quote, evidence level.
- 3–5 personas max, one primary per release; validate by divergent metrics.
