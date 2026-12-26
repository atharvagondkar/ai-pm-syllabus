---
title: Company and product strategy
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 50
---
# Company and product strategy

## Definition

Company strategy is the set of choices about where to compete, how to win, and what to refuse, made under resource constraints. Product strategy translates it for a product or portfolio: target customer and problem, value proposition, differentiation, sequencing of bets, and the metrics that prove the thesis. Richard Rumelt's kernel — diagnosis, guiding policy, coherent actions — and Roger Martin's choice cascade (winning aspiration, where to play, how to win, capabilities, management systems) are the two most usable frames.

## Intuition — why this decides outcomes

Strategy is what makes prioritisation possible. Without it, every customer request and competitor feature is equally urgent, and the roadmap becomes a negotiated list rather than a bet. A real strategy excludes: segments not served, features not built, geographies deferred. If a strategy document offends nobody and forbids nothing, it is a wish list wearing strategy vocabulary.

Strategy is the discipline of choosing where to play and how to win — and therefore what not to do. For AI PMs, strategy determines whether AI is the product, a feature, or a cost line, and whether the company builds defensible capability or rents commodity intelligence at retail prices.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. Where to play / how to win

Lafley and Martin's cascade: winning aspiration, where to play (segments, geographies, channels), how to win (value proposition and advantage), capabilities required, and management systems. A strategy that does not exclude attractive-looking opportunities is a wish list.

### 2. Company strategy versus product strategy

Company strategy allocates capital across businesses; product strategy allocates a team's effort across customer problems. The PM's job is alignment with translation: showing how product choices compound into the company's chosen advantage, and flagging when they do not.

### 3. AI strategy specifically

Build versus buy versus partner per capability layer; data advantage assessment (proprietary, consented, compounding?); distribution advantage; and the cost curve of inference. Renting a frontier model is a tactic; owning the workflow, data loop, and customer trust is the strategy.

### 4. Strategy as choices with costs

Every strategic choice has an opportunity cost that should be named: segments not served, features not built, geographies deferred. Roadmaps that only list additions are not strategy documents.

### 5. Strategy refresh cadence

Strategy is a hypothesis with a review cycle: assumptions logged, leading indicators watched, and explicit triggers for revisiting. AI capability shifts can invalidate assumptions quarterly; annual strategy cycles are too slow for the AI layer, though the customer problem usually changes slowly.

## Formal model and formulas

Rumelt's kernel disciplines the work:

```
Diagnosis:     what is actually going on (market, customer, our position)
Guiding policy: the approach chosen to deal with the diagnosis
Coherent actions: resourced steps that reinforce each other
Test: if actions do not follow from policy, or policy from diagnosis,
      it is not strategy yet
```

Martin's cascade forces consistency between where-to-play (segments, geographies, channels) and how-to-win (cost, differentiation, network effects, service). Product strategy adds a time dimension: sequence bets so early wins fund or de-risk later ones, and state the assumptions whose failure would invalidate the thesis, with signals to watch. Good strategy also names the trade-off explicitly — serving enterprise compliance depth means slower consumer feature velocity — because unacknowledged trade-offs get relitigated at every roadmap review. Strategy is revised on evidence cadence (quarterly signals, annual reset), not rewritten whenever a competitor ships.

The governing relationship, in KaTeX form, is:

$$
\text{Advantage} = \text{value created for chosen segment} - \text{cost to serve}, \quad \text{sustained if hard to copy}
$$

Strategy succeeds when the value-cost gap for a chosen segment exceeds rivals' and is protected by something — data, distribution, switching costs, regulation, brand. AI features alone rarely protect the gap because rivals rent the same models.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="Strategy as a cascade of choices" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Choose where to</tspan><tspan x="84" dy="15">play</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Define how to</tspan><tspan x="241" dy="15">win</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Build</tspan><tspan x="398" dy="15">capabilities</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Measure</tspan><tspan x="555" dy="15">advantage</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">Strategy as a cascade of choices</text></svg>

*Figure: Strategy as a cascade of choices. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: a payments company diagnoses that mid-market merchants churn over reconciliation pain, not checkout conversion, where it already matches rivals. Guiding policy: win on finance-operations depth for merchants doing USD 1–50M volume, refusing enterprise customisation and consumer wallets. Coherent actions: automated reconciliation, accounting integrations, a finance-ops support pod, pricing tied to reconciled volume. Metric thesis: churn falls from 2.1% to 1.4% monthly within a year and expansion revenue rises. When a large prospect demands bespoke enterprise features, the strategy supplies the no — and the reason — in one sentence.

## Worked example 2 — the numbers, end to end

A fintech chooses SME payments in Southeast Asia over consumer wallets: where to play is 50-500 employee firms in three countries; how to win is AI-assisted reconciliation that cuts month-end close from 3 days to 4 hours, priced at USD 49/month against accountant time saved of roughly USD 300/month. Capabilities: bank-feed integrations, categorisation models trained on consented SME data, accountant channel partnerships. Explicitly not doing: consumer app, lending, fourth country this year. The not-doing list is what makes resourcing possible.

## Comparisons and trade-offs

| Frame | Strength | Weakness |
|---|---|---|
| Rumelt kernel | Diagnosis discipline, coherence test | Less guidance on market choice |
| Martin choice cascade | Where/how consistency | Can become workshop theatre |
| Vision/mission statements | Motivation, hiring signal | No choices, no exclusions |
| OKRs alone | Measurable goals | Goals without a theory of winning |
| Roadmap as strategy | Concrete, visible | Sequence without rationale |
| Blue Ocean canvas | Differentiation visualisation | Weak on capabilities and cost |

