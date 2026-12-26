---
title: access control in retrieval (permission-aware search
group: TRACK B — AI Product Management (core to frontier)
order: 136
---
# Access control in retrieval (permission-aware search)

## Definition

Permission-aware retrieval ensures search and RAG systems return only content the requesting user is authorised to see, enforcing access control lists (ACLs) inside the retrieval layer rather than trusting the model or the UI to hide unauthorised material. Every chunk carries permission metadata inherited from its source; every query carries the user's identity and group memberships; retrieval filters candidates to the intersection before ranking, reranking, or context assembly. In banking and other regulated settings this is non-negotiable: an assistant that summarises a document the user cannot open is a data breach with good grammar.

## Intuition

A company library with restricted archives does not let everyone browse everything and rely on readers to avert their eyes from classified files. The catalogue itself only shows what your badge allows. Permission-aware retrieval is badge-checked cataloguing: unauthorised documents do not merely get hidden in the answer — they never enter the candidate set, the context window, the logs, or the model's sight.

## How it works

The architecture has four obligations. First, capture ACLs at ingestion: owner, groups, roles, classification level, and sharing state from the source system, stored per chunk. Second, resolve identity at query time: the user's groups and roles from the identity provider, evaluated fresh, not cached from login last week. Third, filter inside retrieval — pre-filtering during vector/BM25 search (metadata filters, security trimming) rather than post-filtering top results, because post-filtering leaks through ranking gaps, counts, and citations, and starves results when top hits are all unauthorised. Fourth, keep ACLs in sync: permission changes, group membership changes, and deletions propagate with a monitored SLA, because a revoked user retaining retrieval access is a standing breach.

```
query(user, groups) -> hybrid search with ACL filter (chunk.acl intersects user.groups)
                    -> rerank -> context -> answer with citations user can open
never: retrieve everything -> let model/UI hide unauthorised parts
audit: log user, query, chunk ids returned, ACL decision basis
```

Edge cases multiply. Shared documents with link-based access, nested groups, external guests, service accounts, and documents whose permissions differ per section all need explicit modelling. Aggregations leak too: "summarise all layoff plans" must not reveal existence or count of documents the user cannot see. Embeddings themselves can leak information about content, so the vector index needs the same protection as the documents. Caches must be keyed by permission scope, or one user's authorised answer becomes another's leak. Testing requires adversarial accounts: users with partial access probing for existence, content, and metadata of restricted material, in the regression suite.

Performance is a real constraint: ACL filtering over large corpora with complex group sets can slow search, pushing design toward indexed permission tokens, group expansion limits, and partitioning by classification. The PM trade-off is never security versus speed in the abstract; it is which architecture delivers both at your corpus size.

## Diagram

```text
        [User identity + permissions]
            |
            v
        [ACL filter before retrieval]
            |
            v
        [Only authorised chunks ranked]
            |
            v
        [Answer cites allowed sources]
            |
            v
        [Audit log of access]
```

## Worked example

Hypothetical: an internal assistant indexes HR, legal, and engineering wikis. A red-team exercise with a contractor account finds the assistant summarising a restricted restructuring document: retrieval had no ACL filter, and the UI hid the citation link while the answer text disclosed content. Remediation: ACL capture at ingestion, pre-filtering in hybrid search, permission-scoped caching, ACL sync SLA of 15 minutes, and adversarial access tests in CI. Post-fix, the contractor account retrieves zero restricted chunks across 500 probe queries, while authorised HR users see no quality change; p95 latency rises 90 ms from filtering, accepted as the cost of correctness. Hypothetical incident, standard anatomy.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Verdict |
|---|---|---|---|
| No filtering, UI hides sources | Fast to build | Answer text leaks content | Never acceptable |
| Post-filter top-k | Easy retrofit | Leaks via gaps/counts, starves results | Insufficient |
| Pre-filter in retrieval | Correct candidate set | Index/ACL sync complexity | Production standard |
| Partitioned indexes by classification | Strong isolation | Operational overhead | Highly regulated corpora |

## Failure modes & traps

- Filtering citations in the UI while answer text discloses restricted content.
- Post-filtering that leaks existence through result counts and ranking gaps.
- ACLs captured once at ingestion and never synced after permission changes.
- Shared caches keyed by query only, serving authorised answers to unauthorised users.
- Service accounts with broad access used for all queries, bypassing user permissions.
- Existence leakage: "I found 3 documents you cannot access" confirms restricted material.

## Interview follow-ups

**Q1. Why filter inside retrieval?** Anything reaching the context window can surface in the answer, logs, or citations; the candidate set itself must be authorised.

**Q2. Pre-filter versus post-filter?** Pre-filtering gives a correct candidate set; post-filtering leaks through gaps and counts and starves authorised results.

**Q3. How do you keep ACLs current?** Event-driven sync from source systems with a monitored SLA, plus periodic reconciliation audits.

**Q4. How do you test permission safety?** Adversarial accounts with partial access probing content, existence, and metadata, gated in regression tests.

**Q5. What about caches and embeddings?** Permission-scoped cache keys; the vector index protected like the documents, since embeddings leak content signals.

## Cheat sheet

- ACLs per chunk at ingestion; identity resolved fresh per query.
- Pre-filter inside search; never rely on model/UI hiding.
- Sync permission changes and deletions with an SLA.
- Scope caches by permissions; audit every retrieval decision.
- Adversarial access tests are release gates, not audits after incidents.
