---
title: competitive analysis and positioning
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 52
---
# competitive analysis and positioning

## Definition

Competitive analysis is the systematic study of rivals' customers, positioning, product, pricing, channels, and economics to find where your product can win. Positioning is the deliberate choice of the place your product occupies in the target customer's mind relative to alternatives — including doing nothing and manual workarounds, which are often the real incumbents. April Dunford's framework treats positioning as context-setting: competitive alternatives, unique attributes, value, target segment, and market category.

## Intuition — why this decides outcomes

Customers do not evaluate products in a vacuum; they evaluate against the alternative they already use, with its switching costs and habits. Features only matter as translated value for a specific segment. A competitor teardown that lists features without asking who each product is for, and what trade-offs each accepted, produces me-too roadmaps — arriving later at someone else's chosen game.

Competitive analysis done well is not a feature matrix; it is an understanding of who else solves the customer's problem, why customers choose them, and where your advantage is defensible. In AI categories, feature parity arrives monthly, so positioning must rest on workflow, data, distribution, and trust rather than model claims.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. Competitor set definition

Direct rivals, adjacent platforms, manual workarounds, and doing nothing. The spreadsheet and the status quo win more deals than any named competitor in most B2B categories; analysis that ignores them misreads the market.

### 2. Positioning fundamentals

For whom, what problem, what alternative, what unique value, what proof. Positioning is a choice of battlefield: the segment and use case where your strengths matter most and rivals' strengths matter least.

### 3. Feature matrices and their limits

Useful for parity checks, useless for strategy: they weight all features equally and say nothing about willingness to pay, switching costs, or distribution. Complement with win/loss analysis and pricing/packaging comparison.

### 4. Win/loss analysis

Structured interviews on won and lost deals, coded by reason: capability, price, trust, integration, champion, timing. Patterns in losses are the highest-value competitive intelligence a PM can own.

### 5. AI-era competitive dynamics

Model capability commoditises; differentiation migrates to proprietary data loops, embedded workflow, evaluation quality in the customer's domain, compliance posture, and distribution. Track rivals' partnerships and data assets, not only their release notes.

## Formal model and formulas

A usable analysis layers:

```
1. Alternatives map: direct rivals, adjacent tools, manual process, do nothing
2. For each: target segment, positioning claim, pricing/packaging,
   distribution strength, observable economics (funding, headcount, reviews)
3. Win/loss evidence: why deals and users actually chose or left (interviews,
   sales notes, churn surveys) - weighted above marketing claims
4. Positioning choice: segment where our unique attributes create
   disproportionate value; category framing that makes strengths legible
5. Response plan: where to match (table stakes), where to differentiate,
   where to deliberately concede
```

Perceptual maps (two axes customers care about, such as price versus automation depth) reveal crowded quadrants and empty ones — though empty quadrants sometimes signal no demand. Battlecards operationalise analysis for sales: rival strengths conceded honestly, traps to set, proof points. Refresh cadence matters: pricing pages, release notes, job postings, and review sites are leading indicators; a quarterly teardown plus win/loss synthesis beats an annual strategy offsite.

The governing relationship, in KaTeX form, is:

$$
\text{Positioning strength} \approx \frac{\text{value on chosen battlefield}}{\text{best alternative value}} \times \text{proof credibility}
$$

Positioning is relative and segment-specific: the same product can be 2x better for one segment and worse for another. Proof credibility — references, evals, guarantees — multiplies claimed value in risk-averse markets.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="Positioning as battlefield choice" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Define rival set</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Find chosen</tspan><tspan x="241" dy="15">battlefield</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Prove unique</tspan><tspan x="398" dy="15">value</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Learn from</tspan><tspan x="555" dy="15">win/loss</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">Positioning as battlefield choice</text></svg>

*Figure: Positioning as battlefield choice. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: invoicing software for freelancers faces a free incumbent bundled with accounting suites. Feature parity is unwinnable and pointless. Win/loss interviews show switchers cite late-payment chasing, not invoice creation. Positioning shifts to "get paid faster": automated reminders, payment links, late-fee handling, priced per paid invoice. The accounting bundle remains better for tax reporting — conceded explicitly, with an integration instead of a fight. Win rate in the freelancer segment rises because the comparison frame changed from feature count to days-to-payment.

## Worked example 2 — the numbers, end to end

An AI reconciliation tool competes with an incumbent suite (broad, weak AI), a startup (strong AI, no integrations), and spreadsheets (free, manual). Win/loss on 40 deals: wins concentrate in firms using one specific accounting platform where integration depth matters; losses cite incumbent bundling. Positioning narrows to best reconciliation for that platform's mid-size users, proof via close-time reduction case studies, pricing against accountant hours. Win rate in the narrowed segment rises from 18% to 34% in two quarters — positioning as focus, measured.

## Comparisons and trade-offs

| Approach | Strength | Weakness |
|---|---|---|
| Feature matrix | Concrete, quick | Invites me-too roadmap |
| Win/loss interviews | Real decision drivers | Sample bias, access effort |
| Perceptual map | Visual whitespace | Axes chosen subjectively |
| Dunford positioning | Segment-value-attribute logic | Needs honest attribute audit |
| Pricing teardown | Reveals segment strategy | List price hides discounting |
| Review mining | Unfiltered pain points | Vocal-minority distortion |

