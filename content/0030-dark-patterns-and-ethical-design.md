---
title: dark patterns and ethical design
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 30
---
# dark patterns and ethical design

> A2. Product sense, design and UX [P0/L2]

## Definition

Dark patterns (Harry Brignull, 2010; now often "deceptive patterns") are interface designs that trick or manipulate users into actions they would not choose with clear information: subscribing, paying more, surrendering data, or failing to cancel. Ethical design is the opposite discipline: informed consent, honest pricing, symmetric choices, and respect for user autonomy, even when manipulation would lift short-term metrics. Regulators have moved from guidance to enforcement: the EU Digital Services Act bans dark patterns, the US FTC has fined companies over deceptive subscriptions, and India's consumer-protection and DPDP frameworks address misleading design and consent.

For a PM, this is risk management as much as ethics: dark patterns create regulatory exposure, refund and chargeback costs, app-store rejection, press damage and churn that outlasts the conversion they bought.

## Intuition

A good shopkeeper puts prices on shelves and lets you leave. A dark-pattern shop hides prices until the till, makes the exit door look like a wall, and signs you up for a subscription when you thought you bought one item. It works once per customer. Products, unlike tourist traps, need the same customer to return monthly — manipulation is a loan taken against retention at a punishing rate.

## How it works / Formal theory

Brignull's taxonomy, with finance-flavoured examples:

- **Sneaking:** hidden costs at checkout, drip pricing, pre-ticked add-ons (insurance, priority service) in a loan flow.
- **Urgency/scarcity:** fake countdown timers, "only 2 left" that resets, pressure to accept a credit offer before reading terms.
- **Misdirection:** confirm-shaming ("No, I hate saving money"), visual hierarchy hiding the decline option, disguised ads.
- **Obstruction:** roach motel — easy to subscribe, cancellation requires calling during office hours; buried grievance paths.
- **Forced action:** creating an account or granting contacts permission to see a price; consent bundled with unrelated purposes.
- **Trick wording:** double negatives in consent toggles, "uncheck to not receive" constructions.
- **Bait and switch:** advertising one rate, delivering another with conditions in fine print.

```text
Ethical test (apply before shipping):
1. Would users choose this if the design were fully transparent?
2. Is declining as easy as accepting (symmetry of clicks/effort)?
3. Is total cost visible before commitment?
4. Can users undo/cancel as easily as they joined?
5. Would we defend this screen to a regulator and a journalist?
```

Consent quality under DPDP/GDPR-style rules: freely given, specific, informed, unambiguous — pre-ticked boxes and bundled consent fail. A/B tests that "win" via confusion show up later as refunds, complaints and churn; extend measurement windows before declaring victory.

## Diagram

```text
        [Design nudges a choice]
            |
            v
        [Clear info + easy refusal?]
            |
            v
        [Consent specific + unticked?]
            |
            v
        < Cancel as easy as join? >
            |
            v
        [Ethical design / dark pattern]
```

## Worked example

Hypothetical: a lending app pre-ticks a ₹499 "credit protection" add-on, shows EMI prominently but total repayment in grey small print, and requires a phone call to cancel the add-on. Conversion to disbursed loans rises 6% in a two-week test. Over 90 days, however: add-on refund requests reach 18% of borrowers, app ratings drop from 4.3 to 3.8, complaint volume triples, and a regulator's advertising review flags the total-cost presentation (hypothetical). Redesign: add-on unticked with plain-language explanation, total repayment beside EMI in equal size, one-tap cancellation. Conversion settles 2% below the dark version but 8% above the original honest baseline once trust copy is added, refunds fall below 2%, and ratings recover. The dark pattern bought six points for a fortnight and billed the company for a year.

## Comparisons & trade-offs

| Tactic | Short-term gain | Long-term cost |
|---|---|---|
| Pre-ticked add-ons | Attach-rate lift | Refunds, complaints, regulatory action |
| Drip pricing | Checkout starts | Abandonment, distrust, price-comparison loss |
| Roach-motel cancellation | Retained subscribers | Chargebacks, FTC/regulator fines, press |
| Confirm-shaming | Opt-in lift | Brand damage, screenshots that travel |
| Fake urgency | Faster decisions | Learned distrust of all your timers |
| Honest design | Slower initial conversion | Retention, referrals, regulatory safety |

Trade-off is real: ethical design can cost measurable short-term conversion. The PM's job is to price the full horizon — churn, refunds, support, fines, reputation — not the two-week test window.

## Failure modes & traps

- "Everyone does it" as justification; enforcement and press select visible offenders.
- A/B test windows too short to see refunds and churn; declare wins that reverse.
- Dark patterns by accident: inherited templates, growth-team experiments nobody reviewed for consent quality.
- Asymmetric effort: one tap to buy, five screens and a call to cancel.
- Fine-print honesty: technically disclosed, practically hidden — regulators judge the overall impression.
- Targeting vulnerability: pressure tactics on financially stressed users, the fastest route to sanctions and headlines.

## Interview follow-ups

**Q1: A growth experiment using pre-ticked add-ons wins. Ship it?** A: No — check consent validity, refund and complaint impact over a longer window, and regulatory exposure. Redesign honestly and test whether clear value presentation recovers conversion.

**Q2: How do you spot dark patterns in a teardown?** A: Walk the taxonomy: sneaking, urgency, misdirection, obstruction, forced action, trick wording; test symmetry of accept vs decline and total-cost visibility.

**Q3: Persuasion vs manipulation line?** A: Persuasion informs and respects refusal; manipulation hides, pressures or obstructs. If transparency would kill the tactic, it is manipulation.

**Q4: Stakeholder demands a roach-motel cancellation. Response?** A: Price the full cost — chargebacks, complaints, regulatory risk, rating damage — propose honest retention offers at cancellation instead, and escalate with evidence if pressed.

**Q5: Ethical design in AI products?** A: Disclose AI involvement where material, honest capability claims, consent for data use, easy opt-outs, and no anthropomorphic pressure to keep users engaged or spending.

## Cheat sheet

- Dark patterns: sneaking, fake urgency, misdirection, obstruction, forced action, trick wording.
- Tests: transparency, symmetry of decline, total cost upfront, easy undo.
- Short-term conversion bought with trust repays as churn, refunds, fines.
- Consent must be free, specific, informed, unambiguous — no pre-ticked boxes.
