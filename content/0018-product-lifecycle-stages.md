---
title: product lifecycle stages
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 18
---
# product lifecycle stages

> A1. Product fundamentals and discovery [P0/L2]

## Definition

The product lifecycle describes the stages a product passes through in its market: introduction, growth, maturity and decline — a model rooted in marketing theory (Levitt, 1965) and related to Geoffrey Moore's technology adoption lifecycle (innovators, early adopters, early majority, late majority, laggards) and his "chasm" between early adopters and the pragmatic majority. Each stage changes what customers want, what competitors do, which metrics matter, and therefore what the PM should prioritise.

Stage is a property of a product in a segment, not of a company: a payments firm may have a mature card product, a growth-stage UPI product and an introduction-stage lending product simultaneously.

## Intuition

A product is like a person: infancy needs feeding and protection (find fit, few users, high touch), adolescence is growth spurts and awkward scaling, adulthood is strength and routine (optimise, defend, expand), old age is managed decline or reinvention. Giving adult medicine to an infant — heavy process, margin targets — stunts it; treating a mature product like a startup — chasing novelty, ignoring reliability — wastes its cash-generating years.

## How it works / Formal theory

**Introduction:** low sales, high uncertainty, early adopters tolerate rough edges. PM focus: problem validation, PMF signals, reference customers. Metrics: retention of early cohorts, Ellis score, qualitative pull. Spend on learning, not scale.

**Growth:** demand accelerates, competitors enter, the chasm to mainstream buyers demands whole-product completeness (support, integrations, compliance). PM focus: scaling acquisition with sound unit economics, onboarding, reliability, segment expansion. Metrics: growth rate, CAC payback, activation, market share.

**Maturity:** growth slows to market rate, differentiation narrows, price pressure rises. PM focus: retention, expansion revenue, cost-to-serve, platform leverage, adjacent products. Metrics: net revenue retention, churn, gross margin, share of wallet.

**Decline:** demand shrinks due to substitution or regulation. PM focus: harvest cash, reduce investment, migrate customers, sunset gracefully with data export and notice. Metrics: contribution margin, migration rate, support cost per remaining user.

```text
Stage signals: growth rate vs market, new vs repeat revenue mix,
  churn trend, price pressure, competitor entry/exit, support burden
Cash profile: introduction negative, growth reinvested,
  maturity cash-generative, decline harvested
```

The BCG growth-share matrix overlays portfolio choices: stars (growth), cash cows (maturity) fund question marks (introduction); dogs (decline, low share) get divested or sunset.

## Diagram

```text
        [Introduction: find PMF]
            |
            v
        [Growth: scale distribution]
            |
            v
        [Maturity: defend + expand]
            |
            v
        [Decline: harvest / sunset]
            |
            v
        [Reinvest in next curve]
```

## Worked example

Hypothetical: a card-management platform for banks. Introduction (years 1–2): 3 pilot banks, PM lives on-site, success = first bank live and renewing. Growth (years 3–5): 40 banks, competitors appear; PM invests in migration tooling, compliance certifications and a partner ecosystem to cross to conservative banks; CAC payback tracked per segment. Maturity (years 6–9): growth 8% yearly, win rates decided on price and service; PM shifts roadmap to fraud analytics upsell (net revenue retention 112%, hypothetical), automation cutting support cost per bank by 30%, and API platform plays. Decline (year 10+): real-time account-to-account rails erode card volumes in one segment; PM stops new features for that segment, offers migration to the company's A2A product, and manages a 24-month sunset with contractual notice. Same product, four different PM jobs.

## Comparisons & trade-offs

| Stage | Customer | PM priority | Key metric | Biggest risk |
|---|---|---|---|---|
| Introduction | Innovators, early adopters | Fit, references | Cohort retention, Ellis | Building scale before fit |
| Growth | Early majority | Scale, whole product | Payback, activation, share | Reliability/ops collapse, CAC inflation |
| Maturity | Late majority | Retention, expansion, margin | NRR, churn, gross margin | Complacency, disruption from below |
| Decline | Laggards, captive users | Harvest, migrate, sunset | Contribution, migration rate | Stranding customers, reputation |

Trade-off: harvesting maturity funds innovation but starves the core if overdone; over-investing in decline defends revenue that substitution will take anyway.

## Failure modes & traps

- Applying maturity metrics (margin, efficiency) to introduction products, killing them before fit.
- Scaling spend in introduction because growth "looks like" the growth stage; check retention first.
- Missing the chasm: early adopters love vision, pragmatists need references, support and completeness.
- Maturity complacency: optimising the current product while a substitute redefines the job (Christensen's innovator's dilemma).
- Zombie decline products: never sunset, consuming support, security patching and team attention for shrinking revenue.
- One lifecycle for the whole company, misallocating investment across products at different stages.

## Interview follow-ups

**Q1: How do you tell which stage a product is in?** A: Growth rate relative to market, new vs expansion revenue mix, churn and price pressure, competitor behaviour, and who is buying now — pragmatists signal growth/maturity.

**Q2: Roadmap priorities in maturity?** A: Retention and expansion, cost-to-serve automation, platform/API leverage, adjacent jobs for the installed base — funded by, and protecting, the cash engine.

**Q3: When do you sunset a product?** A: When contribution after fully-loaded support and risk cost turns negative or strategically blocking, with a migration path, notice period and data export that protect customers and reputation.

