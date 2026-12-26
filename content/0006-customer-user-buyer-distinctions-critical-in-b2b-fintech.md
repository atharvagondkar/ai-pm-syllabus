---
title: customer/user/buyer distinctions (critical in B2B fintech)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 6
---
# customer/user/buyer distinctions (critical in B2B fintech)

> A1. Product fundamentals and discovery [P0/L2]

## Definition

In B2B products the person who **uses** the product daily, the person who **buys** it, and the organisation that is the **customer** are often three different parties. The user feels usability and workflow fit. The buyer (economic buyer) signs, owns budget and judges ROI, risk and vendor viability. Around them sit influencers and gatekeepers: champions who sell internally, IT/security reviewers, procurement, compliance and risk officers who can veto, and end beneficiaries who never log in. In B2B fintech this cast is larger still: a payments product may be used by a merchant's cashier, bought by its CFO, approved by its bank's risk team, regulated by a central bank, and experienced by the shopper who pays.

Product decisions that optimise for only one party fail: delightful for users but unbuyable, or sold to executives and abandoned by staff.

## Intuition

Selling a school-management system: teachers use it, the principal buys it, parents experience it, the trust's finance head approves it. A demo that thrills the principal with analytics dashboards means nothing if teachers find attendance entry slower than the register and quietly revert. Conversely, teachers loving a free tool does not create budget. You need a value story per party, and you must know whose "no" is fatal at each stage.

## How it works / Formal theory

Map the buying centre before building: for each party record job, success metric, veto power, and what evidence convinces them. Classic B2B roles (from Miller Heiman / MEDDPICC-style qualification): Economic Buyer (budget), Champion (internal seller), User Buyer (judges daily fit), Technical Buyer (integration, security), Coach (guides you), plus procurement and legal as process owners. MEDDPICC adds Metrics, Decision criteria/process, Paper process, Identified pain, Champion, Competition — a checklist that forces you to name these people, not just the company.

```text
Deal probability ~ f(champion strength, economic buyer access,
  user pull, technical/compliance clearance, paper-process speed)
Adoption after sale ~ f(user workflow fit, training, switching cost)
Renewal ~ f(buyer ROI evidence, user retention, risk incidents)
```

Fintech adds regulated parties: the licensed entity carrying liability, the sponsor bank, KYC/AML reviewers, auditors. Their requirements (data residency, audit trails, approval workflows, segregation of duties) are product requirements, not paperwork. A maker-checker flow that slows a user by 20 seconds may be exactly what the risk buyer is paying for.

Segment by party when measuring: user activation and task success; buyer metrics like cost per transaction, reconciliation hours saved, fraud basis points; gatekeeper metrics like audit findings and time-to-approve.

## Diagram

```text
[B2B account]
  +-- [Buyer: budget + contract]
  +-- [User: daily workflow]
  +-- [Customer: value + renewal]
  +-- [Champion / blocker / admin]
```

## Worked example

Hypothetical: a payout platform sells to mid-size marketplaces. Users are finance-operations executives running 4,000 payouts a day; they want bulk upload, failure reasons in plain language, and one-click retry. The buyer is the CFO, who cares about payout success rate (currently 91%), cost per successful payout (₹18, hypothetical) and working-capital timing. The gatekeepers are the marketplace's compliance head and its sponsor bank, requiring beneficiary penny-drop verification, sanctions screening and a full audit log. The champion is the Head of FinOps, whose team works weekends on failures. A roadmap that only adds user conveniences stalls in compliance review; one that only adds controls gets bought and then bypassed via spreadsheets. The winning release pairs retry-with-reason-codes (user), a success-rate and cost dashboard (buyer), and exportable audit trails (gatekeeper) — and the sales deck leads with CFO numbers while onboarding trains FinOps.

## Comparisons & trade-offs

| Party | Cares about | Evidence that convinces | Product surface |
|---|---|---|---|
| User | Speed, clarity, fewer errors | Task time, error rate, pilot usage | Daily workflow UI/API |
| Economic buyer | ROI, risk, total cost | Payback maths, references, pricing clarity | Dashboards, reports, contract terms |
| Champion | Internal credibility, team pain | Before/after metrics they can present | Shareable results, roadmap confidence |
| IT/security | Integration, data, access control | SOC 2/ISO, SSO, pen-test, DPA | Admin, APIs, audit logs |
| Compliance/risk | Regulatory exposure | Controls mapping, maker-checker, screening | Approval flows, evidence exports |
| End beneficiary | Trust, speed, clarity | Success rate, receipts, support | Checkout, notifications |

Trade-off: every control added for gatekeepers taxes user speed; every shortcut for users raises buyer risk. Name the exchange explicitly in specs.

## Failure modes & traps

- Building for the demo audience: executive dashboards nobody opens, while daily users churn.
- No economic-buyer access: a friendly user champion with no budget; the deal dies at quarter-end. Qualify who signs.
- Ignoring the paper process: security review, vendor onboarding and legal redlines can take 6–12 weeks in banking (typical ranges vary); plan launch dates around them.
- One-size pricing: charging per user when value scales per transaction, or vice versa, misaligns buyer ROI.
- Treating compliance as friction: in fintech the control *is* part of the product; removing it can make the product unsellable to regulated buyers.
- Measuring only account-level metrics: usage concentrated in one team while the buyer's whole org was the promise; renewal risk hides.

## Interview follow-ups

**Q1: Users love it, but deals stall. Diagnosis?** A: Likely no economic-buyer value story or a gatekeeper veto. Check stage-by-stage conversion, who attended late-stage meetings, and whether security/compliance review started early or ambushed the close.

**Q2: How do you prioritise user vs buyer requests?** A: Map each to the metric it moves — adoption, revenue, renewal, risk — and to the party who can kill the deal or the renewal. Sequence so both a user win and a buyer-visible win land each quarter.

**Q3: Who do you interview in B2B discovery?** A: All three: users for workflow truth, buyers for ROI and decision criteria, gatekeepers for constraints. Interviewing only users produces lovable, unbuyable products.

**Q4: What changes in fintech specifically?** A: Regulated liability, sponsor-bank oversight, KYC/AML, auditability and data rules become first-class requirements; trust and reversibility outrank novelty.

**Q5: How do you find the real buyer?** A: Ask the champion who signs, whose budget, what happens if nothing changes, and request a short meeting to validate success metrics. Reluctance to introduce you is itself data.

## Cheat sheet

- User ≠ buyer ≠ gatekeeper; map all three plus champion and beneficiary.
- MEDDPICC: Metrics, Economic buyer, Decision criteria/process, Paper process, Pain, Champion, Competition.
- Sell ROI to buyers, workflow fit to users, controls to risk/compliance.
- Renewal = buyer evidence + user retention + no risk surprises.
