---
title: Europe
group: TRACK D — Fintech Domain and Regional Depth
order: 256
---
# Europe

## Definition

Europe as a fintech region is shaped by harmonised regulation across the European Union and closely linked markets: PSD2 (revised Payment Services Directive) enabling open banking and strong customer authentication, GDPR governing personal data, the EU AI Act phasing in risk-based AI regulation, SEPA payment schemes (credit transfer, direct debit, and SEPA Instant) across euro countries, and strong consumer-protection expectations. Passporting lets firms licensed in one EU/EEA state offer services across others, making Europe a single regulatory market in principle with national variation in practice.

## Intuition

Europe trades some speed for scale and certainty: master one regulatory framework and address hundreds of millions of consumers with passported permissions, instant euro payments, and open-banking data access. The product consequences are distinctive — consent-based account data access as a building block, authentication journeys shaped by SCA rules, privacy by design under GDPR, and AI features classified by risk under the AI Act. Firms that treat these as design inputs build defensible products; firms that treat them as legal review at the end rebuild.

## Diagram

```text
Europe: passported licence + SEPA Instant + open-banking APIs (AIS/PIS)
  + SCA + GDPR design + AI Act classification; capped interchange
```

## How it works / Formal theory

PSD2 requires banks to provide licensed third parties access to account information (AIS) and payment initiation (PIS) via APIs with customer consent, and mandates strong customer authentication (two factors) for electronic payments with risk-based exemptions. Open banking thus enables account aggregation, affordability assessment from transaction data, and pay-by-bank checkout. SEPA schemes standardise euro payments: SCT for credit transfers, SDD for direct debits with strong refund rights, and SCT Inst for instant payments in seconds, increasingly the default expectation. GDPR imposes lawful-basis, purpose-limitation, data-minimisation, rights (access, erasure, portability), and breach-notification duties, with significant fines. The EU AI Act classifies AI systems by risk: prohibited practices, high-risk uses (including creditworthiness assessment) with conformity, data-governance, transparency, and human-oversight obligations, and transparency duties for chatbots and generated content, phased in over several years. Interchange caps (0.2% debit, 0.3% credit for consumer cards) shape card economics and push innovation toward account-to-account payments.

```
Europe product stack = passported licence + SEPA/SEPA Instant rails
                     + open-banking APIs (AIS/PIS) + SCA journeys
                     + GDPR data design + AI Act risk classification
```

## Worked example

Hypothetical: a lender launches across three EU markets on one licence via passporting. Underwriting uses open-banking transaction data with explicit consent, improving affordability assessment for thin-file applicants. Repayments collect by SEPA direct debit; disbursement uses SEPA Instant so approved customers receive funds in seconds. The credit model is classified high-risk under the AI Act, so the team documents data governance, bias testing, human-oversight procedures, and customer explanations from the start. GDPR design — minimised data retention, purpose limitation, erasure workflows — is built into the data platform. Regulatory architecture is the product architecture.

National variation inside harmonised Europe still shapes go-to-market. Payment habits differ — card-heavy markets, direct-debit cultures, invoice-payment traditions, and domestic schemes coexisting with SEPA — as do language, consumer-credit norms, and tax reporting. Open-banking API quality and consent journeys vary by bank and country, affecting aggregation and pay-by-bank conversion. Successful entrants localise payment-method mix, disclosure, and support while keeping the regulated core common. Regulatory horizon scanning matters as frameworks evolve: instant-payments mandates, open-finance expansion beyond banking data, digital identity wallets, and AI Act implementation phases each create product requirements and opportunities on multi-year timelines.

## Comparisons & trade-offs

| Framework | Enables/requires | Product consequence |
|---|---|---|
| PSD2 open banking | AIS/PIS access with consent | Aggregation, pay-by-bank, data-driven underwriting |
| SCA | Two-factor authentication | Journey design, exemption optimisation |
| SEPA / SEPA Instant | Standardised euro rails, seconds | Instant disbursement/payout expectations |
| GDPR | Privacy rights, minimisation | Data design, retention, consent records |
| EU AI Act | Risk-based AI obligations | Classification, documentation, oversight for high-risk AI |
| Interchange caps | 0.2%/0.3% consumer caps | Card economics lean; A2A innovation |

## Failure modes & traps

- Assuming passporting removes all national variation; consumer law, language, tax, and conduct expectations still differ.
- Open-banking journeys with consent friction and bank API quality variance ignored in conversion planning.
- SCA implementation that maximises challenges and minimises exemption use, hurting completion.
- GDPR treated as a privacy policy rather than data architecture: retention, erasure, and purpose controls.
- AI features shipped without AI Act classification, discovering high-risk obligations late.
- Direct-debit refund rights and mandate management underestimated in collections design.

## Interview follow-ups

**Q: How does PSD2 change product possibilities?**
A: Consented account data and payment initiation become building blocks: aggregation, affordability from real transactions, pay-by-bank checkout — with SCA shaping authentication journeys.

**Q: What does the EU AI Act mean for a credit product?**
A: Creditworthiness AI is high-risk: data governance, bias management, documentation, transparency, and human oversight obligations must be designed in and evidenced.

**Q: Why is pay-by-bank growing in Europe?**
A: Interchange-capped but still costly cards, SEPA Instant finality, open-banking initiation, and merchant cost pressure — balanced against consumer dispute-right differences.

**Q: Passporting: what does it not solve?**
A: Local language, consumer-protection nuances, tax, marketing rules, and supervisory expectations in host states; one licence, many localisations.

## Cheat sheet

- PSD2: open banking (AIS/PIS) + SCA; SEPA Instant makes euro payments seconds-fast.
- GDPR: consent, minimisation, rights, retention — data architecture, not paperwork.
- EU AI Act: risk tiers; credit AI is high-risk with governance obligations.
- EU consumer interchange caps (0.2% debit / 0.3% credit, Regulation (EU) 2015/751; commercial and three-party schemes differ) shape rail economics toward A2A.
- Passporting scales licensing; localisation still decides adoption.

## Sources

- EUR-Lex summary, Regulation (EU) 2015/751 interchange caps (0.2% consumer debit / 0.3% consumer credit): https://eur-lex.europa.eu/EN/legal-content/summary/fees-for-card-based-payments.html
