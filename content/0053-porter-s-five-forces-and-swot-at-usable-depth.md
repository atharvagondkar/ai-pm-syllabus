---
title: Porter’s five forces and SWOT at usable depth
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 53
---
# Porter’s five forces and SWOT at usable depth

## Definition

Porter's five forces analyse industry profitability through competitive rivalry, threat of new entrants, threat of substitutes, bargaining power of buyers, and bargaining power of suppliers. SWOT inventories internal strengths and weaknesses against external opportunities and threats. Used properly, five forces explain where profit pools sit and whether a market is structurally attractive; SWOT organises what a specific firm should do about its position. Both fail when filled with generic adjectives instead of evidence.

## Intuition — why this decides outcomes

Two industries with identical growth can have opposite economics: one where buyers are fragmented and switching is painful, another where a platform owner sets prices and rivals compete margins to zero. Five forces force that structural question before product enthusiasm. SWOT's value is matching: a strength only matters if it addresses an opportunity or neutralises a threat; lists that never combine into choices are decoration.

Five forces and SWOT survive because they structure judgement about where profit pools sit and who captures them. Used at usable depth — each force tied to evidence and a product implication — they prevent the classic AI-era error of building in a market where platforms or model providers capture all the value.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. The five forces, applied

Rivalry, buyer power, supplier power, substitutes, and new entrants. In AI products, supplier power (frontier model providers) and platform substitutes are usually the decisive forces; map them with evidence — pricing power, switching costs, concentration — not adjectives.

### 2. SWOT with discipline

Strengths and weaknesses are internal and relative; opportunities and threats external. The output must be choices: which strength attacks which opportunity, which weakness must be fixed before which threat lands. A SWOT without implications is a poster.

### 3. Profit pool analysis

Where in the value chain does margin accumulate, and is it moving? AI shifts pools toward whoever owns distribution, proprietary data, or the customer relationship — rarely toward undifferentiated model wrappers.

### 4. From analysis to product choices

Each force should change a decision: supplier power argues for multi-model abstraction; buyer power argues for switching-cost features; substitute threat argues for workflow embedding. If no decision changes, the analysis was decoration.

### 5. Dynamic view

Forces move: regulation raises entry barriers, open models cut supplier power, platforms absorb categories. Date the analysis and name the indicators that would change it.

## Formal model and formulas

Assess each force with observable drivers:

```
Rivalry:        number/size of competitors, growth rate, exit barriers,
                fixed-cost intensity, differentiation
Entrants:       capital needs, regulation/licences, network effects,
                distribution access, switching costs
Substitutes:    price-performance of alternatives incl. manual process
Buyer power:    concentration, volume share, switching cost, price sensitivity
Supplier power: concentration, uniqueness, switching cost, forward integration
Scoring each force (weak/moderate/strong) with evidence -> where profit
accrues and which strategic moves could shift a force in your favour
```

SWOT then converts to TOWS matching: strength-opportunity strategies (attack), weakness-opportunity (build or partner), strength-threat (defend), weakness-threat (avoid or exit). In payments, for example, schemes and large issuing banks hold supplier-like power over processors; buyer power concentrates in large merchants who multi-home across acquirers; substitutes include cash, bank transfers, and account-to-account rails. The PM use is concrete: which force does this feature shift? A reconciliation product reduces buyer price sensitivity by raising switching costs; a distribution partnership weakens entrant threat.

The governing relationship, in KaTeX form, is:

$$
\text{Industry attractiveness} = f(\text{rivalry, buyer, supplier, substitutes, entrants}) \;\; \text{each scored on evidence}
$$

Scoring forces forces evidence: supplier power is high when few providers, high switching cost, and no credible substitute — all checkable claims. The score matters less than the product implication drawn from it.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="Industry structure to product choice" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Map the five</tspan><tspan x="84" dy="15">forces</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Score on</tspan><tspan x="241" dy="15">evidence</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Find profit pool</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Change a</tspan><tspan x="555" dy="15">decision</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">Industry structure to product choice</text></svg>

*Figure: Industry structure to product choice. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: analysing merchant acquiring for small businesses. Rivalry strong (many acquirers, low differentiation on price), buyer power moderate (fragmented merchants but easy switching), supplier power strong (schemes set interchange and rules), entrants moderate (licensing and risk capability are barriers, but aggregators lower them), substitutes growing (account-to-account payments, wallets). Conclusion: pure processing margins compress; profit migrates to software, risk services, and embedded finance around the transaction. A SWOT for one acquirer — strength in vertical software, weakness in brand, opportunity in embedded lending, threat from platform entrants — yields the matching strategy: deepen vertical software and lending rather than cut processing price.

## Worked example 2 — the numbers, end to end

AI customer-support agents: supplier power high (three frontier providers, pricing power, but falling as open models improve), buyer power high (enterprises multi-home and negotiate), rivalry intense, substitutes strong (platform bundles, offshore human support), entrants easy at wrapper level, hard at compliance-heavy enterprise level. Implication: avoid undifferentiated wrapper positioning; build multi-model abstraction to cap supplier power; target regulated industries where entry barriers protect margin; price on resolution outcomes to resist buyer-power commoditisation. Four forces, four decisions.

## Comparisons and trade-offs

