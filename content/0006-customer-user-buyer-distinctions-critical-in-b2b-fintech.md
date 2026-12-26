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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="customer/user/buyer distinctions (critical in B2B fintech) diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Buyer</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">pays</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">User</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">operates</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Beneficiary</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">gains</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Risk owner</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">vetoes</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Champion</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">sells inside</text>
</svg>

*Figure: customer/user/buyer distinctions (critical in B2B fintech) — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

In consumer products buyer, user and beneficiary are usually the same person; in B2B fintech they split, and confusing them kills deals and products. Example: a corporate payments platform — the CFO (economic buyer) cares about cost, control and audit; accounts-payable staff (users) care about speed and not re-keying invoices; suppliers (beneficiaries) care about being paid on time with remittance data; treasury/risk (veto holders) care about fraud, limits and segregation of duties; an internal champion sells it through procurement. A product delightful for AP staff but lacking audit trails dies in risk review; a product perfect for the CFO but painful daily dies in adoption, then renewal.

Each role needs its own value proposition, evidence and metrics, and discovery must interview each separately — buyers describe the job they fund, users reveal workarounds, risk owners reveal non-negotiable controls. Pricing follows the buyer (per entity, per transaction, platform fee), onboarding follows the user, and compliance evidence follows the veto holder. Sales cycles stall when the PM arms the champion with user-delight material but no ROI or risk pack for the other roles.

AI features sharpen this: an AI reconciliation copilot's buyer wants headcount leverage, users want trust and override control, risk wants auditability of every auto-match, and auditors want reproducibility. Designing only for the demo audience — usually the buyer — is the classic enterprise AI failure.

## Second worked example (numerical)

Hypothetical deal maths: platform fee ₹18 lakh/year. Buyer ROI: AP team of 6 processing 4,000 invoices/month at 9 minutes each = 600 hours/month; automation to 3 minutes saves 400 hours ≈ ₹2.4 lakh/month at ₹600/hour loaded, payback under 8 months. But if user adoption reaches only 40% because the UX fights their workflow, realised saving falls to ~₹96,000/month and payback stretches past 18 months — renewal risk. $$\text{Realised ROI} = \text{theoretical ROI} \times \text{adoption}$$ is the equation that forces PMs to design for users while selling to buyers.

## PM metrics and decisions

**Metrics and decisions:** per-role metrics — buyer: ROI, cost per transaction; user: task time, error rate, weekly active operators; risk: control exceptions, audit findings; beneficiary: on-time payment rate. Decision: map all five roles before pricing or roadmap commitments; a missing veto holder discovered late is a schedule risk, not a surprise.

## Practice questions with solutions

**P1. Users love the pilot, procurement blocks it. What was missed?**

Solution: The veto/buyer roles: security review, data residency, audit evidence and commercial terms were not designed for. Map roles and their evidence needs at discovery, not at contract stage.

**P2. Who do you interview first in B2B fintech discovery?**

Solution: Start with users for workflow truth and the buyer for funding logic in parallel; bring risk/compliance in before solution design hardens.

**P3. Pricing per seat vs per transaction here?**

Solution: Per transaction aligns with buyer value and volume growth; per seat penalises adoption by occasional users. Model both against adoption scenarios.

## Advanced nuance and decision checklist

Advanced nuance: role maps change over the deal lifecycle — the champion who bought may leave, users rotate, risk owners tighten after an incident. Design for role succession: admin controls, audit trails and documentation are retention features. In platform/embedded models add a fourth party: the partner who owns distribution and may compete with you later; contract and data boundaries are product decisions. Checklist per enterprise initiative: buyer ROI story, user workflow evidence, veto-holder requirements (security, compliance, audit), beneficiary impact, champion enablement material, pricing aligned to buyer value, adoption metrics per role. If any row is blank, that role will surprise you at the worst moment — usually procurement or renewal.

## Cheat sheet

- User ≠ buyer ≠ gatekeeper; map all three plus champion and beneficiary.
- MEDDPICC: Metrics, Economic buyer, Decision criteria/process, Paper process, Pain, Champion, Competition.
- Sell ROI to buyers, workflow fit to users, controls to risk/compliance.
- Renewal = buyer evidence + user retention + no risk surprises.

## Sources

- [SVPG — B2B product management and viability](https://www.svpg.com/)
- [Nielsen Norman Group — B2B UX and stakeholder roles](https://www.nngroup.com/)
- [Stripe — enterprise payments and platform documentation](https://docs.stripe.com/)
