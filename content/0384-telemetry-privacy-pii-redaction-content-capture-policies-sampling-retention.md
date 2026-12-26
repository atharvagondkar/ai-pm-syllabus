---
title: Telemetry privacy: PII redaction, content capture policies, sampling, retention
group: Latest — Dec 2026 update
order: 384
---
# Telemetry privacy: PII redaction, content capture policies, sampling, retention

> L10. Telemetry & observability for PMs (2026)

## Definition
Telemetry privacy governs what AI observability systems may capture, retain, and share: prompts, outputs, retrieved documents, and tool arguments routinely contain personal, financial, health, or commercially sensitive data. The discipline sets content-capture policies by data class, PII detection and redaction, sampling and retention rules, access controls, regional residency, and customer-facing controls — so debugging power does not become a data-leak surface, including through the observability vendor itself.

## Intuition
Traces are a diary of everything users told the AI and everything it did. That diary is gold for debugging and a liability in a breach, a subpoena, or a customer's security review. Privacy design decides which pages are written, which are blacked out, who may read them, and when they are burned.

## Diagram

```text
prompts/outputs/tool args (may contain PII)
        |  classify -> redact -> sample -> retain (policy per class)
        v
trace store: access control, residency, customer controls
```

## How it works / Formal theory
Classify data first: identifiers (names, emails, account numbers), sensitive content (health, financial, credentials), customer business data, and system data (versions, timings, token counts). Capture policy follows class: system data always; content captured only where debugging value justifies it, with redaction at ingestion — detect and mask PII before storage, because redacting on read leaves the raw data at rest. Measure redaction quality like any classifier:

```
redaction recall    = PII instances masked / PII instances present   # misses are leaks
redaction precision = true PII masked / all masked spans             # over-masking hurts debugging
residual risk ≈ traces stored × PII density × (1 − recall)
```

Sampling reduces exposure and cost: keep full content for errors, escalations, and a small random sample; store metadata-only for the rest. Retention tiers: short (days) for raw content, longer (months) for redacted traces and aggregates, aligned to dispute, audit, and regulatory windows — GDPR erasure requests must reach trace stores and backups, which requires user-keyed indexing and deletion tooling. Access control: role-based, logged, break-glass for production content; support sees redacted views by default. Vendor evaluation is a security review: residency regions, encryption, sub-processors, training-on-your-data prohibitions, deletion SLAs, and exit/export. Customer controls for enterprise tiers: capture on/off per tenant, bring-your-own storage, custom retention. The PM owns the policy trade-offs and customer commitments; security/legal own classification and regulatory mapping; engineering owns enforcement at ingestion.

## Worked example
Hypothetical: a finance assistant's traces contain account numbers and transaction details. Policy: metadata always; content captured with ingestion-time redaction; raw content retained 14 days, redacted traces 13 months for audit; errors kept at 100%, successes sampled at 5% for content. Redaction evaluation on a labelled set: recall 97.5% for account numbers, 92% for free-text names — the name gap drives a second detection pass and a rule that high-risk tenants get metadata-only capture. An enterprise customer's security review passes because residency, deletion tooling, and a no-training clause with the observability vendor are documented. Debugging slows slightly for name-related cases; the team accepts that as the price of the contract.

## Comparisons & trade-offs
| Capture policy | Debugging power | Exposure |
|---|---|---|
| Full content, long retention | Maximum | Maximum breach/regulatory risk |
| Redacted content, tiered retention | High for most failure classes | Residual redaction misses |
| Metadata only | Timing/cost/version analysis | Cannot answer "why this answer" |
| Sampled content (errors + small %) | High where it matters | Rare success-path issues may be missed |
| Customer-controlled (BYO storage/off) | Varies by tenant | Enterprise trust; operational complexity |

## Failure modes & traps
- **Redact-on-read:** raw PII at rest in the trace store and vendor backups; redact at ingestion.
- **Vendor as leak:** observability platform breaches or trains on data; contract, residency, and deletion terms are product requirements.
- **Erasure blind spot:** GDPR deletion honoured in the app database but not traces, eval sets, or backups.
- **Over-capture by default:** full prompts logged "just in case" with no retention limit; every stored byte needs a purpose.
- **Support overexposure:** broad internal access to raw conversations; default to redacted views with logged break-glass.

Incident readiness completes the picture: if the trace store is breached, the team must know exactly what classes of content were captured, for which tenants, over what window — an inventory that only exists if capture policy was deliberate and logged. Tabletop exercises should include the observability vendor as a breach source. Customer trust is built by publishing clear capture and retention commitments and then demonstrating them in security reviews; vague assurances lose enterprise deals that precise policies win.

## Interview follow-ups
**Q: What telemetry privacy do you require before launch?** A: Data classification, ingestion-time redaction with measured recall, sampling and retention tiers, role-based logged access, erasure tooling covering traces, and vendor residency/no-training terms.
**Q: Debugging needs raw prompts; security says no. Resolve.** A: Tiered compromise: redacted by default, short raw retention for errors, break-glass access, tenant-level controls — quantify redaction recall so residual risk is explicit.
**Q: How do you handle a deletion request?** A: User-keyed indexing across traces, eval sets, and feedback stores, with backup expiry documented; verify deletion and report completion.
**Q: Enterprise customer demands no content capture. Product impact?** A: Metadata-only mode per tenant: quality monitoring shifts to outcome metrics and customer-shared examples; price and support expectations adjust accordingly.
**Q: Redaction recall is 95%. Acceptable?** A: Depends on PII density and sensitivity: 5% of account numbers in stored traces is a leak at scale; raise recall, cut sampling, or shorten retention until residual risk fits policy.

## Cheat sheet
- Classify data; capture policy by class; redact at ingestion, measure recall/precision.
- Errors at 100%, success content sampled; raw days, redacted months.
- Erasure must reach traces, eval sets, feedback, and backups.
- Vendor review: residency, no-training, deletion SLA, export/exit.
- Enterprise controls: per-tenant capture off, BYO storage, custom retention.
