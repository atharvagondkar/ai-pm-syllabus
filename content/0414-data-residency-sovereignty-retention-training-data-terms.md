---
title: Data residency, sovereignty, retention & training-data terms
group: Latest — Dec 2026 update
order: 414
---
# Data residency, sovereignty, retention & training-data terms

## Definition

Data residency is where data is physically stored and processed; sovereignty adds which jurisdiction's laws and government-access regimes apply; retention is how long data is kept; and training-data terms state whether customer inputs may be used to improve models. For AI products the relevant data is broader than a database: prompts, retrieved documents, outputs, embeddings, logs, traces, feedback and backups all carry customer content. Regulations such as GDPR in Europe and DPDP in India, plus sector rules in banking and health, turn these choices into contractual commitments that architecture must be able to honour region by region.

## Intuition

Customers asking about residency are really asking three questions: who could compel access to our data, who inside your company and supply chain can see it, and can we make it disappear. A region pin on the primary database answers none of these if prompts are logged in another country, a sub-processor trains on them, or backups linger for a year after deletion. Think of every copy of the data as a separate promise. The PM's craft is enumerating the copies — inference, storage, logs, analytics, support tooling — and attaching a location, retention period and training-use answer to each.

## Diagram

```text
residency (where) + sovereignty (whose law) + retention (how long)
+ training-data terms (may inputs improve models?)
  scope: prompts, docs, embeddings, logs, traces, backups
```

## How it works / Formal theory

Map the data lifecycle before negotiating. For each data class (prompts, outputs, embeddings, traces, feedback, backups) record processing region, storage region, retention default, deletion mechanism, sub-processors involved and training-use status. Zero-retention or short-retention modes, regional inference endpoints, customer-managed encryption keys and private networking are the technical levers; data processing agreements, sub-processor lists with change notification, and region commitments are the contractual ones. Note that residency can raise cost: regional capacity is scarcer, some models launch later in smaller regions, and pinning prevents global load balancing.

```
copies_inventory = for each data class: {process_region, store_region, retention_days,
                                          training_use, sub_processors, deletion_proof}
residency_coverage = customer_data_classes_fully_pinned / total_data_classes
```

Embeddings deserve special attention: they are derived from customer content, can leak information, and are often stored in a separate vector service with its own region and retention. Track residency coverage, retention defaults by plan, DPA exception requests, and deletion completion time. Price strict residency and zero-retention as enterprise tiers when they constrain model choice or capacity.

## Worked example (hypothetical)

Hypothetical: an Indian insurer requires in-country processing under DPDP-aligned terms and zero retention of prompts. You check the stack: inference can pin to an India region, but trace logs default to a US region and the eval tool stores prompts for 90 days. Remediation means regional log storage, disabling prompt capture in traces, contractual zero-retention from the model provider, and deletion verification for embeddings. Suppose regional capacity raises inference cost 18% and the compliant model is one generation behind the global default, costing 3 points of eval accuracy. You present that trade explicitly, price the compliant tier 25% higher, and let the customer's risk owner choose with eyes open rather than discovering the gap in audit.

## Comparisons & trade-offs

| Dimension | Lax default | Enterprise commitment | Cost of commitment |
| --- | --- | --- | --- |
| Processing region | Global routing | Pinned region/country | Capacity scarcity, model lag |
| Retention | 30-90 days logs | Zero or customer-set retention | Harder debugging and eval |
| Training use | Opt-out buried in terms | Contractual never-train | Loses data flywheel |
| Sub-processors | Long, changing list | Named, change notification | Slower vendor swaps |
| Deletion | Best-effort | Timed, verified, incl. backups/embeddings | Engineering effort |
| Encryption | Provider keys | Customer-managed keys (CMEK/BYOK) | Key-management complexity |

## Failure modes & traps

- **Database-only residency:** primary store pinned while logs, traces and analytics export prompts abroad.
- **Embeddings amnesia:** vector indexes treated as non-data despite deriving from sensitive documents.
- **Training-use ambiguity:** marketing says 'we don't train on your data' while terms permit improvement use; align contract, settings and marketing.
- **Deletion theatre:** records deleted from the app but retained in backups, warehouses and eval sets indefinitely.
- **Sovereignty confusion:** assuming an in-country region defeats foreign government-access law applying to the provider; sovereignty is legal as well as geographic.

## Interview follow-ups

**Q: Customer requires in-country processing and zero retention — design and price it.** A: Inventory every data copy, pin inference/storage/logs, disable prompt capture, contract never-train and zero-retention with providers, verify deletion including embeddings, then price the capacity and model-choice cost as a tier.

**Q: Residency versus sovereignty?** A: Residency is geography; sovereignty adds jurisdiction, provider ownership and government-access exposure.

**Q: How do you debug with zero retention?** A: Customer-approved redacted traces, synthetic reproduction, and eval sets the customer controls; accept slower incident analysis as a priced trade.

**Q: What do you put in the DPA?** A: Regions per data class, retention defaults, sub-processor list with notice, training-use prohibition, deletion timelines and audit rights.

## Cheat sheet

- Inventory copies: prompts, outputs, embeddings, traces, feedback, backups — each needs region, retention, training-use.
- Residency = geography; sovereignty = geography + jurisdiction + provider exposure.
- Levers: regional endpoints, zero-retention modes, CMEK, private networking, DPA terms.
- Strict residency costs capacity and model freshness; price it as a tier.
- Deletion must cover embeddings, logs and backups, with verification.
