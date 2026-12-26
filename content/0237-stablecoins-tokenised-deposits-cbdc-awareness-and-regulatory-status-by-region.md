---
title: stablecoins/tokenised deposits/CBDC awareness and regulatory status by region
group: TRACK D — Fintech Domain and Regional Depth
order: 237
---

# stablecoins/tokenised deposits/CBDC awareness and regulatory status by region

## Definition

Stablecoins are crypto tokens designed to hold a stable value, usually pegged 1:1 to a fiat currency and backed by reserves of cash and short-term government securities held by the issuer. Tokenised deposits are commercial-bank deposits represented on a blockchain or distributed ledger, remaining liabilities of the issuing bank. Central bank digital currencies (CBDCs) are digital liabilities of the central bank itself, in retail form for the public or wholesale form for interbank settlement. The three look similar on a screen — a digital unit worth one dollar — but differ in whose promise stands behind it, which is the entire regulatory and risk question.

## Intuition

Money is a claim on an issuer, and these instruments change the issuer and the rail, not the need for trust. A stablecoin is a claim on a private issuer and its reserve management; a tokenised deposit is a claim on a regulated bank, like the deposit you already hold; a CBDC is a claim on the central bank, like cash. The technology promises 24x7 transfer, programmability, and settlement in minutes across borders. The product questions are redemption rights at par, reserve quality and transparency, what happens in issuer failure, and whether regulation in each market treats the instrument as e-money, a security, or something prohibited.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Issuer / central bank to Reserve / backing to Wallet + transfer to Redemption / supervision" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="81" text-anchor="middle" fill="currentColor" font-size="13">Issuer / central</text><text x="80" y="99" text-anchor="middle" fill="currentColor" font-size="13">bank</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Reserve / backing</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Wallet + transfer</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="81" text-anchor="middle" fill="currentColor" font-size="13">Redemption /</text><text x="560" y="99" text-anchor="middle" fill="currentColor" font-size="13">supervision</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Issuer / central bank → Reserve / backing → Wallet + transfer → Redemption / supervision. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

A fiat-backed stablecoin issuer takes dollars, mints tokens, invests reserves in Treasury bills and bank deposits, publishes attestations, and redeems at par for verified customers; secondary-market price holds near par through arbitrage. Risks concentrate in reserve composition, banking access, and run dynamics if holders doubt redemption. Tokenised deposits keep funds inside the banking system: the token moves on-ledger, the deposit liability transfers between banks or within one bank's books, and existing deposit insurance and prudential rules apply. Wholesale CBDC pilots focus on interbank and cross-border settlement with central-bank money finality; retail CBDCs raise design questions about holding limits, privacy, offline use, and disintermediating bank deposits. Regulatory status varies sharply by region and keeps evolving: some jurisdictions license stablecoin issuers with reserve and redemption rules (for example the EU's MiCA e-money token regime and Singapore's MAS stablecoin framework for single-currency stablecoins), others restrict or ban certain uses, and bank regulators generally treat tokenised deposits under existing deposit rules while scrutinising the technology risk.

```
Value claim:  stablecoin -> private issuer reserves
              tokenised deposit -> commercial bank balance sheet
              CBDC -> central bank balance sheet
Run risk rises as reserve liquidity/quality and redemption rights weaken.
```

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Stablecoins are private money claims on an issuer, tokenised deposits are bank deposits in token form, CBDC is a central-bank liability — the credit risk and regulatory treatment differ fundamentally even when the user experience looks identical.

**2.** Reserve quality, redemption rights at par, and supervision decide whether a stablecoin is money-like or an unsecured investment; yield-bearing variants cross into securities territory in several regimes.

**3.** Wholesale CBDC and tokenised-deposit pilots target settlement efficiency; retail CBDC debates centre on privacy, disintermediation and offline use. Product claims must match the specific design, not the label.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: a cross-border payroll firm pays contractors in a corridor where bank transfers take 3 days and cost 4%. Paying in a regulated dollar stablecoin settles in minutes at low network cost, and contractors convert locally. The saving is real, but the firm now holds issuer risk between purchase and payout, contractors bear conversion spreads and local regulatory uncertainty, and finance must account for tokens, screen wallets for sanctions exposure, and prove redemption at par under stress. A tokenised-deposit or CBDC rail would keep claims inside regulated banking/central-bank money — preferable for treasury — but coverage is limited to participating banks and pilot corridors, so the firm chooses per corridor with eyes open.

## Worked numerical: decision arithmetic