**Q4: What changes crossing the chasm?** A: Buyer psychology: references, whole-product completeness, support and compliance outweigh novelty. Marketing and product both shift to pragmatist proof.

**Q5: Can a declining product be revived?** A: Sometimes via new segment, platform repositioning or regulation change — but demand evidence, not nostalgia, must justify reinvestment.

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="product lifecycle stages diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Introduction</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">educate</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Growth</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">scale</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Maturity</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">optimise</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Decline</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">harvest/exit</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Renewal</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">new S-curve</text>
</svg>

*Figure: product lifecycle stages — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Product lifecycle stages — introduction, growth, maturity, decline — describe shifting PM work, not just sales curves. Introduction: educate a narrow segment, tolerate manual operations, optimise learning speed. Growth: scale acquisition and operations, fight reliability and fraud at volume, expand segments carefully. Maturity: optimise conversion, pricing, cost-to-serve and retention; competitors are feature-complete, so differentiation moves to distribution, trust and ecosystem. Decline: harvest cash, manage migration, or exit gracefully — especially in finance, where wind-down must protect customer funds, records and regulatory obligations.

The S-curve view prevents two errors: applying maturity tactics (cost-cutting, feature parity) to an introduction product that needs evangelism, and applying growth spending to a mature product whose market is saturated. Portfolio management overlays lifecycles: mature products fund introduction bets; the PM question is always which curve each product is on and what evidence says so.

Technology shifts reset lifecycles: a mature rules-based fraud product faces a new S-curve from ML/AI approaches; the incumbent's distribution and data are advantages only if the organisation lets the new curve cannibalise the old. Lifecycle thinking in interviews signals you can match strategy to stage rather than reciting growth tactics universally.

## Second worked example (numerical)

Hypothetical stage diagnosis: market growth 4%/year, your share flat at 22%, acquisition cost rising 15%/year, feature requests mostly parity, churn stable. That is maturity: incremental CAC now buys share from competitors at rising prices. If contribution per user is ₹1,200/year and CAC has risen ₹800 → ₹1,400, payback $$= 1400/(1200/12) = 14 \text{ months}$$ versus 8 months before — shift spend to retention, pricing and cost-to-serve, and fund the next S-curve from margin.

## PM metrics and decisions

**Metrics and decisions:** market growth vs your growth, share trend, CAC trend, retention and pricing power by stage. Decision: match investment type to stage; review portfolio balance so mature cash cows fund introduction bets without starving either.

## Practice questions with solutions

**P1. Growth slowed from 40% to 6%. Panic?**

Solution: Diagnose stage: market saturation, segment exhaustion or product problem. Maturity tactics differ from fixing a broken growth engine.

**P2. When do you kill a declining finance product?**

Solution: When harvest value < maintenance, risk and opportunity cost — with a customer-protection wind-down plan for funds, data and complaints.

**P3. How does AI reset a mature product's lifecycle?**

Solution: It can start a new S-curve (copilots, automation) on top of mature distribution/data; manage cannibalisation deliberately rather than defending the old curve.

## Advanced nuance and decision checklist

Advanced nuance: lifecycle stage is diagnosed per segment and geography, not globally — a product mature in India may be in introduction in Singapore, needing different teams and tactics simultaneously. Decline management in finance includes regulatory wind-down duties: customer communication, fund return, record retention, complaint handling for years after closure. Renewal bets should be funded explicitly from mature-product margin with separate metrics, or they will be starved by maturity optimisation targets. Checklist: stage evidence per segment (market growth, share, CAC trend, pricing power), tactic match, portfolio balance across stages, wind-down obligations understood. Strategy errors often are stage-diagnosis errors in disguise.

## Worked decision scenario

Scenario: a mature card-processing product funds an introduction-stage embedded-lending bet. Maturity team optimises cost-to-serve and retention; introduction team gets learning metrics and tolerance for manual ops. Applying maturity targets to the new bet would kill it; applying introduction spending to the mature product would waste margin. Portfolio reviews keep both honest with stage-appropriate scorecards.

Deeper cut — lifecycle and pricing: introduction products price for learning and reference customers, sometimes below cost with explicit subsidy budgets and expiry. Growth products price for share while watching CAC payback deteriorate as early adopters exhaust. Maturity products defend price through bundling, switching costs and service quality rather than feature races. Decline products raise price to remaining dependent users only within ethical and regulatory bounds — in finance, exploiting locked-in customers invites intervention. Each stage also changes the team: introduction needs generalists comfortable with ambiguity, growth needs operators who scale systems, maturity needs optimisers, decline needs disciplined wind-down management. Hiring and incentives that ignore stage produce predictable conflict: growth hackers in a maturity product burn margin, optimisers in an introduction product strangle learning. In interviews, always ask which stage the product is in and what evidence supports that diagnosis; the answer predicts whether your skills match the actual job.

## Cheat sheet

- Introduction → growth → maturity → decline; stage is per product-segment.
- Fit first, then scale, then retention/margin, then harvest/migrate.
- Moore's chasm: pragmatists need whole product and references.
- Cash cows fund question marks; sunset dogs deliberately.

## Sources

- [Harvard Business Review — product life cycle concept](https://hbr.org/)
- [SVPG — product strategy across stages](https://www.svpg.com/)
- [McKinsey — portfolio and growth strategy](https://www.mckinsey.com/)