| Tool | Question answered | Limitation |
|---|---|---|
| Five forces | Is this industry structurally profitable? | Static, industry-level |
| SWOT/TOWS | What should this firm do? | Easily becomes adjective lists |
| PESTLE | Macro forces shaping the market | Too broad for product choices |
| Value chain analysis | Where margin is created/captured | Data-hungry |
| Competitor teardown | What rivals offer and charge | Misses structural power |

Framework completeness versus decision relevance. A light-touch forces analysis that changes two roadmap decisions beats a consulting-grade deck that changes none. Spend depth on the one or two forces that dominate your market.

## Failure modes and traps

- SWOT entries like "strong team" and "growing market" with no evidence or implication.

- Analysing forces at the wrong level: "fintech" instead of the specific segment and geography served.

- Ignoring substitutes outside the category, such as spreadsheets or cash.

- Treating forces as fixed; strategy often aims to shift one, for example raising switching costs.

- Completing the framework and changing no decision — analysis as ritual.

Traps: SWOT lists with generic entries (strong team, growing market); forces scored by gut feel; ignoring supplier power of model providers until a price rise or deprecation hits; and treating the analysis as static while platforms move.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Supplier concentration | Share of COGS from top model/infra provider | Quantifies supplier-power exposure |
| Gross margin trend vs category | Your margin trajectory against rivals | Shows who is capturing the profit pool |
| Switching cost indicators | Integration depth, data stored, workflow embedding per account | Buyer-power counterweight, measurable |
| Entrant velocity | Funded entrants and platform feature launches per year | Threat clock for differentiation |

Revisit the analysis when structural facts move: new regulation, a platform entrant, substitute price-performance crossing thresholds, or buyer consolidation. Between reviews, monitor the indicators named in your scoring — rival pricing behaviour, entrant funding, switching rates — so the next assessment starts from evidence. The test of the exercise remains decision impact: if no roadmap, pricing, or partnership choice changed because of the analysis, it was ritual, and the next iteration should be shorter and sharper.

## PM practice notes — operating cadence

Keep the analysis to one page with evidence per force and a stated implication; length invites filler. Revisit when a structural fact changes — new regulation, a platform entrant, a substitute crossing price-performance thresholds — rather than on a calendar ritual. In roadmap terms, tag major bets with the force they shift, which gives executives a portfolio view of whether the product is building structural advantage or merely adding features. Teach the team the vocabulary; shared structural language improves everyday prioritisation arguments.

Semi-annual forces refresh with evidence; immediate refresh on platform or provider moves; every strategy review checks whether product decisions still match the force analysis.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. Apply five forces to food delivery.** Rivalry intense, buyer power high (low switching), supplier power in restaurants and riders, substitutes home cooking and direct ordering; profit pools are thin, hence fees and ads.

**Q2. SWOT versus five forces?** Five forces reads the industry structure; SWOT reads the firm's position within it; use forces first, then match.

**Q3. How can a product shift a force?** Raise switching costs, aggregate fragmented buyers, build distribution, or secure scarce supply exclusively.

**Q4. Biggest misuse of SWOT?** Unweighted, unevidenced lists never combined into choices.

**Q5. When is a market unattractive despite growth?** When buyers or suppliers capture the value and rivalry passes efficiency gains to customers as lower prices.

**Hard follow-up. Apply five forces to AI coding assistants in two minutes.**

*Model answer.* Rivalry intense, entrants easy at wrapper level, supplier power moderate-high but eroding with open models, buyer power rising as enterprises standardise, substitutes include platform IDE bundles. Profit pool migrates to whoever owns the developer workflow and codebase context. Implication: differentiate on repo-level context, enterprise governance, and workflow embedding — not raw model quality.

## Practice problems with solutions

**Problem 1. Score supplier power for a product built on one frontier model API.**

*Solution.* High: concentrated supply, switching cost in prompts/evals, provider can enter your category. Mitigation: abstraction layer, eval portability, open-model fallback.

**Problem 2. Turn a SWOT into two decisions.**

*Solution.* Pair top strength with top opportunity into a funded bet; pair critical weakness with nearest threat into a mitigation with owner and date.

**Problem 3. Where is the profit pool in AI support agents and why?**

*Solution.* With owners of distribution, workflow integration, and regulated-industry trust; model layer margin compresses as capability commoditises.



## Mastery checklist — can you do each of these without notes?

- Explain **The five forces, applied** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **SWOT with discipline** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Profit pool analysis** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **From analysis to product choices** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Dynamic view** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — the five forces, applied, swot with discipline, profit pool analysis, from analysis to product choices, dynamic view — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- Five forces: rivalry, entrants, substitutes, buyer power, supplier power.

- Evidence per force; conclude where profit accrues.

- SWOT only counts when matched into TOWS choices.

- Strategy can shift a force: switching costs, aggregation, distribution.

- Analyse the specific segment and geography, not the whole industry.
- Formula to remember: $\text{Industry attractiveness} = f(\text{rivalry, buyer, supplier, substitutes, entrants}) \;\; \text{each scored on evidence}$
- Decision rule: Every force must change a decision, or the analysis is decoration.

## Sources

- [Porter's five forces — Wikipedia](https://en.wikipedia.org/wiki/Porter%27s_five_forces_analysis)
- [SWOT analysis — Wikipedia](https://en.wikipedia.org/wiki/SWOT_analysis)
- [Harvard Business Review — strategy](https://hbr.org/)
