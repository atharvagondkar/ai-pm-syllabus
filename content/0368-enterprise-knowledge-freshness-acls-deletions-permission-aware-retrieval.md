---
title: Enterprise knowledge: freshness, ACLs, deletions & permission-aware retrieval
group: Latest — Dec 2026 update
order: 368
---
# Enterprise knowledge: freshness, ACLs, deletions & permission-aware retrieval

## Definition

Enterprise knowledge retrieval must satisfy three constraints consumer RAG can ignore: **permission-awareness** (retrieval respects who may see what, at chunk level, mirroring source-system ACLs), **freshness** (updates and deletions reflected within stated SLAs), and **provability** (audit records of what was retrieved for whom, supporting compliance and incident investigation). The retrieval index becomes a security boundary: anything indexed is potentially answerable, so access control cannot be an afterthought filter on generated text.

## Intuition

An enterprise corpus contains salary bands, unreleased earnings, legal advice and customer data, separated by permissions that exist for legal reasons. A knowledge assistant that indexes everything into one vector store and filters answers by politeness has built a very fluent data leak. The correct mental model: the index is a copy of the company's filing cabinets, and retrieval is an employee pulling files — they may only pull files their badge opens, deletions must actually shred copies, and security must be able to reconstruct who saw what.

## Diagram

```text
source changes/deletes --> re-index + purge embeddings
user ACLs ----------------> filter retrieval per requester
        stale or unauthorised chunk must never reach the model
```

## How it works / Formal theory

ACL synchronisation: connectors ingest documents with their source permissions (users, groups, sharing links), map identities between systems, and keep ACLs updated as sharing changes — often harder than content sync. Retrieval-time enforcement: queries filter by the asker's permission set before ranking/generation, ideally inside the index (pre-filtering) so restricted chunks never enter context. Deletion handling: source deletions propagate to index, caches and derived summaries within SLA; legal holds override deletion where required. Freshness pipelines: change-data-capture or polling with lag monitoring per source.

```
index lag = time from source change to searchable update (p95 per source)
stale-answer rate = answers citing superseded/deleted content / total
permission-leak incidents = answers exposing restricted content (target: 0)
ACL sync coverage = documents with current ACLs / total documents
deletion SLA compliance = deletions propagated within SLA / total deletions
```

Chunk-level granularity matters: one document may mix public and restricted sections; document-level ACLs either over-restrict or leak. Derived artefacts — summaries, graphs, caches — inherit the strictest permissions of their inputs, which complicates precomputation. Testing is adversarial: permission-matrix test suites querying as users with known access, verifying restricted content never surfaces directly, paraphrased, or via summary. Audit logs record user, query, retrieved chunk IDs and answer, retained per compliance policy.

## Worked example

Hypothetical: a 20,000-employee company deploys an internal knowledge assistant over Drive, Confluence and ticketing systems. V1 indexes content with nightly ACL sync and post-generation filtering. Red-team finds two leak classes: documents unshared in the morning remain retrievable until night sync, and paraphrased restricted content passes text filters. V2: ACL-aware pre-filtering in the index, near-real-time ACL change propagation (p95 lag 4 minutes), chunk-level permissions for mixed documents, deletion SLA of 1 hour with compliance dashboard, adversarial permission tests in CI. Hypothetical results: zero leaks in quarterly red-team, stale-answer rate 0.6%, index lag p95 9 minutes for content. The cost is connector engineering exceeding the RAG pipeline itself — the normal enterprise ratio.

## Comparisons & trade-offs

| Enforcement point | Leak risk | Performance | Complexity | Verdict |
|---|---|---|---|---|
| Prompt instruction | Very high | Fast | None | Never sufficient |
| Post-generation filter | High, paraphrase leaks | Fast | Low | Defence in depth only |
| Retrieval pre-filter by ACL | Low | Index design needed | Medium–high | Production standard |
| Per-user/tenant indexes | Lowest | Storage heavy | High | Strict isolation cases |
| Source-system search APIs | Low, native ACLs | Variable latency | Connector dependent | Where APIs allow |

## Failure modes & traps

- **ACL sync lag:** unshared documents remain answerable for hours or days.
- **Paraphrase leakage:** restricted facts reworded past text-matching filters.
- **Summary/graph inheritance:** derived artefacts blending restricted content into shared summaries.
- **Deletion theatre:** source deleted, index/cache/summary copies persist indefinitely.
- **Identity mapping errors:** group membership mismatches granting or denying access wrongly at scale.

## Interview follow-ups

**Q: Where must permissions be enforced?** A: At retrieval, pre-filtering by asker ACLs inside the index, so restricted chunks never enter context; post-filters are backup, not the boundary.

**Q: How do you handle deletions?** A: Propagation pipeline with SLA to index, caches and derived artefacts, compliance dashboard, legal-hold exceptions, verification sampling.

**Q: What freshness do you promise?** A: Per-source lag SLAs measured at p95, displayed where stakes warrant, with stale-answer rate as the outcome metric.

**Q: How do you test for leaks?** A: Adversarial permission-matrix suites, red-teaming paraphrase and summary paths, continuous tests in CI on connector changes.

**Q: Audit requirements?** A: Log user, query, retrieved chunks, answer and timestamp; retention per compliance; reconstructable for incident investigation.

## Operating notes

Run permission and freshness as service-level objectives with named owners per connector: ACL sync lag, content lag, deletion propagation and leak-test results reported beside product metrics. Include permission-matrix tests in connector CI and red-team paraphrase and summary leakage quarterly. Inventory derived artefacts — summaries, graphs, caches, exports — and verify each inherits source permissions and deletion behaviour. Prepare an incident playbook for suspected leaks: revoke, purge, identify affected answers from audit logs, notify per policy. Enterprise buyers will ask for this evidence; having it ready is a competitive asset.

## Cheat sheet

- Index is a security boundary: ACL pre-filtering at retrieval, chunk-level where mixed.
- ACL sync and deletion propagation are first-class pipelines with SLAs.
- Derived summaries/graphs/caches inherit strictest input permissions.
- Leak target is zero; test adversarially, including paraphrase paths.
- Metrics: index lag p95, stale-answer rate, deletion SLA compliance, leaks.
