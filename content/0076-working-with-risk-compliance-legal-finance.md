---
title: working with risk, compliance, legal, finance
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 76
---
# working with risk, compliance, legal, finance

> A6. Stakeholders, leadership and communication [P0/L2]

## Definition

Risk, compliance, legal and finance are control functions: they exist so the company can take profitable risk without breaking laws, licences or its balance sheet. Risk owns credit, fraud, market and operational loss; compliance owns regulatory obligations (KYC/AML, consumer protection, data privacy, record-keeping); legal owns contracts, liability and intellectual property; finance owns unit economics, pricing guardrails, capital and reporting. For a PM, working with them well means bringing them in during problem framing — when design choices are cheap — rather than at launch review, when their only remaining tool is "no".

## Intuition

These teams are not brakes; they are the people who know where the cliff edges are. A PM who treats a compliance review as a toll gate gets slow, defensive answers. A PM who arrives with "here is the customer problem, three design options, and the data each would collect" gets a partner who often finds the fourth option that is both compliant and better. The underlying trade is explicit: every control costs conversion or speed, and every missing control costs expected loss, fines or licence risk. Your job is to price both sides, not to win an argument.

## How it works

Start by mapping obligations to the product surface. For a payments or lending feature, list: who must be verified (KYC tiers), what must be disclosed (fees, APR, cooling-off), what records must be retained and for how long, what must be monitored (transaction monitoring, sanctions screening), and what happens on failure (chargebacks, complaints, regulator reporting). Then design the control into the flow: step-up verification only when risk signals fire, disclosures at the decision point rather than in a PDF, audit logs by default.

Quantify with expected loss: `Expected loss = probability of event × loss given event × exposure`. A fraud control that adds 2% friction to checkout but cuts fraud losses from 40 bps to 25 bps of volume is usually worth it; compute both sides in the same currency. Finance will ask for contribution margin per transaction after interchange, processing, fraud losses, support cost and capital cost — bring that table yourself.

Operating rhythm that works: a named counterpart in each function; a 30-minute weekly or fortnightly clinic during build; decisions recorded in a short memo (options, risks, who accepted residual risk); and launch criteria agreed in writing before build ends, including kill-switch and rollback triggers. Distinguish hard constraints (law, licence condition, scheme rule) from risk appetite (a business choice an accountable executive can change) from preference (how a team is used to doing it). Only the first is non-negotiable.

## Diagram

```text
        [Bring problem early]
            |
            v
        [Risk/compliance/legal/finance]
            |
            v
        [Constraints + options priced]
            |
            v
        [Controls designed in]
            |
            v
        [Launch gate + monitoring]
```

## Worked example (hypothetical)

Hypothetical: a PM proposes raising a wallet top-up limit from ₹10,000 to ₹50,000 for minimally-KYC users. Compliance notes the regulatory cap for that KYC tier is ₹10,000 — a hard constraint, so the proposal as stated is dead. Reframed: one-tap upgrade to full KYC inside the top-up flow, with document capture and liveness check. Risk models fraud/AML exposure; finance models interchange and float. Numbers: 100,000 users hit the cap monthly; 18% complete upgrade when prompted in-flow vs 4% via email; each upgraded user adds a hypothetical ₹60/month contribution. Incremental contribution ≈ 100,000 × (0.18 − 0.04) × ₹60 = ₹840,000/month, against added verification cost of roughly 14,000 × ₹25 = ₹350,000 one-time. The control became the growth feature.

## Comparisons & trade-offs

| Function | Core question | PM artefact that helps |
|---|---|---|
| Risk | What do we lose, how often, how bad? | Loss model, limits, monitoring plan |
| Compliance | Which obligation applies, and how do we evidence it? | Obligation map, disclosure copy, retention plan |
| Legal | Who is liable, under what contract? | Terms draft, partner responsibilities, IP check |
| Finance | Does each unit make money after all costs? | Unit-economics table, sensitivity analysis |

Bringing them in early costs PM time and slows discovery slightly; bringing them in late costs rework, delayed launches and occasionally a product that cannot ship at all. Early almost always wins for regulated features; for unregulated internal tools, a light-touch review is proportionate.

## Failure modes & traps

- Asking "is this allowed?" with no design options — you will get the most conservative answer.
- Confusing a partner bank's policy or a scheme rule with law, and failing to negotiate the negotiable.
- Designing disclosures for legal safety that no user reads, then being surprised by complaints and regulator attention to dark patterns.
- Letting risk thresholds be set by whoever shouts loudest instead of by expected-loss maths and an accountable owner.
- No audit trail: when an incident or regulator query arrives, "the PM decided in a meeting" is not evidence.
- Treating finance review as a pricing rubber stamp rather than testing sensitivity to fraud, churn and cost of capital.

## Interview follow-ups

**Q: Compliance says no to your feature two weeks before launch. What do you do?** A: First establish which kind of no it is: hard legal constraint, risk appetite, or preference. If hard, redesign around it and own the miss on process — they should have been involved earlier. If appetite, quantify the expected loss and the upside, and take it to the accountable executive with both numbers. Never route around a control quietly.

**Q: How do you balance fraud controls against conversion?** A: Price both sides per transaction: friction cost is lost conversion × margin; control benefit is reduced expected fraud loss plus avoided chargeback fees. Use step-up checks targeted at risky segments so most users see no friction, and measure approval rate and fraud bps together on one dashboard.

**Q: What do you bring to a first meeting with legal?** A: The user flow, the data collected and why, who the contracting parties are, where money and liability sit, and the specific decisions I need. Vague briefs produce vague, slow answers.

**Q: How do you handle a control that hurts a metric you own?** A: Report the metric with and without the control's effect, agree the guardrail threshold in advance, and look for design improvements that recover conversion legitimately — better timing, clearer copy, fewer fields — rather than weakening the control.

## Cheat sheet

- Hard constraint vs risk appetite vs preference: only the first is immovable.
- Expected loss = probability × loss given event × exposure; price friction the same way.
- Bring options, not a single design, to control reviews.
- Agree launch criteria, kill-switch and residual-risk owner in writing before build ends.
- Contribution margin must include fraud, support, processing and capital costs.
