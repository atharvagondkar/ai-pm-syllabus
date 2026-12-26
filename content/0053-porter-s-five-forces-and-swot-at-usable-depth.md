---
title: Porter’s five forces and SWOT at usable depth
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 53
---
# Porter’s five forces and SWOT at usable depth

> A5. Strategy, business and growth [P0/L2]

## Definition
Porter's five forces analyse industry profitability through competitive rivalry, threat of new entrants, threat of substitutes, bargaining power of buyers, and bargaining power of suppliers. SWOT inventories internal strengths and weaknesses against external opportunities and threats. Used properly, five forces explain where profit pools sit and whether a market is structurally attractive; SWOT organises what a specific firm should do about its position. Both fail when filled with generic adjectives instead of evidence.

## Intuition
Two industries with identical growth can have opposite economics: one where buyers are fragmented and switching is painful, another where a platform owner sets prices and rivals compete margins to zero. Five forces force that structural question before product enthusiasm. SWOT's value is matching: a strength only matters if it addresses an opportunity or neutralises a threat; lists that never combine into choices are decoration.

## How it works / Formal theory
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

## Diagram

```text
[Industry attractiveness]
  +-- [5 forces: rivalry, entrants,]
  +-- [substitutes, buyer/supplier power]
  +-- [SWOT: internal vs external]
  +-- [Implication -> roadmap bets]
```

## Worked example
Hypothetical: analysing merchant acquiring for small businesses. Rivalry strong (many acquirers, low differentiation on price), buyer power moderate (fragmented merchants but easy switching), supplier power strong (schemes set interchange and rules), entrants moderate (licensing and risk capability are barriers, but aggregators lower them), substitutes growing (account-to-account payments, wallets). Conclusion: pure processing margins compress; profit migrates to software, risk services, and embedded finance around the transaction. A SWOT for one acquirer — strength in vertical software, weakness in brand, opportunity in embedded lending, threat from platform entrants — yields the matching strategy: deepen vertical software and lending rather than cut processing price.

## Comparisons & trade-offs
| Tool | Question answered | Limitation |
|---|---|---|
| Five forces | Is this industry structurally profitable? | Static, industry-level |
| SWOT/TOWS | What should this firm do? | Easily becomes adjective lists |
| PESTLE | Macro forces shaping the market | Too broad for product choices |
| Value chain analysis | Where margin is created/captured | Data-hungry |
| Competitor teardown | What rivals offer and charge | Misses structural power |

## Failure modes & traps
- SWOT entries like "strong team" and "growing market" with no evidence or implication.
- Analysing forces at the wrong level: "fintech" instead of the specific segment and geography served.
- Ignoring substitutes outside the category, such as spreadsheets or cash.
- Treating forces as fixed; strategy often aims to shift one, for example raising switching costs.
- Completing the framework and changing no decision — analysis as ritual.

## Interview follow-ups
**Q1. Apply five forces to food delivery.** Rivalry intense, buyer power high (low switching), supplier power in restaurants and riders, substitutes home cooking and direct ordering; profit pools are thin, hence fees and ads.
**Q2. SWOT versus five forces?** Five forces reads the industry structure; SWOT reads the firm's position within it; use forces first, then match.
**Q3. How can a product shift a force?** Raise switching costs, aggregate fragmented buyers, build distribution, or secure scarce supply exclusively.
**Q4. Biggest misuse of SWOT?** Unweighted, unevidenced lists never combined into choices.
**Q5. When is a market unattractive despite growth?** When buyers or suppliers capture the value and rivalry passes efficiency gains to customers as lower prices.

## Signals & measurement
Revisit the analysis when structural facts move: new regulation, a platform entrant, substitute price-performance crossing thresholds, or buyer consolidation. Between reviews, monitor the indicators named in your scoring — rival pricing behaviour, entrant funding, switching rates — so the next assessment starts from evidence. The test of the exercise remains decision impact: if no roadmap, pricing, or partnership choice changed because of the analysis, it was ritual, and the next iteration should be shorter and sharper.

## PM practice notes
Keep the analysis to one page with evidence per force and a stated implication; length invites filler. Revisit when a structural fact changes — new regulation, a platform entrant, a substitute crossing price-performance thresholds — rather than on a calendar ritual. In roadmap terms, tag major bets with the force they shift, which gives executives a portfolio view of whether the product is building structural advantage or merely adding features. Teach the team the vocabulary; shared structural language improves everyday prioritisation arguments.

## Cheat sheet
- Five forces: rivalry, entrants, substitutes, buyer power, supplier power.
- Evidence per force; conclude where profit accrues.
- SWOT only counts when matched into TOWS choices.
- Strategy can shift a force: switching costs, aggregation, distribution.
- Analyse the specific segment and geography, not the whole industry.
