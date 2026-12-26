---
title: privacy (PII, data minimisation, consent, retention, data residency, PDPA/GDPR basics, training-data use by vendors)
group: TRACK B — AI Product Management (core to frontier)
order: 217
---
# privacy (PII, data minimisation, consent, retention, data residency, PDPA/GDPR basics, training-data use by vendors)

> B10. Responsible AI, safety, security, privacy, governance [P0/L2]

## Definition
Privacy for AI products covers how personal data is collected, minimised, consented, retained, secured and deleted across prompts, retrieval, memory, logs and vendor processing — under regimes such as GDPR in Europe and PDPA in Singapore. AI-specific risks include memorisation, retrieval leakage, inference of sensitive traits and vendor training on customer data.

## Intuition
Users hand AI systems unusually intimate material: documents, messages, financial details, health questions. That intimacy is the product's value and its liability. Privacy design decides whether users can trust the system with real work, and whether the company can defend its data practices to regulators and enterprise customers.

## Diagram

```text
Personal data -> minimise -> consent/purpose -> retain briefly
  -> processors/vendors under contract -> delete; residency respected
```

## How it works / Formal theory
Apply privacy principles to AI data flows. **Data minimisation**: send the model only what the task needs — redact account numbers, truncate history, retrieve narrowly. **Purpose limitation and consent**: data collected for service is not automatically training data; separate, explicit consent for training use, with opt-out honoured in pipelines. **Retention**: define lifetimes for prompts, uploads, memory and logs; delete on schedule and on request, including vector indexes and backups per policy. **Data residency**: know where processing and storage occur; enterprise and regulated customers may require in-region processing. **Vendor terms**: no-training clauses, sub-processor transparency, deletion proof, breach notification. **User rights**: access, correction, deletion and portability that actually work across AI artefacts — memories, embeddings, fine-tunes are hard cases needing design. GDPR basics: lawful basis, data-subject rights, DPIAs for high-risk processing, 72-hour breach notification, fines up to 4% of global turnover. Singapore PDPA: consent, purpose limitation, protection and retention-limitation obligations, breach notification duties. Technical measures: PII detection and redaction before model calls, tenant isolation in retrieval, encryption, access control, and differential privacy or federated approaches where appropriate.

```
privacy exposure = data sensitivity × volume × retention × number of processors
minimise every factor; AI features tend to maximise all four by default
```

## Worked example (hypothetical)
Hypothetical: an AI assistant for bank staff initially sends full customer profiles to a vendor model and logs everything indefinitely. Privacy review redesigns: field-level minimisation (only data the task needs), PII tokenisation before vendor calls, no-training contract clause, 90-day log retention with redaction, in-region processing, and a customer-data deletion flow covering retrieval indexes. Hypothetical outcome: feature passes enterprise and regulatory review, and a later vendor breach exposes tokenised data of minimal value. Privacy engineering converted a blocker into a selling point.

## Comparisons & trade-offs
| Control | Risk reduced | Cost | Limit |
|---|---|---|---|
| Minimisation/redaction | Exposure, leakage | Engineering, some quality | Over-redaction hurts tasks |
| No-training vendor terms | Secondary use | Negotiation, price | Trust plus audit needed |
| Short retention | Breach impact, rights | Debugging harder | Complaint windows need records |
| In-region processing | Residency compliance | Cost, model choice | Regional capacity limits |
| On-device/small models | Data never leaves | Capability limits | Device constraints |

## Failure modes & traps
- **Training on customer data by default**: buried terms, enterprise revolt, regulatory exposure.
- **Retrieval leakage**: one tenant's documents answering another's query; isolation must be tested, not assumed.
- **Deletion that misses embeddings**: source deleted, vectors and memories persist.
- **Log honeypot**: indefinite full-prompt logs with broad internal access.
- **Consent theatre**: dark-pattern consent that regulators and users see through.
- **Inference surprise**: system deduces health, politics or finances and surfaces it; inferred data is still personal data.

## Interview follow-ups
**Q: Can we train on user conversations?** A: Only with clear lawful basis and explicit consent, opt-out honoured, minimisation and de-identification; default answer for enterprise and regulated data is no.
**Q: How do you handle deletion requests for AI data?** A: Map every artefact — raw data, indexes, memories, logs, fine-tunes — with deletion or suppression mechanisms and proof; design for it before launch.
**Q: GDPR vs PDPA in one product?** A: Build to the stricter common denominator: minimisation, consent, rights, retention limits, breach process; localise notices and residency as needed.
**Q: Privacy versus quality trade-off?** A: Usually smaller than feared: minimisation and redaction often preserve task quality; measure on evals rather than assuming.

## Cheat sheet
- Minimise what reaches the model; redact PII by default.
- Service data ≠ training data; separate explicit consent.
- Retention limits and working deletion across indexes and memory.
- Vendor terms: no-training, residency, deletion, breach notice.
- GDPR and PDPA both demand purpose limitation and user rights.

## Metrics and rollout
Track PII-redaction coverage, retention compliance, deletion-request completion time, vendor sub-processor changes and privacy complaints. Conduct DPIAs for high-risk AI features before launch, with product and privacy owners jointly accountable. Roll out privacy controls as platform capabilities — redaction, retention, deletion — so every feature inherits them. Publish plain-language data practices; in AI, privacy clarity is a competitive feature for enterprise and regulated buyers.

## Privacy as product differentiator
In enterprise and regulated markets, demonstrable privacy practice wins deals: clear data-flow documentation, no-training commitments, residency options, deletion proof and audit rights shorten security reviews. Consumer trust follows similar logic when practices are explained plainly at the moment of data sharing. Design privacy choices with genuine alternatives — a non-personalised mode that still works — rather than consent-or-leave. Track privacy metrics in product reviews alongside growth, and involve privacy engineering in feature design from the first sketch. Retrofitted privacy is expensive; designed-in privacy is a feature.
