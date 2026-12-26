---
title: product-market fit (definition, signals, false signals)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 4
---
# product-market fit (definition, signals, false signals)

> A1. Product fundamentals and discovery [P0/L2]

## Definition

Product-market fit (PMF) is the degree to which a product satisfies a strong, specific market demand: a defined segment of customers repeatedly uses it, retains, pays (or otherwise sustains the business model) and would be genuinely disappointed if it disappeared. Marc Andreessen's 2007 formulation — being in a good market with a product that can satisfy it — emphasises that market quality dominates: in a great market, demand pulls product out of the startup. PMF is not a binary event or a launch milestone; it is segment-specific, degree-based, and can be lost when markets, competitors or platforms shift.

Sean Ellis's survey operationalised one signal: ask active users "How would you feel if you could no longer use this product?" and treat roughly 40% answering "very disappointed" as a strong indicator, based on his work with startups that went on to grow.

## Intuition

PMF feels like a boulder rolling downhill: you push less, it accelerates. Customers complain when it is down, pull it into new teams, tolerate rough edges and missing features because the core value is scarce. Without fit, every sale is uphill: long cycles, discounting, churn, and feature requests that never converge. The classic diagnostic is retention shape, not applause.

## How it works / Formal theory

Assess PMF on converging evidence, never one metric:

1. **Retention curves flatten.** Cohort retention that decays to a stable plateau (rather than zero) indicates a core of users for whom value recurs. A consumer product retaining, say, 25–30% of a cohort at month 6 with a flat tail is a very different animal from one decaying 100 → 40 → 18 → 7 → 2 (illustrative shapes, hypothetical).
2. **Ellis score** at or above ~40% "very disappointed" among active users in the target segment.
3. **Organic pull:** word-of-mouth share of new users rising, sales cycles shortening, win rates improving without heavier discounting.
4. **Engagement depth:** core action frequency per active user stable or rising as cohorts scale, not diluting.
5. **Unit economics:** payback period and LTV/CAC improving as retention compounds; PMF with negative contribution margin is a charity, not a business, unless deliberately subsidised with a path out.

```text
Ellis score = "very disappointed" / all survey respondents (active users)
Retention plateau > 0  =>  a segment finds recurring value
PMF(segment A) does not imply PMF(segment B)
```

Superhuman's published approach segmented the Ellis score by persona and built only for the high-scoring segment, lifting its score from 22% to 58% over iterations — a reminder to measure fit per segment, not blended.

## Diagram

```text
        [Active users retain?]
            |
            v
        [Ellis 'very disappointed']
            |
            v
        [Willingness to pay?]
            |
            v
        < Organic pull / word of mouth >
            |
            v
        [PMF signal (segment-level)]
```

## Worked example

Hypothetical: an invoicing tool for freelancers surveys 412 weekly-active users; 173 say "very disappointed" if it vanished: 42% Ellis score. Cohort retention: month 1 58%, month 3 41%, month 6 36%, month 9 34% — flattening, suggesting a retained core. But segmenting shows solo freelancers score 51% with flat retention, while small agencies score 19% and churn by month 3. Paid acquisition CAC is ₹1,900, average monthly gross profit per user ₹260, so payback is about 7.3 months against a median lifetime beyond 12 months for the solo segment (all hypothetical). Conclusion: real but narrow PMF. Strategy: double down on solo freelancers, stop building agency multi-seat features, revisit agencies later with a different product motion.

## Comparisons & trade-offs

| Signal | Genuine PMF | False signal |
|---|---|---|
| Growth | Organic/referral share rising | Growth bought with ads, discounts, incentives |
| Retention | Curve flattens above zero | High signups, cohorts decay to ~0 |
| Revenue | Renewals, expansion, low discounting | One large logo, prepaid multi-year masking churn |
| Feedback | "Don't take it away", pull into new teams | Polite praise, awards, press, waitlist size |
| Sales | Shortening cycles, inbound RFPs | Founder-led heroic deals, custom builds per client |

Trade-off: chasing a bigger segment before fit in a narrow one dilutes the product; staying narrow too long caps the market. The sequence is usually wedge first, expand from strength.

## Failure modes & traps

- Surveying the wrong population: Ellis score among all signups (including dormant) understates; among hand-picked fans overstates. Survey active users in the target segment.
- Incentive-driven retention: cashback or free credits keep users "active" until subsidies stop; measure unsubsidised cohorts.
- Vanity launch spike: press signups mistaken for demand; watch week-4 retention of that cohort.
- Blended averages: one segment with fit hides two without; always segment retention and Ellis score.
- Declaring PMF then scaling spend: if payback exceeds cash runway, growth accelerates death.
- Assuming fit is permanent: platform shifts, regulation or a better-funded competitor can erode it; re-measure after major changes.

## Interview follow-ups

**Q1: How would you measure PMF for a B2B SaaS product?** A: Logo and revenue retention by cohort and segment, Ellis-style survey of champion users, expansion rate, sales cycle length and win rate trend, plus qualitative "what would you do if we shut down?" answers.

**Q2: Retention is strong but growth is flat. PMF?** A: Possibly fit in a niche with weak distribution. That is a go-to-market problem, not necessarily a product problem; test channels and referral mechanics before rebuilding features.

**Q3: Ellis score is 28%. What next?** A: Segment respondents, find the highest-scoring persona, interview them for the must-have benefit, interview the disappointed-but-not-very group for blockers, and build the roadmap from that gap — the Superhuman playbook.

**Q4: Can you have PMF with negative unit economics?** A: Demand fit yes, business fit no. Unless there is a credible path — pricing power, cost curve, adjacent revenue — scaling just loses money faster.

**Q5: When do you scale acquisition spend?** A: When retention plateaus, payback is comfortably inside runway, and marginal CAC at higher spend still clears LTV with margin for error.

## Cheat sheet

- PMF: specific segment, repeated use, retention plateau, would-be-disappointed users.
- Ellis benchmark ≈40% "very disappointed" among active target users.
- Segment everything; blended numbers hide the truth.
- False signals: bought growth, incentives, press, one big logo, polite praise.
