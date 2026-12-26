---
title: Security review & procurement: SOC 2, HIPAA, GDPR/DPDP, questionnaires, trust centres
group: Latest — Dec 2026 update
order: 415
---
# Security review & procurement: SOC 2, HIPAA, GDPR/DPDP, questionnaires, trust centres

## Definition

Security review and procurement is the process by which an enterprise verifies a vendor before purchase: certifications such as SOC 2 and ISO 27001, sector regimes such as HIPAA for health data, privacy law compliance under GDPR or DPDP, penetration-test summaries, data-flow diagrams, sub-processor lists and long security questionnaires. For AI products the review adds model providers, training-data terms, human-review access, eval practices and incident handling for model failures. A PM who treats this as paperwork after the sale discovers it is actually a product surface: review cycle time determines revenue timing.

## Intuition

Imagine procurement as a border crossing where your product's evidence is its passport. Strong certifications are visas stamped in advance; missing documents mean weeks in secondary inspection while competitors with tidier paperwork walk through. The questions are predictable — encryption, access control, retention, sub-processors, incident response — which means answers can be productised: a trust centre, standard evidence pack, pre-filled questionnaire responses and architecture diagrams maintained like features. AI adds new border questions about where prompts go and who can read them, and vague answers there stall deals that classic SaaS reviews would pass.

## Diagram

```text
vendor evidence: SOC 2 / ISO 27001, HIPAA/GDPR/DPDP posture,
pen-test summary, data-flow diagram, sub-processors, model terms
        |
        v
security review --> procurement approval (or exception path)
```

## How it works / Formal theory

Build an evidence system, not one-off answers. Maintain a trust centre with certifications, pen-test summaries, data-flow and architecture diagrams, sub-processor list, retention and training-data terms, and AI-specific addenda covering model providers, human review, eval gates and content-safety controls. Map common questionnaire frameworks (SIG, CAIQ) to canonical answers so each review reuses approved text. Track where reviews stall: identity, residency, retention and sub-processors dominate AI deals, so pre-empt those with product features and documentation.

```
review_cycle_days   = signature_date - security_review_start
questionnaire_reuse = answers_from_canonical_library / total_questions
blocked_deals       = deals_stalled_on_compliance / total_enterprise_deals
```

Certification scope matters: a SOC 2 report covering the core platform but excluding the new agent service invites findings. Sequence certifications by segment — SOC 2 Type II and ISO 27001 for general enterprise, HIPAA readiness where health data is involved, GDPR/DPDP documentation for respective regions. Give sales a review-readiness checklist so expectations are set before signature, and staff a security-review owner who can join customer calls.

## Worked example (hypothetical)

Hypothetical: a bank's vendor-risk process asks 380 questions and requests data-flow diagrams showing every model call. Your canonical library answers 310 questions immediately; the remaining 70 cluster on prompt retention and human review. You respond with the zero-retention configuration, named model sub-processors, and a policy that human reviewers see only customer-approved redacted samples. Review completes in 5 weeks instead of the bank's typical 12. The PM lesson is quantified: if average enterprise deal is $240,000 and review delay pushes two deals per quarter across a quarter boundary, evidence quality is a revenue feature worth dedicated roadmap capacity.

Questionnaire quality also compounds commercially: consistent, evidence-backed answers reduce follow-up rounds, which are where calendar time actually accumulates. Assign an owner for the canonical library, review it quarterly against product changes, and retire claims the product no longer supports before a customer auditor does it for you. Where a control is genuinely missing, a dated remediation plan with compensating controls usually preserves more trust than optimistic wording that collapses under evidence requests.

## Comparisons & trade-offs

| Evidence | Proves | Typical gap in AI products |
| --- | --- | --- |
| SOC 2 Type II / ISO 27001 | Controls operate over time | New agent service outside audit scope |
| Pen-test summary | External attack surface tested | Prompt-injection testing absent |
| Data-flow diagram | Where prompts/outputs travel | Logs, traces and eval tools omitted |
| Sub-processor list | Supply-chain transparency | Model providers unnamed |
| AI addendum | Training use, human review, evals | Marketing claims without contractual backing |
| Incident policy | Response and notification | Model-failure incidents undefined |

## Failure modes & traps

- **Certification scope gaps:** audited platform, unaudited AI features; reviewers find the seam immediately.
- **Questionnaire improvisation:** each deal answered from scratch with inconsistent claims that later become contractual liabilities.
- **Overclaiming compliance:** 'HIPAA compliant' or 'GDPR certified' phrasing that misstates how these regimes work and erodes trust.
- **Stale trust centre:** expired reports and old diagrams signal weak control discipline.
- **Sales promising review outcomes:** timelines and exceptions committed before security owners see the requirements.

## Interview follow-ups

**Q: Get an AI product through a bank's vendor-risk process.** A: Lead with trust-centre evidence, data-flow diagrams including model calls and logs, named sub-processors, retention/training terms, eval and human-review policies, and a named security owner on calls; track stall points and fix them as product work.

**Q: Which certification first?** A: SOC 2 Type II or ISO 27001 by segment geography, then sector regimes where the pipeline demands them; scope must include the AI service.

**Q: How do you cut review cycle time?** A: Canonical answer library mapped to SIG/CAIQ, pre-filled packs, and product features for the recurring blockers: SSO/SCIM, residency, retention, audit export.

**Q: A customer demands an exception you cannot meet?** A: State the gap plainly, offer compensating controls or deployment-model alternatives, and price the work if it is buildable.

## Cheat sheet

- Procurement is a product surface: review cycle time moves revenue.
- Trust centre + canonical questionnaire library + AI addendum, maintained like features.
- AI-specific evidence: model sub-processors, training use, human review, eval gates, prompt data flows.
- Certification scope must cover the agent service, not just the core platform.
- Metrics: review_cycle_days, questionnaire_reuse, blocked_deals.
