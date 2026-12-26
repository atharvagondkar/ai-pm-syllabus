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

## Cheat sheet

- Introduction → growth → maturity → decline; stage is per product-segment.
- Fit first, then scale, then retention/margin, then harvest/migrate.
- Moore's chasm: pragmatists need whole product and references.
- Cash cows fund question marks; sunset dogs deliberately.
