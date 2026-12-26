---
title: willingness-to-pay research
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 59
---
# willingness-to-pay research

## Definition

Willingness-to-pay (WTP) research estimates the maximum price customers will accept for a product or feature, and how that ceiling varies by segment. Methods divide into stated-preference techniques — Van Westendorp price sensitivity meter, Gabor-Granger, conjoint analysis, direct surveys — and revealed-preference evidence from actual behaviour: price experiments, win/loss data, discount patterns, and purchase history. WTP is a distribution across customers, not a single number.

## Intuition — why this decides outcomes

Customers cannot reliably tell you what they will pay; they can tell you what feels expensive, cheap, or suspiciously cheap, and they reveal truth when money moves. Research triangulates: stated methods map the acceptable range and segment differences cheaply, experiments validate at real prices. Pricing far below WTP leaves margin that funds competitors; pricing above it converts a good product into a churn statistic.

Willingness to pay is the ceiling every pricing decision lives under, and the most lied-about number in product research. Customers state one number, reveal another, and procurement negotiates a third. PM craft is triangulating methods and trusting behaviour over statements.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. Stated versus revealed preference

Surveys and interviews elicit stated WTP, biased by hypothetical thinking and anchoring. Revealed WTP comes from actual purchase behaviour: conversion at prices, discount acceptance, churn at rises. Weight revealed evidence far higher.

### 2. Van Westendorp and Gabor-Granger

Van Westendorp price-sensitivity meter finds acceptable ranges from four questions; Gabor-Granger tests purchase intent at price points. Both are useful for ranges and fences, neither predicts exact conversion.

### 3. Conjoint analysis

Customers trade off features against price in choice tasks, yielding part-worth utilities and WTP per feature. Strong for packaging design; needs careful attribute selection and enough respondents per segment.

### 4. Value quantification as WTP anchor

For B2B, WTP ceiling is value created: hours saved, losses avoided, revenue gained, each with evidence. ROI calculators anchored in customer numbers beat generic surveys because procurement argues with their own inputs.

### 5. WTP by segment and context

WTP varies by segment, budget owner, urgency, and alternative cost. The same AI feature is worth 10x more during a compliance deadline. Segment WTP before averaging it away.

## Formal model and formulas

Van Westendorp asks four questions — at what price is it too cheap (quality doubt), a bargain, expensive but consider, too expensive — and plots cumulative curves; intersections estimate an acceptable range and an optimal price point. Gabor-Granger shows a price and asks purchase likelihood, stepping price up or down to trace a demand curve. Conjoint presents feature-price bundles and infers part-worth utilities:

```
Utility(bundle) = sum of attribute part-worths - price coefficient x price
WTP for a feature = its part-worth / price coefficient
e.g. part-worth 0.8, price coefficient 0.04 per $ -> WTP = USD 20/month
```

Revealed methods dominate for final decisions: randomised price tests on new cohorts, geographic pricing pilots, and analysis of discount depth needed to close deals by segment. Segment WTP by company size, use case, current alternative spend, and value received; the spread between segments is usually where packaging earns its keep. Anchor effects matter — reference prices from incumbents, budgets, and procurement categories shape stated WTP as much as value does.

The governing relationship, in KaTeX form, is:

$$
\text{WTP}_{\text{ceiling}} = \text{value created} - \text{switching cost} - \text{risk premium}
$$

Customers pay up to value minus friction and risk. Reducing switching cost and perceived risk — pilots, guarantees, migration help — raises achievable price without changing the product, a lever PMs underuse.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="Triangulating willingness to pay" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Quantify value</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Elicit stated</tspan><tspan x="241" dy="15">WTP</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Observe revealed</tspan><tspan x="398" dy="15">WTP</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Triangulate</tspan><tspan x="555" dy="15">range</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">Triangulating willingness to pay</text></svg>

*Figure: Triangulating willingness to pay. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: a compliance-reporting add-on is researched with 240 finance managers. Van Westendorp suggests an acceptable range of \(120–\\)260 monthly, optimal near \(180. Conjoint shows automated audit trails carry \\)70 of WTP while custom dashboards carry \(15, redirecting roadmap priority. A price test on new accounts at \\)149 versus \(199 finds conversion 11% lower at \\)199 but revenue per account 22% higher, with no churn difference after two cycles. The team prices at \(199 for mid-market, \\)129 for small businesses whose WTP distribution sits lower, and bundles audit trails into the higher tier.

## Worked example 2 — the numbers, end to end

An AI document tool: Van Westendorp survey suggests acceptable range USD 30-55/user/month. Conjoint shows audit-trail feature adds USD 12 WTP for enterprise, near zero for SMB. Revealed data: at USD 49, enterprise conversion 22%, SMB 6%; at USD 29 SMB conversion 14% with similar retention. Decision: SMB tier USD 29 without audit features, enterprise USD 59 with governance bundle. Each method contributed a different piece; none alone would have produced the packaging.

## Comparisons and trade-offs

| Method | Output | Weakness |
|---|---|---|
| Van Westendorp | Acceptable range, optimal point | Stated preference, no value context |
| Gabor-Granger | Demand curve by price | Hypothetical purchase intent |
| Conjoint | Feature-level WTP | Design complexity, respondent burden |
| Price experiment | Real conversion/churn | Traffic needs, fairness optics |
| Win/loss analysis | Sensitivity in real deals | Sales-filtered, lagging |
| Discount analysis | Revealed price flexibility | Confounded by negotiation skill |

