---
title: audit trails and record-keeping
group: TRACK B — AI Product Management (core to frontier)
order: 215
---
# audit trails and record-keeping

> B10. Responsible AI, safety, security, privacy, governance [P0/L2]

## Definition
Audit trails and record-keeping for AI means logging enough about each significant AI decision or output — inputs, data sources, model and prompt versions, retrieved evidence, output, human actions, timestamps — to reconstruct what happened, answer customer complaints, satisfy regulators and debug failures. It is the memory of the system, designed before it is needed.

## Intuition
When a customer asks "why was I declined?", a regulator asks "show me the decision", or an incident asks "what changed?", the audit trail is the difference between evidence and speculation. AI systems are stochastic and versioned weekly; without records, yesterday's behaviour is unreproducible and every dispute becomes your word against the customer's.

## Diagram

```text
Every AI decision/action -> immutable log (inputs, model, output,
  approver, timestamp) -> audit, dispute and incident reconstruction
```

## How it works / Formal theory
Decide what to log by decision significance. For consequential decisions: request context, input data snapshot or references, model identity and version, prompt/template version, retrieved documents with versions, tool calls and results, output, confidence or scores, guardrail actions, human approvals/overrides, and final outcome. Store immutably (append-only, tamper-evident), with retention aligned to regulation and complaint windows — financial records often 5–7 years — and access controls matching data sensitivity. Balance completeness against privacy: logs contain PII, so minimise, redact where possible, encrypt, and govern access with purpose limitation. Make records queryable by customer, decision, model version and time so investigations take minutes. Version everything that affects behaviour: models, prompts, retrieval corpora, policies, thresholds; a decision record pointing at unversioned artefacts cannot be reconstructed. For customer-facing answers, store the exact artefact shown. Sampling may suffice for low-risk generative features, but sampling must be random and documented.

```
reconstructability test: given only the record, can an independent reviewer
re-derive what the customer experienced and why? If not, logging is insufficient.
```

## Worked example (hypothetical)
Hypothetical: a customer complains an AI assistant quoted a fee lower than charged. With audit records, support retrieves the session: quoted figure, pricing-engine response, model and prompt version, timestamp, and the confirmation screen shown. Root cause: stale cached rate for 40 minutes. The bank refunds the difference, identifies 312 similarly affected customers from logs, proactively remediates, and evidences the fix to compliance. Without records, the same complaint becomes an unresolvable dispute and the affected population stays unknown.

## Comparisons & trade-offs
| Logging depth | Reconstructability | Cost / privacy risk | Fits |
|---|---|---|---|
| Metadata only | Low | Low | Low-risk features |
| Full decision record | High | Medium, PII controls needed | Credit, fraud, advice, payments |
| Sampled full records | Medium | Medium | High-volume low-risk generation |
| Everything forever | High | High, honeypot risk | Rarely justified |

## Failure modes & traps
- **Unversioned artefacts**: logs reference "the model" and "the prompt" with no versions; reconstruction impossible after updates.
- **PII honeypot**: complete prompt/response logs with weak access control and indefinite retention.
- **Logs nobody can query**: data dumped in formats investigations cannot use under time pressure.
- **Missing human actions**: AI output logged, approvals and overrides not; accountability chain broken.
- **Retention mismatch**: records deleted before complaint or regulatory windows close.

## Interview follow-ups
**Q: What do you log for an AI credit decision?** A: Inputs, data sources, model/prompt/policy versions, scores, reason codes, human actions, outcome and customer communication — immutably, queryable by customer.
**Q: Logging vs privacy trade-off?** A: Minimise and redact, encrypt, purpose-limit access, set retention by regulation; privacy is a design constraint, not a reason to keep no records.
**Q: How long do you retain?** A: Aligned to sector rules and complaint windows, often 5–7 years in finance, with documented deletion thereafter.
**Q: How do you test audit readiness?** A: Reconstruction drills: pick random past decisions and rebuild them from records alone, timed.

## Cheat sheet
- Log inputs, versions (model/prompt/data/policy), evidence, output, human actions.
- Immutable, queryable, access-controlled; retention matched to regulation.
- Store the exact artefact shown to the customer.
- Minimise PII in logs; encrypt and purpose-limit access.
- Drill reconstruction; untested records fail when needed.

## Metrics and rollout
Track reconstruction-drill success and time, log completeness rates, access-audit findings and retention compliance. Roll out logging with the feature — retrofitting records after launch leaves an unexplainable gap exactly where early incidents cluster. Build investigation tooling for support and compliance, not only engineering. Review log schemas at every model or policy change so new behaviour remains reconstructable.

## Records as a product surface
Support, compliance and customers all consume records, so design retrieval experiences for each: support needs session reconstruction in seconds, compliance needs population queries and exports, customers may have rights to their decision records. Define record schemas with the same care as APIs, version them, and test backward compatibility. Cost management matters at scale: tiered storage, compression and sampling for low-risk traffic keep retention affordable without sacrificing consequential-decision records. Periodically audit access to records themselves — who queried what — because the audit trail is sensitive data. Records that are complete, queryable and governed turn disputes into lookups.

Define record ownership explicitly: product owns schema completeness, engineering owns pipeline reliability, compliance owns retention and access policy, and support owns retrieval usability. Without named owners, each gap is discovered by an auditor or a customer dispute. Test the full chain quarterly with a reconstruction drill using a randomly chosen historical decision, timed end to end.
