---
title: growth loops vs funnels
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 60
---
# growth loops vs funnels

> A5. Strategy, business and growth [P0/L2]

## Definition
A growth funnel models linear progression — awareness, acquisition, activation, retention, revenue, referral (AARRR) — where each stage loses a fraction of users. A growth loop is a closed system where output of one cycle becomes input to the next: users create content that attracts users, transactions generate data that improves the product, revenue funds acquisition. Loops compound; funnels leak. Mature growth thinking identifies the dominant loop, its conversion rates, and its cycle time.

## Intuition
Funnels optimise conversion at each step but require constant external fuel — ad spend, sales effort — because nothing recycles. Loops reinvest: every cohort makes the next cohort cheaper or the product better. The strategic question shifts from "how do we fill the top?" to "what does usage produce that produces more usage, and how fast does it cycle?"

## How it works / Formal theory
Loop arithmetic:

```
Loop gain per cycle = product of step conversion rates
e.g. 100 users -> 30 invite -> 12 join -> 8 activate -> 8 new users
     who invite... viral coefficient K = invites per user x conversion
K > 1: self-sustaining (rare); K = 0.3: each paid user yields 1/(1-0.3)
     = 1.43 total users, cutting effective CAC by ~30%
Cycle time matters: same K weekly compounds far faster than quarterly
```

Loop types: viral/referral loops, content loops (user-generated content indexed by search), marketplace liquidity loops (supply attracts demand attracts supply), data loops (usage improves models, improving retention), and paid loops (revenue reinvested in acquisition where LTV exceeds CAC). Funnels remain the right diagnostic inside a loop step — activation conversion, for instance — so the models complement rather than compete. Loop health metrics: K or reinvestment rate, cycle time, and saturation signals as the addressable audience depletes.

## Diagram

```text
        [User gets value]
            |
            v
        [Creates artefact / invite]
            |
            v
        [New user arrives]
            |
            v
        [New user gets value]
            |
            v
        [Loop gain compounds]
            ^
            +---- repeat (with updated evidence/state)
```

## Worked example
Hypothetical: a design-tool product's sharing loop: 100 active users share 45 files publicly; those files draw 900 viewers; 6% sign up (54); 40% activate (about 22 new active users). K ≈ 0.22 per cycle of roughly two weeks. Paid acquisition still drives growth, but effective CAC falls about 22% because each paid cohort regenerates a fifth of itself. Improving viewer-to-signup conversion from 6% to 8% lifts K to 0.29 — worth more than equivalent ad spend because it compounds every cycle. The team therefore staffs the sharing surface as a growth feature, not a collaboration afterthought.

## Comparisons & trade-offs
| Dimension | Funnel | Loop |
|---|---|---|
| Shape | Linear, leaky | Closed, compounding |
| Fuel | External spend/effort | Output recycled as input |
| Key metrics | Stage conversion | K, cycle time, saturation |
| Optimisation | Biggest leak | Weakest loop step, faster cycle |
| Failure mode | Rising CAC at saturation | Loop stalls if one step breaks |
| Example | Ad -> signup -> paid | Users create content -> search -> users |

## Failure modes & traps
- Calling any referral programme a loop when K is 0.02 and cycle time is a year; arithmetic, not labels.
- Optimising funnel top while activation leaks, pouring water into a broken bucket.
- Loops that degrade quality — spammy invites, low-grade content — borrowing growth from trust.
- Ignoring saturation: early K in a dense community falls as the audience exhausts.
- Data loops claimed where more data does not measurably improve the product.

## Interview follow-ups
**Q1. Funnel or loop for this product?** Map how usage could produce new usage; if no credible recycling exists, run funnel discipline and build loop assets deliberately.
**Q2. K is 0.4. Good?** Strong amplifier: effective CAC cut by about a third; below 1 still needs external fuel.
**Q3. How do you speed a loop?** Shorten cycle time — instant sharing, faster indexing, quicker time-to-value — often beats raising conversion.
**Q4. Marketplace loop metrics?** Liquidity: match rate, time to first transaction, supply/demand balance by segment and geography.
**Q5. When do loops turn negative?** Congestion, spam, fraud, or quality dilution where growth degrades the experience driving it.

## Signals & measurement
Instrument each loop step as a funnel with its own conversion and cycle-time distribution, then review the product of conversions monthly. Watch for loop decay: invite acceptance falling, content indexing slowing, marketplace match rate dropping in new geographies. Compare loop investment returns against paid acquisition using effective CAC so budget debates stay honest. Also monitor negative externalities per cycle — spam reports, low-quality content share, fraud rate — with thresholds that pause optimisation of volume until quality recovers. A loop is an asset on the balance sheet of growth; manage its yield and its depreciation.

## PM practice notes
Draw your loop with real conversion numbers per step and update them monthly; the weakest step is usually obvious once quantified. Assign an owner to loop health the way funnels have owners, and instrument cycle time explicitly. Protect loop quality with guardrails — invite acceptance rate, content quality, fraud rate — so growth mechanics do not consume trust. In planning, compare a loop improvement against paid spend on equal terms using effective CAC; compounding usually wins and deserves the headcount.

## Cheat sheet
- Funnels leak and need fuel; loops recycle output into input.
- K = invites per user x conversion; total users = paid / (1−K).
- Cycle time compounds as powerfully as conversion.
- Loop types: viral, content, liquidity, data, paid reinvestment.
- Guard loop quality; spam growth borrows from trust.