Research rigour versus decision speed: conjoint studies take weeks; a landing-page price test takes days but measures intent, not payment. Match method to stakes — packaging architecture earns rigour, a single price point earns a test.

## Failure modes and traps

- Asking "what would you pay?" directly and believing the answer; hypothetical bias understates or overstates wildly.

- Researching users when buyers hold the budget, especially in B2B where they differ.

- One WTP number for all segments, missing packaging opportunity and overpricing the sensitive segment.

- Testing price without measuring churn at renewal, where resistance actually appears.

- Ignoring the reference alternative: WTP is relative to current spend, including free manual process.

Traps: asking what would you pay and believing the answer; surveying users when buyers hold budget; ignoring the alternative's price as anchor; WTP research on a product description customers do not understand, especially AI capabilities they cannot evaluate until use.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Stated vs revealed gap | Survey WTP against actual conversion prices | Calibrates how much to trust future surveys |
| Conversion by price point | Revealed demand curve from tests | The WTP evidence that matters most |
| Feature WTP from conjoint | Part-worth per feature by segment | Packaging fence design input |
| Discount requests by segment | Where price resistance actually appears | Field signal of WTP ceilings |

Keep WTP evidence versioned with sample, segment, method, and date, and compare predictions against realised conversion and churn after pricing changes; the gap calibrates how much to discount stated methods next time. Track discount depth by segment as revealed WTP in the field. When win rates at list price rise while churn holds, ceilings may have moved up with delivered value — a signal to re-research rather than assume. Pricing confidence should be an evidence inventory, not a personality trait.

## PM practice notes — operating cadence

Combine methods in sequence: qualitative value interviews, a stated-preference study for range and feature priorities, then a live price test for the decision. Refresh WTP evidence after major value additions or competitor moves; ceilings move. Share findings with sales as segment guidance — where discounting is unnecessary, where it is decisive — so research changes deal behaviour, not just list price. Record assumptions beside the chosen price so future PMs know what evidence would justify revisiting it. Pricing confidence, visibly grounded, also protects against reflexive discounting under quarter-end pressure.

Per packaging change: one stated method plus one revealed test. Per enterprise deal cycle: win/loss price probing. Annually: WTP refresh as alternatives and value evidence evolve.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. How do you price a feature with no comparable?** Quantify outcome value, run Van Westendorp or conjoint for range and feature value, validate with a cohort price test.

**Q2. Stated WTP says \(200, experiments say \\)140 converts. Trust?** Experiments for the decision; stated data for segment and feature insight.

**Q3. Who do you research in B2B?** Economic buyers for ceiling, users for value drivers; both, separately.

**Q4. WTP varies 5x across customers. Implication?** Packaging and price metrics that self-select segments, rather than one compromised price.

**Q5. How does free tier affect WTP research?** Anchors reference price at zero; research the upgrade trigger value, not the whole product.

**Hard follow-up. Users say they would pay USD 100/month; conversion at USD 40 is 3%. What is true WTP?**

*Model answer.* Revealed behaviour wins: at USD 40, 97% decline, so median WTP is far below stated. Likely causes: hypothetical bias, users are not buyers, or value is unclear before use. I would test lower price points and a trial that lets value be experienced, and interview non-converters about the alternative they chose instead.

## Practice problems with solutions

**Problem 1. Design WTP research for a new AI feature with no pricing history.**

*Solution.* Value quantification with 8-10 customers, Van Westendorp for range, landing-page or pilot price test for revealed behaviour, segment everything.

**Problem 2. Why does a free trial change measured WTP?**

*Solution.* Experience reduces risk premium and reveals value; post-trial conversion measures informed WTP, usually higher for genuinely valuable AI features.

**Problem 3. Procurement demands 40% discount. What does that tell you about WTP?**

*Solution.* Little directly — it is negotiation. Check walk-away behaviour, alternative quotes, and whether value evidence reached the budget owner.



## Mastery checklist — can you do each of these without notes?

- Explain **Stated versus revealed preference** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Van Westendorp and Gabor-Granger** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Conjoint analysis** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Value quantification as WTP anchor** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **WTP by segment and context** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — stated versus revealed preference, van westendorp and gabor-granger, conjoint analysis, value quantification as wtp anchor, wtp by segment and context — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- WTP is a segment distribution, not a single number.

- Van Westendorp: acceptable range; conjoint: feature-level WTP.

- Revealed behaviour beats stated preference for final price.

- Research buyers for ceiling, users for value drivers.

- Wide WTP spread argues for packaging, not one price.
- Formula to remember: $\text{WTP}_{\text{ceiling}} = \text{value created} - \text{switching cost} - \text{risk premium}$
- Decision rule: Trust revealed behaviour; use stated methods for ranges and fences only.

## Sources

- [Willingness to pay — Wikipedia](https://en.wikipedia.org/wiki/Willingness_to_pay)
- [Van Westendorp price sensitivity meter — Wikipedia](https://en.wikipedia.org/wiki/Van_Westendorp%27s_Price_Sensitivity_Meter)
- [Conjoint analysis — Wikipedia](https://en.wikipedia.org/wiki/Conjoint_analysis)
