---
title: market analysis (TAM/SAM/SOM top-down and bottom-up)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 51
---
# market analysis (TAM/SAM/SOM top-down and bottom-up)

## Definition

Market analysis estimates the revenue opportunity for a product using three nested quantities. TAM (total addressable market) is annual revenue if every plausible customer bought. SAM (serviceable addressable market) is the slice reachable given geography, segment, regulation, and product scope. SOM (serviceable obtainable market) is the share realistically capturable in a defined period given competition, channels, and capacity. Top-down sizing starts from published industry totals and applies filters; bottom-up builds from unit counts times price.

## Intuition — why this decides outcomes

The numbers matter less than the assumptions exposed. A TAM figure is an argument about who the customer is, what they pay, and how often — dressed as arithmetic. Investors and executives probe the filters, not the headline: why this segment, why this price, why this share in three years. Bottom-up estimates are harder to inflate because each multiplier can be checked against something observable.

Market sizing is how PMs argue about opportunity before spending years building. In AI categories, sizing also forces the automation question: are you sizing software spend, labour spend replaced, or transaction volume — three numbers differing by orders of magnitude, each implying a different product and price.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. TAM, SAM, SOM definitions that hold up

TAM: all plausible customers at your price. SAM: the slice your product, geography, and regulation can serve. SOM: what you can actually obtain given channels and competition in a stated period. Each step down must be justified by a mechanism, not a percentage pulled from air.

### 2. Top-down sizing and its abuses

Industry reports give ceilings and growth rates, but filter percentages compound invented precision. Use top-down as a cross-check and for growth drivers, never as the primary build.

### 3. Bottom-up sizing

Units times price times penetration, with each factor observable or testable. Bottom-up exposes the assumption that matters — usually penetration or realised price — so research can target it.

### 4. Sizing AI and transaction businesses

For AI automation, size the labour or error cost replaced, then apply a capture rate. For payments, volume times take rate, with GMV stated separately. Confusing the pool with your revenue is the classic inflation.

### 5. Sensitivity and refresh

Present ranges, name the two assumptions the answer is most sensitive to, and refresh quarterly as realised price, penetration, and win rates replace estimates.

## Formal model and formulas

Bottom-up template:

```
TAM = number of target customers x annual revenue per customer
SAM = TAM x fraction in served geography/segment/regulatory scope
SOM = SAM x realistic share (from channel capacity, win rates, sales cycle)
Example: 400k merchants x USD 600/yr = USD 240M TAM
         35% in launch countries -> USD 84M SAM
         4% share in 3 years    -> USD 3.4M SOM (revenue, year 3)
```

Top-down cross-check: start from an industry report total, apply segment and geography percentages, and require the two methods to land within a defensible factor — if they differ by 10x, an assumption is wrong somewhere. Sanity checks include revenue per customer versus observed willingness to pay, implied market share versus the largest incumbent, and growth rate versus the underlying driver (merchant count, transaction volume). For transaction businesses, size on volume times take rate, and state gross merchandise value separately from revenue to avoid inflating by two orders of magnitude. Present ranges with named sensitivities rather than single-point false precision.

The governing relationship, in KaTeX form, is:

$$
\text{TAM} = N_{\text{customers}} \times P_{\text{annual}}, \quad \text{SOM} = \text{SAM} \times s_{\text{obtainable}}
$$

Every term is an assumption with a source. The share term must respect channel capacity: obtainable share cannot exceed what your sales and distribution machinery can physically close in the period.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="Bottom-up sizing with a top-down cross-check" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Count customers</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Price from value</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Filter to SAM</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Ground SOM in</tspan><tspan x="555" dy="15">channels</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">Bottom-up sizing with a top-down cross-check</text></svg>

*Figure: Bottom-up sizing with a top-down cross-check. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: expense-management software for companies of 50–500 employees in Southeast Asia. Bottom-up: roughly 180,000 such companies; price \(8 per employee monthly at average 120 employees gives about \\)11,500 per company yearly, but realistic seat penetration of 40% reduces this to \(4,600. TAM ≈ \\)830M. SAM restricts to three launch countries and English-first product: 45%, about \(370M. SOM assumes 2% share by year three given two funded competitors: roughly \\)7.4M annual revenue. Top-down check: regional SaaS spend reports imply a similar order of magnitude. The sensitivity that matters most is seat penetration; halving it halves everything, so the team validates it in pilot accounts first.

## Worked example 2 — the numbers, end to end

AI invoice processing for mid-size firms in APAC: 120,000 target firms; each processes about 400 invoices monthly; manual cost roughly USD 2.50 per invoice, so labour pool per firm is USD 12,000 yearly. Pricing at USD 0.80 per invoice gives USD 3,840 per firm yearly at full penetration; realistic penetration 60% gives USD 2,304. TAM is about USD 276M. SAM restricts to three launch countries and English-language invoices: 40%, about USD 110M. SOM at 1.5% share in three years: about USD 1.7M ARR — which then must be checked against sales capacity: at USD 2,304 per account, that is roughly 720 accounts, or 20 closes monthly, needing about 3 account executives at observed conversion. The sizing now constrains hiring, which is what sizing is for.

## Comparisons and trade-offs