Focus versus optionality. Early products need exploration breadth; scaling products need focus depth. The strategic error is applying scaling focus to an unvalidated market, or exploration breadth to a market that rewards depth.

## Failure modes and traps

- Strategy as ambition: "be the leading platform" with no diagnosis or exclusions.

- Copying a competitor's roadmap, which guarantees arriving second at their chosen game.

- Incoherent actions: premium positioning funded like a cost-leadership play.

- Strategy written once and never connected to roadmap, hiring, or budget decisions.

- Confusing a goal (grow 30%) with a strategy (the choices that make growth plausible).

- Refusing to revise when diagnosis evidence changes, defending sunk cost as conviction.

Traps: strategy as slogans (AI-first, customer-obsessed) with no choices; copying a rival's visible features without their invisible capabilities; AI strategy that is really a vendor selection; and product roadmaps disconnected from company strategy, so every team optimises locally.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Win rate in chosen segment | Deals won versus rivals in target segment | Tests whether how-to-win is real |
| Segment revenue concentration | Share of growth from chosen segments | Detects strategy drift into opportunistic deals |
| Capability milestones | Dated proof points for required capabilities | Strategy without capability building is aspiration |
| Assumption validity | Logged strategic assumptions still true at review | Triggers refresh before results force it |

Test strategy against allocation: percentage of roadmap capacity serving each strategic bet, hiring aligned to required capabilities, and deals declined for fit. A strategy that never causes a no is not operating. Review assumption signals quarterly — segment win rates, churn causes, competitor moves — and distinguish thesis failure from execution failure before revising direction.

## PM practice notes — operating cadence

Write strategy in a short document the team can actually cite in prioritisation arguments; if nobody quotes it, it is decoration. Link every roadmap item to a strategic bet or label it maintenance, and review the ratio quarterly — drift toward unlabelled work is the earliest sign strategy is decaying. Communicate exclusions as proudly as inclusions, especially to sales, who need the no with its reason before they are in front of a customer. Revisit assumptions on a fixed cadence with fresh customer and market evidence, and record what changed and why, so revisions look like learning rather than whiplash.

Quarterly: assumption and indicator review. Annually or on trigger: full cascade refresh. Per roadmap cycle: every major bet mapped to where-to-play/how-to-win or explicitly labelled as exploration.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. How do you build product strategy for a new area?** Diagnose customer pain and market structure, choose where to play and how to win, sequence bets, state assumptions and kill signals.

**Q2. Strategy versus roadmap?** Strategy is choices and rationale; roadmap is the sequenced expression of those choices over time.

**Q3. Leadership wants to serve every segment. Response?** Price the dilution: show capacity maths and what quality or speed each segment loses; force an explicit ranking.

**Q4. How do you know strategy is working?** Leading signals tied to the thesis — win rate in target segment, churn cause mix — not only lagging revenue.

**Q5. When do you change strategy?** When diagnosis facts change materially, not when execution gets hard; distinguish thesis failure from execution failure.

**Hard follow-up. Leadership says our strategy is to be the AI leader in our category. What is missing?**

*Model answer.* Choices. Which segment, which customer problem, what advantage beyond renting the same models as rivals, which capabilities we will build, and what we will stop doing. I would translate the slogan into the cascade with the team and bring back two or three coherent options with costs, because AI leader is an aspiration, not a strategy.

## Practice problems with solutions

**Problem 1. Write where-to-play/how-to-win for an AI expense tool.**

*Solution.* Segment, geography, and channel choices; winning mechanism (automation rate, accuracy, integrations); capabilities; explicit exclusions.

**Problem 2. A big client wants a feature outside strategy. Decide.**

*Solution.* Price it: revenue versus roadmap displacement and maintenance tail, whether it generalises to the segment, and who approves the exception. Exceptions are fine; unpriced ones are drift.

**Problem 3. Name your product's data advantage honestly.**

*Solution.* Is the data proprietary, consented for training, refreshed by usage, and actually improving quality measurably? If any answer is no, the moat claim needs downgrading.



## Mastery checklist — can you do each of these without notes?

- Explain **Where to play / how to win** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Company strategy versus product strategy** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **AI strategy specifically** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Strategy as choices with costs** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Strategy refresh cadence** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — where to play / how to win, company strategy versus product strategy, ai strategy specifically, strategy as choices with costs, strategy refresh cadence — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- Rumelt: diagnosis, guiding policy, coherent actions.

- Martin: where to play and how to win must be consistent.

- Strategy excludes; a document forbidding nothing is a wish list.

- State assumptions and the signals that would invalidate them.

- Roadmap expresses strategy; it is not a substitute for it.
- Formula to remember: $\text{Advantage} = \text{value created for chosen segment} - \text{cost to serve}, \quad \text{sustained if hard to copy}$
- Decision rule: Strategy is choices with named costs; if nothing is excluded, nothing was decided.

## Sources

- [Playing to Win — Lafley and Martin](https://hbr.org/)
- [Good strategy / bad strategy — Rumelt](https://en.wikipedia.org/wiki/Richard_Rumelt)
- [SVPG — product strategy](https://www.svpg.com/)
