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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="personas and segmentation diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Behaviour</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">data</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Segments</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">that differ</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Persona</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">archetype</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Needs</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">per segment</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Decision</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">targeting</text>
</svg>

*Figure: personas and segmentation — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Segmentation divides a market into groups that behave differently enough to warrant different product, pricing or messaging decisions. Useful bases: firmographic (size, industry), behavioural (transaction volume, frequency), needs-based (speed vs cost vs control), and value-based (willingness to pay). A segment is only real if you can identify its members in data, reach them through a channel, and serve them differently at a profit. Personas are the qualitative complement: evidence-based archetypes that make a segment's goals, constraints and vocabulary concrete for design decisions. A persona invented in a workshop with a stock photo and a favourite coffee is decoration; a persona grounded in interviews and behavioural data, with explicit non-goals, is a decision tool.

The failure pattern is demographic personas (Priya, 28, urban) that predict nothing about behaviour, while the variables that matter — cash-flow volatility, approval hierarchy, smartphone quality, language, trust in banks — go unexamined. In Indian and Southeast Asian fintech, segments often split on formality (GST-registered vs cash-based), ticket size, and who actually operates the phone versus who owns the account.

Validate segments by whether they predict behaviour: if two personas retain, pay and churn identically, merge them. Keep the set small — three to five primary personas — and attach each to metrics so segment performance is reviewed, not assumed.

## Second worked example (numerical)

Hypothetical segment economics: Segment A, 50,000 SMEs, conversion 4%, ARPU ₹900/month, churn 3%/month. Segment B, 400,000 micro-merchants, conversion 1.5%, ARPU ₹120, churn 8%. Expected lifetime value approx $$LTV \approx \frac{ARPU}{churn}$$ gives A: ₹30,000; B: ₹1,500. Expected customers: A 2,000, B 6,000. Gross LTV pool: A ₹6 crore vs B ₹90 lakh. The smaller segment is worth ~6.7× more — segmentation exists to surface exactly this inversion before marketing spend follows headcount.

## PM metrics and decisions

**Metrics and decisions:** segment size, reachable share, conversion, ARPU, churn, cost-to-serve and support burden per segment; persona-to-metric linkage reviewed quarterly. Decision: choose a beachhead segment where pain, reachability and economics coincide; explicitly list segments you are not serving yet.

## Practice questions with solutions

**P1. Marketing wants 12 personas. Response?**

Solution: Ask which decisions each persona changes; consolidate to the few behaviourally distinct archetypes tied to metrics, park the rest as research notes.

**P2. How do you validate a persona?**

Solution: Check it predicts behaviour in data (retention, feature use, willingness to pay) and that interview evidence, not workshop opinion, supports its goals and constraints.

**P3. Segment by age or by behaviour for a payments app?**

Solution: Behaviour and needs first — transaction type, frequency, failure anxiety; age only if it proxies something you cannot measure directly.

## Advanced nuance and decision checklist

Advanced nuance: segmentation is a hypothesis to be maintained, not a one-time workshop output. Re-validate when behaviour data shifts, when a new channel brings a different mix, or when pricing changes who converts. Behavioural segments (power transactors, dormant, seasonal) often outperform demographic ones for product decisions, while firmographic segments work for sales targeting — use both, labelled. Personas should include anti-personas: who this product is deliberately not for, which sharpens scope decisions. Checklist: segment identifiable in data, reachable via a channel, behaviourally distinct, economically sized, persona grounded in evidence with goals/constraints/vocabulary, metrics reported per segment. A segment you cannot measure is a story, not a segment.

## Worked decision scenario

Scenario: two merchant segments look identical demographically but differ behaviourally — daily-settlement-dependent kirana stores versus monthly-billing distributors. The first needs instant payout and tolerates fees; the second needs reconciliation and credit terms. One persona for both produces a product that serves neither. Segmentation by cash-flow rhythm, discovered in interviews and confirmed in transaction data, drives different pricing, features and messaging. That is segmentation earning its keep.

## Cheat sheet

- Segmentation must be identifiable, reachable, differently servable.
- Behaviour and jobs predict product needs better than demographics.
- Persona = one page: context, jobs, pains, workaround, success metric, quote, evidence level.
- 3–5 personas max, one primary per release; validate by divergent metrics.

## Sources

- [Nielsen Norman Group — personas and segmentation research](https://www.nngroup.com/articles/persona/)
- [SVPG — market segmentation for product strategy](https://www.svpg.com/)
- [Product Talk — interviewing and synthesis](https://www.producttalk.org/)