| Method | Strength | Weakness |
|---|---|---|
| Top-down | Fast, uses published data | Filter percentages easily gamed |
| Bottom-up | Auditable assumptions | Needs unit data, slower |
| Value-based | Ties price to customer value | Value estimates speculative |
| Analogous market | Grounds share assumptions | Analogies may not transfer |
| Volume x take rate | Natural for payments | GMV confused with revenue |

Precision versus honesty: a range with named sensitivities beats a point estimate, but executives still need a planning number. Give the range, the planning case, and what evidence would move you between them.

## Failure modes and traps

- TAM defined as an entire industry ("global payments is USD 2 trillion") with no path to the product's slice.

- SOM share asserted without channel capacity: 10% share with two salespeople and a nine-month cycle.

- Price assumed at list while discounts and seat penetration quietly halve realised revenue.

- Double counting customers across segments or geographies in the unit build.

- Static sizing for a market whose driver is growing or shrinking double digits yearly.

Traps: TAM as an entire industry; SOM share asserted without channel maths; list price instead of realised price; double-counted segments; sizing labour pool as if capture were 100%; and never refreshing the model after launch, so expansion decisions run on fundraising fiction.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Realised price vs assumed | Actual revenue per account against sizing assumption | Usually the largest sizing error |
| Penetration actuals | Seat or volume penetration in live accounts | Second-largest error; validate in pilots |
| Win rate and cycle length | Observed sales conversion and duration | Grounds SOM share in machinery, not hope |
| SAM expansion yield | Incremental revenue per new geography/segment | Sequences expansion by return on localisation cost |

Refresh sizing assumptions as actuals arrive: realised price, penetration, win rates, and channel capacity replacing estimates. Track which assumption the answer is most sensitive to and direct research there. A sizing model that is never updated becomes a fundraising artefact rather than a planning tool; the quarterly refresh is what keeps expansion sequencing honest.

## PM practice notes — operating cadence

Keep the sizing model alive: revisit unit counts, realised price, and share quarterly as actuals replace assumptions, and track which assumption moved the answer most. Use SAM to sequence expansion — the next geography or segment is the one whose incremental SAM justifies localisation and compliance cost. In roadmap debates, SOM discipline prevents building enterprise features for a segment whose obtainable revenue cannot repay them. When presenting, show the build in one table; an audience that can see the multipliers argues about the right things.

Quarterly refresh with actuals; before any expansion decision, incremental SAM versus entry cost; in roadmap debates, SOM discipline applied to segment-specific feature requests.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. Size the market for X, live.** Define customer, count units, price from value or comparables, apply geography and segment filters, then a share grounded in channels; narrate assumptions as you go.

**Q2. Top-down and bottom-up disagree 5x. What now?** Find the divergent assumption — usually unit count or price — and test it against an observable source.

**Q3. Why do investors distrust TAM slides?** Because filters are chosen to flatter; credibility comes from bottom-up builds and honest SOM.

**Q4. How does pricing change sizing?** Revenue TAM scales with price, but adoption falls; present price scenarios, not one point.

**Q5. Sizing a brand-new category?** Use value created per customer and analogous adoption curves; widen ranges and say why.

**Hard follow-up. Size the market for AI agents that answer customer support tickets, live.**

*Model answer.* I would define the unit as resolved tickets, not seats: target companies, ticket volume per company, current cost per resolution, automation rate realistically achievable, and price per resolution as a capture share of saved cost. Then SAM by language and channel coverage, SOM by sales capacity and incumbent displacement. I would narrate each assumption and flag automation rate as the sensitivity to validate first.

## Practice problems with solutions

**Problem 1. Bottom-up size a USD 20/month tool for 2M freelancers with 30% paying penetration at full adoption.**

*Solution.* TAM = 2M x 240 x 0.30 = USD 144M yearly revenue at full adoption; then apply geography and obtainable share for SAM/SOM.

**Problem 2. Top-down says USD 5B, bottom-up says USD 400M. Reconcile.**

*Solution.* Find the divergent factor — usually customer count definition or price. Test against an observable: registry counts, competitor revenue, or pilot willingness to pay.

**Problem 3. Why is GMV not TAM for a payments product?**

*Solution.* GMV is money moved; revenue is GMV times take rate. Presenting GMV as market size inflates by 50-200x and destroys credibility on first inspection.



## Mastery checklist — can you do each of these without notes?

- Explain **TAM, SAM, SOM definitions that hold up** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Top-down sizing and its abuses** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Bottom-up sizing** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Sizing AI and transaction businesses** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Sensitivity and refresh** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — tam, sam, som definitions that hold up, top-down sizing and its abuses, bottom-up sizing, sizing ai and transaction businesses, sensitivity and refresh — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- TAM all plausible customers, SAM reachable slice, SOM capturable share.

- Bottom-up: units x price x penetration; cross-check top-down.

- Payments: volume x take rate; never present GMV as revenue.

- SOM must respect channel capacity and sales-cycle length.

- Ranges with named sensitivities beat single-point precision.
- Formula to remember: $\text{TAM} = N_{\text{customers}} \times P_{\text{annual}}, \quad \text{SOM} = \text{SAM} \times s_{\text{obtainable}}$
- Decision rule: Bottom-up build, top-down check, SOM grounded in channel capacity.

## Sources

- [TAM SAM SOM — Wikipedia](https://en.wikipedia.org/wiki/Total_addressable_market)
- [a16z — market sizing](https://a16z.com/)
- [Sequoia Capital — writing a business plan](https://www.sequoiacap.com/article/writing-a-business-plan/)
