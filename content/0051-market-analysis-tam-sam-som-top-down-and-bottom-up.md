---
title: market analysis (TAM/SAM/SOM top-down and bottom-up)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 51
---
# market analysis (TAM/SAM/SOM top-down and bottom-up)

> A5. Strategy, business and growth [P0/L2]

## Definition
Market analysis estimates the revenue opportunity for a product using three nested quantities. TAM (total addressable market) is annual revenue if every plausible customer bought. SAM (serviceable addressable market) is the slice reachable given geography, segment, regulation, and product scope. SOM (serviceable obtainable market) is the share realistically capturable in a defined period given competition, channels, and capacity. Top-down sizing starts from published industry totals and applies filters; bottom-up builds from unit counts times price.

## Intuition
The numbers matter less than the assumptions exposed. A TAM figure is an argument about who the customer is, what they pay, and how often — dressed as arithmetic. Investors and executives probe the filters, not the headline: why this segment, why this price, why this share in three years. Bottom-up estimates are harder to inflate because each multiplier can be checked against something observable.

## How it works / Formal theory
Bottom-up template:

```
TAM = number of target customers x annual revenue per customer
SAM = TAM x fraction in served geography/segment/regulatory scope
SOM = SAM x realistic share (from channel capacity, win rates, sales cycle)
Example: 400k merchants x $600/yr = $240M TAM
         35% in launch countries -> $84M SAM
         4% share in 3 years    -> $3.4M SOM (revenue, year 3)
```

Top-down cross-check: start from an industry report total, apply segment and geography percentages, and require the two methods to land within a defensible factor — if they differ by 10x, an assumption is wrong somewhere. Sanity checks include revenue per customer versus observed willingness to pay, implied market share versus the largest incumbent, and growth rate versus the underlying driver (merchant count, transaction volume). For transaction businesses, size on volume times take rate, and state gross merchandise value separately from revenue to avoid inflating by two orders of magnitude. Present ranges with named sensitivities rather than single-point false precision.

## Diagram

```text
    \----------------- TAM: all target customers ------------------/    
                                   v                                    
          \------------ SAM: served geo/segment -------------/          
                                   v                                    
                \------- SOM: obtainable share --------/                
                                   v                                    
                      \ Bottom-up channel check -/                      
```

## Worked example
Hypothetical: expense-management software for companies of 50–500 employees in Southeast Asia. Bottom-up: roughly 180,000 such companies; price $8 per employee monthly at average 120 employees gives about $11,500 per company yearly, but realistic seat penetration of 40% reduces this to $4,600. TAM ≈ $830M. SAM restricts to three launch countries and English-first product: 45%, about $370M. SOM assumes 2% share by year three given two funded competitors: roughly $7.4M annual revenue. Top-down check: regional SaaS spend reports imply a similar order of magnitude. The sensitivity that matters most is seat penetration; halving it halves everything, so the team validates it in pilot accounts first.

## Comparisons & trade-offs
| Method | Strength | Weakness |
|---|---|---|
| Top-down | Fast, uses published data | Filter percentages easily gamed |
| Bottom-up | Auditable assumptions | Needs unit data, slower |
| Value-based | Ties price to customer value | Value estimates speculative |
| Analogous market | Grounds share assumptions | Analogies may not transfer |
| Volume x take rate | Natural for payments | GMV confused with revenue |

## Failure modes & traps
- TAM defined as an entire industry ("global payments is $2 trillion") with no path to the product's slice.
- SOM share asserted without channel capacity: 10% share with two salespeople and a nine-month cycle.
- Price assumed at list while discounts and seat penetration quietly halve realised revenue.
- Double counting customers across segments or geographies in the unit build.
- Static sizing for a market whose driver is growing or shrinking double digits yearly.

## Interview follow-ups
**Q1. Size the market for X, live.** Define customer, count units, price from value or comparables, apply geography and segment filters, then a share grounded in channels; narrate assumptions as you go.
**Q2. Top-down and bottom-up disagree 5x. What now?** Find the divergent assumption — usually unit count or price — and test it against an observable source.
**Q3. Why do investors distrust TAM slides?** Because filters are chosen to flatter; credibility comes from bottom-up builds and honest SOM.
**Q4. How does pricing change sizing?** Revenue TAM scales with price, but adoption falls; present price scenarios, not one point.
**Q5. Sizing a brand-new category?** Use value created per customer and analogous adoption curves; widen ranges and say why.

## Signals & measurement
Refresh sizing assumptions as actuals arrive: realised price, penetration, win rates, and channel capacity replacing estimates. Track which assumption the answer is most sensitive to and direct research there. A sizing model that is never updated becomes a fundraising artefact rather than a planning tool; the quarterly refresh is what keeps expansion sequencing honest.

## PM practice notes
Keep the sizing model alive: revisit unit counts, realised price, and share quarterly as actuals replace assumptions, and track which assumption moved the answer most. Use SAM to sequence expansion — the next geography or segment is the one whose incremental SAM justifies localisation and compliance cost. In roadmap debates, SOM discipline prevents building enterprise features for a segment whose obtainable revenue cannot repay them. When presenting, show the build in one table; an audience that can see the multipliers argues about the right things.

## Cheat sheet
- TAM all plausible customers, SAM reachable slice, SOM capturable share.
- Bottom-up: units x price x penetration; cross-check top-down.
- Payments: volume x take rate; never present GMV as revenue.
- SOM must respect channel capacity and sales-cycle length.
- Ranges with named sensitivities beat single-point precision.