A firm holds $5 million in a dollar stablecoin for cross-border payouts, saving 0.9% vs correspondent fees on $20 million monthly flow, but must hold the float 6 days average. Treasury yield available elsewhere is 4.5%/year; the stablecoin pays no yield.

| Item | Calculation |
|---|---|
| Fee saving | $20,000,000 × 0.9% = $180,000/month |
| Average float | $5,000,000 |
| Yield foregone | $5,000,000 × 4.5% ÷ 12 = $18,750/month |
| Net benefit | ≈$161,250/month before risk costs |
| Depeg stress: 2% on float | $100,000 one-off loss |

**Formula:** Net = fee saving − yield foregone − expected risk cost. **Result:** Strongly positive if redemption at par is credible.

A single 2% depeg wipes out over half a month's saving; a redemption freeze is worse. Counterparty limits, reserve transparency and exit ramps are product requirements, not treasury trivia.

Sensitivity: if flow falls to $4 million/month, fee saving drops to $36,000 while float cost persists — float must scale with flow or the model inverts.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Instrument | Issuer/claim | Regulation | Settlement | Main risk |
|---|---|---|---|---|
| Fiat stablecoin | Private issuer, reserves | Licensing emerging (MiCA, MAS frameworks) | 24x7, minutes | Reserve/run, banking access |
| Tokenised deposit | Commercial bank | Existing deposit/prudential rules | On-ledger, bank hours vary | Bank credit, interoperability |
| Wholesale CBDC | Central bank | Central-bank operated | Final, programmable | Limited availability |
| Retail CBDC | Central bank | Public policy design | Instant, possibly offline | Privacy, bank disintermediation |
| Correspondent banking | Bank chain | Mature | Hours-days | Cost, opacity, cut-offs |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Redemption performance | Time and price vs par | Par, within stated window |
| Reserve transparency | Attestation/audit cadence | Current, by named auditor |
| All-in corridor cost | Fees + FX + float cost | Vs correspondent baseline |
| Exposure limit use | Holdings ÷ approved limit | Within treasury policy |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Treating all "dollar tokens" as equivalent; reserve quality and redemption rights differ enormously between issuers.
- Assuming peg stability in calm markets proves run resilience; attestations are snapshots, not guarantees.
- Ignoring sanctions/AML obligations because transfers are on-chain; wallet screening and travel-rule duties still apply.
- Building customer balances on an instrument that local regulation then restricts, forcing abrupt migration.
- Confusing tokenised deposits with stablecoins in customer disclosures — insurance and claim rights differ.
- Programmability features (freezing, blacklists) surprising users who expected cash-like bearer properties.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: Stablecoin versus tokenised deposit — what is the core difference?**
A: The claim. A stablecoin is a claim on a private issuer's reserves; a tokenised deposit is a claim on a regulated bank, with deposit protections and prudential oversight. The rail technology can be identical.

**Q: Where do stablecoins genuinely beat existing rails today?**
A: 24x7 cross-border transfer in corridors with slow, expensive banking, and programmable settlement — provided issuer, reserve, and local regulatory risks are managed.

**Q: What would you diligence before building on a stablecoin?**
A: Reserve composition and attestations, redemption rights and timelines, licensing status per market, banking partners, freeze/blacklist policy, and wind-down behaviour.

**Q: Why are central banks cautious with retail CBDC?**
A: Bank-deposit flight in stress, privacy design, operational resilience at national scale, and unclear demand where instant payments already work well.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** Why would a bank prefer tokenised deposits over stablecoins?

*Worked solution:* The deposit stays a regulated bank liability inside existing supervision, capital and deposit-insurance frameworks, while gaining programmability and 24×7 settlement. Stablecoins move the claim outside that perimeter.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Same screen, different claim: private issuer vs commercial bank vs central bank.
- Stablecoin safety = reserve quality/liquidity + redemption at par + licensing.
- Tokenised deposits stay inside bank regulation and insurance frameworks.
- CBDC: wholesale = interbank finality; retail = public policy trade-offs.
- Regulation differs by region and evolves; verify status per market before building.
- AML/sanctions duties follow the value, whatever the rail.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- Bank for International Settlements / CPMI — payments, CBDC and financial-stability research: https://www.bis.org/
- Bank of England — payments, RTGS, stablecoin and CBDC publications: https://www.bankofengland.co.uk/
- European Central Bank — payments, TARGET, digital euro and SEPA publications: https://www.ecb.europa.eu/
- Monetary Authority of Singapore — regulation, payments and fintech guidance: https://www.mas.gov.sg/
- Reserve Bank of India — regulations, payment systems and consumer protection: https://www.rbi.org.in/