Breadth of positioning versus credibility: claiming everything for everyone wins no segment. Narrow positioning feels like leaving money on the table; in practice it is how challengers beat incumbents, expanding after the beachhead holds.

## Failure modes and traps

- Analysing only named competitors while the manual spreadsheet process holds 80% of the market.

- Copying a rival's feature without their distribution, brand, or cost structure that makes it work.

- Positioning claims every rival could make ("easy, powerful, secure") — differentiation that differentiates nothing.

- Treating competitor marketing as fact instead of checking win/loss and product behaviour.

- Reacting to every rival launch, letting their roadmap set your priorities.

Traps: competitor analysis as a quarterly slide nobody acts on; copying rival features without their strategy; positioning on model superiority that evaporates next release; ignoring the status-quo competitor; and pricing analysis that compares list prices instead of total cost including implementation and risk.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Win rate by segment/rival | Deals won against each named alternative | Shows where positioning actually holds |
| Loss reason distribution | Coded reasons from win/loss interviews | Prioritises roadmap by revenue evidence |
| Share of voice / consideration | Survey or search presence in category | Leading indicator of pipeline quality |
| Price realisation vs rivals | Discount depth needed to win | Reveals perceived differentiation honestly |

Measure competitive position with outcomes, not artefact counts: win rate by segment and named rival, loss reasons coded consistently, price realisation versus list, review ratings on dimensions customers mention, and share of voice in channels that matter. A quarterly one-page synthesis — what rivals shipped, what win/loss says, what we will match, differentiate, or concede — keeps analysis tied to decisions. Archive dated snapshots of rival pricing and positioning; memory rewrites competitive history, and the archive shows whether a rival is actually gaining or merely announcing loudly.

## PM practice notes — operating cadence

Maintain a living competitor file: positioning, pricing, notable releases, hiring signals, and dated win/loss quotes, so analysis is retrieval rather than archaeology. Brief sales with battlecards that concede rival strengths — credibility with prospects rises and reps actually use them. In roadmap reviews, require each major item to state its competitive logic: match, differentiate, or concede. Watch adjacent entrants and platform owners, who often matter more than direct rivals; the history of payments and SaaS is full of distribution owners absorbing a feature category.

Monthly: win/loss coding review. Quarterly: competitor moves and positioning refresh. Per launch: battlecards updated with proof points, not adjectives.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. A competitor launches your planned feature. Response?** Check segment overlap and execution quality; accelerate only if it changes win/loss dynamics, otherwise differentiate on your chosen axis.

**Q2. How do you position against a free incumbent?** Change the value frame to an outcome they do not optimise, target the segment feeling that pain, integrate where they are strong.

**Q3. What evidence do you trust most?** Win/loss interviews and churn reasons, then observed product and pricing, then marketing claims last.

**Q4. When do you match a feature?** When it becomes table stakes in your segment's buying criteria; match minimally and invest the surplus in differentiation.

**Q5. How often do you refresh analysis?** Lightweight monthly signals, quarterly teardown with win/loss synthesis.

**Hard follow-up. A platform giant just shipped your core feature free. What do you do?**

*Model answer.* First, verify depth: bundled features are often shallow where your segment needs depth — integrations, accuracy on their data, compliance, support. Then narrow and deepen on the battlefield where that depth pays, accelerate the data/workflow moat, and reposition pricing against outcomes rather than features. Competing feature-for-feature with a free bundle is the losing move; changing the battlefield is the winning one.

## Practice problems with solutions

**Problem 1. Define the competitor set for AI meeting notes in a bank.**

*Solution.* Direct tools, platform bundles, manual note-taking, and prohibition (compliance blocks recording) — the last is often the real rival.

**Problem 2. Write a positioning statement for a fraud AI for small merchants.**

*Solution.* For small online merchants losing sales to false declines, unlike rule-based tools, it approves more good orders at the same fraud rate, proven by A/B results in their segment.

**Problem 3. Losses cite price but discounts do not fix win rate. Diagnose.**

*Solution.* Price is the stated reason; the real reason is value or trust. Win/loss interviews probing the chosen alternative's perceived safety usually reveal it.

## Scenario drill

A rival announces a headline feature your customers start requesting. Check win/loss evidence on whether it decides deals in your segment before reprioritising; matching announcements is how roadmaps become other companies' strategy documents.


## Mastery checklist — can you do each of these without notes?

- Explain **Competitor set definition** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Positioning fundamentals** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Feature matrices and their limits** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Win/loss analysis** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **AI-era competitive dynamics** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — competitor set definition, positioning fundamentals, feature matrices and their limits, win/loss analysis, ai-era competitive dynamics — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- Alternatives include manual process and doing nothing.

- Positioning: segment, unique attributes, translated value, category.

- Win/loss evidence outweighs marketing claims.

- Decide explicitly: match, differentiate, or concede.

- Refresh quarterly; watch pricing, releases, hiring, reviews.
- Formula to remember: $\text{Positioning strength} \approx \frac{\text{value on chosen battlefield}}{\text{best alternative value}} \times \text{proof credibility}$
- Decision rule: Choose the battlefield where your strengths matter; prove it with win/loss evidence.

## Sources

- [Positioning — Wikipedia](https://en.wikipedia.org/wiki/Positioning_%28marketing%29)
- [Obviously Awesome — April Dunford](https://www.aprildunford.com/)
- [a16z — competitive strategy](https://a16z.com/)
