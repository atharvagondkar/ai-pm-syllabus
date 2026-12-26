---
title: ingestion pipelines (parsing PDFs/docs/tables, OCR, metadata, deduplication, freshness/updates, deletions)
group: TRACK B — AI Product Management (core to frontier)
order: 133
---
# Ingestion pipelines: parsing, OCR, metadata, deduplication, freshness, deletions

## Definition

An ingestion pipeline turns source content — PDFs, Word documents, wikis, tickets, web pages, scans — into indexed, retrievable chunks with metadata, and keeps that index correct as sources change. Stages include extraction/parsing, OCR for scanned or image content, cleaning, chunking, embedding, metadata enrichment (source, owner, dates, permissions), deduplication, and incremental updates including deletions. Ingestion quality is invisible when good and catastrophic when bad: most "the AI gave a wrong answer" incidents in enterprise RAG trace back to stale, duplicated, mis-parsed, or unauthorised content in the index.

## Intuition

A library that buys books but shelves them randomly, keeps superseded editions beside current ones, never removes withdrawn titles, and lets anyone read restricted archives will mislead every reader, however brilliant. Ingestion is librarianship: cataloguing, shelving by rules, weeding old editions, and enforcing who may borrow what. The model is just the reader.

## How it works

Parsing is format-specific warfare. PDFs hide text in columns, headers, footers, tables, and scanned images; layout-aware parsers and OCR recover reading order and table structure, with quality varying wildly by document vintage. Office documents carry tracked changes and comments that must not leak into the index. HTML needs boilerplate stripping. Every parser needs a quality check: sample outputs, measure extraction completeness, and route low-confidence documents for better processing or exclusion.

Metadata is extracted or inherited: title, author/owner, created/updated dates, version, source system, language, and access control list. Permissions must be captured at ingestion and kept in sync, because retrieval-time filtering depends on them. Deduplication uses content hashes for exact copies and similarity hashing for near-duplicates (the same policy PDF in five folders); without it, duplicates crowd retrieval results and outdated copies outvote current ones.

Freshness requires change detection: webhooks or polling from source systems, incremental re-ingestion of changed documents, version supersession, and — hardest — deletions propagating to chunks, embeddings, caches, and backups per retention policy. A deleted or access-revoked document that remains retrievable is both a wrong-answer bug and a security incident.

```
pipeline: source -> parse/OCR -> clean -> chunk -> enrich metadata+ACL
        -> dedup -> embed -> index -> verify (counts, spot checks, freshness SLA)
monitor: ingestion lag, parse failure rate, stale-doc count, deletion propagation time
```

Idempotency matters: re-running ingestion must not duplicate chunks. Stable document and chunk IDs derived from source identity make updates and deletions surgical instead of full re-indexes.

## Diagram

```text
        [Sources: PDFs/docs/tables]
            |
            v
        [Parse + OCR + clean]
            |
            v
        [Dedupe + metadata + ACLs]
            |
            v
        [Embed + index]
            |
            v
        [Freshness, updates, deletions]
```

## Worked example

Hypothetical: a bank's assistant answers from a policy index refreshed monthly by full re-ingestion. Audit finds 12% of indexed policies superseded, the same lending policy present in four versions, and 300 documents from a decommissioned drive whose access was revoked but content remained. Moving to event-driven incremental ingestion with version supersession, near-duplicate detection, ACL sync, and deletion propagation cuts stale-content answers from 9% to under 1% on the eval set and closes the access hole. Ingestion lag SLA: changes reflected within 15 minutes, deletions within 1 hour, both monitored and alerted. Hypothetical numbers; the failure classes are standard.

Ingestion also needs backfill and replay discipline. When a parser improves or chunking strategy changes, reprocessing the corpus must be planned like a migration: shadow index, quality comparison on the eval set, cutover, rollback path. Source-system owners are stakeholders, not just data providers — agreements on change notification, ACL semantics, and retention prevent silent breakage when a wiki reorganises or a drive changes sharing defaults. The pipeline's runbook should name, per source, the owner, sync method, freshness SLA, and escalation path when checks fail.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| Periodic full re-index | Simple, self-healing | Stale between runs, costly | Small, slow-changing corpora |
| Incremental/event-driven | Fresh, efficient | Sync bugs, deletion complexity | Production enterprise RAG |
| Layout-aware parsing + OCR | Tables/scans usable | Cost, latency, errors | PDFs, forms, archives |
| Aggressive dedup | Cleaner retrieval | May merge distinct versions | Messy shared drives |

## Failure modes & traps

- Superseded versions indexed beside current ones; the model blends or picks the old policy.
- Deletions and permission revocations not propagating to the index.
- OCR errors in numbers and names indexed as truth.
- Headers, footers, and boilerplate polluting chunks and embeddings.
- Tracked changes/comments from documents leaking into searchable text.
- No ingestion monitoring, so a broken connector silently freezes the corpus.

## Interview follow-ups

**Q1. Why does ingestion deserve PM attention?** Answer quality, freshness, and access safety are determined there; model choice cannot fix a corrupt corpus.

**Q2. How do you keep the index fresh?** Event-driven incremental updates, version supersession, monitored lag SLAs, and deletion propagation with verification.

**Q3. How do you handle duplicates?** Exact and near-duplicate detection, canonical source selection, and supersession rules so one current version wins.

**Q4. What metadata is non-negotiable?** Source, owner, dates/version, language, and ACL — filtering, citation, and audit depend on them.

**Q5. How do you validate parsing quality?** Sampled extraction checks per format, parse-failure metrics, and retrieval evals sliced by document type.

## Cheat sheet

- Ingestion determines freshness, authority, and access safety.
- Parse layout-aware; OCR with quality checks; strip boilerplate.
- Metadata + ACL captured at ingestion, kept in sync.
- Dedup exact and near copies; supersede old versions.
- Deletions propagate everywhere; monitor lag and failures.
