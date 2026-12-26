---
title: regulation awareness
group: TRACK B — AI Product Management (core to frontier)
order: 220
---
# regulation awareness

> B10. Responsible AI, safety, security, privacy, governance [P0/L2]

## Definition
Regulation awareness for AI PMs means knowing the rules that shape what can be built, where, with what evidence: the EU AI Act's risk tiers, sector rules in finance and health, privacy law, consumer protection, and national frameworks such as Singapore's Model AI Governance Framework and MAS guidance. It is not legal expertise; it is enough literacy to design within the rules and know when to involve counsel.

## Intuition
Regulation in AI is not a final compliance check; it determines product architecture — what data can be used, what autonomy is allowed, what records and explanations must exist, and which markets can launch when. PMs who discover obligations at launch pay in redesign and delay. PMs who design with them ship faster and sell into regulated buyers competitors cannot serve.

## Diagram

```text
Classify use case by risk tier -> duties: data governance,
  documentation, human oversight, transparency -> evidence pack
```

## How it works / Formal theory
Anchor frameworks. **EU AI Act**: risk-based tiers — prohibited practices, high-risk systems (including credit scoring, employment, education) with duties for risk management, data governance, documentation, human oversight, accuracy and robustness; transparency duties for chatbots and generated content; phased implementation (as amended in 2026, Annex III high-risk duties such as credit scoring apply from 2 December 2027 — verify against the current consolidated text before planning dates). **Privacy**: GDPR and PDPA as covered in privacy design. **Sector rules**: financial-services model risk, outsourcing and consumer-protection expectations; MAS FEAT principles (fairness, ethics, accountability, transparency) and Veritas assessment methodology in Singapore; US ECOA for credit, state AI laws emerging. **Standards**: NIST AI RMF and ISO/IEC 42001 as voluntary scaffolding that increasingly becomes procurement requirements. PM practice: classify each feature by risk tier early, map obligations to design requirements (oversight, logging, explanations, evals), maintain evidence as you build, and track regulatory change as a roadmap input. Jurisdiction strategy matters: launch sequencing, data residency and feature flags by market.

```
regulatory cost is lowest at design time and highest at launch time
classify risk tier before architecture, not after
```

## Worked example (hypothetical)
Hypothetical: a fintech plans an AI credit pre-screening feature for EU and Singapore launch. Early classification: high-risk under the EU AI Act, FEAT-relevant in Singapore. Design consequences absorbed upfront: documented data governance, bias testing by segment, human oversight for declines, adverse-action reasons, audit logging, model inventory entry. Launch proceeds on schedule in both markets, and the evidence pack becomes a sales asset with bank partners. A competitor who treated regulation as a final check spends two quarters retrofitting and misses the partner window.

## Comparisons & trade-offs
| Framework | Scope | Character | PM implication |
|---|---|---|---|
| EU AI Act | Horizontal, risk-tiered | Binding law, phased | Classify features; high-risk duties by design |
| GDPR / PDPA | Personal data | Binding law | Minimisation, rights, residency |
| MAS FEAT / Veritas | Singapore finance AI | Principles + assessment | Fairness and accountability evidence |
| NIST AI RMF / ISO 42001 | General AI governance | Voluntary standards | Procurement and audit scaffolding |
| Sector rules (ECOA etc.) | Credit, health, employment | Binding | Reasons, appeals, validation |

## Failure modes & traps
- **Compliance as final gate**: obligations discovered after architecture freezes.
- **One-market thinking**: designing for home rules, then finding EU or Singapore launch blocked.
- **Paper compliance**: documentation without the underlying testing, oversight and monitoring.
- **Regulation as excuse**: gold-plating low-risk features while high-risk ones lack real controls.
- **No change tracking**: phased laws and new guidance missed until audit.

## Interview follow-ups
**Q: How does the EU AI Act affect product design?** A: Risk-tier classification drives duties: high-risk uses need data governance, documentation, oversight, accuracy evidence; transparency duties apply to chatbots and generated content.
**Q: Singapore versus EU approach?** A: Singapore leans principles-based with sector guidance such as MAS FEAT; the EU legislates horizontally with tiers and penalties. Design to satisfy both where markets overlap.
**Q: What is the PM's regulatory job?** A: Early classification, translating obligations into requirements and evidence, involving counsel at design time, and tracking change.
**Q: Regulation: brake or moat?** A: Both — it raises build cost, but compliant products win regulated buyers and markets that non-compliant rivals cannot enter.

## Cheat sheet
- Classify risk tier before architecture; obligations become requirements.
- EU AI Act: prohibited, high-risk duties, transparency obligations.
- MAS FEAT and sector rules shape finance AI in Singapore.
- Evidence built during development beats retrofit at launch.
- Track phased implementation and jurisdictional differences.

## Metrics and rollout
Maintain a regulatory register mapping features to frameworks, obligations, evidence and owners, reviewed quarterly and on legal change. Track time-to-approval for regulated launches and audit findings as product metrics. Roll out features by jurisdiction with flags where obligations differ. Build evidence packs as reusable assets for enterprise sales and partner due diligence; in regulated markets, demonstrable governance is part of the product.

## Building regulatory literacy in teams
PMs need working literacy, not law degrees: the frameworks affecting their markets, the classification logic, and the evidence each obligation implies. Embed regulatory review into discovery and design rituals so counsel shapes options early instead of vetoing late. Maintain a watchlist of phased implementation dates and guidance updates with owners. Use regulatory requirements as design inputs in roadmaps and estimates, visible to leadership. Teams that understand the rules propose compliant designs first time; teams that treat regulation as external friction generate rework and launch risk.

## Sources

- MAS, Guidelines on FEAT Principles: https://www.mas.gov.sg/regulation/guidelines/guidelines-on-feat-principles
- EU AI Act dates above are as amended in 2026; verify against the current consolidated Regulation (EU) 2024/1689 text before relying on them.
